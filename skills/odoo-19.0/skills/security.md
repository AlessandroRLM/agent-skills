---
name: odoo-security
description: >
  Defines how to secure Odoo 19.0 modules: access rights (ir.model.access.csv),
  groups and privileges (res.groups, res.groups.privilege), record rules
  (ir.rule, global vs group, multi-company), field-level access (groups=,
  compute_sudo), sudo() and with_user(), _allow_sudo_commands, @api.private,
  and the check_access / has_access / _filtered_access APIs. Covers the
  pitfalls of Odoo's security reference: unsafe public methods, bypassing the
  ORM, SQL injection and the SQL wrapper, building domains with Domain,
  unescaped content and Markup, escaping vs sanitizing, eval vs safe_eval vs
  literal_eval, getattr on records, and transaction correctness (commit,
  savepoints, swallowed exceptions). Includes the OCA conventions for group
  and rule XML IDs.
  Trigger: When adding a model or a group, writing security CSV/XML, writing a
  public (button/RPC) method, calling sudo() or with_user(), writing raw SQL,
  combining domains from user input, building HTML in Python, evaluating
  stored expressions, committing or catching database errors, or porting
  security files from 17.
license: Apache-2.0
metadata:
  author: AlessandroRLM
  version: "1.0"
---

## When to Use

Use this skill when:

- Creating a model, a wizard, or a group, and writing `ir.model.access.csv`,
  groups XML, or record rules
- Restricting a field to some groups with `groups=`
- Writing a public method (button action, controller target, RPC entry point)
- Calling `sudo()`, `with_user()`, or checking access in Python
- Writing raw SQL, combining domains that come from the client, building HTML
  in Python, or evaluating a stored expression
- Calling `cr.commit()`, opening a cursor, or catching an exception around ORM
  calls
- Porting `security/` files or access-check calls from 17

Markers: ❌ marks a trap (it works in the usual case and fails silently or
late under a condition stated next to it). Rules without a marker are
trade-offs or conventions, and say which.

---

## Critical Patterns

### Pattern 1: The Three Layers and How They Compose

Every CRUD operation passes, in order:

1. **Access rights** (`ir.model.access`): model-level, per operation. Additive:
   a user gets the union of the rights of all their groups. No matching line
   means no access (`ir.model.access._get_allowed_models`,
   `addons/base/models/ir_model.py:2157`).
2. **Record rules** (`ir.rule`): record-level domains, checked after access
   rights. Default-allow: when no rule applies to the model and operation,
   every record passes.
3. **Field access** (`groups=` on the field): per field, for read and write.

`sudo()` skips all three. Rules on an `_inherits` parent model also apply to
the child through the delegation field (`ir.rule._compute_domain`,
`addons/base/models/ir_rule.py:146`).

Give every concrete model, **TransientModel wizards included**, at least one
access line. A model without one is unusable for every non-superuser, and on
install or upgrade the loader logs a warning `The models [...] have no access
rules in module ..., consider adding some, like:` with a ready-made CSV line
(`odoo/modules/loading.py:257`). AbstractModels have no table and need none.

- Grant per group, one line for each group that uses the model.
- For a model that only server code touches through `sudo()` (logs, audit
  trails, technical queues), add one line with an empty group and all
  permissions `0`: it grants nothing, because `_get_allowed_models` only
  counts lines whose `perm_<mode>` is set (`ir_model.py:2166`), and it
  silences the warning, because the loader only lists models with no line at
  all (`odoo/modules/loading.py:252`).
- ❌ A line with an empty `group_id` and any permission set grants that
  permission to *every* user, portal and public included
  (`a.group_id IS NULL OR ...`, `ir_model.py:2169`). Nothing at the call site
  shows it. In 19 creating such a line also logs `Rule ... has no group, this
  is a deprecated feature` (`ir_model.py:2229`).

```csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_my_expense_request_user,my.expense.request user,model_my_expense_request,my_expense_request_group_user,1,1,1,0
access_my_expense_request_manager,my.expense.request manager,model_my_expense_request,my_expense_request_group_manager,1,1,1,1
access_my_expense_approve_wizard_user,my.expense.approve.wizard user,model_my_expense_approve_wizard,my_expense_request_group_user,1,1,1,0
access_my_expense_audit_none,my.expense.audit none,model_my_expense_audit,,0,0,0,0
```

`model_id:id` is `model_` + the model name with dots replaced by
underscores. The CSV references the groups, so the groups XML must load
first; the order of `data` is covered in `manifest.md`.

### Pattern 2: Groups and Privileges — the 19 Model Shape

The groups data model changed. In 19:

| Model / field | Meaning |
| --- | --- |
| `ir.module.category` | App section in the user form |
| `res.groups.privilege` | Exclusive selection inside a category (`category_id`) |
| `res.groups.privilege_id` | The privilege the group belongs to |
| `res.groups.user_ids` | Users explicitly in the group |
| `res.groups.implied_ids` / `implied_by_ids` | Groups added along with this one / groups that add this one |
| `res.users.group_ids` | Groups explicitly assigned |
| `res.users.all_group_ids` | Explicit and implied groups |

Removed in 19: `res.groups.category_id` (use `privilege_id`, whose
`res.groups.privilege` carries `category_id`), `res.groups.users` (use
`user_ids`) and `res.users.groups_id` (use `group_ids`); see
`addons/base/models/res_groups.py:17,36` and `res_users.py:257`. A 17-style
groups file that sets them fails to load with
`ValueError: Invalid field 'category_id' in 'res.groups'`; Python code that
reads `user.groups_id` raises `AttributeError`.

Name group XML IDs `<model_name>_group_<group_name>` (`user`, `manager`, ...).
This is the OCA convention (CONTRIBUTING, "Security, View and Action"); the
Odoo 19 coding guidelines name groups `<module_name>_group_<group_name>`
instead. Neither has a runtime effect and no lint checks either; this skill
keeps the model-based name so that a model's groups, rules, views, menus and
actions share one prefix and are found together.
View, menu and action IDs are covered in `actions.md`.

```xml
<odoo>
    <record id="module_category_expense_request" model="ir.module.category">
        <field name="name">Expense Requests</field>
    </record>

    <record id="privilege_expense_request" model="res.groups.privilege">
        <field name="name">Expense Requests</field>
        <field name="category_id" ref="module_category_expense_request"/>
    </record>

    <record id="my_expense_request_group_user" model="res.groups">
        <field name="name">User</field>
        <field name="privilege_id" ref="privilege_expense_request"/>
        <field name="implied_ids" eval="[Command.link(ref('base.group_user'))]"/>
    </record>

    <record id="my_expense_request_group_manager" model="res.groups">
        <field name="name">Administrator</field>
        <field name="privilege_id" ref="privilege_expense_request"/>
        <field name="implied_ids" eval="[Command.link(ref('my_expense_request_group_user'))]"/>
        <field name="user_ids" eval="[Command.link(ref('base.user_root')), Command.link(ref('base.user_admin'))]"/>
    </record>
</odoo>
```

Checking membership in Python:

- `self.env.user.has_group('module.xmlid')`: one fully-qualified external ID.
  `base.group_no_one` is only true in debug mode. A non-internal user calling
  it on another user gets an `AccessError` (`res_users.py:1077`).
- `self.env.user.has_groups('a.g1,a.g2,!a.g3')`: member of at least one
  positive group and of none of the `!` groups. Same syntax as `groups=`.
- `self.env.is_admin()` / `self.env.is_system()`: Access Rights / Settings
  group, or superuser mode. `self.env.su` is the superuser-mode flag.

### Pattern 3: Record Rules — Global vs Group, Multi-Company

Name rules `<model_name>_rule_<concerned_group>`, where the suffix is the
group's short name, `public`, or `company` for the multi-company rule (OCA
CONTRIBUTING, "Security, View and Action", and the Odoo 19 coding guidelines,
"XML IDs and naming"). It has no runtime effect and no lint checks it.

```xml
<odoo noupdate="1">
    <record id="my_expense_request_rule_company" model="ir.rule">
        <field name="name">Expense request: multi-company</field>
        <field name="model_id" ref="model_my_expense_request"/>
        <field name="domain_force">[('company_id', 'in', company_ids)]</field>
    </record>

    <record id="my_expense_request_rule_user" model="ir.rule">
        <field name="name">Expense request: own requests</field>
        <field name="model_id" ref="model_my_expense_request"/>
        <field name="groups" eval="[Command.link(ref('my_expense_request_group_user'))]"/>
        <field name="domain_force">[('requester_id', '=', user.id)]</field>
    </record>

    <record id="my_expense_request_rule_manager" model="ir.rule">
        <field name="name">Expense request: all requests</field>
        <field name="model_id" ref="model_my_expense_request"/>
        <field name="groups" eval="[Command.link(ref('my_expense_request_group_manager'))]"/>
        <field name="domain_force">[(1, '=', 1)]</field>
    </record>
</odoo>
```

How they combine (`ir.rule._compute_domain`, `ir_rule.py:141-173`):

- A rule without `groups` is **global**. Global rules are AND-ed: each one
  restricts further.
- Rules with `groups` apply only to members and are OR-ed among themselves:
  adding one can widen access, never beyond the global rules.
- The result is `global_1 AND global_2 AND (group_1 OR group_2 ...)`. Above, a
  manager (who also has the user group through `implied_ids`) sees every
  request of their companies; a plain user sees only their own.
- ❌ Two global rules with disjoint domains remove all access for everyone,
  without an error: lists come back empty. Keep global rules few and make
  sure they overlap.
- `perm_read/write/create/unlink` on a rule select the operations the rule
  applies to; an unselected operation ignores the rule. They do not grant
  anything (unlike on `ir.model.access`). All four default to `True`.

`domain_force` is evaluated with `safe_eval` against exactly these names
(`ir.rule._eval_context`, `ir_rule.py:38-51`):

| Name | Value |
| --- | --- |
| `user` | Current user, a singleton recordset with an empty context |
| `company_id` | Id of the current company (`env.company.id`) |
| `company_ids` | Ids of the companies active in the switcher (`env.companies.ids`) |

`website` adds `website`. Removed in 19: `time`, which 17 provided; `uid` and
`context` were never available. A rule that uses them fails the
`_check_domain` constraint (`Invalid domain`, `ir_rule.py:74`) at install.

❌ `user.company_ids` lists every company the user is allowed in and ignores
the switcher: a rule built on it shows records of companies the user switched
off. Use `company_ids`, which `_eval_context` fills from the switcher
(`env.companies.ids`, `ir_rule.py:49`). For records that may also belong to a
parent company of an active one or to no company, use
`['|', ('company_id', 'parent_of', company_ids), ('company_id', '=', False)]`:
`parent_of` matches the active companies and their ancestors, and the second
leaf matches shared records.

Use `noupdate="1"` for rule files when administrators may adapt the shipped
rules, because an upgrade then leaves the database rule untouched
(`odoo/tools/convert.py:360`); a fix to such a rule needs a migration script
or a new XML ID. Leave a rule updatable when it must follow the code on every
upgrade.

Record rules filter what users see; they do not keep records consistent. For
a model with `company_id`, set `_check_company_auto = True` and
`check_company=True` on company-scoped relations so that `create()` and
`write()` call `_check_company()` and reject a record that points to another
company's data (`orm/models.py:4522,4749`).

### Pattern 4: Field Access — `groups=` and `compute_sudo`

```python
internal_note = fields.Text(groups='my_module.my_expense_request_group_manager')
cost_center_code = fields.Char(groups='base.group_user,!base.group_portal')
```

`groups` takes comma-separated external IDs, with `!` to exclude, evaluated by
`res.users.has_groups()`. For a user outside the groups:

- the field disappears from `fields_get()` and from the views sent to the client;
- reading it (`read`, `search_read`, or attribute access `record.field` in
  Python, `orm/fields.py:1649`), writing it, or searching on it raises
  `AccessError`;
- superuser mode ignores it.

`compute_sudo` decides whose access the compute method runs with
(`Field.compute_value`, `orm/fields.py:1901`):

- Defaults: `True` for stored computed fields and for related fields, `False`
  for non-stored computed fields (`orm/fields.py:448,456`). A stored value
  must not depend on the user who triggered the recompute.
- Set `compute_sudo=True` on a non-stored field when the compute reads fields
  or records the reader may not access, or when the value must be the same for
  every reader. The compute then skips record rules too, so it can aggregate
  records of other users or companies: expose only a value every reader may
  see.
- Keep `False` when the value should reflect the reader's access, such as a
  count of the records the user can see. The compute then raises
  `AccessError` for a user outside the groups of a field it reads.
- ❌ Searching a non-stored related field with `compute_sudo=True` (the
  default) builds the domain with `any!` (`orm/fields.py:768`), which skips
  record rules on the intermediate models. A user can filter on the value of
  a record they cannot read. Set `compute_sudo=False` on a related field whose
  path crosses records the user may not see.

Override `_has_field_access(field, operation)` to customize field access.
`check_field_access_rights()` still exists but is deprecated: it logs a
`DeprecationWarning`. Use `_check_field_access(field, operation)` to raise, or
`fields_get()` to list accessible fields.

### Pattern 5: Checking Access in Python

| Method | Returns | RPC | Use |
| --- | --- | --- | --- |
| `records.check_access(operation)` | `None`, raises `AccessError` | No (`@api.private`) | Assert access before privileged work |
| `records.has_access(operation)` | `bool` | Yes | Branch on access |
| `records._filtered_access(operation)` | Allowed subset | No | Keep only allowed records |
| `records._check_access(operation)` | `None` or `(forbidden, error_factory)` | No | Override point for all three |

`operation` is `'read'`, `'write'`, `'create'`, or `'unlink'`. Each checks access
rights, then record rules on the records' ids; all return "allowed" in
superuser mode. On an empty recordset only the model-level right is checked:
`self.env['my.model'].browse().check_access('create')`.

Deprecated since 18, still running with a `DeprecationWarning` and delegating
to the new API (`orm/models.py:4166-4197`):

| 17 | 19 |
| --- | --- |
| `check_access_rights(op)` | `browse().check_access(op)` |
| `check_access_rights(op, raise_exception=False)` | `browse().has_access(op)` |
| `check_access_rule(op)` | `check_access(op)` |
| `_filter_access_rules(op)` / `_filter_access_rules_python(op)` | `_filtered_access(op)` |

`browse()` checks nothing. Reading a field of a browsed record checks read
access when the value is fetched (`BaseModel.fetch`, `orm/models.py:3805`), so
a forbidden id raises `AccessError` on first read, not on `browse()`.

### Pattern 6: `sudo()`, `with_user()`, and `_allow_sudo_commands`

- `records.sudo()` enables superuser mode: access rights, record rules, and
  field groups are skipped. `env.user` and `env.uid` do not change, so
  `create_uid`/`write_uid` and `has_group()` still reflect the real user.
- `records.with_user(user)` switches to `user` and leaves superuser mode
  (unless `user` is the superuser `base.user_root`), so every check applies
  to that user.
- `records.with_company(company)` only changes the current company and the
  active companies; it grants nothing. Outside superuser mode, reading
  `env.company` for a company the user is not allowed in raises `AccessError`.
- `sudo()`, `with_user()`, `with_company()`, and `with_context()` are
  `@api.private`: not callable over RPC.

Use `sudo()` when the user is entitled to an *effect* but not to the
*operation* that produces it: writing an audit line, posting a message on a
document they may read, reading a configuration parameter, reading a
comodel to compute a value they may see. `sudo()` only returns the same
records in an environment with `su=True` (`orm/models.py:5997`), so what it
bypasses is limited to the operations run on that recordset and on records
reached from it. Scope it:

1. Check the caller's permission and the records' state first, as the user.
2. Apply `sudo()` to the narrowest recordset and the single operation that
   needs it.
3. Hand back plain values the caller may see, not the sudo recordset.

The traps, each invisible where `sudo()` is written:

- ❌ Caller-chosen input under `sudo()`: ids, a domain, or field names from
  the client, used in a sudo `search`, `read` or `search_count`, let the
  caller read or probe exactly what rules and field groups hide, because
  `check_access` and the field check return early in superuser mode
  (`orm/models.py:4120`, `orm/fields.py:1649`).
- ❌ A sudo recordset outliving its operation: relational fields return
  records in the same environment, so every record reached from it is sudo
  too, and a Python caller that receives it keeps superuser mode. Over RPC,
  `call_kw` converts a returned recordset to ids
  (`odoo/service/model.py:103-104`), so the leak there is through values: a `read()`, a dict, or a rendered
  template built from sudo records.
- ❌ Companies: multi-company separation is a record rule, and no rule
  applies in superuser mode (`ir_rule.py:120`), so a sudo search returns
  records of every company unless its domain filters on company.

Conventions of this skill, not runtime rules: name a variable that holds a
sudo recordset with a `_sudo` suffix, because a sudo recordset looks like any
other where it is used later (the second trap above); and explain each
`sudo()` in a comment that names the effect the user is entitled to, so a
reviewer can check the scope. pylint-odoo has no check for either; a project
may enforce the comment with its own lint rule.

`_allow_sudo_commands = False` on a model protects it from One2many and
Many2many commands issued from a privileged environment: when another model
writes `Command`s targeting it from `sudo()` or `with_user()`, the ORM drops
superuser mode and applies the commands as the user that started the
transaction (`_check_sudo_commands`, `orm/fields_relational.py:774`). `base`
sets it on `ir.config_parameter`, `ir.cron`, `ir.rule`, `res.groups`,
`res.users` and most `ir.actions.*` models, so `Command`s that your own sudo
code issues on them run with that user's access. Set it on models whose
records grant power (configuration, executable code, credentials).

### Pattern 7: Public Methods Are an API — `@api.private`

`odoo.service.model.get_public_method` (`odoo/service/model.py:45`) decides
what RPC can call. A method is **not** callable when:

- its name starts with `_`;
- it is decorated with `@api.private` in any class of the model's MRO (an
  override without the decorator stays private);
- it is a `classmethod` or `staticmethod`.

❌ Every other method, including every `action_*` button, can be called by any
authenticated user with **any record ids and any arguments** (`call_kw`
browses the ids it receives, `odoo/service/model.py:87`). Access rights and
rules are only checked by CRUD operations, so a public method that does
`self.sudo().write(...)` lets anyone write any record. In a public method:

- check the caller's permission and the records' state before acting;
- treat every argument as untrusted input (ids, field names, domains, values);
- delegate the privileged work to a `_private` method.

Prefix new non-RPC methods with `_`. Buttons (`type="object"`) and client
calls need a public name; use `@api.private` for a method that must keep a
public name but must not be reachable over RPC, typically an existing public
method that other modules call:

```python
from odoo import api, models


class ResPartner(models.Model):
    _inherit = 'res.partner'

    @api.private
    def sync_credit_limit(self) -> None:
        ...
```

### Pattern 8: SQL — Prefer the ORM; Otherwise the `SQL` Wrapper

Raw SQL bypasses access rights, record rules, field groups, `active`,
translations, and the cache. OCA's "Do not bypass the ORM" has no lint check;
the criteria: use `search`, `_read_group`, and `write` unless the ORM cannot
express the query (window functions, recursive CTEs, bulk `UPDATE ... FROM`)
or a measured bottleneck requires SQL. When to write SQL for performance is
covered in `performance.md`; when you do:

- Injection: pylint-odoo `sql-injection` (mandatory) flags `cr.execute()`
  with a query built by `+`, `%`, `.format()` or an f-string.
- ❌ The lint does not look inside `SQL(...)`: `SQL(f"... {name}")` and
  `SQL("SELECT " + column)` pass it and are injectable. The first argument of
  `SQL` must be a string literal; values go as arguments. Nested `SQL`
  objects are merged with their parameters.
- Use `SQL.identifier(name)` for a table or column name. It quotes the name
  and asserts it is a valid identifier (`odoo/tools/sql.py:201`); for a name
  that comes from the caller, also check it against `self._fields` or an
  allowlist, since an `assert` is not input validation.
- Write a literal `%` as `%%`, even without parameters: `SQL()` formats the
  code in every case (`code % ()`, `odoo/tools/sql.py:109`), so a lone `%`
  raises when the query is built.
- ❌ `cr.execute()` does not flush pending ORM writes, so the query reads
  stale rows. Run it with `self.env.execute_query(sql)` (list of tuples) or
  `execute_query_dict(sql)`, which flush the fields declared with
  `to_flush=` first (`orm/environments.py:533`).
- ❌ The database does not apply record rules: restrict the query to ids the
  user may access, or check access first.
- ❌ After a raw `UPDATE`/`INSERT`/`DELETE`, the ORM cache still holds the old
  values: invalidate the touched model
  (`self.env['model'].invalidate_model([...])`), and call `modified([...])`
  on the written records so stored computed fields that depend on the column
  are recomputed (recipe: `performance.md`, Example 5).
- Unpacking an `SQL` object as `code, params = sql` logs a
  `DeprecationWarning` (`odoo/tools/sql.py:178`); use `sql.code` and
  `sql.params`.

### Pattern 9: Combine Domains with `Domain`, Not List Concatenation

❌ A domain list from the client is untrusted. Concatenating a security
condition to it does not restrict it: `['|', ('id', '>', 0)] + [('user_id', '=', uid)]`
becomes `id > 0 OR user_id = uid`, which matches everything. `+=` also mutates
the caller's list.

`Domain` (`from odoo.fields import Domain`) parses each part into a node, so
`Domain(user_domain) & Domain('requester_id', '=', self.env.uid)` always means
`(user domain) AND (requester is me)`. Parsing also raises `ValueError` on a
malformed list and on the internal operators `any!` / `not any!`, which skip
access checks on the comodel and are refused in domain lists
(`orm/domains.py:259`). `Domain` objects are immutable: `domain &= other`
rebinds the name.

`odoo.osv.expression.AND/OR/normalize_domain` still work but log a
`DeprecationWarning`; use `Domain.AND([...])`, `Domain.OR([...])`, `&`, `|`, `~`.

A relational field with `bypass_search_access=True` skips access rules on the
comodel when searching through it. Renamed in 19: 17's `auto_join` is now
`bypass_search_access`; the ORM logs `unknown parameter 'auto_join'` and
ignores it (`orm/fields.py:533`).

### Pattern 10: HTML — Escape Text, Sanitize Untrusted Markup

- **Escaping** turns text into HTML code (`<` becomes `&lt;`). Needed every
  time text is mixed into HTML, trusted or not.
- **Sanitizing** turns untrusted HTML into safer HTML by stripping tags and
  attributes. It does not work on text: sanitizing unescaped text corrupts it
  (`html_sanitize('<R&D>')` returns `Markup('')`).

`markupsafe.Markup` marks a string as HTML. Operations that combine a `Markup`
with plain `str` escape the `str`: `Markup('<b>%s</b>') % name`,
`Markup('<p>') + name`, `Markup('<b>{n}</b>').format(n=name)`. The traps, none
of which pylint-odoo detects:

- ❌ `Markup(f'<b>{name}</b>')` or `Markup('<b>%s</b>' % name)`: the value is
  inserted before `Markup` exists, so nothing is escaped.
- ❌ `'Click %s' % link` with a `Markup` link: the result is a plain `str`, and
  the link is escaped when rendered. Wrap the template: `escape('Click %s') % link`.
- `markupsafe.escape` (alias `odoo.tools.html_escape`) returns `Markup` and
  leaves an existing `Markup` untouched.
- `self.env._()` escapes the translated template and the `str` arguments
  when at least one argument is `Markup`, and returns `Markup`
  (`odoo/tools/translate.py:433`).

Store user-provided HTML in `fields.Html`: it sanitizes on write by default
(`sanitize=True`, with `sanitize_tags`, `sanitize_attributes`,
`sanitize_style`, `sanitize_form`). `sanitize_overridable=True` lets members of
`base.group_sanitize_override` (implied by Settings) store unsanitized HTML.
`odoo.tools.html_sanitize()` takes the same options.

Templates: render with `t-out`, which escapes `str` and renders `Markup` as
HTML. In server QWeb, `t-raw` still renders without escaping and logs a
deprecation warning (`base/models/ir_qweb.py:2499`); in OWL, `t-raw`
behaves like `t-out` and a value renders as HTML only when wrapped with
`markup()` from `@odoo/owl`. Pass structure and content separately to a template instead of
building HTML strings with user data in them.

### Pattern 11: Parsing vs Evaluating

| Input | Parse with |
| --- | --- |
| Number | `int()`, `float()` |
| JSON | `json.loads()` |
| Python literal (list, dict, tuple, domain stored as text) | `ast.literal_eval()` |
| Expression that needs names (`uid`, `context_today`) | `safe_eval(expr, context)` |

`eval()`: pylint `eval-used` (mandatory in the OCA config).

`safe_eval` (`from odoo.tools.safe_eval import safe_eval`) blocks dunder
names, imports, and unsafe opcodes, but whoever writes the expression can
still call every object placed in its context. Use it for expressions written
by trusted privileged users (server actions, rule domains, action domains),
and put only what the expression needs in the context; parse anything else
with the table above. `from odoo.tools import safe_eval` imports the
*module*, because `odoo/tools/__init__.py` exports no `safe_eval` name:
calling it directly raises `TypeError: 'module' object is not callable`.

### Pattern 12: Dynamic Field Access — `record[name]`, Not `getattr`

❌ When the name comes from the caller, `getattr(record, name)` reaches any
attribute: methods (`unlink`, `sudo`), private helpers, the environment.
`record[name]` only reads fields (unknown names raise `KeyError`,
`orm/models.py:6707`) and goes through the field's access check. Check the
name against an allowlist as well, and do not add `sudo()`: the caller's own
field access is the check that matters.

`getattr` is the right tool for dispatching to a method whose name the code
builds itself. When part of the name comes from data (a function name stored
in a record), check first that it starts with a fixed private prefix such as
`_report_<prefix>_`: only the methods written for that dispatch match it, so
the data cannot reach an arbitrary method.

### Pattern 13: The Framework Owns the Transaction

The framework opens a transaction per request and per cron job, commits after
the call returns, and rolls back atomically on error.

- `cr.commit()`: pylint-odoo `invalid-commit` (mandatory). ❌ A commit on the
  request or cron cursor persists half of an operation that fails later, and
  in a `TransactionCase` it raises `AssertionError: Cannot commit or rollback
  a cursor from inside a test` (`odoo/tests/common.py:1071`). A commit is
  correct in two situations:
  - Cron batches: call `self.env['ir.cron']._commit_progress(processed,
    remaining=...)` (`addons/base/models/ir_cron.py:846`), which commits and
    reports progress, so a later failure does not roll back the batches
    already processed.
  - Recording that an external system already acted (an e-invoice accepted,
    an email sent) before a later step can roll the record back: a rollback
    would erase the record while the external effect stays. Guard the commit
    with `not modules.module.current_test` (`odoo/modules/module.py:111`, set
    by the test runner while a test runs), because a test cursor's commit
    raises. Add an inline
    `pylint: disable=invalid-commit` with a comment that says why the commit
    is correct, as OCA requires.
- A cursor the code opens itself is its own transaction:
  `with self.env.registry.cursor() as new_cr:` commits on a clean exit and
  rolls back on error; use `self.env(cr=new_cr)` to work in it. Use it for
  data that must survive the caller's rollback. OCA's
  example with `api.Environment.manage()` and `odoo.registry(...)` is
  outdated: neither exists in 19.
- To run code only once the transaction is committed (notify an external
  system), register it with `self.env.cr.postcommit.add(func)` instead of
  committing.
- ❌ Catching an ORM or database error without a savepoint leaves the
  transaction aborted in PostgreSQL and the ORM cache out of sync with the
  database (a savepoint rollback clears the cache, `odoo/sql_db.py:139`; an
  `except` alone does not): the next query fails far from the cause. Catch
  specific exceptions in a block as small as possible.
- To recover from a failure and continue, isolate the step:
  `with self.env.cr.savepoint():`. It flushes on entry, and on error rolls
  back only the block and clears the cache (`odoo/sql_db.py:132-151`).
  Savepoints are PostgreSQL subtransactions, and many in one transaction
  overflow PostgreSQL's per-session subtransaction cache, which slows every
  later visibility check (PostgreSQL documentation, "Subtransactions"):
  process large batches in a cron with `_commit_progress` instead of one
  savepoint per record.
- `except ...: pass`: pylint-odoo `except-pass` (mandatory). When ignoring the
  exception is correct, log it with `exc_info=True` and say in the message
  why it is safe, as OCA's "Exceptions" section asks.

---

## Decision Tree

```
New concrete model or wizard?            → ir.model.access line per group that uses it
Model only touched through sudo()?       → one empty-group line with 0,0,0,0
New AbstractModel?                       → no ACL
Users of a group see only some records?  → group rule (groups set), OR-ed with other group rules
Restriction for everyone (company)?      → global rule, AND-ed: keep global rules few and overlapping
Model has company_id?                    → global rule on company_ids + _check_company_auto
                                           + check_company=True on company-scoped relations
Field visible to some groups only?       → groups='module.group' on the field
Non-stored compute reads such a field?   → compute_sudo=True, value must not leak it
Value must reflect the reader's access?  → compute_sudo=False (default for non-stored)

Grouping groups in the user form?        → res.groups.privilege (category_id) + privilege_id
17 file sets category_id / users?        → privilege_id / user_ids (loading fails otherwise)
XML IDs?                                 → <model_name>_group_<name>, <model_name>_rule_<group>

Assert access before privileged work?    → records.check_access(op)
Branch on access?                        → records.has_access(op)
Keep allowed records only?               → records._filtered_access(op)
Customize record access?                 → override _check_access(op)

Method called from a button or RPC?      → public: verify permission + state, args untrusted
Method only called from Python?          → _prefix, or @api.private to keep a public name
User entitled to an effect, not the op?  → check first, sudo() on that one operation, return values
Run as another user?                     → with_user(user)
Model grants power if edited via O2M/M2M? → _allow_sudo_commands = False

ORM can express the query?               → search / _read_group / write
Otherwise                                → SQL('literal %s', value) + execute_query + to_flush
Table/column name in SQL?                → SQL.identifier(name), allowlisted if from the caller
Domain from the client?                  → Domain(user_domain) & Domain(...)

Text into HTML?                          → Markup('<tag>%s</tag>') % text, or escape(text)
User-provided HTML?                      → fields.Html (sanitized) / html_sanitize
Template output?                         → t-out
Text to a value?                         → int / float / json.loads / ast.literal_eval
Expression written by an admin?          → safe_eval with a minimal context
Field name from the caller?              → allowlist + record[name]

Long batch in a cron?                    → ir.cron._commit_progress()
Data must survive the caller's rollback? → with self.env.registry.cursor() as new_cr
Act after commit?                        → self.env.cr.postcommit.add(func)
Recover from one failing step?           → with self.env.cr.savepoint()
```

---

## Code Examples

### Example 1: A Public Action, Its Private Worker, and an Audit Model

```python
# models/expense_request.py
from markupsafe import Markup

from odoo import fields, models
from odoo.exceptions import AccessError, UserError


class ExpenseRequest(models.Model):
    _name = 'my.expense.request'
    _description = 'Expense Request'
    _check_company_auto = True

    name = fields.Char(required=True)
    company_id = fields.Many2one('res.company', required=True, default=lambda self: self.env.company)
    requester_id = fields.Many2one('res.users', required=True, default=lambda self: self.env.user)
    partner_id = fields.Many2one('res.partner', check_company=True)
    state = fields.Selection([('draft', 'Draft'), ('approved', 'Approved')], default='draft', required=True)
    internal_note = fields.Text(groups='my_module.my_expense_request_group_manager')
    approval_summary = fields.Html(readonly=True)

    def action_approve(self) -> None:
        # Public: any user can call it over RPC with any ids. The user group
        # may write requests, so the write's own check does not stop approval.
        if not self.env.user.has_group('my_module.my_expense_request_group_manager'):
            raise AccessError(self.env._("Only expense administrators can approve requests."))
        if any(request.state != 'draft' for request in self):
            raise UserError(self.env._("Only draft requests can be approved."))
        self._approve()

    def _approve(self) -> None:
        self.write({'state': 'approved'})
        for request in self:
            request.approval_summary = self.env._(
                "Approved by %(user)s: %(name)s",
                user=self.env.user.name,
                name=Markup("<strong>%s</strong>") % request.name,
            )
        # sudo: the audit model's only access line grants nothing, so that
        # only this method writes audit lines.
        self.env['my.expense.audit'].sudo().create([
            {'request_id': request.id, 'user_id': self.env.uid, 'action': 'approve'}
            for request in self
        ])
```

### Example 2: Untrusted Domain and Field Name from the Client

```python
# models/expense_request.py (continued)
from odoo import api, models
from odoo.api import DomainType
from odoo.exceptions import AccessError
from odoo.fields import Domain

_EXPORTABLE_FIELDS = frozenset({'name', 'state', 'partner_id'})


class ExpenseRequest(models.Model):
    _inherit = 'my.expense.request'

    @api.model
    def search_own_requests(self, domain: DomainType) -> list[int]:
        own_requests = Domain('requester_id', '=', self.env.uid)
        return self.search(Domain(domain) & own_requests).ids

    def read_exportable_value(self, field_name: str) -> str | int | bool:
        self.ensure_one()
        if field_name not in _EXPORTABLE_FIELDS:
            raise AccessError(self.env._("Field %s cannot be exported.", field_name))
        value = self[field_name]
        return value.id if isinstance(value, models.BaseModel) else value
```

### Example 3: Raw SQL When It Is Justified

```python
# models/expense_request.py (continued)
from odoo import models
from odoo.tools import SQL


class ExpenseRequest(models.Model):
    _inherit = 'my.expense.request'

    def _count_by_state(self) -> dict[str, int]:
        if not self:
            return {}
        # The database ignores record rules: only count what the user can read.
        self.check_access('read')
        rows = self.env.execute_query(SQL(
            """
            SELECT state, COUNT(*)
              FROM %s
             WHERE id IN %s
             GROUP BY state
            """,
            SQL.identifier(self._table),
            tuple(self.ids),
            to_flush=self._fields['state'],
        ))
        return dict(rows)
```

### Example 4: Testing Access as a Restricted User

```python
# tests/test_expense_request_security.py
from odoo.exceptions import AccessError
from odoo.tests import TransactionCase, new_test_user, tagged


@tagged('post_install', '-at_install')
class TestExpenseRequestSecurity(TransactionCase):

    @classmethod
    def setUpClass(cls) -> None:
        super().setUpClass()
        user_group = 'my_module.my_expense_request_group_user'
        cls.requester = new_test_user(cls.env, login='requester', groups=user_group)
        cls.other_user = new_test_user(cls.env, login='other', groups=user_group)
        cls.request = cls.env['my.expense.request'].with_user(cls.requester).create({'name': 'Taxi'})

    def test_user_cannot_read_other_users_request(self) -> None:
        with self.assertRaises(AccessError):
            self.request.with_user(self.other_user).read(['name'])

    def test_user_cannot_approve(self) -> None:
        with self.assertRaises(AccessError):
            self.request.with_user(self.requester).action_approve()

    def test_user_cannot_read_restricted_field(self) -> None:
        with self.assertRaises(AccessError):
            self.request.with_user(self.requester).read(['internal_note'])
```

---

## Commands

```bash
# Install or upgrade; models without an access line are listed in the log
# with a CSV line to start from
./odoo-bin -d mydb -u my_module --stop-after-init 2>&1 | grep -A3 "have no access rules"

# Effective record-rule domain of a user for an operation
# (the shell reads code from stdin; its env runs as superuser)
echo "print(env['ir.rule'].with_user(env.ref('base.user_demo'))._compute_domain('my.expense.request', 'write'))" \
  | ./odoo-bin shell -d mydb

# Can that user write record 42?
echo "print(env['my.expense.request'].browse(42).with_user(env.ref('base.user_demo')).has_access('write'))" \
  | ./odoo-bin shell -d mydb

# Denials are logged at INFO: "Access Denied by ACLs" (rights, fields)
# and "Access Denied by record rules" (rules)
grep -E "Access Denied by (ACLs|record rules)" odoo.log

# Run the module's security tests
./odoo-bin -d mydb -u my_module --test-tags /my_module --stop-after-init
```

---

## Related

- `orm-models.md`: `_check_company_auto`, model types (which ones need ACLs)
- `orm-fields.md`: `groups=`, `check_company=`, `compute_sudo`, `fields.Html` options
- `orm-decorators.md`: `@api.private`, `@api.model`, `@api.constrains`
- `orm-recordsets.md`: `Domain`, environment switching
- `actions.md`: button actions as public methods, `groups` on menus and
  actions, XML IDs of views, menus and actions
- `manifest.md`: `data` order, security files first
- `mixins.md`: `portal.mixin` access tokens, `mail.thread` followers
- `performance.md`: when raw SQL is justified
- `testing.md`: `new_test_user`, testing as a restricted user
- `views.md`: view modifiers hide or lock fields in the UI only; they protect no data
