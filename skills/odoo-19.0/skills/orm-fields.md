---
name: odoo-orm-fields
description: >
  Reference for Odoo 19.0 field types and their options.
  Covers scalar fields (Char, Text, Html, Integer, Float, Monetary, Boolean,
  Date, Datetime, Selection, Binary, Image), relational fields (Many2one,
  One2many, Many2many, Command), and field modes and options (compute,
  related, store, copy, index, ondelete, required, readonly, translate,
  aggregator, tracking, groups, company_dependent), field and variable
  naming conventions, and what 17.0 field options do in 19.0.
  Trigger: When declaring any field on a model, choosing between field types,
  configuring compute/related/store options, or understanding field parameters.
license: Apache-2.0
metadata:
  author: AlessandroRLM
  version: "1.0"
---

## When to Use

Use this skill when:

- Declaring any new field on a model
- Choosing between field types (e.g. Float vs Monetary, Char vs Text)
- Deciding whether a computed field should be `store=True` or `store=False`
- Using `related=` to mirror a field from a linked model
- Configuring `index`, `copy`, `ondelete`, `translate`, `tracking`, `groups`, `required`, `readonly`, `aggregator`
- Working with Many2one, One2many, or Many2many relationships and their write commands
- Naming a field or a variable that holds records or ids
- Porting field declarations written for 17.0

---

## Critical Patterns

### Pattern 1: Scalar Field Types

| Field       | PostgreSQL column                                         | What to know                                                                                                                                                                                                           |
| ----------- | --------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Char`      | `varchar`; `varchar(n)` with `size=n`; `jsonb` if translated | `size=n` sizes the column, caps input length in the web client, and silently truncates longer values on `create()`/`write()`. The source marks `size` deprecated in a comment only; it emits no warning. Raising or removing `size` widens the column on upgrade; lowering it leaves the column as is. `trim=True` (default) is applied by the web client and by imports only; `write()` from Python stores the value untrimmed.                              |
| `Text`      | `text`; `jsonb` if translated                             | Multi-line plain text, no size.                                                                                                                                                                                        |
| `Html`      | `text`; `jsonb` if translated                             | Sanitized on write by default (`sanitize=True`). `sanitize_style`, `sanitize_tags`, `sanitize_attributes`, `strip_style`, `strip_classes` tune it.                                                                     |
| `Integer`   | `int4`                                                    | `aggregator='sum'` by default, except a field named `sequence` (no aggregator).                                                                                                                                       |
| `Float`     | `float8` without `digits`; `numeric` with `digits`        | `digits` is `(total, decimals)` or the name of a `decimal.precision` record; values are rounded to that scale on write. `aggregator='sum'` by default.                                                                  |
| `Monetary`  | `numeric`                                                 | Amount in the currency of `currency_field` (default `'currency_id'`, then `'x_currency_id'`). Rounded to that currency's decimals. `aggregator='sum'` by default.                                                       |
| `Boolean`   | `bool`                                                    |                                                                                                                                                                                                                        |
| `Date`      | `date`                                                    | Python value is `datetime.date`. Compare only with `date` objects.                                                                                                                                                     |
| `Datetime`  | `timestamp` (without time zone)                           | Naive datetime in UTC. Assigning a timezone-aware datetime raises `ValueError`. The web client converts to the user's timezone.                                                                                       |
| `Selection` | `varchar`                                                 | `selection` is a list of `(value, label)`, a method, or a method name.                                                                                                                                                 |
| `Binary`    | none by default; `bytea` with `attachment=False`          | `attachment=True` is the default: the value lives in `ir.attachment`, not in the model's table.                                                                                                                        |
| `Image`     | same as `Binary`                                          | Resized on write to `max_width`/`max_height` keeping the aspect ratio (default `0`: no resize). `verify_resolution=True` rejects images above 50 megapixels.                                                            |

Translated fields (`translate=True`) are stored as a `jsonb` column keyed by
language code, whatever the field type.

```python
from odoo import fields, models


class MyOrder(models.Model):
    _name = 'my.order'
    _description = 'My Order'
    _inherit = ['mail.thread']

    name = fields.Char(required=True, copy=False, index='trigram')
    code = fields.Char(size=16)
    note = fields.Text(translate=True)
    body = fields.Html(sanitize_style=True)
    sequence = fields.Integer(default=10)
    # A named precision comes from the module that defines it (here: uom), so
    # the module must depend on it. An unknown name silently yields 2 decimals.
    quantity = fields.Float(digits='Product Unit')
    # Summing percentages in grouped list views is meaningless.
    discount = fields.Float(digits=(5, 2), aggregator='avg')
    company_id = fields.Many2one('res.company', required=True, default=lambda self: self.env.company)
    currency_id = fields.Many2one(related='company_id.currency_id', store=True)
    price = fields.Monetary()
    is_urgent = fields.Boolean()
    deadline = fields.Date(default=fields.Date.context_today)
    confirmed_at = fields.Datetime(readonly=True, copy=False)
    state = fields.Selection(
        selection=[
            ('draft', 'Draft'),
            ('confirmed', 'Confirmed'),
            ('done', 'Done'),
            ('cancelled', 'Cancelled'),
        ],
        default='draft',
        required=True,
        tracking=True,
    )
    attachment = fields.Binary()
    attachment_name = fields.Char()
    image_1920 = fields.Image(max_width=1920, max_height=1920)
```

Facts the example relies on:

- `string` is optional: the ORM derives the label from the field name,
  dropping a trailing `_id`/`_ids` and capitalizing words (`partner_id` →
  "Partner"). Leaving it out when it equals that label is an OCA convention
  (CONTRIBUTING, Fields) enforced by pylint-odoo `attribute-string-redundant`.
- Field labels and help texts are exported for translation without `_()`;
  wrapping them is flagged by pylint-odoo `translation-field`.
- `required=True` adds `NOT NULL` to a stored column. On a table with rows,
  empty rows are first filled with the field's default; without a default the
  constraint cannot be added, the failure is only logged, and the column stays
  nullable.
- `index=True` on a translated field is ignored with a warning. Translated
  fields accept only `index='trigram'`.
- `fields.Date.today` returns the date in UTC (the server process runs with
  `TZ=UTC`); `fields.Date.context_today` returns the date in the user's
  timezone. Use `context_today` for a date the user reads or enters (document
  dates, deadlines): with `Date.today`, a user at UTC-5 creating a record
  after 19:00 gets tomorrow's date. `Date.today` fits dates with no user
  behind them, such as cron bookkeeping.
- `translate=True` suits text the business maintains per language (product
  names, descriptions, website and mail content). Leave it off for codes,
  references and names entered once in one language: the column becomes
  `jsonb`, only a trigram index applies, and a write updates only the current
  language, so the other languages keep their previous text until someone
  translates it.
- A field named `state` gets `copy=False` unless declared otherwise.
- `min_display_digits=` (int or precision name) without `digits` creates a
  `numeric` column that keeps every significant digit and only pads the
  display, for example `min_display_digits='Product Price'` (a precision
  defined by `product`).

### Pattern 2: Relational Field Types

```python
from odoo import fields, models


class MyOrder(models.Model):
    _name = 'my.order'
    _description = 'My Order'

    partner_id = fields.Many2one(
        'res.partner',
        required=True,
        index=True,
        ondelete='restrict',
        domain=[('is_company', '=', True)],
        context={'default_is_company': True},
    )
    user_id = fields.Many2one(
        'res.users',
        default=lambda self: self.env.user,
        index='btree_not_null',
    )
    line_ids = fields.One2many('my.order.line', 'order_id', copy=True)
    tag_ids = fields.Many2many('my.order.tag')
    reviewer_ids = fields.Many2many('res.users', 'my_order_reviewer_rel', 'order_id', 'user_id')
    approver_ids = fields.Many2many('res.users', 'my_order_approver_rel', 'order_id', 'user_id')


class MyOrderLine(models.Model):
    _name = 'my.order.line'
    _description = 'My Order Line'

    order_id = fields.Many2one('my.order', required=True, index=True, ondelete='cascade')
```

Many2one:

- Stores the foreign key (`int4`) in this table. No index is created unless
  `index` is set. Index a Many2one when its table grows and the column is
  filtered, grouped or joined on, or when it is the inverse of a One2many:
  reading the One2many searches on it, and deleting a comodel record scans
  the column to apply `ondelete`. Skip the index on small configuration
  tables (PostgreSQL reads them sequentially anyway, so the index only adds
  write cost), on
  transient models (the vacuum keeps them small), and when a composite index
  already starts with the column (PostgreSQL uses its leading column).
  `index='btree_not_null'`
  suits columns that are mostly empty. Index types and costs:
  `performance.md`.
- `ondelete` defaults to `'set null'`, or `'restrict'` when `required=True`.
  Choose it by ownership: `'cascade'` when this record belongs to the target
  (lines of a document), `'restrict'` when deleting the target must be
  blocked while records point to it (master data used by posted documents),
  `'set null'` when the link is optional. `required=True` with
  `ondelete='set null'` raises `ValueError` when the registry loads, and so
  does `'restrict'` towards `ir.model`, `ir.model.fields`, `ir.module.module`
  and the other reflection models.
- On a TransientModel pointing to a regular model, the default is `'cascade'`
  for required fields, so wizards never block deletions. A Many2one from a
  regular model to a TransientModel is forbidden (`ValueError`).
- `domain` and `context` only filter and configure the selection widget in
  the client; `write()` accepts any record. Enforce real rules with
  `@api.constrains` or `check_company=True` plus `_check_company_auto = True`.
  A `domain=` computed by a method follows the same lambda rule as `default=`
  (Pattern 3).
- `bypass_search_access=True` lets searches through this field skip the
  comodel's access rules (17's `auto_join` no longer exists, see Pattern 4);
  when to accept that is in `security.md`.

One2many:

- Stores nothing in this table; it reads the comodel's inverse Many2one, which
  must exist (missing inverse raises an error at load).
- `copy=False` by default: duplicating the parent does not duplicate children
  unless `copy=True`.

Many2many:

- Without `relation`, the join table is `<table1>_<table2>_rel` (alphabetical
  order of the two tables), with columns `<model_table>_id` and
  `<comodel_table>_id`.
- A Many2many from a model to itself needs an explicit `relation` (assertion
  error otherwise).
- Two Many2many fields of the same model on the same comodel get the same
  implicit table and columns, which raises `TypeError` at load. Give each its
  own `relation`, as `reviewer_ids` and `approver_ids` do. Two fields that
  both declare the same `relation` explicitly are allowed and share the rows.
- `ondelete` accepts only `'cascade'` (default) or `'restrict'`.

### Pattern 3: Computed, Related, and Default Fields

```python
from datetime import date, timedelta

from odoo import api, fields, models


class MyOrder(models.Model):
    _name = 'my.order'
    _description = 'My Order'

    def _default_deadline(self) -> date:
        return fields.Date.context_today(self) + timedelta(days=14)

    # The lambda looks the method up on the final registry class, so an
    # override in an inheriting module is honored.
    deadline = fields.Date(default=lambda self: self._default_deadline())
    priority = fields.Integer(default=0)
    created_on = fields.Datetime(default=fields.Datetime.now)
    partner_id = fields.Many2one('res.partner', required=True, index=True)
    currency_id = fields.Many2one('res.currency', required=True)
    line_ids = fields.One2many('my.order.line', 'order_id')

    line_count = fields.Integer(compute='_compute_line_count')
    amount_total = fields.Monetary(compute='_compute_amount_total', store=True)

    partner_email = fields.Char(related='partner_id.email')
    partner_country_id = fields.Many2one(related='partner_id.country_id', store=True)

    @api.depends('line_ids')
    def _compute_line_count(self) -> None:
        for order in self:
            order.line_count = len(order.line_ids)

    @api.depends('line_ids.price_subtotal')
    def _compute_amount_total(self) -> None:
        for order in self:
            order.amount_total = sum(order.line_ids.mapped('price_subtotal'))
```

Defaults the ORM applies:

| Kind                     | `store` | `readonly`               | `copy`                                  | `compute_sudo` |
| ------------------------ | ------- | ------------------------ | --------------------------------------- | -------------- |
| Plain field              | `True`  | `False`                  | `True` (`False` for One2many)           | n/a            |
| `compute=`               | `False` | `True` unless `inverse=` | `False` (unless stored and not readonly) | same as `store` |
| `related=`               | `False` | `True`                   | `False`                                 | `True`         |

- ❌ `default=_default_deadline` (a method reference) when another module may
  override `_default_deadline`: the field stores the function object and
  calls it directly, without looking the name up on the model, so the
  override is silently ignored unless the overriding module redeclares the
  field. pylint-odoo `inheritable-method-lambda` flags method references in
  `default=` and `domain=`; `inheritable-method-string` asks for the method
  name as a string in `compute=`, `inverse=` and `search=`. Method name
  prefixes (`_compute_`, `_inverse_`, `_search_`) are in `orm-models.md`.
- A non-stored computed field is not recomputed on every read: the value is
  cached for the transaction and recomputed when a dependency changes. It
  cannot be sorted or grouped, and can be searched only through a `search=`
  method.
- A non-stored related field whose path is made of Many2one fields, with the
  default `compute_sudo=True`, is the exception: the ORM joins the target
  table, so it can be searched, sorted and grouped without `store=True`.
- A stored computed field is written when its dependencies change and can be
  searched, grouped and sorted without a `search=` method. Store it when
  lists, reports or domains need it, or when computing it is expensive and it
  is read far more than its dependencies change. Keep it non-stored when it
  depends on the context or the current user (a stored value is computed
  once, for whoever triggered it), or on data shared by many records (a
  write to that data recomputes every dependent row). Index it only when
  domains filter on it
  (`performance.md`).
- `store=True` on a related field copies the value into this table: use it
  for heavy filtering or a needed index, at the price of recomputing every
  row when the source changes. A stored related field on a translated field
  logs that it "will not be computed correctly in all languages".
- A related field reads the target as superuser (`compute_sudo=True`), so it
  can expose a value the user could not read on the target model; see
  `security.md`.
- `copy=False` on a plain field keeps the value out of `copy()`. Set it on
  values that must differ or restart on a duplicate: sequence numbers and
  references (a unique constraint would otherwise fail the copy), links to
  downstream documents (invoices, pickings), and timestamps or users of
  workflow steps. Leave the default on data the user expects to reuse.
  `copy=True` on a One2many duplicates its lines, which suits lines that
  belong to the document.
- A default on a readonly related field without inverse is useless and logs
  `Redundant default`.
- `precompute=True` (stored computed fields only) computes the value before
  the `INSERT`; it is skipped when `create()` receives a value or a default
  exists. A `precompute` on a non-computed or non-stored field is dropped with
  a warning.
- `readonly=True` only affects the UI: Python code can still write the field.

### Pattern 4: Field Options That Behave Differently in 19

| Written for 17                                        | What happens in 19                                                                                                                               | Use instead                                                                                     |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| `group_operator='avg'`                                | Still works: `DeprecationWarning` and the value is moved to `aggregator`.                                                                        | `aggregator='avg'`                                                                              |
| `auto_join=True`                                      | Logged as `unknown parameter 'auto_join'` and ignored: searches through the field go back to subqueries with access checks.                     | `bypass_search_access=True`                                                                     |
| `states={'draft': [('readonly', False)]}`             | Logged as `unknown parameter 'states'` and ignored.                                                                                             | `readonly`/`required`/`invisible` expressions in the view, e.g. `readonly="state != 'draft'"` |
| `groups='...'` on a field read freely by Python code  | Reading, writing or searching the field outside `sudo()` raises `AccessError` for users outside the groups, including `record.field` in Python. | `compute_sudo=True` on fields computed from it, or an explicit `sudo()` (`security.md`) |
| `company_dependent=True` backed by `ir.property`      | `ir.property` no longer exists. The value is a `jsonb` column on the model's table keyed by company id; `ir.default` provides the fallback.     | Read and write the field through the ORM; set fallbacks with `ir.default`                      |
| `digits='Product Unit of Measure'`                    | The precision record is named `Product Unit`; an unknown name silently falls back to 2 decimals.                                                | `digits='Product Unit'`                                                                         |

`company_dependent` fields accept only Char, Text, Html, Float, Integer,
Boolean, Date, Datetime, Selection and Many2one. `required=True` and
`translate=True` are unsupported on them; the ORM only warns at load, so
nothing stops the declaration. They get `index='btree_not_null'` and
`copy=False` by default.

Any other parameter the field class does not know is logged as
`unknown parameter` and ignored, unless the model allows it in
`_valid_field_parameter` (for example `tracking` on models inheriting
`mail.thread`). pylint-odoo `renamed-field-parameter` only knows
`digits_compute` and `select`, so none of the rows above is caught by lint;
search the server log for `unknown parameter` after an upgrade.

### Pattern 5: Field and Variable Names

Conventions from OCA CONTRIBUTING (Fields, Variable names); no pylint-odoo
message checks them.

- Many2one fields end in `_id`, One2many and Many2many fields in `_ids`
  (`partner_id`, `order_line_ids`). The ORM relies on the suffix only for the
  default label, which drops it.
- Any other field ends in `_id`/`_ids` only when it holds ids: `res_id`
  (a `Many2oneReference`, stored as an integer), or an external system's id
  stored as Char.
- Python variables follow the same rule: a recordset is named for what it
  holds (`partners`, `order`), and `_id`/`_ids` is kept for ids or lists of
  ids (`partner_id = partners[0].id`).
- Names are snake_case and say what they hold (`selected_fields`, not
  `sfields`); one-letter names only in lambdas, loop indices and maths. Module constants are UPPER_CASE.

---

## Decision Tree

```
Single-line text?               → fields.Char
Multi-line plain text?          → fields.Text
Rich HTML content?              → fields.Html (sanitized by default)
Whole number?                   → fields.Integer
Decimal (non-monetary)?         → fields.Float (digits= tuple or precision name)
Currency amount?                → fields.Monetary (needs a currency Many2one, default name currency_id)
True/False toggle?              → fields.Boolean
Date only (no time)?            → fields.Date
Date + time?                    → fields.Datetime (naive UTC)
Fixed list of choices?          → fields.Selection
File or raw bytes?              → fields.Binary (stored as attachment by default)
Photo / avatar?                 → fields.Image (max_width/max_height), or inherit image.mixin

Link to one other record?       → fields.Many2one (index=True if filtered on a growing table)
List of child records?          → fields.One2many (needs inverse Many2one; index it unless the table stays small)
Tags / multiple records?        → fields.Many2many (explicit relation for self-links or a second m2m to the same comodel)

Derived from calculation?       → compute= (non-stored unless searched, grouped or costly)
Needs to be searched/sorted?    → compute= + store=True (index=True if filtered), or search= method
Mirror field from related model?→ related= (searchable, sortable and groupable through Many2one paths
                                  without store; store=True for an index or heavy filtering)
Value must differ on duplicate? → copy=False (sequence numbers, links to downstream documents)
Aggregate differently in group by? → aggregator= ('avg', 'max', None, ...)
Value per company?              → company_dependent=True
Text maintained per language?   → translate=True (not for codes or single-language names)
Log change in chatter?          → tracking=True (model inherits mail.thread; fields users audit)
Restrict to some users?         → groups= (every non-sudo access is checked; security.md)
```

---

## Code Examples

### Example 1: Monetary Field — Full Setup

```python
from odoo import api, fields, models


class MyContract(models.Model):
    _name = 'my.contract'
    _description = 'Contract'

    company_id = fields.Many2one(
        'res.company',
        required=True,
        index=True,
        default=lambda self: self.env.company,
    )
    currency_id = fields.Many2one(related='company_id.currency_id', store=True)
    line_ids = fields.One2many('my.contract.line', 'contract_id')
    amount_untaxed = fields.Monetary(compute='_compute_amounts', store=True)
    amount_tax = fields.Monetary(compute='_compute_amounts', store=True)
    amount_total = fields.Monetary(compute='_compute_amounts', store=True)

    @api.depends('line_ids.price_subtotal', 'line_ids.price_tax')
    def _compute_amounts(self) -> None:
        for contract in self:
            contract.amount_untaxed = sum(contract.line_ids.mapped('price_subtotal'))
            contract.amount_tax = sum(contract.line_ids.mapped('price_tax'))
            contract.amount_total = contract.amount_untaxed + contract.amount_tax


class MyContractLine(models.Model):
    _name = 'my.contract.line'
    _description = 'Contract Line'

    contract_id = fields.Many2one('my.contract', required=True, index=True, ondelete='cascade')
    currency_id = fields.Many2one(related='contract_id.currency_id')
    price_subtotal = fields.Monetary()
    price_tax = fields.Monetary()
```

- The currency field must exist on the same model: an unknown
  `currency_field` fails an assertion when the registry loads. Lines get it
  through a related field.
- A Monetary field whose currency field has another name declares it:
  `fields.Monetary(currency_field='company_currency_id')`.
- One compute method can fill several fields; list all of them with the same
  `compute=` and assign each one in every branch.

### Example 2: Selection Field — Extending Choices in an Inherited Model

```python
from odoo import fields, models


class SaleOrder(models.Model):
    _inherit = 'sale.order'

    state = fields.Selection(
        selection_add=[('pending_approval', 'Pending Approval'), ('sale',)],
        ondelete={'pending_approval': 'set default'},
    )
```

- The singleton `('sale',)` places the new value right before `sale`; without
  it, new values are appended at the end.
- `ondelete` decides what happens to records holding the value when the module
  is uninstalled: `'set null'` (default), `'cascade'` (delete the records),
  `'set default'` (needs a default on the field), `'set <value>'`, or a
  callable receiving the records.
- On a `required=True` selection, leaving a new value on `'set null'` raises
  `ValueError` at load. On a non-required one it silently empties the field,
  so set a policy whenever an empty value would break the record.
- `selection=` on an inheriting model replaces the whole list and logs a
  warning; extend with `selection_add=`.

### Example 3: One2many and Many2many Write Commands

```python
from odoo import fields, models
from odoo.fields import Command


class MyOrder(models.Model):
    _name = 'my.order'
    _description = 'My Order'

    line_ids = fields.One2many('my.order.line', 'order_id')
    tag_ids = fields.Many2many('my.order.tag')

    def _set_tags(self, tag_ids: list[int]) -> None:
        self.write({'tag_ids': [Command.set(tag_ids)]})

    def _add_tag(self, tag_id: int) -> None:
        self.write({'tag_ids': [Command.link(tag_id)]})

    def _replace_lines(self, product_ids: list[int]) -> None:
        self.write({
            'line_ids': [Command.clear()]
            + [Command.create({'product_id': product_id}) for product_id in product_ids],
        })
```

| Command                    | Tuple              | Effect                                                                                  |
| -------------------------- | ------------------ | --------------------------------------------------------------------------------------- |
| `Command.create(vals)`     | `(0, 0, vals)`     | Create a comodel record and link it                                                     |
| `Command.update(id, vals)` | `(1, id, vals)`    | Write `vals` on the linked record                                                       |
| `Command.delete(id)`       | `(2, id, 0)`       | Delete the record from the database                                                     |
| `Command.unlink(id)`       | `(3, id, 0)`       | Remove the link; on a One2many the child is deleted if its inverse is `ondelete='cascade'`, else its inverse is emptied |
| `Command.link(id)`         | `(4, id, 0)`       | Add a link to an existing record                                                        |
| `Command.clear()`          | `(5, 0, 0)`        | Remove all links (`unlink` on each)                                                     |
| `Command.set(ids)`         | `(6, 0, ids)`      | Replace all links with `ids`                                                            |

`Command` is importable from `odoo.fields` or `odoo`. RPC clients cannot use
it and send the integer tuples. Assigning a recordset, a list of ids or
`False` to an x2many field is converted to `Command.set(...)` or
`Command.clear()`.

### Example 4: Access, Readonly, and Tracking

```python
from odoo import api, fields, models


class MyOrder(models.Model):
    _name = 'my.order'
    _description = 'My Order'
    _inherit = ['mail.thread']

    internal_cost = fields.Float(groups='base.group_system')
    # Readable by every user, so it must not depend on the user's groups.
    margin = fields.Float(compute='_compute_margin', compute_sudo=True)
    amount = fields.Monetary(tracking=10)
    currency_id = fields.Many2one('res.currency', required=True)
    state = fields.Selection([('draft', 'Draft'), ('done', 'Done')], default='draft', tracking=True)
    confirmed_at = fields.Datetime(readonly=True, copy=False)

    @api.depends('amount', 'internal_cost')
    def _compute_margin(self) -> None:
        for order in self:
            order.margin = order.amount - order.internal_cost
```

- `groups` takes comma-separated group XML ids; any non-sudo read, write or
  domain on the field by a user outside them raises `AccessError`, including
  `order.internal_cost` in Python. Without `compute_sudo=True`,
  `_compute_margin` would fail for every other user. Field access and when
  `compute_sudo` may leak a value: `security.md`.
- `tracking=True` tracks with sequence 100; an integer sets the order in the
  tracking message (lower first). Tracking needs the model to inherit
  `mail.thread`; on other regular models the parameter is logged as unknown
  and ignored.
- Every change of a tracked field posts a chatter entry with a tracking
  value. Track what users audit: status, responsible, amounts, committed
  dates. Leave untracked fields that change on most writes or that are
  recomputed from many lines; they flood the chatter and the tracking table.
- Conditional readonly/required/invisible goes in the view as Python
  expressions (`readonly="state != 'draft'"`); the field-level `states=`
  parameter is ignored.

---

## Commands

```bash
# After adding/changing fields, upgrade the module to apply schema changes
./odoo-bin -d mydb -u my_module

# Check column types, NOT NULL and indexes of a model's table
psql -d mydb -c "\d my_order"

# List Many2many join tables
psql -d mydb -c "\dt *_rel"

# Inspect a field definition (the shell runs code piped on stdin)
echo "print(env['my.order']._fields['partner_id'].ondelete)" | ./odoo-bin shell -d mydb
```

---

## Related

- `orm-models.md`: model types, `_inherit`, member order, `models.Constraint` and `models.Index`
- `orm-decorators.md`: `@api.depends`, `@api.depends_context`, `@api.constrains`, `@api.onchange`
- `orm-recordsets.md`: `mapped()`, domains, `sudo()`, searching on fields
- `actions.md`: views and actions that display these fields
- `manifest.md`: `depends` needed for comodels and named precisions
- `mixins.md`: `mail.thread` tracking, `image.mixin`
- `performance.md`: `index`, stored computed fields, prefetching
- `testing.md`: testing computes, constraints and access to restricted fields
- `security.md`: field `groups`, `compute_sudo`, related fields read as superuser
- `views.md`: widgets and the `invisible`/`readonly`/`required` modifiers in views
