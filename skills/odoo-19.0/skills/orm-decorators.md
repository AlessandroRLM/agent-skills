---
name: odoo-orm-decorators
description: >
  Focused guide to the Odoo 19.0 @api decorators and how each one fails when misused.
  Covers correct usage and critical gotchas for: @api.depends,
  @api.depends_context, @api.constrains, @api.ondelete, @api.onchange,
  @api.model and @api.model_create_multi, plus @api.private and @api.readonly
  and the decorator uses removed in 19.0 (@api.returns, @api.model on a
  single-dict create).
  Trigger: When writing compute methods, field validation, deletion checks,
  onchange handlers, default_get overrides, create() overrides, or
  RPC-exposed methods in Odoo 19.0 Python code.
license: Apache-2.0
metadata:
  author: AlessandroRLM
  version: "1.0"
---

## When to Use

Use this skill when:

- A computed field is not updating when its source fields change
- A `@api.constrains` method is not blocking invalid saves
- An `@api.onchange` is not firing or behaving inconsistently
- You are overriding `create()` and unsure which decorator to use
- You need to understand the exact difference between onchange and constrains
- A public method must not be callable over RPC, or an RPC read method should
  run on a read-only cursor

How to read the markers: `❌` marks a trap, code that works in the usual case
and fails silently or late under a condition you cannot see where it is
written. Choices that depend on context are written as "use X when Y", and
style rules name their source (Odoo, OCA, or the pylint-odoo message that
enforces them).

---

## The Six Decorators — Quick Reference

| Decorator                 | When it runs                                                                    | Receives                          | Primary use                  |
| ------------------------- | ------------------------------------------------------------------------------- | --------------------------------- | ---------------------------- |
| `@api.depends`            | When a dependency is modified (stored: recomputed on flush or read)             | recordset (multi)                 | Compute field values         |
| `@api.depends_context`    | When a listed context key differs (separate cache per value)                    | recordset (multi)                 | Context-sensitive compute    |
| `@api.constrains`         | Inside `create()`/`write()` when a listed field is written; on stored recompute | **sudo** recordset (multi)        | Validate and block save      |
| `@api.onchange`           | When the user edits a listed field in a form (also `odoo.tests.Form`)           | pseudo-record (single, `NewId`)   | Update other fields in UI    |
| `@api.model`              | Any call; over RPC it is called without ids                                     | the model, record contents unused | default_get, model helpers   |
| `@api.model_create_multi` | On `create()`, with one dict or a list of dicts                                 | the model + **list** of dicts     | Override `create()`          |

Method names: pylint-odoo enforces the `_compute_`, `_inverse_` and `_search_`
prefixes (`method-compute`, `method-inverse`, `method-search`, mandatory in
the OCA 19.0 config). The other prefixes and the order of members in a model
are in `orm-models.md`.

---

## Critical Patterns

### `@api.depends` — The Most Misused

**Rule:** list every field whose value affects the result. The ORM builds
recompute triggers only from the declared dependencies (`odoo/orm/fields.py`,
`Field.get_depends`), so a missing one leaves the value stale with no error.

```python
# all three fields that affect the result are listed
@api.depends('price_unit', 'quantity', 'discount')
def _compute_price_subtotal(self) -> None:
    for line in self:
        price = line.price_unit * (1 - line.discount / 100)
        line.price_subtotal = price * line.quantity

# traverse relational fields with dot-notation
@api.depends('partner_id.country_id.name')
def _compute_partner_country(self) -> None:
    for rec in self:
        rec.partner_country = rec.partner_id.country_id.name or ''

# trigger on One2many children changes
@api.depends('line_ids.price_subtotal')
def _compute_amount_total(self) -> None:
    for order in self:
        order.amount_total = sum(order.line_ids.mapped('price_subtotal'))
```

What the ORM checks when the registry loads:

- A dependency that does not exist raises `ValueError: Wrong @depends on
  '<method>' ... Dependency field '<name>' not found in model <model>`.
- `@api.depends('id')` (or any path through `id`) raises
  `NotImplementedError: Compute method cannot depend on field 'id'.` at import.
- A field that depends on itself through a relation
  (`@api.depends('parent_id.total')` on `total`) must be declared with
  `recursive=True`; otherwise a warning is logged and the ORM sets it.
- One compute method shared by several fields must use the same `store`,
  `compute_sudo` and `precompute` on all of them; mixing them logs a warning,
  and reading the non-stored field can rewrite the stored one.

**Gotchas:**

```python
# ❌ Missing dependency: changing quantity registers no recompute, the value stays stale
@api.depends('price_unit')
def _compute_subtotal(self) -> None:
    for rec in self:
        rec.subtotal = rec.price_unit * rec.quantity

# ❌ Not assigning in every branch (see below: silent on stored fields)
@api.depends('partner_id')
def _compute_label(self) -> None:
    for rec in self:
        if rec.partner_id:
            rec.label = rec.partner_id.name

# Assign in every code path
@api.depends('partner_id')
def _compute_label(self) -> None:
    for rec in self:
        rec.label = rec.partner_id.name if rec.partner_id else ''
```

A record left unassigned fails differently depending on `store`:

- Non-stored (readonly) field: reading it raises
  `ValueError: Compute method failed to assign <record>.<field>`.
- Stored field: the ORM marks it computed before calling the method
  (`Field.compute_value`), so the record silently keeps its previous value in
  the database (or `False` on a new record).

**Assigning fields the method does not compute.** By default, assign only the
fields whose `compute=` names this method. Assigning another field works, but
what it does depends on the record, not on the code (`Field.__set__`,
`odoo/orm/fields.py`):

- On a new record (a form being edited, `NewId`), the value only goes to the
  cache.
- On a saved record it becomes a full `write()`: access check, `write_date`,
  tracking, constraints.

❌ Assigning another field from a non-stored compute: the compute runs with
the reader's rights (`compute_sudo` defaults to `store`), so the `write()`
happens on every read of a saved record, and a user without write access gets
an `AccessError` when the field is displayed. Whether it fails depends on who
reads the record, not on the code.

A stored compute runs as superuser (`Field.compute_value`), so the `write()`
succeeds during the recompute. Use it there when an auxiliary stored field
must follow the same edit both in the form (cache only) and on save (a
`write()` in the recompute). When the other field derives from the same
inputs, declare it with the same `compute=` instead; when it records a user
action, set it in `write()` or in an onchange. Calling `.write()` inside a
compute is flagged by pylint-odoo `no-write-in-compute` (mandatory).

---

### `@api.depends_context` — Context-Sensitive Compute

Use it when the result depends on the runtime environment (user, company,
language, a context key), not only on stored field values.

```python
from odoo import api, fields, models


class ProjectTask(models.Model):
    _inherit = 'project.task'

    is_my_task = fields.Boolean(compute='_compute_is_my_task')
    is_current_company = fields.Boolean(compute='_compute_is_current_company')

    # the result differs per user
    @api.depends('user_ids')
    @api.depends_context('uid')
    def _compute_is_my_task(self) -> None:
        for task in self:
            task.is_my_task = self.env.user in task.user_ids

    # the result differs per active company
    @api.depends('company_id')
    @api.depends_context('company')
    def _compute_is_current_company(self) -> None:
        for task in self:
            task.is_current_company = task.company_id == self.env.company
```

The ORM keeps one cached value per combination of the listed keys. Keys with
special handling (`odoo/orm/environments.py`, `Environment.cache_key`):

- `company`: `self.env.company.id`, which follows `allowed_company_ids`.
- `uid`: the user id plus the superuser flag (only the user id when the field
  has `compute_sudo=True`).
- `lang`: `context['lang']`.
- `active_test`: the context value, or the field's own `context`.
- `bin_size*`: the boolean value of the key.

Any other key is read as is from `self.env.context` (a list becomes a tuple)
and must be hashable.

**Stored or not.** Keep the field non-stored when its value must differ per
user, company or language on read: a stored column holds the value computed in
whichever context triggered the last recompute, and every other reader sees
that value. The ORM does not refuse `store=True`; only translated fields
assert (`translated field ... cannot depend on context`). Store it when the
context only supplies the initial value of an editable field or of a transient
wizard created in that context: the value is computed once, in the creating
context, and then stays fixed until a listed `@api.depends` field changes.

---

### `@api.constrains` — The Validation Decorator

**Rules:** loop over `self`, list every field the check reads, and raise
`ValidationError` (all three are traps, below).

```python
from odoo import api, fields, models
from odoo.exceptions import ValidationError


class MyLeaveRequest(models.Model):
    _name = 'my.leave.request'
    _description = 'Leave Request'

    employee_id = fields.Many2one('hr.employee', required=True)
    date_from = fields.Date()
    date_to = fields.Date()

    @api.constrains('date_from', 'date_to')
    def _check_dates(self) -> None:
        for rec in self:
            if rec.date_from and rec.date_to and rec.date_from > rec.date_to:
                raise ValidationError(self.env._(
                    "Start date (%(start)s) must be before end date (%(end)s).",
                    start=rec.date_from,
                    end=rec.date_to,
                ))

    # cross-record check; exclude the record being validated
    @api.constrains('employee_id', 'date_from', 'date_to')
    def _check_no_overlap(self) -> None:
        for rec in self:
            overlap = self.search_count([
                ('employee_id', '=', rec.employee_id.id),
                ('id', '!=', rec.id),
                ('date_from', '<=', rec.date_to),
                ('date_to', '>=', rec.date_from),
            ], limit=1)
            if overlap:
                raise ValidationError(self.env._("Leave request overlaps with an existing one."))
```

When the check runs:

- In `create()`, for every field that has a value after defaults are added;
  in `write()`, for every field in `vals`. A field that is neither given nor
  defaulted does not trigger the check, so "value is missing" cannot be
  enforced here: use `required=True`, or check in `create()`.
- When a stored computed field listed in the decorator is recomputed.
- Before `create()`/`write()` returns: the exception aborts the call, and the
  request transaction is rolled back.

**`self` is a sudo recordset.** Odoo 19 runs every constraint method with
`self.sudo()` (`BaseModel._validate_fields`): searches inside the check ignore
access rights and record rules (the overlap search above sees every company),
and `self.env.su` is `True`. `self.env.user` is still the real user. A
permission check written as a constraint (anything relying on `self.env.su` or
on an `AccessError`) always passes; put it in `create()`/`write()` or in the
action method instead (see `security.md`).

**Exception type.** ❌ Raising `UserError` in a constraint. It blocks the
save the same way, because `ValidationError` subclasses `UserError`
(`odoo/exceptions.py:119`), but the hierarchy only works one way: a handler
for `UserError` also catches `ValidationError`, while a handler for
`ValidationError` lets a `UserError` through. Code that reacts to invalid data
catches `ValidationError`: the partner merge wizard skips a rejected
`parent_id` that way (`base/wizard/base_partner_merge.py:392`), and a test
asserts it with `assertRaises(ValidationError)`. With a `UserError`, that
handler never runs, the merge aborts and the test fails, and the failure shows
only when such a caller runs. The error dialog is also titled "Invalid
Operation" instead of "Validation Error"
(`web/static/src/core/errors/error_dialogs.js`).

**Gotchas:**

```python
# ❌ Empty decorator: the check never runs, and nothing is logged
@api.constrains()
def _check_something(self) -> None: ...

# ❌ Dotted name: ignored (one warning at registry load:
# "@constrains parameter ... is not a field name"), so editing the
# partner's email never runs the check
@api.constrains('partner_id.email')
def _check_partner_email(self) -> None: ...

# ❌ No loop: passes single-record saves, fails on batch writes
@api.constrains('amount')
def _check_amount(self) -> None:
    if self.amount < 0:
        raise ValidationError(self.env._("Amount must be positive."))

# ❌ The check reads 'amount' but lists only 'name': changing amount never reruns it
@api.constrains('name')
def _check_amount(self) -> None:
    for rec in self:
        if rec.amount < 0:
            raise ValidationError(self.env._("Amount must be positive."))

# List every field the check reads, loop over self
@api.constrains('amount')
def _check_amount(self) -> None:
    for rec in self:
        if rec.amount < 0:
            raise ValidationError(self.env._("Amount must be positive."))
```

Why each one fails:

- Empty or unmatched list: `_validate_fields` runs a check only when a written
  field appears in its list (`odoo/orm/models.py`, `BaseModel._validate_fields`);
  an empty list never matches.
- No loop: `self` holds every record of the `create()` or `write()` call.
  Reading a scalar field on several records raises
  `ValueError: Expected singleton`, so the failure appears first in an import,
  a cron or a multi-record edit. Reading a relational field on several records
  returns the union without error (`odoo/orm/fields_relational.py`,
  `_Relational.__get__`), so `if not self.partner_id: raise ...` passes as
  soon as one record of the batch has a partner. A deliberate set-based check
  over the whole
  recordset is fine (`base/models/res_groups.py`, `_check_disjoint_groups`).
- Listed fields: a field read but not listed never triggers the check. Listing
  an extra field is harmless, the check only runs more often. List one on
  purpose when the check reads a non-stored computed field: such a field is
  never written (see below), so list the stored fields it derives from (for
  example `company_id`).

Listing a non-stored field that has no inverse logs
`@constrains parameter ... is not writeable`: such a field is never written, so
the check never runs for it.

**Catching exceptions.** An `except` block whose body is only `pass` is
flagged by pylint-odoo `except-pass` (mandatory; OCA CONTRIBUTING,
"Exceptions"). Catch the specific exception and log why continuing is safe;
`orm-recordsets.md` lists which ORM exceptions a block can raise.

---

### `@api.ondelete` — Blocking Deletion

Use `@api.ondelete(at_uninstall=False)` to refuse a deletion for business
reasons. `unlink()` calls these methods before deleting
(`BaseModel.unlink`), and skips them while the module is being uninstalled,
so uninstalling does not leave the module's records behind. Raising inside an
`unlink()` override instead is flagged by pylint-odoo `no-raise-unlink`
(mandatory).

```python
from odoo import api, fields, models
from odoo.exceptions import UserError


class MyContract(models.Model):
    _name = 'my.contract'
    _description = 'Contract'

    state = fields.Selection([('draft', 'Draft'), ('signed', 'Signed')], default='draft')

    @api.ondelete(at_uninstall=False)
    def _unlink_except_signed(self) -> None:
        if any(contract.state == 'signed' for contract in self):
            raise UserError(self.env._("A signed contract cannot be deleted."))
```

Set `at_uninstall=True` only when the check must also hold during
uninstallation, such as keeping the default language when no other is
installed. Odoo names these methods `_unlink_if_<condition>` or
`_unlink_except_<condition>` (both from the `api.ondelete` docstring).

---

### `@api.onchange` — UI-Only, Never Guaranteed

**Rule:** `@api.onchange` runs only when a form (the web client, or
`odoo.tests.Form` in tests) calls `onchange()`. It does not run during
programmatic `create()` or `write()`. If logic must hold on save, use
`@api.constrains` or a computed field.

```python
from odoo import api, models
from odoo.api import ValuesType


class SaleOrder(models.Model):
    _inherit = 'sale.order'

    # update UI fields when partner changes
    @api.onchange('partner_id')
    def _onchange_partner_id_warning(self) -> dict[str, ValuesType] | None:
        if self.partner_id and not self.partner_id.email:
            return {
                'warning': {
                    'title': self.env._("Missing Email"),
                    'message': self.env._("This customer has no email address on file."),
                    'type': 'notification',
                }
            }
        return None
```

The web client reads two keys from the returned dict
(`BaseModel._apply_onchange_methods`): `value` (field values to assign, an
older equivalent of assigning on `self`) and `warning` (`title`, `message`,
optional `type`: `'notification'` shows a notification, anything else a
dialog). Any other key, `domain` included, is ignored without a warning.

To restrict a relational field from another field's value, put the domain on
the field or in the view, where it can reference other fields of the record:

```python
from odoo import fields, models


class MyContract(models.Model):
    _name = 'my.contract'
    _description = 'Contract'

    company_id = fields.Many2one('res.company', required=True)
    partner_id = fields.Many2one(
        'res.partner',
        domain="[('company_id', 'in', (False, company_id))]",
    )
```

When the allowed values need Python to compute, add a non-stored computed
Many2many (`allowed_partner_ids`) and use
`domain="[('id', 'in', allowed_partner_ids)]"`.

**Gotchas:**

```python
# ❌ self.id in a domain: self.id is a NewId. The domain logs "Domains don't
# support NewId, use .ids instead" and becomes ('id', 'not in', []), so the
# edited record matches itself
@api.onchange('name')
def _onchange_name(self) -> dict[str, ValuesType] | None:
    if self.search_count([('name', '=', self.name), ('id', '!=', self.id)], limit=1):
        return {'warning': {'title': self.env._("Duplicate"), 'message': self.env._("Name already used.")}}
    return None

# self.ids (or self._origin.id) gives the real id, empty for a new record
@api.onchange('name')
def _onchange_name(self) -> dict[str, ValuesType] | None:
    if self.search_count([('name', '=', self.name), ('id', 'not in', self.ids)], limit=1):
        return {'warning': {'title': self.env._("Duplicate"), 'message': self.env._("Name already used.")}}
    return None

# ❌ Relying on an onchange for programmatic creates:
# self.env['my.model'].create({'partner_id': p.id}) never calls
# _onchange_partner_id, so street stays empty

# A stored, editable computed field runs on create/write AND in the form
street = fields.Char(compute='_compute_street', store=True, readonly=False)

@api.depends('partner_id')
def _compute_street(self) -> None:
    for rec in self:
        rec.street = rec.partner_id.street

# ❌ Dotted name: ignored, logs "@api.onchange(...) parameters must be field names"
@api.onchange('partner_id.country_id')
def _onchange_partner_country(self) -> None: ...
```

**Raising in an onchange.** Raising `UserError` or `ValidationError` in an
onchange rejects the edit while the user types: the web client applies a
change only after the onchange call returns
(`web/static/src/model/relational_model/record.js`, `Record._update`), so the
field keeps its previous value. Use it when the value must be refused before
the form recomputes anything else: a constraint runs only on save, after the
form has already recomputed other fields from the invalid value. It does not
protect the data, because `create()` and `write()` never call onchanges; when
the rule must hold on save, add a constraint as well. Return a `warning`
instead when the user may keep the value:

```python
# Warn in the form, enforce on save
@api.onchange('qty')
def _onchange_qty(self) -> dict[str, ValuesType] | None:
    if self.qty < 0:
        return {'warning': {'title': self.env._("Invalid"), 'message': self.env._("Qty must be positive.")}}
    return None

@api.constrains('qty')
def _check_qty(self) -> None:
    for rec in self:
        if rec.qty < 0:
            raise ValidationError(self.env._("Qty must be positive."))
```

The record is a pseudo-record that may not exist in the database: calling
`create`, `read`, `write` or `unlink` on it is undefined behavior. Assign fields
on `self` or call `self.update(...)`. A One2many or Many2many field cannot
modify itself from its own onchange (both from the `api.onchange` docstring).

---

### `@api.model` vs `@api.model_create_multi`

**Rule:** `@api.model` is for methods where only the model matters, not the
records in `self`. `@api.model_create_multi` is the decorator for overriding
`create()`: the body always receives a **list** of dicts, and callers may still
pass a single dict.

```python
from collections.abc import Sequence

from odoo import api, models
from odoo.api import ValuesType


class ProjectTask(models.Model):
    _inherit = 'project.task'

    @api.model
    def default_get(self, fields: Sequence[str]) -> ValuesType:
        res = super().default_get(fields)
        if 'company_id' in fields:
            res['company_id'] = self.env.company.id
        return res

    @api.model
    def _get_default_stage(self) -> models.BaseModel:
        return self.env['project.task.type'].search([], limit=1)
```

❌ Keep the base parameter name `fields` in a `default_get` override. A caller
that passes it by keyword (`default_get(fields=['name'])`) gets a `TypeError`
from an override that renamed it to `fields_list`, and `/json/2` passes every
argument by keyword, so it answers `422` (`signature.bind`,
`rpc/controllers/json2.py`); the failure depends on how some other module or
client calls the model.

Over RPC (`/web/dataset/call_kw`, `/json/2`), a method decorated with
`@api.model` is called without ids; `/json/2` rejects the call with
`422 cannot call <model>.<method> with ids` when ids are sent. In Python,
`@api.model` changes nothing: `self` is whatever recordset you called it on.

```python
from odoo import api, models
from odoo.api import Self, ValuesType


class MyModel(models.Model):
    _name = 'my.model'
    _description = 'My Model'
    _inherit = ['mail.thread']

    @api.model_create_multi
    def create(self, vals_list: list[ValuesType]) -> Self:
        for vals in vals_list:
            if not vals.get('name'):
                vals['name'] = self.env['ir.sequence'].next_by_code('my.model') or self.env._('New')
        records = super().create(vals_list)
        for record in records:
            record.message_post(body=self.env._("Record created."))
        return records
```

A `create()` or `write()` override without a `super()` call is flagged by
pylint-odoo `method-required-super`, and one that calls `super()` without
returning by `missing-return` (both mandatory).

**Gotchas:**

```python
# Removed in 19: @api.model on a create() written for one dict
@api.model
def create(self, vals: ValuesType) -> Self:
    vals['state'] = 'draft'        # vals is a list here: TypeError
    return super().create(vals)
```

In Odoo 19, `@api.model` on a method named `create` returns
`@api.model_create_multi` (`odoo/orm/decorators.py`, `model()`), and there is
no single-record compatibility wrapper anymore: the body receives a list even
when the caller passed one dict, so a body written for one dict fails at
runtime (`TypeError`/`AttributeError` on the list). Use
`@api.model_create_multi` and a `vals_list` body.

```python
# ❌ No decorator on the override
def create(self, vals_list: list[ValuesType]) -> Self:
    # A caller passing one dict hands the dict itself to this body (iterating it
    # yields keys), and RPC create fails because the method is not marked as a
    # model method. Decorators are not inherited from the overridden create.
    return super().create(vals_list)

# ❌ Modifying vals_list after super(): super() has already consumed it, the
# records never see the change, and nothing reports it
@api.model_create_multi
def create(self, vals_list: list[ValuesType]) -> Self:
    records = super().create(vals_list)
    for vals in vals_list:
        vals['name'] = 'ignored'
    return records

# Modify vals before super()
@api.model_create_multi
def create(self, vals_list: list[ValuesType]) -> Self:
    for vals in vals_list:
        vals['processed'] = False
    return super().create(vals_list)
```

**One `super().create()` call or several.** Call it once with the whole list
when every record is created in the same environment: the ORM inserts the
batch together and runs computes and constraints once for it. Call it once per
group when the groups need a different environment, for example one call per
company with `with_company()`, and concatenate the results.

---

### Overriding a Decorated Method

Odoo 19 does not copy decorators from the overridden method to the override.
What happens when the override omits the decorator depends on how the ORM
reads it:

| Decorator on the parent                     | Override without the decorator                                                  |
| ------------------------------------------- | ------------------------------------------------------------------------------- |
| `@api.depends`, `@api.depends_context`      | Kept: the ORM merges the dependencies of every override in the MRO              |
| `@api.constrains`, `@api.ondelete`          | **Lost**: the ORM reads only the final method, so the check no longer runs      |
| `@api.onchange`                             | **Lost**: the onchange no longer fires                                          |
| `@api.model`, `@api.model_create_multi`     | **Lost**: RPC calls pass ids as the first argument; `create` loses the wrapper  |
| `@api.private`                              | Kept: any class in the MRO marking it private makes it private                  |
| `@api.readonly`                             | Kept: the first class in the MRO that sets it decides                           |

❌ Repeat the decorator on every override of a constraint, ondelete, onchange,
model or create method: the ORM collects these methods with `getmembers()` on
the final class (`BaseModel._constraint_methods`, `_ondelete_methods`,
`_onchange_methods`) and finds no marker on an undecorated override, so the
check disappears without any message. On a compute override, add
`@api.depends` only for the new dependencies.

---

### `@api.private` and `@api.readonly` — RPC Exposure

Every public method of a model (name without a leading `_`) can be called over
RPC on any record ids with any arguments, and a button of `type="object"` calls
the same way. Two decorators change that:

```python
from odoo import api, models


class MyModel(models.Model):
    _inherit = 'my.model'

    # Public name kept for Python callers; RPC raises AccessError
    # "Private methods (such as 'my.model.recompute_totals') cannot be called remotely."
    @api.private
    def recompute_totals(self) -> None: ...

    # RPC through /web/dataset/call_kw, call_button and /json/2 starts on a
    # read-only cursor, served by the replica when one is configured.
    @api.readonly
    def get_dashboard_data(self) -> dict[str, int]: ...
```

- `@api.private`: refused by `get_public_method` (`odoo/service/model.py`) for
  every RPC entry point, and a view whose button targets it fails validation
  (`... is private and cannot be called from a button`). A name starting with
  `_` is already private; use the decorator for a public name that must stay
  callable from Python, or for an ORM method. An override cannot make it
  public again. Who may call what is covered in `security.md`.
- `@api.readonly`: the request starts on a read-only cursor whenever the
  registry has a read-only pool, which is the case with a replica
  (`--db_replica_host`), with `--dev replica`, and with `--test-enable`
  (`odoo/orm/registry.py`). Without one it changes nothing.
  ❌ Use it only on methods that never write: when the method writes, the
  request fails with `ReadOnlySqlTransaction`, Odoo logs a warning and runs the
  whole request again on a read/write cursor (`odoo/http.py`), so everything
  the method did before the write, external calls included, happens twice.

`@api.returns` was removed in 19: `odoo.api` does not export it, so
`@api.returns('self')` raises `AttributeError` when the module is imported.
Remove it; the method returns the recordset as is.

---

## Decision Tree

```
Field derives its value from other fields?
  → @api.depends (list ALL dependencies, assign in EVERY branch)
  → Also add @api.depends_context if result depends on lang/company/user
    (non-stored when the value must differ per reader)
  → Must also apply on create/write and be editable? store=True, readonly=False

Need to BLOCK save when data is invalid?
  → @api.constrains + raise ValidationError (loop over self, list every field read)
  → Runs as sudo: no permission checks inside
  → An onchange alone never blocks programmatic writes

Need to BLOCK deletion?
  → @api.ondelete(at_uninstall=False), not a raise inside unlink()

Need to UPDATE form fields or warn when user types in the UI?
  → @api.onchange (remember: does NOT run on programmatic create/write)
  → Add @api.constrains too if the rule must be enforced on save
  → Need a dynamic domain? domain on the field or view, not in the onchange return

Writing default_get or a model-level helper?
  → @api.model

Overriding create()?
  → @api.model_create_multi (vals_list is a list, modify it BEFORE super)

Public method that must not be callable over RPC?
  → @api.private (or rename it with a leading _)

RPC method that only reads?
  → @api.readonly
```

---

## onchange vs constrains — Side-by-Side

|                              | `@api.onchange`                                   | `@api.constrains`                               |
| ---------------------------- | ------------------------------------------------- | ----------------------------------------------- |
| When it runs                 | User edits field in a form                        | Inside `create()` / `write()`                   |
| Runs on programmatic create? | No                                                | Yes (listed field written)                      |
| Purpose                      | Update other fields, warn                         | Validate; it runs after the values are written  |
| Can reliably block save?     | No                                                | Yes                                             |
| `self.id` is a real integer? | No (`NewId`; use `self.ids`)                      | Yes                                             |
| Access rights apply?         | Yes (current user)                                | No (runs as sudo)                               |
| How to signal a problem      | Return `{'warning': {...}}`; raise to reject edit | `raise ValidationError(...)`                    |

---

## Related

- `orm-models.md`: model member order, method naming prefixes,
  `models.Constraint` for SQL-level checks
- `orm-fields.md`: `compute`, `store`, `readonly=False`, `precompute`, `recursive`
- `orm-recordsets.md`: `search`, `sudo()`, domains, `NewId` records, catching exceptions
- `actions.md`: action methods called from buttons
- `security.md`: RPC exposure of public methods, `sudo()` and access checks
- `performance.md`: batch-friendly compute and create methods
- `testing.md`: testing onchanges with `odoo.tests.Form` and constraints
- `mixins.md`: `mail.thread` methods used in `create()` overrides
- `manifest.md`: module dependencies
