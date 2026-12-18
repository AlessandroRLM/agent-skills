---
name: odoo-orm-models
description: >
  Defines how to correctly declare Odoo 19.0 model classes: choosing between
  models.Model, models.TransientModel, and models.AbstractModel; configuring
  class-level attributes (_name, _description, _inherit, _inherits, _order,
  _rec_name, _rec_names_search, _table, _log_access); declaring SQL constraints
  and indexes with models.Constraint, models.Index, and models.UniqueIndex;
  structuring the full anatomy of a model file in the correct order; and naming
  model classes, methods and variables per the Odoo and OCA guidelines.
  Trigger: When creating a new model class, choosing how to extend an existing
  model, setting ordering/display name rules, adding SQL-level constraints
  or indexes, or naming model classes, methods and variables.
license: Apache-2.0
metadata:
  author: AlessandroRLM
  version: "1.0"
---

## When to Use

Use this skill when:

- Deciding which model base class to use (Model vs TransientModel vs AbstractModel)
- Creating a brand-new model with `_name`
- Extending an existing Odoo model with `_inherit` or `_inherits`
- Configuring `_order`, `_rec_name`, `_rec_names_search`, or `_table`
- Declaring SQL constraints or indexes on a model
- Structuring the internal order of a model file correctly
- Naming model classes, methods, variables, and ordering imports

---

## Critical Patterns

### Pattern 1: The Three Model Types — When to Use Each

```python
from odoo import models


# 1. models.Model
# Persistent records stored in the database.
# Use for: any business object that needs to be saved (orders, partners, tasks…)
class SaleOrder(models.Model):
    _name = 'sale.order'
    _description = 'Sale Order'


# 2. models.TransientModel — in wizards/, not models/
# Temporary records for wizards, multi-step dialogs, import/export helpers.
class ProjectTaskImport(models.TransientModel):
    _name = 'project.task.import'
    _description = 'Import Tasks from CSV'


# 3. models.AbstractModel
# No database table and no records.
# Use for: shared behaviour other models inherit (mail.thread), or a service
# model whose methods run on the empty recordset (ir.qweb, ir.http).
class TimestampMixin(models.AbstractModel):
    _name = 'my.timestamp.mixin'
    _description = 'Adds processed_at timestamp to any model'
```

- ❌ Do not keep data in a TransientModel that anything reads after the
  wizard closes. The daily `ir.autovacuum` cron deletes every transient record
  whose `write_date` is older than `--transient-age-limit` hours (default 1.0)
  and, when `--osv-memory-count-limit` is set, the oldest rows above that count
  (`odoo/orm/models_transient.py:23-61`, `odoo/tools/config.py:440-444`). The
  deletion is silent. A Many2one from a regular Model to a TransientModel is
  refused at load (`odoo/orm/fields_relational.py:298-299`).
- Put TransientModel classes in `wizards/`: pylint-odoo `no-wizard-in-models`
  (mandatory). Extensions of `res.config.settings` stay in `models/`.
- Name a transient model `<related_base_model>.<action>` and avoid the word
  "wizard" (Odoo coding guidelines, convention).
- An AbstractModel cannot inherit a regular Model, and a regular class cannot
  extend an abstract one without its own `_name`: both raise `TypeError` at
  load (`odoo/orm/model_classes.py:233-258`).

### Pattern 2: Key Class-Level Attributes

```python
from odoo import models


class ProjectTask(models.Model):
    # Technical name: dot-separated, lowercase, singular.
    _name = 'project.task'
    _description = 'Project Task'
    _inherit = ['mail.thread', 'mail.activity.mixin']

    # Default ORDER BY for search() and list views
    _order = 'priority desc, sequence, id desc'

    # Field used to compute display_name (Many2one labels, breadcrumbs, chatter)
    _rec_name = 'full_reference'

    # Fields searched by name_search() (Many2one autocomplete)
    _rec_names_search = ['full_reference', 'code']
```

- `_name`: required for a new model. With a string `_inherit` and no `_name`,
  `_name` is the inherited name (`odoo/orm/models.py:241-244`). Model names are
  dot-separated, lowercase and singular (`sale.order`, not `sale.orders`):
  convention from OCA "Models" and the Odoo coding guidelines. Existing plural
  names such as `res.users` stay: `_table` derives from `_name`
  (`odoo/orm/model_classes.py:266`), so renaming a model points it at a new
  table.
- `_description`: set it on every new model. Without it the registry logs
  `The model %s has no _description` and the UI label falls back to `_name`
  (`odoo/orm/model_classes.py:274-276`). Extensions inherit it.
- `_order`: default `'id'` (`odoo/orm/models.py:434`). The ORM adds no
  tiebreaker (`odoo/orm/models.py:5249-5279`). End with `id` when the leading
  keys are not unique and the records are paged (list views,
  `search(limit=..., offset=...)`), because PostgreSQL returns ties in any
  order and a page can repeat or skip records. When the leading keys are
  unique, or the records are never split into pages, there is nothing to
  repeat or skip and `id` can be left out.
- `_rec_name`: defaults to `'name'` when the model has a `name` field,
  otherwise unset and `display_name` becomes `"model,id"`
  (`odoo/orm/model_classes.py:435-441`, `odoo/orm/models.py:1446-1452`).
  `name_get()` is removed in 19: override `_compute_display_name()` to build a
  richer label. pylint-odoo `deprecated-name-get` (mandatory) flags
  `name_get`.
- `_rec_names_search`: defaults to `[_rec_name]` (`odoo/orm/models.py:1464`).
- `_table`: defaults to `_name` with dots replaced by underscores, and must be
  a valid PostgreSQL identifier of at most 63 characters or loading fails
  (`odoo/orm/model_classes.py:266`, `odoo/orm/utils.py:97-102`). Set it when
  the derived name is too long, or when the model maps onto an existing table:
  `project.task.stage.personal` reads the many2many table
  `project_task_user_rel`.
- `_log_access`: defaults to `_auto` (True for Model and TransientModel)
  (`odoo/orm/model_classes.py:267`). `False` drops `create_uid`,
  `create_date`, `write_uid` and `write_date` (`odoo/orm/models.py:283-292`),
  so `create` and `write` stop setting them
  (`odoo/orm/models.py:4393-4402`, `odoo/orm/models.py:4787-4811`). Use it on
  high-volume tables the system writes where nobody needs who/when per row:
  each row is smaller and each write updates two fewer columns. Keep the
  default otherwise: without the columns, `get_metadata()` (the "View
  Metadata" debug entry) has no author or date to show
  (`odoo/orm/models.py:3966-3969`).
  A TransientModel with `_log_access = False` raises `TypeError`, because
  its vacuum reads `write_date` (`odoo/orm/model_classes.py:217-221`).
- SQL constraints and indexes are separate `models.Constraint` /
  `models.Index` attributes, not a list attribute (see Pattern 3).

### Pattern 3: SQL Constraints and Indexes — `models.Constraint`, `models.Index`, `models.UniqueIndex`

```python
from odoo import fields, models


class ProjectTask(models.Model):
    _name = 'project.task'
    _description = 'Project Task'

    name = fields.Char(required=True)
    code = fields.Char()
    sequence = fields.Integer()
    project_id = fields.Many2one('project.project')
    active = fields.Boolean(default=True)

    # Constraint: ALTER TABLE ... ADD CONSTRAINT <definition>
    # SQL name: project_task_name_project_uniq
    _name_project_uniq = models.Constraint(
        'UNIQUE(name, project_id)',
        'Task name must be unique within a project.',
    )
    _positive_sequence = models.Constraint(
        'CHECK(sequence >= 0)',
        'Sequence must be a positive number.',
    )

    # Index: CREATE INDEX ... ON project_task <definition>
    # Composite or partial index that a single field's index=True cannot express.
    _project_active_idx = models.Index('(project_id, active) WHERE active IS TRUE')

    # UniqueIndex: CREATE UNIQUE INDEX ... ON project_task <definition>
    # Use it for PARTIAL uniqueness: a UNIQUE constraint cannot take a WHERE clause.
    _code_uniq = models.UniqueIndex(
        '(code) WHERE code IS NOT NULL',
        'Code must be unique.',
    )
```

Rules the ORM enforces:

- The attribute name must start with `_`. A name starting with `__` is
  mangled by Python to `_ClassName__...`. Either case fails an assertion when
  the module is imported (`odoo/orm/table_objects.py:44-45`).
- The SQL object name is `{model._table}_{attribute name without the leading _}`.
  `_name_project_uniq` on `project.task` becomes `project_task_name_project_uniq`.
  A name over 63 characters is cut to 54 and suffixed with a CRC32 hash
  (`odoo/tools/sql.py:800-809`).
- The message is optional. An empty message falls back to a default error.
- Removed in 19: `_sql_constraints` and `_constraints`. Odoo 19 only logs
  `Model attribute '_sql_constraints' is no longer supported` and creates
  nothing (`odoo/orm/model_classes.py:157-164`). A ported module that keeps
  `_sql_constraints` silently loses its constraints. Use `models.Constraint`
  and `@api.constrains`.

- ❌ Do not add a `Constraint` or `UniqueIndex` to a table whose rows already
  violate it without cleaning them first (a pre-migration script). The
  install or upgrade succeeds without the constraint: the failure is only
  logged on the `odoo.schema` logger (`odoo/orm/registry.py:718-748`). The
  same happens when you change the definition of an existing constraint,
  which is dropped and re-added (`odoo/orm/table_objects.py:109-122`).

When porting from 17, reuse the tuple's name as the attribute name:
`('name_project_uniq', ...)` becomes `_name_project_uniq = models.Constraint(...)`,
so the SQL object keeps the name it already has in the database.

### Pattern 4: `_inherit` — The Four Inheritance Modes

```python
from odoo import fields, models


# Mode 1: Extension (no _name)
# Adds fields/methods to an existing model WITHOUT creating a new table.
class SaleOrder(models.Model):
    _inherit = 'sale.order'

    custom_reference = fields.Char()


# Extension that also adds mixins: _name is required with a list.
class ResPartner(models.Model):
    _name = 'res.partner'
    _inherit = ['res.partner', 'my.timestamp.mixin']


# Mode 2: New model + copy behaviour (new _name + _inherit)
# Creates a NEW table with all fields/methods of the parent.
class SpecialOrder(models.Model):
    _name = 'special.order'
    _description = 'Special Order'
    _inherit = 'sale.order'


# Mode 3: Mixin composition (list of AbstractModels)
# Inherit behaviour from one or more abstract models/mixins.
class HelpdeskTicket(models.Model):
    _name = 'helpdesk.ticket'
    _description = 'Helpdesk Ticket'
    _inherit = ['mail.thread', 'mail.activity.mixin', 'my.timestamp.mixin']


# Mode 4: _inherits (delegation)
# Each member row points to one partner row; partner fields read and write
# through partner_id. The child has its own table.
class LibraryMember(models.Model):
    _name = 'library.member'
    _description = 'Library Member'
    _inherits = {'res.partner': 'partner_id'}

    partner_id = fields.Many2one('res.partner', required=True, ondelete='cascade')
```

- ❌ Do not omit `_name` when `_inherit` is a list. Odoo 19 then derives
  `_name` from the class name and only logs a warning
  (`odoo/orm/models.py:246-249`): class `ResPartner` happens to give
  `res.partner`, but class `Partner` silently creates a new model `partner`
  with its own table.
- Mode 2 fits when you need a separate table with the same fields and
  behaviour as an existing model (`ir.actions.act_window` from
  `ir.actions.actions`, `event.event.ticket` from `event.type.ticket`). Later
  extensions of the parent reach the copy too: the registry rebuilds every
  model listed in the parent's `_inherit_children`
  (`odoo/orm/model_classes.py:296-298`).
- Mode 4 fits when every child record is also a parent record that must show
  up wherever the parent does (`res.users` → `res.partner`,
  `product.product` → `product.template`, `hr.employee` → `hr.version`).
  Creating a child creates a parent row. The Many2one must be
  `required=True` with `ondelete='cascade'` or `'restrict'`, or loading
  raises `TypeError` (`odoo/orm/model_classes.py:465-477`); the ORM marks it
  `delegate=True` itself (`odoo/orm/fields_relational.py:256-265`).

### Pattern 5: Naming and Python Style

Enforced by pylint-odoo (OCA 19.0 mandatory config), so CI reports them:

- Compute, inverse and search methods start with `_compute_`, `_inverse_`,
  `_search_`: `method-compute`, `method-inverse`, `method-search`.
- Pass compute/inverse/search methods by string name, and defaults or domains
  as `lambda self: self._default_x()`, so that overrides apply:
  `inheritable-method-string`, `inheritable-method-lambda`.
- Translate with `self.env._(...)`: `prefer-env-translation`. Use named
  `%(name)s` placeholders with arguments passed to `_()`, never `.format()` or
  f-strings on the translated string: `translation-positional-used`,
  `translation-injection`, `translation-fstring-interpolation`.
- CRUD overrides call `super()` and return its result:
  `method-required-super`, `missing-return`.
- Same-module imports are relative (`from . import utils`):
  `odoo-addons-relative-import`.

Conventions without a lint message (OCA CONTRIBUTING "Models", "Symbols",
"Idioms" and the Odoo coding guidelines agree unless noted):

- Prefixes `_default_<field>`, `_selection_<field>`, `_onchange_<field>`,
  `_check_<constraint>` and `action_` for button methods. The ORM finds these
  methods through their decorator or the name a field or view passes, never
  through the prefix (`odoo/orm/models.py:519-545` collects `_constrains`,
  `odoo/orm/models.py:561-593` collects `_onchange`), so the prefixes only
  tell the reader what a method is for.
- Class names are PascalCase, named after the model: `sale.order` →
  `SaleOrder`, `im_livechat.channel` → `Im_LivechatChannel`. The reader maps
  the class to its model, and when `_name` is missing Odoo derives it from the
  class name with this mapping (`odoo/orm/models.py:246-249`, see the ❌ in
  Pattern 4).
- Suffix a variable with `_id`/`_ids` only when it holds ids; a record or
  recordset is `partner`/`partners`. Constants are `UPPER_CASE`. One-letter
  names only in lambdas and loop indices (OCA "Variable names").
- A variable holding a model (`self.env['res.partner']`) is PascalCase
  (`Partner`) per the Odoo guidelines. OCA's example uses snake_case
  (`res_partner`). Pick one per module.
- Import order: standard library, third-party, `odoo`, `odoo.addons`, then
  relative imports, each group sorted (isort or ruff `I`). OCA adds a last
  group for optional third-party libraries wrapped in
  `try`/`except ImportError`: use it only when the module must load without
  the library; otherwise declare it in the manifest's `external_dependencies`
  and import it at the top.
- For `self.ensure_one()` in action methods, see Example 1.

OCA points outdated for 19: `@api.multi`, `@api.one`, `api.v7`, `oldname` and
`_sql_constraints` no longer exist; the OCA model-order list puts default
methods after the fields, while the Odoo 19 guidelines put them before (see
Example 1).

---

## Decision Tree

```
Stores data permanently?              → models.Model
Temporary form / wizard?              → models.TransientModel, in wizards/
Reusable behaviour for other models?  → models.AbstractModel

Modify existing Odoo model?           → _inherit = 'existing.model' (no _name)
Add mixins to an existing model?      → _name = 'existing.model' + _inherit = ['existing.model', 'mixin']
Brand-new model?                      → _name = 'my.model' + _description
New model based on existing one?      → _name = 'new.model' + _description + _inherit = 'existing.model'
Add mixin behaviour to a new model?   → _inherit = ['mail.thread', ...] (list)
Child record is also a parent record? → _inherits = {'parent.model': 'field_id'}

Records are paged and sort keys tie?  → _order = 'field1 desc, field2, id'
Display name ≠ 'name' field?          → _rec_name = 'other_field'
Display name built from several fields? → override _compute_display_name()
Autocomplete on more fields?          → _rec_names_search = [...]

Uniqueness across all rows?           → models.Constraint('UNIQUE(...)')
Uniqueness on a subset of rows?       → models.UniqueIndex('(...) WHERE ...')
Row-level rule expressible in SQL?    → models.Constraint('CHECK(...)')
Rule that needs Python or other records? → @api.constrains (see orm-decorators.md)
Composite or partial index?           → models.Index('(...)')
Index on one field?                   → index=True on the field
```

---

## Code Examples

### Example 1: Correct Model File Structure (internal order)

The order follows the Odoo 19 coding guidelines. It has no runtime effect:
`default=lambda self: ...` resolves the method when the default is computed.

```python
# models/project_task.py
from odoo import api, fields, models
from odoo.api import Self, ValuesType
from odoo.exceptions import ValidationError


class ProjectTask(models.Model):
    # 1. Private attributes
    _name = 'project.task'
    _description = 'Project Task'
    _inherit = ['mail.thread', 'mail.activity.mixin']
    _order = 'sequence, priority desc, id desc'

    # 2. Default methods and default_get
    def _default_sequence(self) -> int:
        return 10

    # 3. Fields (see orm-fields.md for field rules)
    name = fields.Char(required=True)
    code = fields.Char(copy=False)
    sequence = fields.Integer(default=lambda self: self._default_sequence())
    priority = fields.Selection([('0', 'Normal'), ('1', 'High')], default='0')
    project_id = fields.Many2one('project.project')
    deadline = fields.Date()
    planned_hours = fields.Float()
    effective_hours = fields.Float()
    remaining_hours = fields.Float(compute='_compute_remaining_hours')
    kind = fields.Selection(selection='_selection_kind')

    # 4. SQL constraints and indexes
    _name_project_uniq = models.Constraint(
        'UNIQUE(name, project_id)',
        'Task name must be unique per project.',
    )

    # 5. Compute, inverse and search methods (field order)
    @api.depends('planned_hours', 'effective_hours')
    def _compute_remaining_hours(self) -> None:
        for task in self:
            task.remaining_hours = task.planned_hours - task.effective_hours

    # 6. Selection methods
    @api.model
    def _selection_kind(self) -> list[tuple[str, str]]:
        return [('internal', self.env._("Internal")), ('customer', self.env._("Customer"))]

    # 7. Constrains and onchange methods
    @api.constrains('deadline')
    def _check_deadline(self) -> None:
        for task in self:
            if task.deadline and task.deadline < task.create_date.date():
                raise ValidationError(self.env._("The deadline cannot be before the creation date."))

    @api.onchange('project_id')
    def _onchange_project_id(self) -> None:
        self.deadline = False

    # 8. CRUD overrides (create, write, unlink, then name_search, _search, ...)
    @api.model_create_multi
    def create(self, vals_list: list[ValuesType]) -> Self:
        for vals in vals_list:
            if not vals.get('code'):
                vals['code'] = self._prepare_reference()
        return super().create(vals_list)

    # 9. Action methods (called from buttons/menus)
    def action_open_project(self) -> dict:
        self.ensure_one()
        return self.project_id._get_records_action()

    # 10. Business methods
    def _prepare_reference(self) -> str:
        return self.env['ir.sequence'].next_by_code('project.task') or '/'
```

- ❌ Do not write `create(self, vals)` for a single dict. `@api.model` on
  `create` is turned into `@api.model_create_multi`
  (`odoo/orm/decorators.py:322-323`), so the body receives a list: `vals.get`
  raises, and `'key' in vals` is silently False. Decorator details live in
  `orm-decorators.md`.
- `self.ensure_one()` at the start of an action method fits when it acts on
  one record (opens that record's form, returns an action for it). Reading a
  field on several records already raises `Expected singleton`
  (`odoo/orm/fields.py:1654-1658`), but only when the code reaches that read;
  `ensure_one()` raises on entry (`odoo/orm/models.py:5950-5961`), before any
  work the transaction rollback does not undo, such as an external HTTP call.
  A button that also runs on a list selection iterates over `self` instead.
- Action methods are public and callable over RPC: check state and access in
  them as `security.md` (Pattern 7) describes.
- `odoo.api` re-exports the ORM's type aliases (`Self`, `ValuesType`,
  `DomainType`, `ContextType`, `IdType`), so they can be imported at runtime.

### Example 2: Extending `res.partner`

```python
# models/res_partner.py
from odoo import fields, models


class ResPartner(models.Model):
    _inherit = 'res.partner'

    customer_code = fields.Char(copy=False, index=True)
    is_vip = fields.Boolean(string='VIP Customer')
```

- ❌ Do not declare a field whose name an installed module already defines on
  the model unless you mean to override it. The new declaration redefines the
  field for every module that uses it: a different field type discards the
  earlier attributes, and the same type merges yours into them
  (`odoo/orm/model_classes.py:369-415`, `odoo/orm/fields.py:414-428`). Nothing
  is logged. For example, `account` already defines `credit_limit` (a
  `Float`) on `res.partner` (`addons/account/models/partner.py:523`).

### Example 3: Abstract Mixin — Reusable Across Models

```python
# models/mixins.py
from odoo import fields, models


class MyAuditMixin(models.AbstractModel):
    """Add audit fields: processed_by and processed_at to any model."""
    _name = 'my.audit.mixin'
    _description = 'Audit Mixin'

    processed_by = fields.Many2one('res.users', readonly=True, copy=False)
    processed_at = fields.Datetime(readonly=True, copy=False)

    def _mark_as_processed(self) -> None:
        """Stamp the record with current user and timestamp."""
        self.write({
            'processed_by': self.env.uid,
            'processed_at': fields.Datetime.now(),
        })


# Usage in any other model:
class MyPurchaseOrder(models.Model):
    _name = 'my.purchase.order'
    _description = 'Purchase Order'
    _inherit = ['my.audit.mixin', 'mail.thread']
    # Now has processed_by, processed_at, and _mark_as_processed()
```

---

## Commands

```bash
# After changing fields, models, constraints or data files, upgrade the module.
# A change to method bodies only needs a server restart.
./odoo-bin -d mydb -u my_module

# Check the generated DB table, its constraints and indexes
psql -d mydb -c "\d project_task"

# Verify the model is registered (the shell runs code piped on stdin)
echo "print(env['project.task']._table)" | ./odoo-bin shell -d mydb

# Porting from 17: rewrite _sql_constraints into models.Constraint.
# Best effort; review the diff. Run with --dry-run first to list the files.
# Through odoo-bin, --addons-path is replaced by every addons path, core
# included, so --glob is what limits the rewrite to your module
# (odoo/cli/upgrade_code.py:245-248, odoo/cli/upgrade_code.py:110-123).
./odoo-bin upgrade_code --script sql-constraint --addons-path=/path/to/addons --glob 'my_module/**/*' --dry-run
./odoo-bin upgrade_code --script sql-constraint --addons-path=/path/to/addons --glob 'my_module/**/*'
```

---

## Related

- `orm-fields.md`: field types and options, including `index=True`, and field naming
- `orm-decorators.md`: `@api.constrains`, `@api.model_create_multi`, `@api.depends`
- `security.md`: public action methods, `sudo`, access rights
