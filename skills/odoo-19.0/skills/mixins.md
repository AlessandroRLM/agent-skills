---
name: odoo-mixins
description: >
  Guide to Odoo 19.0 built-in mixins and abstract classes: mail.thread,
  mail.activity.mixin, portal.mixin, rating.mixin, website.published.mixin,
  utm.mixin and avatar.mixin, plus ir.sequence for reference numbers.
  Explains what each adds, which module provides it, and how to inherit and
  configure it correctly.
  Trigger: When you need to add chatter/messaging, field tracking, activities,
  sequence numbers, ratings, portal access, website publishing, or UTM
  tracking to a model.
license: Apache-2.0
metadata:
  author: AlessandroRLM
  version: "1.0"
---

## When to Use

Use this skill when:

- Adding a chatter (message thread) to a model
- Logging field changes in the chatter
- Enabling activity scheduling on a model (reminders, calls, emails)
- Auto-generating reference numbers (SO00001, PO/<year>/00001, etc.)
- Allowing customers to rate records (helpdesk, services)
- Giving portal users access to specific records
- Publishing records on the website
- Tracking marketing UTM source/medium/campaign on records

---

## Critical Patterns

### Pattern 1: Mail Thread + Activities

```python
from odoo import fields, models


class ServiceRequest(models.Model):
    _name = 'my.service.request'
    _description = 'Service Request'
    _inherit = ['mail.thread', 'mail.activity.mixin']

    name = fields.Char(required=True, tracking=True)
    user_id = fields.Many2one('res.users', string='Responsible', tracking=True)
    state = fields.Selection(
        [('new', 'New'), ('in_progress', 'In Progress'), ('done', 'Done')],
        default='new',
        tracking=True,
    )
```

List `mail` in the manifest `depends`. Without it the module still loads
when another dependency happens to pull `mail` in first, and fails on a
database where it does not: the registry raises
`TypeError: Model ... inherits from non-existing model 'mail.thread'`
(`odoo/orm/model_classes.py:196`).

The mixins add these fields:

- `mail.thread`: `message_ids`, `message_follower_ids`, `message_partner_ids`,
  `message_is_follower`, `message_needaction`, `message_needaction_counter`,
  `message_has_error`, `message_has_error_counter`, `message_attachment_count`,
  `has_message`.
- `mail.activity.mixin`: `activity_ids`, `activity_state`, `activity_user_id`,
  `activity_type_id`, `activity_type_icon`, `activity_date_deadline`,
  `my_activity_date_deadline`, `activity_summary`,
  `activity_exception_decoration`, `activity_exception_icon`.
  The activity fields come from this mixin, not from `mail.thread`.

Redeclare one of them only to change attributes, and give only those
attributes, for example to restrict a field,
`activity_ids = fields.One2many(groups="hr.group_hr_user")`, or to change a
delete policy, `campaign_id = fields.Many2one(ondelete='set null')`. The ORM
merges every definition of a field in inheritance order, the later attributes
overriding the earlier ones (`odoo/orm/fields.py:427-430`), so an attribute
you restate no longer follows the mixin's definition, and a redefinition with
another field type drops all of the mixin's attributes (`:420`). A full
redefinition with another comodel or inverse field replaces what the mixin's
methods rely on, without an error: `activity_schedule` keeps creating
`mail.activity` records linked by `res_id`
(`mail/models/mail_activity_mixin.py:403`, `:409`), which such an
`activity_ids` does not list.

```xml
<form>
    <sheet>
        <!-- your fields -->
    </sheet>
    <chatter/>
</form>
```

`<chatter/>` is compiled by the `mail` form compiler into the chatter
component: followers, messages, attachments, and activities when the model
inherits `mail.activity.mixin`. After `</sheet>`, the layout puts it beside or
below the sheet depending on the screen width; inside `<sheet>` the compiler
keeps it in the sheet (`mail/static/src/chatter/web/form_compiler.js:71`).
Put it after `</sheet>` unless the form needs the chatter inside the sheet. It
accepts these boolean attributes:

- `open_attachments`: show the attachment box expanded
- `reload_on_post`, `reload_on_attachment`, `reload_on_follower`,
  `reload_on_activity`: reload the form after that event, for fields computed
  from messages, attachments, followers or activities

Removed in 19: the older markup, `<div class="oe_chatter">` containing
`<field name="message_ids" widget="mail_thread"/>` and
`widget="mail_followers"`/`widget="mail_activity"` fields, does not render a
chatter. Those widgets are not registered; the web client logs
`Missing widget` in the browser console
(`web/static/src/views/fields/field.js:140`) and shows the fields as plain
relational fields. Use `<chatter/>`.

Show activities in other views with the activity widgets on `activity_ids`:

```xml
<field name="activity_ids" widget="kanban_activity"/>  <!-- kanban card -->
<field name="activity_ids" widget="list_activity"/>    <!-- list column -->
```

Schedule and close activities from code by activity type XML id:

```python
class ServiceRequest(models.Model):
    _inherit = 'my.service.request'

    def action_submit(self) -> None:
        self.write({'state': 'in_progress'})
        for service_request in self:
            service_request.activity_schedule(
                'mail.mail_activity_data_todo',
                summary=self.env._("Review the request"),
                user_id=service_request.user_id.id,
            )

    def action_close(self) -> None:
        self.write({'state': 'done'})
        self.activity_feedback(
            ['mail.mail_activity_data_todo'],
            feedback=self.env._("Request closed"),
        )
```

- `activity_schedule(act_type_xmlid='', date_deadline=None, summary='', note='', **act_values)`
  creates one `mail.activity` per record. `date_deadline` defaults to today in
  the user's timezone. It expects a `date`; a `datetime` only logs a warning
  (`mail/models/mail_activity_mixin.py:376`). Extra keyword arguments such as
  `user_id` become values of the activity. Without `user_id`, the activity
  type's default user is used; when the type has none, the activity is left
  unassigned.
- `activity_feedback`, `activity_reschedule` and `activity_unlink` take a
  **list** of type XML ids. A bare string is iterated character by character,
  every lookup fails quietly (`base/models/ir_model.py:2314`), and the call
  does nothing without an error (`mail/models/mail_activity_mixin.py:338`).
- By default (`only_automated=True`) these three methods only touch activities
  created by `activity_schedule`, which sets `automated=True`
  (`mail/models/mail_activity_mixin.py:348`). Activities users created by hand
  are skipped without notice; pass `only_automated=False` when the flow must
  also close or move those.
- The context key `mail_activity_automation_skip` makes all of these return
  without doing anything.

### Pattern 2: Reference numbers with `ir.sequence`

```python
from odoo import api, fields, models
from odoo.api import Self, ValuesType


class PurchaseRequest(models.Model):
    _name = 'my.purchase.request'
    _description = 'Purchase Request'

    name = fields.Char(
        string='Reference',
        required=True,
        copy=False,
        readonly=True,
        default=lambda self: self.env._('New'),
    )

    @api.model_create_multi
    def create(self, vals_list: list[ValuesType]) -> Self:
        placeholder = self.env._('New')
        for vals in vals_list:
            if vals.get('name', placeholder) == placeholder:
                vals['name'] = (
                    self.env['ir.sequence'].next_by_code('my.purchase.request')
                    or placeholder
                )
        return super().create(vals_list)
```

```xml
<!-- data/ir_sequence_data.xml -->
<odoo noupdate="1">
    <record id="ir_sequence_my_purchase_request" model="ir.sequence">
        <field name="name">Purchase Request</field>
        <field name="code">my.purchase.request</field>
        <field name="prefix">PR/%(year)s/</field>
        <field name="padding">5</field>
        <field name="company_id" eval="False"/>
    </record>
</odoo>
```

Draw the number in `create()`, not in the field `default`. A form opened for
a new record calls `onchange`, which evaluates every field default
(`web/models/models.py:2040`, `odoo/orm/models.py:1307`); a user who opens a
new form and discards it has consumed a number, with no trace of it. A
default is acceptable only on a model whose records are created in code, never
from a form.

`next_by_code` behavior:

- It picks the sequence with that code for `self.env.company` first, then one
  with no company (`base/models/ir_sequence.py:287`). When the record's company
  can differ from the environment's, for example a user creating a record for
  another allowed company or a cron, the number comes silently from the wrong
  company's sequence. Pass the record's company:
  `self.env['ir.sequence'].with_company(vals.get('company_id'))`; without a
  `company_id` in `vals`, `with_company` keeps the environment's company
  (`odoo/orm/models.py:6022`).
- It returns `False` when no sequence matches. The `or placeholder` fallback
  keeps `create()` working and leaves the record named `New` without an
  error; drop the fallback when a missing sequence must stop the creation
  instead, since `name` is required.
- It checks read access on `ir.sequence` (`base/models/ir_sequence.py:285`),
  which only `base.group_user` has, so a portal or public user creating the
  record gets an `AccessError`. Use `self.env['ir.sequence'].sudo()` when such
  users create the record, for example from a website form; otherwise keep
  the plain call and its access check. Scope that `sudo()` to the one call,
  see `security.md`.
- The default `implementation='standard'` uses a PostgreSQL sequence: fast, and
  numbers drawn in a transaction that rolls back are lost. Use `no_gap` when
  the numbering must have no gaps, as for legal documents: it locks the
  sequence row with `FOR UPDATE NOWAIT` (`base/models/ir_sequence.py:61`) until
  the transaction ends, so a concurrent transaction drawing from the same
  sequence fails with `LockNotAvailable`, which the RPC layer retries
  (`odoo/service/model.py:28`). Use `standard` otherwise.

Prefix and suffix accept `%(year)s`, `%(y)s`, `%(month)s`, `%(day)s`,
`%(doy)s`, `%(woy)s`, `%(weekday)s`, `%(h24)s`, `%(h12)s`, `%(min)s`,
`%(sec)s`, `%(isoyear)s`, `%(isoy)s`, `%(isoweek)s`, plus `range_` and
`current_` variants of each.

`ir.sequence` has no `company_dependent` field: a data file that sets it fails
to load with `ValueError: Invalid field 'company_dependent' on model
'ir.sequence'` (`odoo/orm/models.py:4681`). For one numbering per company,
create one sequence record per company with `company_id` set.

XML ids of the sequence, subtype and record-rule records in this guide follow
the naming conventions in `actions.md`.

`sequence.mixin` exists, but it is defined in `account` and built for
accounting documents: it derives the next number from the format of the
previous record in the same period (`_sequence_field`, `_sequence_date_field`).
Use it only for models that already depend on `account` and need that
behavior; use `ir.sequence` everywhere else.

---

## Decision Tree

```
Need message log / followers?       → _inherit = ['mail.thread']
Need field change log?              → mail.thread + tracking=True on the field
Need activities (calls, tasks)?     → _inherit = ['mail.thread', 'mail.activity.mixin']
Need auto-incrementing reference?   → ir.sequence + next_by_code() in create()
Need customer satisfaction ratings? → _inherit = ['rating.mixin']
Need portal customer access?        → _inherit = ['portal.mixin'] + ACL + ir.rule
Need website published toggle?      → _inherit = ['website.published.mixin']
Need UTM tracking?                  → _inherit = ['utm.mixin']
Need avatar/image on model?         → _inherit = ['avatar.mixin']
```

Each mixin lives in a module that must be in the manifest `depends`:

| Mixin                     | Module    | Adds                                                                 |
| ------------------------- | --------- | -------------------------------------------------------------------- |
| `mail.thread`             | `mail`    | messages, followers, field tracking, incoming email routing          |
| `mail.activity.mixin`     | `mail`    | activities and the activity fields listed in Pattern 1               |
| `rating.mixin`            | `rating`  | `rating.rating` statistics; already inherits `mail.thread`           |
| `portal.mixin`            | `portal`  | `access_url`, `access_token`, `access_warning`, share URLs           |
| `website.published.mixin` | `website` | `is_published`, `website_published`, `can_publish`, `website_url`    |
| `utm.mixin`               | `utm`     | `campaign_id`, `source_id`, `medium_id`                              |
| `avatar.mixin`            | `base`    | `image_1920`… (from `image.mixin`) and computed `avatar_1920`…`_128` |

`avatar.mixin` generates an SVG placeholder from the initial of the field
named by `_avatar_name_field` (default `'name'`) when no image is set.

`utm.mixin` fills its fields in `default_get` from the `odoo_utm_campaign`,
`odoo_utm_source` and `odoo_utm_medium` cookies, set from the `utm_campaign`,
`utm_source` and `utm_medium` URL parameters. Records created outside an
HTTP request, or by users in `sales_team.group_sale_salesman`, get no UTM
values from cookies (`utm/models/utm_mixin.py:30`). To add a tracked
parameter, override `tracking_fields()` on `utm.mixin` itself
(`_inherit = 'utm.mixin'`): the mixin calls
`self.env['utm.mixin'].tracking_fields()` (`utm/models/utm_mixin.py:33`), so an
override on the inheriting model is never called and raises no error.

---

## Code Examples

### Example 1: Rating Mixin

```python
from odoo import fields, models


class ServiceContract(models.Model):
    _name = 'my.service.contract'
    _description = 'Service Contract'
    _inherit = ['rating.mixin']

    name = fields.Char(required=True)
    partner_id = fields.Many2one('res.partner', required=True)
    user_id = fields.Many2one('res.users', string='Account Manager')

    def action_request_rating(self) -> None:
        template = self.env.ref('my_module.mail_template_service_contract_rating')
        for contract in self:
            contract.rating_send_request(
                template,
                lang=contract.partner_id.lang,
                force_send=False,
            )
```

- `rating.mixin` already inherits `mail.thread`; listing both is harmless.
- `rating_send_request(template, lang=False, force_send=True)` is defined on
  `mail.thread` by the `rating` module. It posts the rendered template on the
  record as a note through `message_post_with_source`. `force_send=True` sends
  the email synchronously; `force_send=False` leaves it to the mail queue cron.
- The customer who rates is `_rating_get_partner()`, the record's
  `partner_id` by default. The person being rated is `_rating_get_operator()`,
  the partner of `user_id` by default. Override these two methods when the
  model uses other field names.
- The template builds the rating links with
  `object._rating_get_access_token()`: `/rate/<token>/5`, `/rate/<token>/3`
  and `/rate/<token>/1`. The rating controller accepts only 5 (happy),
  3 (neutral) and 1 (unhappy); 0 means not rated.
- Statistics: `rating_count`, `rating_avg`, `rating_avg_text`,
  `rating_percentage_satisfaction`, `rating_last_value`, and the methods
  `rating_get_grades()` and `rating_get_stats()`.

### Example 2: Portal Mixin (share records with portal users)

```python
from odoo import fields, models


class RepairOrder(models.Model):
    _name = 'my.repair.order'
    _description = 'Repair Order'
    _inherit = ['portal.mixin', 'mail.thread']

    name = fields.Char(required=True)
    partner_id = fields.Many2one('res.partner', required=True, index=True)

    def _compute_access_url(self) -> None:
        for repair_order in self:
            repair_order.access_url = f'/my/repair-orders/{repair_order.id}'
```

The override assigns every record of a model this module defines, so it skips
`super()`: the mixin's version only sets `'#'`
(`portal/models/portal_mixin.py:30`). When extending a model another module
defines, call `super()` so that module's URL logic still runs, as
`res = super()._compute_access_url()` ending with `return res`: a method that
calls `super()` without a `return` triggers pylint-odoo `missing-return`, which
is in the OCA mandatory set.

A portal ACL without a record rule lets portal users read **every** record of
the model: with no rule for the user's groups, `ir.rule` adds no domain
(`base/models/ir_rule.py:153`), and nothing at the call site shows it. Pair
the ACL with a rule that limits them to their own records (rules and ACLs are
covered in `security.md`):

```csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_my_repair_order_portal,my.repair.order portal,model_my_repair_order,base.group_portal,1,0,0,0
```

```xml
<record id="my_repair_order_rule_portal" model="ir.rule">
    <field name="name">Repair order: portal users see their own</field>
    <field name="model_id" ref="model_my_repair_order"/>
    <field name="domain_force">[('partner_id', 'child_of', [user.commercial_partner_id.id])]</field>
    <field name="groups" eval="[Command.link(ref('base.group_portal'))]"/>
</record>
```

The page behind `access_url` is a controller you write. Check access with
`_document_check_access`, which accepts either normal read access or a valid
`access_token`, and returns the record as superuser
(`portal/controllers/portal.py:961`); use that record only to render the page
(`security.md` covers sudo records):

```python
from odoo import http
from odoo.exceptions import AccessError, MissingError
from odoo.http import Response, request

from odoo.addons.portal.controllers.portal import CustomerPortal


class RepairOrderPortal(CustomerPortal):

    @http.route('/my/repair-orders/<int:record_id>', type='http', auth='public', website=True)
    def portal_repair_order(self, record_id: int, access_token: str | None = None, **kw) -> Response:
        try:
            repair_order_sudo = self._document_check_access(
                'my.repair.order', record_id, access_token,
            )
        except (AccessError, MissingError):
            return request.redirect('/my')
        return request.render(
            'my_module.portal_repair_order_page',
            {'repair_order': repair_order_sudo},
        )
```

`get_portal_url()` and `_get_share_url()` build links that carry the
`access_token`; `_portal_ensure_token()` creates the token on first use.

### Example 3: Website Published Mixin

```python
from odoo import fields, models


class EventPage(models.Model):
    _name = 'my.event.page'
    _description = 'Event Page'
    _inherit = ['website.published.mixin']

    name = fields.Char(required=True, translate=True)
    content = fields.Html(translate=True)

    def _compute_website_url(self) -> None:
        for page in self:
            page.website_url = f"/event-pages/{self.env['ir.http']._slug(page)}"
```

As in Example 2, the override assigns every record of a model this module
defines, so it skips `super()`; the mixin's version only sets `'#'`.

- `website.published.mixin` adds `is_published` (stored, indexed),
  `website_published` (related to `is_published`, writable), `can_publish`,
  `website_url` (computed, `'#'` until you override `_compute_website_url`)
  and `website_absolute_url`.
- Creating a published record or writing `is_published` raises `AccessError`
  when `can_publish` is `False` for the user
  (`website/models/mixins.py:242`, `:248`). Override `_compute_can_publish`
  for rules other than write access through the current website.
- Removed in 19: the module-level `slug` function in
  `odoo.addons.http_routing.models.ir_http`; importing it fails with
  `ImportError`. Use `self.env['ir.http']._slug(record)`
  (`http_routing/models/ir_http.py:57`).
- Backend publish button, in the form's button box:
  `<field name="is_published" widget="website_redirect_button"/>`.

### Example 4: `tracking` — Field-Level Change Log

```python
from typing import Any, Literal

from odoo import fields, models


class ServiceOrder(models.Model):
    _name = 'my.service.order'
    _description = 'Service Order'
    _inherit = ['mail.thread']

    state = fields.Selection(
        [('draft', 'Draft'), ('confirmed', 'Confirmed')],
        default='draft',
        tracking=True,
    )
    partner_id = fields.Many2one('res.partner', tracking=10)
    user_id = fields.Many2one('res.users', tracking=True)
    currency_id = fields.Many2one('res.currency', required=True)
    amount_total = fields.Monetary(currency_field='currency_id', tracking=True)

    def _track_subtype(self, initial_values: dict[str, Any]) -> models.Model | Literal[False]:
        self.ensure_one()
        if 'state' in initial_values and self.state == 'confirmed':
            return self.env.ref('my_module.mail_message_subtype_service_order_confirmed')
        return super()._track_subtype(initial_values)
```

```xml
<record id="mail_message_subtype_service_order_confirmed" model="mail.message.subtype">
    <field name="name">Order Confirmed</field>
    <field name="res_model">my.service.order</field>
    <field name="default" eval="True"/>
    <field name="description">Service order confirmed</field>
</record>
```

- `tracking` is accepted only on models that inherit `mail.thread`
  (`mail/models/mail_thread.py:502`) and on abstract models. On any other
  model the registry only logs `Field ...: unknown parameter 'tracking'`
  (`odoo/orm/fields.py:531`) and nothing is tracked.
- An integer is the display order of the field in the tracking message:
  lower values are listed first, and `tracking=True` counts as 100. Here
  `partner_id` (10) is listed before the other fields.
- Supported field types: char, text, integer, float, monetary, date,
  datetime, boolean, selection, many2one, one2many and many2many. A properties
  field is tracked only when the field holding its definition is tracked
  (`mail/models/mail_thread.py:627`). Tracking another type, such as html or
  binary, loads without warning and raises `NotImplementedError` at the end of
  the first transaction that changes it
  (`mail/models/mail_tracking_value.py:172`).
- Every `write()` on the model reads the current value of every tracked field
  of the written records, not only the fields being written
  (`mail/models/mail_thread.py:389`, `_track_prepare`). Track the fields
  followers need to see a change of; each computed, related or x2many tracked
  field adds that read to every write.
- Tracking values are computed in a pre-commit hook, so the message appears
  when the transaction flushes, not right after `write()`. Tests that assert
  tracking messages call `self.flush_tracking()` from
  `odoo.addons.mail.tests.common.MailCase` (test conventions: `testing.md`).
- `_track_subtype` returns a `mail.message.subtype` record or `False`;
  followers subscribed to that subtype are notified of the change.
- Context keys for bulk imports and scripts: `tracking_disable` (no mail
  features at all on create/write), `mail_notrack` (no tracking),
  `mail_create_nolog` (no "created" message), `mail_create_nosubscribe`
  (creator not subscribed).

### Example 5: Sending Messages Programmatically

```python
from markupsafe import Markup

from odoo import models


class ServiceOrder(models.Model):
    _inherit = 'my.service.order'

    def action_confirm(self) -> None:
        self.write({'state': 'confirmed'})
        for order in self:
            order.message_post(
                body=self.env._("Order confirmed by %(user)s.", user=self.env.user.name),
                message_type='comment',
                subtype_xmlid='mail.mt_note',
            )
            order.message_post(
                body=Markup("<p>%s</p>") % self.env._("Your order has been confirmed."),
                message_type='comment',
                subtype_xmlid='mail.mt_comment',
                partner_ids=order.partner_id.ids,
            )
```

- `message_post` takes keyword arguments only and works on a single record;
  call it per record. It returns the new `mail.message` record.
- `subtype_xmlid='mail.mt_note'` logs an internal note: only employees see it
  and only the partners in `partner_ids` are notified.
  `subtype_xmlid='mail.mt_comment'` sends a message to followers subscribed to
  Discussions plus `partner_ids`. Without a subtype, `mail.mt_note` is used.
- `message_type` defaults to `'notification'`, which the chatter shows as a
  system log: no bubble, not editable. Pass `'comment'` when the post stands
  for something a person wrote: it gets a bubble and its author can edit it
  (`mail/static/src/core/common/message_model.js:199`, `:218`). `'email'` means an email received by the mail
  gateway and `'email_outgoing'` a mass mailing: neither sends an email from a
  post. `'user_notification'` raises `ValueError`; use `message_notify()` for
  that.
- A `str` body is HTML-escaped. Pass a `markupsafe.Markup` for HTML and
  interpolate values with `%` so they are escaped. `body_is_html=True` exists
  for RPC callers and logs a warning when an internal user uses it
  (`mail/models/mail_thread.py:2325`).
- Literal `body` and `subject` strings go through `self.env._()`: pylint-odoo
  `translation-required` and `prefer-env-translation` report them, and the
  `translation-*` messages enforce named `%(name)s` placeholders over
  positional ones, `.format()` and f-strings (OCA "Idioms").
- `partner_ids` and `attachment_ids` must be lists of integer ids, not
  recordsets or ORM commands; `attachments` takes `(name, content)` or
  `(name, content, info)` tuples with raw, not base64, content; any other
  shape raises `ValueError` (`mail/models/mail_thread.py:2264-2288`). Passing
  `model`, `res_id` or `subtype` raises `ValueError`.
- `partner_ids` are notified, not subscribed, unless the context has
  `mail_post_autofollow=True`. On a model with `_mail_thread_customer = True`,
  the record's customer is subscribed when listed in `partner_ids`, unless
  the context sets `mail_post_autofollow=False`
  (`mail/models/mail_thread.py:2317`).
- Posting requires write access on the record (`_mail_post_access = 'write'`,
  `mail/models/mail_thread.py:132`). Set `_mail_post_access = 'read'` when users
  who can only read the record must be able to discuss it, as on a support
  ticket; keep `'write'` when posting counts as editing the record.
- To post a `mail.template` or a QWeb view, use
  `message_post_with_source(template_or_view_or_xmlid, render_values=None, message_type='notification', subtype_xmlid=False, ...)`
  (`mail/models/mail_thread.py:2644`). Removed in 19:
  `message_post_with_template` and `message_post_with_view`; calling them
  raises `AttributeError`.
- Followers: `message_subscribe(partner_ids=None, subtype_ids=None)` and
  `message_unsubscribe(partner_ids=None)` (`mail/models/mail_thread.py:4646`);
  the `channel_ids` parameter is removed.

---

## Commands

```bash
# Upgrade module after adding _inherit
./odoo-bin -d mydb -u my_module

# Subtypes available for a model (the shell runs code piped on stdin)
echo "print(env['mail.message.subtype'].search([('res_model', 'in', ['my.service.order', False])]).mapped('name'))" \
  | ./odoo-bin shell -d mydb

# Render a rating request without sending it: force_send=False queues the
# email, and the shell rolls the transaction back on exit
echo "contract = env['my.service.contract'].browse(1); contract.rating_send_request(env.ref('my_module.mail_template_service_contract_rating'), force_send=False); print(contract.message_ids[:1].body)" \
  | ./odoo-bin shell -d mydb
```

---

## Related

- `orm-models.md`: `_inherit` modes, model member order, `create` overrides
- `orm-fields.md`: field types and attributes, `Monetary` and `currency_field`
- `orm-decorators.md`: `@api.depends`, `@api.depends_context`, `@api.model_create_multi`
- `orm-recordsets.md`: `sudo()`, `with_company()`, `with_context()`
- `actions.md`: action methods called from buttons
- `manifest.md`: `depends` for `mail`, `portal`, `rating`, `website`, `utm`
- `performance.md`: batching writes and posts over recordsets
- `testing.md`: testing tracking and messages
- `security.md`: ACLs and record rules for portal access
- `views.md`: placing `<chatter/>` in the form, and form view conventions
