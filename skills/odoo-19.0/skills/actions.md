---
name: odoo-actions
description: >
  Guide for defining all Odoo 19.0 action types: window actions (ir.actions.act_window),
  server actions (ir.actions.server), URL actions (ir.actions.act_url), client actions
  (ir.actions.client), and scheduled actions (ir.cron) with the batch progress API
  (_commit_progress). Covers action binding to menus, buttons, and server-side triggers,
  and the XML id and data file conventions for actions, menus, crons and other records.
  Trigger: When creating menu items, button actions, wizard launchers, cron jobs,
  redirects, XML data records, or any system response to user interaction in Odoo 19.0.
license: Apache-2.0
metadata:
  author: AlessandroRLM
  version: "1.0"
---

## When to Use

Use this skill when:

- Adding a menu item that opens a model's list or form view
- Creating a button that triggers Python logic or opens a wizard
- Defining a scheduled action (cron job)
- Opening a URL or external page from a button
- Returning an action dict from a Python method
- Binding an action to a model's action menu ("Action" dropdown)
- Naming the XML id of an action, menu, cron or other data record

---

## Critical Patterns

### Pattern 1: Window Action + Menu Item

A `<menuitem action="...">` or `parent="..."` resolves the XML id when the file
loads (`odoo/tools/convert.py:295,308`), so the referenced action or menu must
come from a file loaded earlier; otherwise the module fails to install. Two
layouts satisfy this:

- Odoo coding guidelines: root and section menus in an optional
  `views/<module>_menus.xml` listed first; each `views/<model>_views.xml`
  declares its views, its action and the menu item that opens it.
- All menus in one `views/<module>_menus.xml` listed after the views.

See `manifest.md` for the `data` order.

```xml
<!-- views/my_module_menus.xml -->
<odoo>
    <menuitem
        id="my_module_menu_root"
        name="My Module"
        sequence="10"
        web_icon="my_module,static/description/icon.png"
    />

    <menuitem
        id="my_module_menu_config"
        name="Configuration"
        parent="my_module_menu_root"
        sequence="90"
    />
</odoo>
```

```xml
<!-- views/my_module_model_views.xml -->
<odoo>
    <record id="my_module_model_action" model="ir.actions.act_window">
        <field name="name">My Models</field>
        <field name="res_model">my.module.model</field>
        <field name="path">my-models</field>
        <field name="view_mode">list,form</field>
        <field name="help" type="html">
            <p class="o_view_nocontent_smiling_face">
                No records found. Create your first one!
            </p>
        </field>
    </record>

    <menuitem
        id="my_module_model_menu"
        name="My Models"
        parent="my_module_menu_root"
        action="my_module_model_action"
        sequence="10"
    />
</odoo>
```

A menu without `parent` is an app root; `web_icon` is read only on such a menu
(`convert.py:296`). Give a child menu either an `action` or child menus, not
both: a menu with children renders as a dropdown in the navbar and its action
is never opened (`web/static/src/webclient/navbar/navbar.xml:164,213`). A menu
is hidden from users outside its `groups` and from users
who cannot read the action's model (`ir_ui_menu.py:85,127`); a menu without an
action is hidden when no child is visible. Groups belong to `security.md`.

View types are `list`, `form`, `kanban`, `graph`, `pivot`, `calendar`, plus
those added by installed modules. `tree` was renamed in 19:

- `view_mode` `tree,form` installs (the action only rejects duplicated modes and
  spaces, `ir_actions.py:300`), but opening the action raises `No default view
  of type 'tree' could be found!` (`ir_ui_view.py:3043`).
- A view whose root element is `<tree>` fails to install (`ir.ui.view.type`
  has no `tree`, `ir_ui_view.py:149`); use `<list>`.

`path` sets the URL segment: the action opens at `/odoo/my-models` instead of
`/odoo/action-my_module.my_module_model_action`. It must be unique across all
action types, match `[a-z][a-z0-9_-]*`, and cannot be `new` or start with `m-`
or `action-`; otherwise saving the action raises a `ValidationError`
(`ir_actions.py:82`).

Other window action fields:

| Field | Values and behavior |
| --- | --- |
| `target` | `current` (default), `new` (dialog), `fullscreen`, `main` (current, clearing the breadcrumbs). Removed in 19: `inline`; loading it raises `Wrong value for ir.actions.act_window.target: 'inline'` (`ir_actions.py:317`). |
| `group_ids` | Groups allowed to see the action. Renamed in 19 from `groups_id`; XML that still sets `groups_id` fails with `Invalid field 'groups_id' on model 'ir.actions.act_window'`. The same rename applies to `ir.actions.server` and `ir.actions.report` (`ir_actions.py:329,661`, `ir_actions_report.py:183`). |
| `view_id` | Specific view for its type, used when that type is in `view_mode` and not already set through `view_ids`. |
| `search_view_id` | Specific search view. |
| `limit` | Records per page in list views, default `80`. |
| `domain`, `context` | Optional; `domain` defaults to none and `context` to `{}`. See Example 4. |

### Pattern 2: Server Action (Python triggered from UI)

```xml
<record id="my_module_model_action_send_reminder" model="ir.actions.server">
    <field name="name">Send Reminder</field>
    <field name="model_id" ref="model_my_module_model"/>
    <field name="binding_model_id" ref="model_my_module_model"/>
    <field name="binding_view_types">list,form</field>
    <field name="state">code</field>
    <field name="code">action = records.action_send_reminder()</field>
</record>
```

`binding_model_id` adds the action to the model's Action menu; `binding_type`
defaults to `action` and `binding_view_types` to `list,form`. Any action type
can be bound this way, not only server actions: the binding fields belong to
`ir.actions.actions` (`ir_actions.py:74`), and the Action menu lists every
action bound to the model (`_get_bindings`, `ir_actions.py:186`), for example a
window action that opens a wizard.

`state` is required and has no default on `ir.actions.server`
(`ir_actions.py:612`); omitting it makes the record fail to load. The base
values are `code`, `object_write`, `object_create`, `object_copy`, `webhook`
and `multi`; modules add more (`mail` adds `mail_post`, `next_activity`,
`followers` and `remove_followers`).

Python code runs with (`ir_actions.py:140,1111`):

- `env`: the calling user's environment, not sudo.
- `model`: the empty recordset of `model_id`.
- `record` / `records`: the active record(s) from `active_id` / `active_ids`,
  `None` when the action runs without them.
- `log(message, level='info')`, `_logger`, `UserError`, `Command`, `time`,
  `datetime`, `dateutil`, `timezone`, `float_compare`, `b64encode`, `b64decode`,
  `uid`, `user`.

Assigning a dict to `action` returns it to the client as the next action.

`run()` checks access before running (`_can_execute_action_on_records`,
`ir_actions.py:1215`):

- With `group_ids` set, the user must belong to one of the groups.
- Without `group_ids`, the user needs write access on the model and on the
  target records; otherwise `run()` raises `AccessError`.

The `code` field is stripped, not dedented (`ir_actions.py:963,1016`). Write
multi-line code flush left: two statements indented under
`<field name="code">` fail the syntax check on save, so the module does not
load ("unexpected indent").

### Pattern 3: Return Action From Python (open wizard or view)

```python
from typing import Any

from odoo import models


class MyModel(models.Model):
    _inherit = 'my.module.model'

    def action_open_refund_wizard(self) -> dict[str, Any]:
        self.ensure_one()
        return {
            'type': 'ir.actions.act_window',
            'name': self.env._("Create Refund"),
            'res_model': 'my.module.wizard',
            'view_mode': 'form',
            'target': 'new',
            'context': {
                'default_origin_id': self.id,
                'default_partner_id': self.partner_id.id,
            },
        }

    def action_view_orders(self) -> dict[str, Any]:
        self.ensure_one()
        action = self.env['ir.actions.actions']._for_xml_id('sale.action_orders')
        if len(self.order_ids) == 1:
            action['views'] = [(self.env.ref('sale.view_order_form').id, 'form')]
            action['res_id'] = self.order_ids.id
        else:
            action['domain'] = [('id', 'in', self.order_ids.ids)]
        return action
```

The web client opens the views listed in `views`, not `view_mode`
(`web/controllers/utils.py:23,105`):

- A dict without `views` gets them generated from `view_mode` and `view_id`.
  `view_mode` is then mandatory, and a `view_id` combined with several modes
  raises a `ValueError`.
- `_for_xml_id` returns a dict that already has `views`. Setting
  `action['view_mode'] = 'form'` on it changes nothing; replace `views` to open
  the form.
- In a dict from `_for_xml_id`, `context` and `domain` are strings, as stored on
  the record. Assign a new value instead of calling `.update()` on them.
- Fields of the action model that the web client does not read are dropped.
  Keys that are not fields at all reach the client with a server warning; send
  extra data through `context` or `params` instead.

Methods called from buttons are public: any user with access to the model can
call them over RPC on any record and with any arguments
(`odoo/service/model.py:45`). Validate state and access in them; see
`security.md` (Pattern 7).

### Pattern 4: XML Ids and Data Files

Convention sources: Odoo 19 coding guidelines ("XML files") and OCA
CONTRIBUTING ("XML files", "Naming xml_id"); both agree except where noted.
None of it changes runtime behavior.

Enforced by OCA's `oca-checks-odoo-module` pre-commit hook (odoo-pre-commit-hooks
v0.1.7, the version OCA pins for 19.0), so CI reports them:

- `xml-redundant-module-name`: write `id="my_action"`, not
  `id="my_module.my_action"`, in a `<record>` of the module itself.
- `xml-deprecated-data-node`: a file whose only child is `<data>` uses
  `<odoo>` or `<odoo noupdate="1">` instead. Keep `<data noupdate="1">` only
  in a file that mixes updatable and non-updatable records.
- `xml-record-missing-id`, `xml-duplicate-record-id`, `xml-duplicate-fields`:
  every `<record>` has an id, unique in the module, and sets each field once.

Naming patterns, not enforced by any check. A fixed pattern lets a reader
derive a record's id from its model and kind, and keeps a model's records
together when ids are sorted or searched. `<model_name>` is the model with
dots replaced by underscores (`my_module_model` for `my.module.model`):

| Record | XML id |
| --- | --- |
| Main window action of a model | `<model_name>_action` |
| Other actions of the model (window, server, client, report) | `<model_name>_action_<detail>` |
| Menu opening a model's action | `<model_name>_menu`; submenus `<model_name>_menu_<detail>` |
| App root and section menus | `<module>_menu_root`, `<module>_menu_<section>` |
| View | `<model_name>_view_<view_type>` |
| Record rule | `<model_name>_rule_<concerned_group>` (`user`, `public`, `company`, ...) |
| Group | `<model_name>_group_<group_name>` (OCA) |
| Cron and other data records | `<model_name>_<record_name>`, so `ir_cron_<name>` |
| Demo record | suffix `_demo` |

Criteria for the patterns that need judgement:

- Prefix with `<model_name>` when the record belongs to one model; use
  `<module>` for app menus and actions that belong to none (URL and dashboard
  actions). Do not rename existing ids to follow the pattern: other modules
  and stored references (`ir.model.data`, menus, filters, URLs without `path`)
  point at them.
- Group ids: this skill follows OCA's `<model_name>_group_<name>`. Odoo's 19
  coding guidelines use `<module>_group_<name>` instead; neither has a runtime
  effect, so pick one per repository and keep it.
- Suffix `_demo` on records loaded from the manifest's `demo` key. Demo records
  exist only when demo data is installed, so the suffix makes a reference to
  one from a `data` file visible in review.
- Group records by model within a file, so a reader finds a model's records in
  one place, except where action, menu and view dependencies force another
  order.
- Prefer `<menuitem>` over `<record model="ir.ui.menu">` (Odoo guidelines): it
  builds the `action` reference value from a plain xml id (`convert.py:308`)
  and takes the menu name from the action when `name` is omitted
  (`convert.py:311`).
- Within a `<record>`, place `id` before `model`; within a `<field>`, `name`
  first, then the value (`eval`, `ref` or text), then other attributes. One
  order in every record keeps records scannable and diffs small.

`ir.filters`: the field is `user_ids` in 19 (`ir_filters.py:14`), and an empty
`user_ids` shares the filter with all users. OCA's rule to set an explicit
`user_id` is outdated: a record that sets `user_id` fails to load, and OCA's
19.0 hooks do not check it.

---

## Decision Tree

```
Open a model's records?          → ir.actions.act_window
Run Python code on records?      → ir.actions.server (state='code')
Open external URL?               → ir.actions.act_url
Open OWL client component?       → ir.actions.client
Run on a schedule?               → ir.cron
Scheduled job over many records? → ir.cron + batches reported with _commit_progress
Open dialog/wizard?              → act_window with target='new'
Open form of specific record?    → act_window + res_id + views=[(view_id, 'form')]
Bind to model Action menu?       → the action (server action for code, act_window
                                   for a wizard) + binding_model_id
Button opens related records?    → Return action dict from Python method
```

---

## Code Examples

### Example 1: URL Action

```xml
<record id="my_module_action_open_website" model="ir.actions.act_url">
    <field name="name">Visit Website</field>
    <field name="url">https://www.example.com</field>
    <field name="target">new</field>
</record>
```

`target` is `new` (new tab, the default), `self` (replaces the current page) or
`download` (`ir_actions.py:455`).

### Example 2: Scheduled Action (Cron Job)

```xml
<!-- data/ir_cron_data.xml, listed in the manifest's 'data' -->
<odoo noupdate="1">
    <record id="ir_cron_unlink_old_cancelled" model="ir.cron">
        <field name="name">My Module: Remove old cancelled records</field>
        <field name="model_id" ref="model_my_module_model"/>
        <field name="state">code</field>
        <field name="code">model._cron_unlink_old_cancelled()</field>
        <field name="interval_number">1</field>
        <field name="interval_type">days</field>
        <field name="user_id" ref="base.user_root"/>
    </record>
</odoo>
```

```python
from datetime import timedelta

from odoo import api, fields, models


class MyModel(models.Model):
    _inherit = 'my.module.model'

    @api.model
    def _cron_unlink_old_cancelled(self, batch_size: int = 500) -> None:
        domain = [
            ('state', '=', 'cancelled'),
            ('create_date', '<', fields.Datetime.now() - timedelta(days=30)),
        ]
        records = self.search(domain, limit=batch_size)
        records.unlink()
        remaining = self.search_count(domain) if len(records) == batch_size else 0
        self.env['ir.cron']._commit_progress(len(records), remaining=remaining)
```

`ir.cron` delegates to an `ir.actions.server` record, so a cron is a code
server action plus a schedule:

- Removed in 19: `numbercall` and `doall`. A cron record that still sets them
  fails to load with `Invalid field 'numbercall' on model 'ir.cron'`. A cron
  runs while `active` is true (the default); to stop it from the job itself,
  pass `deactivate=True` to `_commit_progress`.
- `state` defaults to `code` on `ir.cron` (`ir_cron.py:142`), unlike a plain
  server action.
- ❌ Leaving `interval_type` out of a cron record: it is `minutes`, `hours`,
  `days`, `weeks` or `months` and defaults to `months` (`ir_cron.py:113`), so a
  job meant to run more often loads without error and silently runs monthly.
- The job runs as `user_id`, default the user creating the record, which is
  the superuser when the module installs it (`ir_cron.py:110`,
  `modules/loading.py:404`). `base.user_root` runs as superuser. Any other user
  needs write access on the model, as for any server action.
- The context carries `lastcall`, the last successful run.

`noupdate` is a trade-off. Fields set in an updatable record are rewritten on
every module update, so an administrator's change to them is lost; fields left
out of the XML are not touched. With `noupdate="1"` the administrator's changes
survive, but later changes to the record in the module (code, interval) no
longer reach existing databases on update, because the loader skips records
flagged `noupdate` (`odoo/orm/models.py:5184`), and need a migration script.
Use `noupdate="1"` when administrators are expected to tune the schedule or
deactivate the job; keep the record updatable when the module must control its
code and schedule, and then leave `active` out of the XML so an update does not
reactivate a job an administrator stopped.

❌ A public cron entry point: any user with access to the model can call it
over RPC, at any time and with any arguments, and nothing signals the exposure.
RPC refuses only names starting with `_` and `@api.private` methods
(`odoo/service/model.py:54,68`), while the cron code may call a private method
(`safe_eval` rejects names containing `__` and a fixed list of frame and code
attributes, not a single leading `_`, `odoo/tools/safe_eval.py:219`).
Use a leading `_`, or `@api.private` when the name must stay public. This skill
names entry points `_cron_<name>`, after the `_<kind>_<name>` method patterns of
the Odoo coding guidelines, so a reader sees that data XML calls the method. See
`orm-decorators.md` for `@api.private`.

#### Batching with `_commit_progress`

Report progress in batches when the backlog can outgrow one run: a job that
processes everything in one call holds one transaction until the cron time
limit (`limit_time_real_cron`, by default `limit_time_real`,
`odoo/service/server.py:899`) kills it, and loses all its work. A job whose work
always fits in one short transaction does not need the progress API.
`_commit_progress(processed, *, remaining=None, deactivate=False)`
(`ir_cron.py:846`):

- Adds `processed` to the done count and commits the transaction.
- Without `remaining`, subtracts `processed` from the stored remaining count.
- Returns the seconds left for this run; `0` means return as soon as possible.

While a call reports work remaining, the scheduler calls the method again in the
same run (until at least 10 calls and 10 seconds have passed), then reschedules
the job as soon as other ready jobs have run instead of waiting for the next
interval (`ir_cron.py:493`).

❌ Writing `nextcall` from inside the job: after the job returns, the scheduler
recomputes `nextcall` from the value it read when it acquired the job and
overwrites it (`_reschedule_later`, `ir_cron.py:635`). To run a job sooner, call
`cron._trigger(at)` (`ir_cron.py:735`).

Deprecated in 19: `_notify_progress(done=..., remaining=...)`
(`ir_cron.py:823`); replace it with `_commit_progress`.

A method that manages its own loop reports progress per record and stops when
time runs out:

```python
@api.model
def _cron_sync_pending(self) -> None:
    domain = [('state', '=', 'pending')]
    records = self.search(domain)
    self.env['ir.cron']._commit_progress(remaining=len(records))
    for record in records:
        # The record may have been locked, deleted or changed since the search.
        record = record.try_lock_for_update().filtered_domain(domain)
        if not record:
            continue
        record._sync()
        if not self.env['ir.cron']._commit_progress(1):
            break
```

Failure handling:

- A call that raises without having committed progress marks the run as failed
  (`ir_cron.py:519`). After 5 consecutive failures spanning at least 7 days, the
  job is deactivated and `_notify_admin` reports it (base only logs a warning).
  Three consecutive timeouts also count as a failure (`ir_cron.py:33-36`).
- ❌ Catching an exception and then calling `_commit_progress` without rolling
  back: the commit (`ir_cron.py:887`) persists the writes the failed record had
  already flushed, and after a database error the cursor rejects every further
  query. Catching every exception also hides failures from the deactivation
  count. When you catch one, roll back first (`self.env.cr.rollback()`), then
  log or commit a status.
- Outside a cron, `_commit_progress` only commits (`ir_cron.py:871`). A button
  that calls such a method commits mid-request, and a test that calls it
  directly fails because test cursors refuse to commit
  (`odoo/tests/common.py:1071`). See `testing.md` for running the job in tests.

### Example 3: Client Action (OWL Component)

```xml
<record id="my_module_action_dashboard" model="ir.actions.client">
    <field name="name">My Dashboard</field>
    <field name="tag">my_module.MyDashboard</field>
</record>
```

```js
// static/src/components/my_dashboard.js
import { Component } from "@odoo/owl";
import { registry } from "@web/core/registry";
import { standardActionServiceProps } from "@web/webclient/actions/action_service";

export class MyDashboard extends Component {
    static template = "my_module.MyDashboard";
    static props = { ...standardActionServiceProps };
}

registry.category("actions").add("my_module.MyDashboard", MyDashboard);
```

The `tag` must match the registry key. The JS file and its template go in the
`web.assets_backend` bundle of the manifest. Data returned from Python as
`'params': {...}` reaches the component as `this.props.action.params`.
`target` accepts the same values as a window action (`ir_actions.py:1440`).

### Example 4: Window Action With Filters and Context

```xml
<record id="project_task_action_overdue" model="ir.actions.act_window">
    <field name="name">Overdue Tasks</field>
    <field name="res_model">project.task</field>
    <field name="view_mode">list,form</field>
    <field name="domain">[('date_deadline', '&lt;', context_today().strftime('%Y-%m-%d')), ('is_closed', '=', False)]</field>
    <field name="context">{'search_default_my_tasks': 1, 'default_priority': '2'}</field>
</record>
```

`domain` and `context` are Python expressions evaluated by the web client
(`web/static/src/webclient/actions/action_service.js:425`), where `uid` and
`context_today()` are available. The `domain` filters every search of the
action and cannot be removed by the user. In `context`,
`search_default_<filter name>` enables a search-view filter the user can remove,
and `default_<field>` prefills records created from the action. Escape `<` as
`&lt;` inside XML.

---

## Commands

```bash
# Load new or changed action, menu and cron XML
./odoo-bin -d mydb -u my_module --stop-after-init

# Check that the action exists (the shell runs code piped on stdin)
echo "print(env.ref('my_module.my_module_model_action'))" | ./odoo-bin shell -d mydb

# Run a cron now. The job commits in its own cursor; the commit keeps the
# updated schedule, which the shell otherwise rolls back on exit.
echo "env.ref('my_module.ir_cron_unlink_old_cancelled').method_direct_trigger(); env.cr.commit()" | ./odoo-bin shell -d mydb
```

---

## Related

- `orm-models.md`: model file order, public action methods
- `orm-fields.md`: fields referenced by action domains and contexts
- `orm-decorators.md`: `@api.model` for cron entry points, `@api.private`
- `orm-recordsets.md`: domains, `search_count`, locking, transactions
- `manifest.md`: `data` order and `web.assets_backend`
- `mixins.md`: chatter and activity server action types
- `performance.md`: batch sizes for scheduled jobs
- `testing.md`: testing crons with `method_direct_trigger()`
- `security.md`: groups on actions and menus, access checks in server actions,
  public methods as an API
- `views.md`: the list, form, search and kanban views a window action opens
