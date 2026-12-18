---
name: odoo-orm-recordsets
description: >
  Complete guide to Odoo 19.0 recordset operations: building domains with the
  Domain class or the list syntax; creating records (create with Command);
  reading (search, search_count, search_fetch, search_read, browse, read,
  name_search, _read_group); updating (write); deleting and archiving (unlink,
  action_archive); recordset manipulation (mapped, filtered, filtered_domain,
  grouped, sorted, exists, ids); the environment (env, sudo, with_context,
  with_company, with_user, env._); and transactional patterns (SQL wrapper,
  flush and invalidation, savepoints, row locks).
  Trigger: When querying, creating, modifying, or deleting records in Python;
  working with self.env; writing search domains; or chaining recordset operations.
license: Apache-2.0
metadata:
  author: AlessandroRLM
  version: "1.0"
---

## When to Use

Use this skill when:

- Writing any code that reads from or writes to the database
- Building search domains for `search()`, `search_count()`, record rules or view filters
- Using `self.env` to access other models or user/company context
- Chaining `mapped()`, `filtered()`, `sorted()`, `grouped()` on a recordset
- Aggregating data with `_read_group()`
- Needing to run code as superuser (`sudo()`), as another user, or in another company
- Handling transactions with savepoints, row locks or raw SQL

---

## Critical Patterns

### Pattern 1: Domains — the `Domain` Class and the List Syntax

A domain is a logical predicate over records. Odoo 19 represents it as a
`Domain` object (`from odoo.fields import Domain`). Every ORM method that takes
a domain accepts either a `Domain` or the serialized list form; the type alias
is `DomainType` (`Domain | list`).

#### Building domains with `Domain`

```python
from odoo.fields import Domain

confirmed = Domain('state', '=', 'sale')
big = Domain('amount_total', '>', 1000)

both = confirmed & big           # AND
either = confirmed | big         # OR
not_confirmed = ~confirmed       # NOT
mine = Domain.AND([confirmed, big, Domain('user_id', '=', self.env.uid)])
sale_or_done = Domain.OR([Domain('state', '=', 'sale'), Domain('state', '=', 'done')])
everything = Domain.TRUE         # matches every record
nothing = Domain.FALSE           # matches nothing

# Parse a list into a Domain, and serialize it back to the prefix list form.
domain = Domain([('state', '=', 'sale'), ('amount_total', '>', 1000)])
as_list = list(domain)           # ['&', ('state', '=', 'sale'), ('amount_total', '>', 1000)]
```

`Domain` objects are immutable: `&=` and `|=` rebind the name to a new object
and never mutate a domain received as an argument.

When any operand comes from a caller (an RPC argument, the context, an action),
combine with `&` and `|`. `Domain(...)` rejects a malformed list with
`ValueError` (`odoo/orm/domains.py:276`); list concatenation accepts it
silently, so a caller passing `['|', ('id', '>', 0)]` turns an appended
restriction into an OR branch and the restriction no longer applies.

```python
from odoo.api import DomainType


# ❌ A caller's ['|', ('id', '>', 0)] becomes ['|', ('id', '>', 0), ('user_id', '=', uid)]: an OR.
def _get_visible_orders_domain_unsafe(self, domain: list) -> list:
    return domain + [('user_id', '=', self.env.uid)]


# Domain() raises on the malformed list; a valid one stays ANDed with the restriction.
def _get_visible_orders_domain(self, domain: DomainType) -> Domain:
    return Domain(domain) & Domain('user_id', '=', self.env.uid)
```

For domains your own code built, list `+` gives the same result: the parser
joins the top-level terms of a well-formed list with AND
(`odoo/orm/domains.py:275`). Preferring `Domain` operators there too is this
skill's convention: every operand is validated when it is built, so a later
change that leaves one malformed raises instead of turning the concatenation
into an OR, as in the example above. `Domain + list` returns a plain
list (`odoo/orm/domains.py:338`).

To test a domain, use `domain.is_true()` / `domain.is_false()`. `bool(domain)`
is kept for compatibility with the old `[]` check: `Domain.TRUE` is falsy and
every other domain, including `Domain.FALSE`, is truthy.

#### The list syntax

Conditions in a list are joined by an implicit AND. `'&'`, `'|'` and `'!'` are
prefix operators: `'&'` and `'|'` apply to the next two terms, `'!'` to the next one.

```python
domain = [
    ('state', '=', 'sale'),
    ('amount_total', '>', 1000),
    ('user_id', '=', self.env.uid),
]

domain = ['|', ('state', '=', 'sale'), ('state', '=', 'done')]

domain = ['!', ('state', '=', 'cancel')]

# (A AND B) OR (C AND D)
domain = ['|',
    '&', ('state', '=', 'sale'), ('amount_total', '>', 1000),
    '&', ('state', '=', 'done'), ('user_id', '=', self.env.uid),
]
```

#### Condition operators

A condition is `(field_expr, operator, value)`. Valid operators:

| Operator                                | Meaning                                                                                     |
| --------------------------------------- | ------------------------------------------------------------------------------------------- |
| `=`, `!=`                               | equal / not equal; `False` means "not set"                                                  |
| `>`, `>=`, `<`, `<=`                    | comparison                                                                                  |
| `=?`                                    | `True` when `value` is `None`/`False`, otherwise behaves like `=`                           |
| `in`, `not in`                          | value is a collection                                                                       |
| `like`, `ilike` (and `not ...`)         | pattern wrapped in `%...%`; `ilike` is case-insensitive                                     |
| `=like`, `=ilike` (and `not ...`)       | raw SQL `LIKE` pattern (`_` one char, `%` any string)                                      |
| `child_of`, `parent_of`                 | descendants / ancestors along the model's `_parent_name` hierarchy                          |
| `any`, `not any`                        | some related record matches the sub-domain in `value` (many2one, one2many, many2many, `id`) |
| `any!`, `not any!`                      | like `any`, without record rules on the comodel                                             |

Deprecated in 19, still parsed with a `DeprecationWarning`: `'<>'` (use
`'!='`), `'=='` (use `'='`) and any upper-case spelling such as `'IN'` or
`'NOT ILIKE'` (`odoo/orm/domains.py:820,1283,1291`). An unknown operator raises
`ValueError`. `any!`/`not any!` are refused inside a list domain passed to
`Domain([...])`; build them with `Domain('field', 'any!', sub_domain)`.

#### Values

```python
conditions = [
    ('partner_id', '=', partner.id),                 # many2one: compare ids
    ('partner_id', 'in', partners.ids),
    ('partner_id.country_id.code', '=', 'CL'),       # dot-notation traverses many2one/x2many
    ('tag_ids', 'in', tags.ids),                     # has at least one of these tags
    ('tag_ids', 'not in', [tag.id]),                 # has none of these tags
    ('partner_id', '=', False),                      # not set
    ('partner_id', '!=', False),                     # set
    ('partner_id', 'ilike', 'acme'),                 # relational vs string: matches on display_name
    # Descendants: the record itself plus every record below it in the hierarchy.
    ('id', 'child_of', parent.id),
    # Records whose partner is `company` or any of its child contacts.
    ('partner_id', 'child_of', company.id),
]

# Any order with at least one line whose product is out of stock.
out_of_stock = Domain('order_line', 'any', Domain('product_id.qty_available', '<=', 0))
```

Pass ids, not records. A recordset value still works: it is converted to `.ids`
with a logged warning (`odoo/orm/domains.py:838`). ❌ A `NewId` value (a record
created in an onchange, before it is saved) does not: the condition is replaced
by `in []` or `not in []` with only a log line (`odoo/orm/domains.py:833`), so
a positive condition matches nothing and a negative one matches everything.
In onchange code, use `record._origin.id` (`False` for a record never saved)
or filter in memory.

#### Dates

```python
from odoo import fields

Domain('deadline', '<', fields.Date.today())
Domain('birthday.month_number', '=', 2)          # date part: integer value

# Relative values, evaluated in the user's timezone.
Domain('date_order', '>=', 'today')              # today at midnight
Domain('date_order', '<', '-3d +1H')             # now - 3 days + 1 hour
Domain('date_order', '>=', '=monday -1w')        # Monday of the previous week
```

Date parts: `year_number`, `quarter_number`, `month_number`,
`iso_week_number`, `day_of_week`, `day_of_month`, `day_of_year`,
`hour_number`, `minute_number`, `second_number`. Relative values start with
optional `today` or `now`, followed by terms `+N<unit>`, `-N<unit>` or
`=N<unit>` with units `d`, `w`, `m`, `y`, `H`, `M`, `S`, or a lower-case weekday.
Datetime values must be naive UTC; an aware datetime is converted with a warning.

---

### Pattern 2: `search()` and Related Query Methods

```python
# search(domain, offset=0, limit=None, order=None) -> recordset
# Always returns a recordset: empty when nothing matches, never None.
orders = self.env['sale.order'].search([('state', '=', 'sale')])

recent = self.env['sale.order'].search(
    [('state', '=', 'sale')],
    limit=10,
    order='date_order desc, id desc',
)

# search_count(domain, limit=None) -> int: a SELECT COUNT(*), no records loaded.
count = self.env['sale.order'].search_count([('state', '=', 'sale')])
has_any = bool(self.env['sale.order'].search_count([('state', '=', 'sale')], limit=1))
```

- `order` takes stored fields and non-stored related fields, with optional
  `asc`/`desc` and `nulls first`/`nulls last`. Ordering by a many2one sorts by
  the comodel's `_order`, not by the raw id; write `partner_id.id` to sort by id.
  When `order` is omitted, the model's `_order` applies.
- Records with `active=False` are excluded unless the domain filters on
  `active` or the context has `active_test=False`:
  `Model.with_context(active_test=False).search(...)`.
- `search()` applies the current user's access rights and record rules.
- pylint-odoo `no-search-all` (OCA mandatory) flags `search([])` without
  `limit`. An empty domain is reasonable on a model bounded by configuration
  (companies, journals, warehouses); on a transactional model it loads every
  row. Pass a real domain or a `limit`, or disable the message on that line
  with the reason when the model is bounded. `search_count([])` is not flagged.
- Use `search_count()` when only the number is needed: it runs a
  `SELECT COUNT(*)` and loads no records. When the code uses the records
  anyway, `len(records)` costs nothing more.
- A `search()` per record inside a loop runs one query per iteration. For more
  than a handful of records, search once with an `in` condition on the loop's
  ids and split the result with `grouped()`; see `performance.md`.

#### `search_fetch()` and `fetch()`

```python
# Search and load the given fields into the cache in the minimum number of queries.
orders = self.env['sale.order'].search_fetch(
    [('state', '=', 'sale')],
    ['name', 'partner_id', 'amount_total'],
    limit=100,
)

# Load fields for records already in hand.
orders.fetch(['name', 'amount_total'])
```

Use `search_fetch()` in backend code that is about to read known fields of the
result. It returns records, not dicts, and is private: it is not callable over RPC.

#### `search_read()` and `read()`

```python
# list of dicts; useful when the caller needs plain data (RPC, exports).
data = self.env['sale.order'].search_read(
    domain=[('state', '=', 'sale')],
    fields=['name', 'partner_id', 'amount_total'],
    limit=100,
    order='date_order desc',
)
# [{'id': 1, 'name': 'S00001', 'partner_id': (5, 'Partner name'), 'amount_total': 500.0}, ...]

values = orders.read(['name', 'partner_id'])
```

Many2one values come back as `(id, display_name)` (a list once serialized to
JSON), x2many values as a list of ids. Pass `load=None` to get the bare id of
many2one fields.

#### `name_search()`

```python
# name_search(name='', domain=None, operator='ilike', limit=100) -> list[tuple[int, str]]
matches = self.env['res.partner'].name_search('acme', domain=[('is_company', '=', True)], limit=5)
```

Renamed in 19: the extra filter parameter is `domain`
(`odoo/orm/models.py:1527`); the 17.0 keyword `args=` raises `TypeError`.

#### Aggregation: `_read_group()`

```python
groups = self.env['sale.order']._read_group(
    domain=[('state', '=', 'sale')],
    groupby=['partner_id', 'date_order:month'],
    aggregates=['amount_total:sum', '__count'],
)
for partner, month, total, count in groups:
    ...
```

`_read_group(domain, groupby=(), aggregates=(), having=(), offset=0, limit=None, order=None)`
returns a list of tuples: the groupby values first, then the aggregates, in the
order requested. Relational groupby values are recordsets, so
`partner.name` works directly. Aggregates are `'field:func'` with a PostgreSQL
aggregate function, `count_distinct`, or `recordset`; `'__count'` counts the
records of each group. Date groupbys accept `day`, `week`, `month`, `quarter`,
`year` and the integer date parts listed in Pattern 1.

`read_group()` is deprecated in 19: it still works but emits a
`DeprecationWarning` (`odoo/orm/models.py:2754`); no pylint-odoo message flags
it. Use `_read_group()` in backend code, or `formatted_read_group()` (same
parameters as `_read_group()`, defined by the `web` module) when the caller
needs the list-of-dicts format the web client uses.

---

### Pattern 3: `browse()` — Records from Known IDs

```python
partner = self.env['res.partner'].browse(42)
partners = self.env['res.partner'].browse([1, 2, 3])
name = partner.name    # the first field access runs the query
```

`browse()` runs no query and checks nothing. The first field read checks
access rights and record rules (`AccessError`) and raises `MissingError` for ids
that do not exist. Filter possibly stale ids with `.exists()`. Ids received
from a caller (RPC arguments, context, URL) are untrusted; browsing them under
`sudo()` is covered in `security.md`.

---

### Pattern 4: `create()` — Insert Records

```python
from odoo.fields import Command

order = self.env['sale.order'].create({
    'partner_id': partner.id,
})

# One call for many records: the ORM batches the INSERTs.
orders = self.env['sale.order'].create([
    {'partner_id': first_partner.id},
    {'partner_id': second_partner.id},
])

task = self.env['project.task'].create({
    'name': 'My Task',
    'project_id': project.id,
    'tag_ids': [Command.set([first_tag.id, second_tag.id])],
})

order = self.env['sale.order'].create({
    'partner_id': partner.id,
    'order_line': [
        Command.create({'product_id': product.id, 'product_uom_qty': 1.0}),
    ],
})
```

`create()` takes a list of dicts and returns a recordset of the same length;
a single dict returns a single record. `Command` is also importable as
`from odoo import Command`.

---

### Pattern 5: `write()` — Update Records

```python
order.write({'state': 'sale', 'note': 'Approved'})

# Same values on every record: a single write() call for the whole recordset.
orders.write({'state': 'cancel'})

# Assigning a field calls write() for that record.
order.note = 'Approved'
```

x2many fields take a list of commands. Each dict key appears once, so put every
command for a field in the same list:

```python
record.write({
    'tag_ids': [
        Command.link(new_tag.id),        # (4, id) add an existing record
        Command.unlink(old_tag.id),      # (3, id) remove the link, keep the record
    ],
    'line_ids': [
        Command.create({'name': 'New line'}),    # (0, 0, values)
        Command.update(line.id, {'qty': 5}),     # (1, id, values)
        Command.delete(obsolete_line.id),        # (2, id) delete the record
    ],
})

record.write({'tag_ids': [Command.clear()]})                     # (5,) remove all links
record.write({'tag_ids': [Command.set([t1.id, t2.id])]})         # (6, 0, ids) replace all
```

The tuple forms in the comments are the same integers and still work; the
`Command` helpers make the intent readable.

When every record gets the same values, call `write()` once on the recordset:
each `write()` call repeats the access check, value conversion and compute
triggering, while the database UPDATEs are batched at flush either way
(`_write_multi`, `odoo/orm/models.py:4530`). When the values depend on the
record, write per record: `write()` applies one dict to every record in `self`
(`odoo/orm/models.py:4340`).

---

### Pattern 6: `unlink()` and Archiving

```python
record.unlink()
stale = self.env['mail.message'].search([
    ('date', '<', cutoff),
    ('message_type', '=', 'notification'),
])
stale.unlink()

# Hide records without deleting them (models with an `active` field).
records.action_archive()
records.action_unarchive()
```

`toggle_active()` is deprecated in 19: it emits a `DeprecationWarning`
(`odoo/orm/models.py:5808`); call `action_archive()` or `action_unarchive()`
instead.

---

### Pattern 7: Recordset Manipulation Methods

#### `mapped()`

```python
names = orders.mapped('name')                   # list of str
partners = orders.mapped('partner_id')          # recordset, duplicates removed
banks = orders.mapped('partner_id.bank_ids')    # dot path: union of recordsets
total = sum(lines.mapped('price_subtotal'))
discounted = orders.mapped(lambda o: o.amount_total * 0.9)
```

A function that returns records yields their union, keeping the order of first
occurrence.

#### `filtered()` and `filtered_domain()`

```python
active_orders = orders.filtered('active')
company_orders = orders.filtered('partner_id.is_company')   # any value on the path is truthy
mine = orders.filtered(lambda o: o.user_id == self.env.user)
confirmed = orders.filtered(Domain('state', '=', 'sale'))
confirmed = orders.filtered_domain([('state', '=', 'sale'), ('amount_total', '>', 1000)])
```

Both filter in memory and keep the recordset's order; fields not yet in cache
are still fetched.

#### Recordset methods, comprehensions and queries

OCA (CONTRIBUTING, Idioms) asks for `filtered`, `mapped` and `sorted` on
recordsets. No pylint-odoo message enforces it, so choose by what the result
must be:

- Use `mapped('relation')` when you want the related records: it returns their
  union, without duplicates or empty values. A comprehension returns a list
  with one entry per record, duplicates and empty recordsets included.
- For a scalar field, `mapped('field')` and a comprehension return the same
  list; `mapped()` also fetches the field for the whole set in one query when
  it exceeds the prefetch size (`odoo/orm/models.py:6182`). Use a comprehension
  when each item combines several fields or builds a key-value pair, such as
  `{line.id: line.qty for line in lines}`.
- Use `filtered()` on records already in hand: it sees unsaved (onchange)
  records and pending values, and runs no query for cached fields. Use
  `search()` with a domain when the records are not loaded yet or the set is
  large: the database applies the condition, record rules and indexes, and
  only the matching rows come back. `filtered_domain()` evaluates a domain in
  memory, so the same domain can serve both.

#### `grouped()`

```python
by_partner = orders.grouped('partner_id')        # {res.partner(5,): sale.order(1, 4), ...}
by_month = orders.grouped(lambda o: o.date_order.month)
```

`grouped()` partitions records already in hand without an aggregation query.
Every resulting recordset shares the original prefetch set.

#### `sorted()`

```python
by_date = orders.sorted('date_order')
by_amount_then_id = orders.sorted('amount_total desc, id')   # same syntax as `order`
by_lambda = orders.sorted(lambda o: o.partner_id.name)
default_order = orders.sorted()                              # model's _order
reversed_dates = orders.sorted('date_order', reverse=True)
```

#### Other helpers

```python
records = records.exists()       # drop ids deleted from the database; new records are kept
id_list = records.ids            # list[int]

combined = record_a | record_b   # union, duplicates removed
concatenated = record_a + record_b   # concatenation, duplicates kept
common = record_a & record_b     # intersection
diff = record_a - record_b       # difference
is_member = record in records    # True only for a single record present in `records`
has_name = 'name' in records     # True if the model has a field `name`
```

`ensure_one()` raises `ValueError("Expected singleton: ...")` unless the
recordset holds exactly one record. Call it at the top of a method that treats
`self` as one record (reads `self.field` as a single value, returns an action
for `self.id`). Reading a field on several records already raises, but on an
empty recordset it returns the field's empty value without error
(`odoo/orm/fields.py:1660`), and a `write()` on several records changes all of
them; `ensure_one()` stops both. A method that loops `for record in self`
does not need it.

```python
from typing import Any

from odoo.exceptions import UserError


def action_confirm_order(self) -> dict[str, Any]:
    self.ensure_one()
    if self.state != 'draft':
        raise UserError(self.env._("Only draft orders can be confirmed."))
    self.write({'state': 'sale'})
    return {'type': 'ir.actions.act_window', 'res_model': self._name, 'res_id': self.id, 'view_mode': 'form'}
```

---

### Pattern 8: Environment — `self.env`

#### Attributes

```python
partners = self.env['res.partner'].search([('customer_rank', '>', 0)])

user = self.env.user          # res.users record, in sudo mode
uid = self.env.uid            # int
company = self.env.company    # first of allowed_company_ids, else the user's main company
companies = self.env.companies    # allowed_company_ids (company switcher), else all the user's companies
lang = self.env.lang          # context 'lang', or None
tz = self.env.tz              # pytz timezone: context 'tz', user tz, or UTC
cr = self.env.cr              # database cursor
su = self.env.su              # True in sudo mode

value = self.env.context.get('my_key', default_value)
```

`self.env.context` is a `frozendict`: item assignment raises. Change it with
`with_context()`.

Deprecated in 19: `self._cr`, `self._uid` and `self._context` emit a
`DeprecationWarning` (`odoo/orm/models.py:5931`); use `self.env.cr`,
`self.env.uid`, `self.env.context`. pylint-odoo `deprecated-self-cr` (OCA
mandatory) flags `self._cr`.

#### Translations: `self.env._`

```python
raise UserError(self.env._("Order %s cannot be cancelled.", order.name))
```

`self.env._` translates into the environment's language and needs no import.
Pass format arguments to it; formatting the string before the call makes the
lookup miss the translation. pylint-odoo enforces this in the OCA mandatory
config: `prefer-env-translation` (use `self.env._`),
`translation-not-lazy`, `translation-format-interpolation` and
`translation-fstring-interpolation` (no formatting before the call), and
`translation-positional-used` (several arguments need named placeholders:
`self.env._("%(order)s for %(partner)s", order=..., partner=...)`).

#### `with_context()`

```python
from odoo.tools import clean_context

partner_fr = partner.with_context(lang='fr_FR')                     # current context + lang
no_defaults = partner.with_context(clean_context(self.env.context))  # drops every default_* key
```

`with_context(ctx=None, /, **overrides)` builds
`dict(ctx if ctx is not None else env.context, **overrides)`. Passing a dict
replaces the context instead of extending it, except `allowed_company_ids`,
which is carried over when the new context does not set it
(`odoo/orm/models.py:6040`). ❌ `with_context(ctx)` with a dict meant to add
keys silently drops `lang`, `tz`, `active_test` and every other key the caller
set. pylint-odoo `context-overridden` (OCA mandatory) flags a lone dict
argument; pass keys as keyword arguments (`with_context(**ctx)` to merge a
dict).

Context keys propagate to every call made with the new records, including
`create()` of other models: a `default_<field>` key also sets the default of any
other model that has a field with that name. Replacing the context is the
right call when such keys must not reach the next call:
`clean_context(self.env.context)` (`odoo/tools/misc.py:957`) returns the
context without its `default_*` keys, which `default_get()` reads
(`odoo/orm/models.py:1291`), and the linter does not flag it.

Removed in 19: the `force_company` key is no longer supported; setting it emits
a `DeprecationWarning` (`odoo/orm/models.py:6059`), and neither `env.company`
nor company-dependent fields read it. Use `with_company(company)`.

#### `sudo()`, `with_user()`, `with_company()`

These are recordset methods; `Environment` has no `sudo`, `with_user` or
`with_company` attribute, so `self.env.with_user(...)` raises `AttributeError`.

```python
# sudo(flag=True): skip access rights and record rules; the user stays the same.
payslip_count = self.env['hr.payslip'].sudo().search_count([('employee_id', '=', employee.id)])
record.sudo(False)                                  # back to normal checks

# with_user(user): run as another user, without sudo mode (the superuser is always in sudo mode).
order = self.env['sale.order'].with_user(other_user).create({'partner_id': partner.id})

# with_company(company): company first in allowed_company_ids.
company_orders = self.env['sale.order'].with_company(other_company)

# Environment-level equivalent: a new env with changed cr/user/context/su.
other_env = self.env(user=other_user)
other_env['sale.order'].search([('state', '=', 'sale')])
```

`sudo()` crosses record-rule boundaries, including company isolation: records
from companies the user cannot access become visible, and methods that pick
"the" record among many (default company, a BoM) may pick a different one
(`odoo/orm/models.py:5973`). When to use `sudo()` and what a sudo result may
expose is covered in `security.md`.

#### `ref()`

```python
admin = self.env.ref('base.user_admin')
group = self.env.ref('base.group_user')
maybe = self.env.ref('my_module.optional_record', raise_if_not_found=False)   # None if missing
```

---

### Pattern 9: Transactions and Raw SQL

This pattern covers the API. Transaction correctness (when to commit, roll
back or isolate work) is covered in `security.md`.

The ORM delays writes: field updates stay in memory until a flush.
`cr.execute()` does not flush (`odoo/sql_db.py:420`), so ❌ raw SQL without a
prior `flush_model()`
reads stale column values, and an UPDATE is later overwritten by the pending
values. After raw SQL writes, invalidate the cache, or reads keep returning the
old cached values, and call `modified()` on the written records, or stored
computed fields that depend on the column stay stale. Build queries with the `SQL` wrapper
(`from odoo.tools import SQL`): its parameters are passed to psycopg2, never
interpolated.

```python
from datetime import datetime

from odoo import fields, models
from odoo.tools import SQL


class MyModuleModel(models.Model):
    _inherit = 'my.module.model'

    def _close_stale_drafts(self, cutoff: datetime) -> int:
        model = self.env['my.module.model']
        # Pending ORM values for these columns would be flushed after the
        # UPDATE and overwrite it.
        model.flush_model(['state', 'processed_at', 'create_date', 'company_id'])
        rows = self.env.execute_query(SQL(
            """
            UPDATE my_module_model
               SET state = %s, processed_at = %s
             WHERE state = %s AND create_date < %s AND company_id = %s
            RETURNING id
            """,
            'done', fields.Datetime.now(), 'draft', cutoff, self.env.company.id,
        ))
        closed = model.browse([record_id for record_id, in rows])
        closed.invalidate_recordset(['state', 'processed_at'])
        # stored computes depending on these columns are recomputed only for
        # the records the framework is told about (see performance.md)
        closed.modified(['state', 'processed_at'])
        return len(closed)

    def _partner_totals(self) -> dict[int, float]:
        self.env['sale.order'].flush_model(['partner_id', 'amount_total', 'state'])
        rows = self.env.execute_query(SQL(
            "SELECT partner_id, SUM(amount_total) FROM sale_order WHERE state = %s GROUP BY partner_id",
            'sale',
        ))
        return dict(rows)
```

- `env.execute_query(sql)` runs the query and returns `list[tuple]`;
  `env.execute_query_dict(sql)` returns `list[dict]`. Both flush only the fields
  recorded in the `SQL` object's metadata (`SQL.identifier(table, column, to_flush=field)`).
  A hand-written query string carries none, so flush explicitly.
- `invalidate_model(fnames=None, flush=True)` flushes before invalidating
  (`odoo/orm/models.py:6738`). Without the flush before the UPDATE, that flush
  writes the stale in-memory values over the SQL change.
- `SQL.identifier(name)` quotes a table or column name. pylint-odoo
  `sql-injection` (OCA mandatory) flags queries built by string formatting.
- Raw SQL skips access rights, record rules, `active` filtering, translations
  and computed-field recomputation. When to bypass the ORM (OCA CONTRIBUTING,
  "Do not bypass the ORM") and SQL injection are covered in `security.md`.

#### Savepoints

```python
import logging

from odoo.api import Self
from odoo.exceptions import UserError

_logger = logging.getLogger(__name__)


def _process_each(self, records: Self) -> None:
    for record in records:
        try:
            with self.env.cr.savepoint():
                record._do_risky_operation()
        except UserError as error:
            _logger.warning("Skipped %s: %s", record, error)
```

`cr.savepoint(flush=True)` flushes on entry and rolls back to the savepoint
when an exception leaves the block, so the rest of the transaction stays
usable. `ValidationError`, `AccessError`, `MissingError` and `LockError` all
subclass `UserError` (`odoo/exceptions.py:77-119`).

Which exceptions to catch depends on what a failure means:

- Catch `UserError` (or a narrower class) when a business refusal for one
  record must not stop the others, as above. A programming error (`KeyError`,
  `TypeError`) then still stops the loop and shows up.
- Catch `Exception` only for best-effort work whose failure must never abort
  the caller (demo data, optional notifications), and log it with
  `_logger.exception(...)` so the traceback is kept: the savepoint has already
  rolled back the failed work, so the log is the only trace of a programming
  error caught there.
- pylint-odoo `except-pass` (OCA mandatory, CONTRIBUTING "Exceptions") flags an
  `except` block that only contains `pass`; log the exception and say why
  continuing is safe.

When raising, use `UserError` for an error the user can act on, or the
narrower class from `odoo.exceptions` that matches the cause (OCA
CONTRIBUTING, Idioms); `ValueError` from `ensure_one()` marks a programming
error.

Each savepoint that writes holds a subtransaction id until the transaction
ends, and PostgreSQL keeps only 64 of them in its per-backend cache; past that,
visibility checks in every session slow down. For loops whose record count can
grow, process in batches per transaction (a scheduled action) instead of one
savepoint per record.

#### Row locks

```python
records.lock_for_update()                      # raises LockError if any row is locked by another transaction
locked = records.try_lock_for_update(limit=50) # the subset that could be locked
```

Both use `FOR UPDATE SKIP LOCKED`, so they never wait for another transaction.
Pass `allow_referencing=True` (`FOR NO KEY UPDATE`) when the work does not
change identifiers, so other transactions can still reference the rows.

#### Commit

The framework commits at the end of the request or cron job and rolls back on
an unhandled exception. Inside tests, `cr.commit()` raises `AssertionError`
(`odoo/tests/common.py:1071`). pylint-odoo `invalid-commit` (OCA mandatory)
flags `cr.commit()`; when an explicit commit is correct is covered in
`security.md`.

---

## Decision Tree

```
Combine a caller's domain?               → Domain(...) with & | ~ (list + only for self-built domains)
Query records matching conditions?       → search(domain)
Count records?                           → search_count(domain); len(records) if the records are used anyway
Search and read known fields in backend? → search_fetch(domain, field_names)
Plain dicts for RPC or export?           → search_read(domain, fields)
Aggregate (sum, count) by group?         → _read_group(domain, groupby, aggregates)
Grouped dicts for the web client?        → formatted_read_group(...); read_group() is deprecated
Fetch by known IDs?                      → browse(ids) (+ exists() if ids may be stale)
Autocomplete by display name?            → name_search(name, domain=...)
Create one record?                       → create({vals})
Create many records at once?             → create([vals1, vals2, ...])
Set x2many values?                       → Command.create/link/unlink/set/clear/...
Same values on every record?             → recordset.write({vals}), one call
Update one field on one record?          → record.field = value (calls write)
Delete records?                          → recordset.unlink()
Hide records without deleting?           → action_archive() / action_unarchive()
Extract field values / related records?  → mapped('field') (comprehension for per-record pairs)
Filter records already loaded?           → filtered(lambda | 'field' | Domain) / filtered_domain(domain)
Partition records in memory?             → grouped('field' | lambda)
Sort in memory?                          → sorted('field desc, id' | lambda)
Remove deleted from set?                 → exists()
Method treats self as one record?        → ensure_one() at the top
Run as superuser?                        → recordset.sudo(); when and how: security.md
Run as another user?                     → recordset.with_user(user)
Switch company?                          → recordset.with_company(company); force_company removed
Change language/context?                 → with_context(lang='xx_XX'); drop default_* keys: clean_context
Translate a message?                     → self.env._("...", args)
Write raw SQL?                           → flush_model + execute_query(SQL(...)) + invalidate + modified
Partial rollback on failure?             → with env.cr.savepoint()
Lock rows before updating?               → lock_for_update() / try_lock_for_update()
```

---

## Commands

```bash
# Interactive shell; env is in superuser mode and the transaction is rolled
# back on exit unless the session calls env.cr.commit().
./odoo-bin shell -d mydb

# Non-interactive: the shell executes Python read from stdin.
echo "print(env['sale.order'].search([('state', '=', 'sale')], limit=3).mapped('name'))" | ./odoo-bin shell -d mydb
echo "print(env['res.partner'].search_count([('customer_rank', '>', 0)]))" | ./odoo-bin shell -d mydb

# Log every SQL query (shortcut for --log-handler=odoo.sql_db:DEBUG)
./odoo-bin -d mydb --log-sql

# Slowest queries (requires the pg_stat_statements extension)
psql -d mydb -c "SELECT query, mean_exec_time FROM pg_stat_statements ORDER BY mean_exec_time DESC LIMIT 5;"
```

---

## Related

- `orm-models.md`: model classes, `_order`, `_rec_name`, `_rec_names_search`
- `orm-fields.md`: field types, relational fields, `active`, `index=True`
- `orm-decorators.md`: `@api.model_create_multi`, `@api.depends`, `@api.private`
- `actions.md`: action dictionaries returned from Python methods, cron jobs
- `mixins.md`: `mail.thread` and `message_post()`
- `performance.md`: prefetching, batching, `_read_group()` over loops
- `testing.md`: test transactions and `with_user()` in tests
- `security.md`: access rights, record rules, `sudo()` and public methods
- `manifest.md`: module dependencies such as `web`
