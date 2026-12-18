---
name: odoo-views
description: >
  Guide for writing and inheriting Odoo 19.0 views: form, list, search and
  kanban archs, view inheritance (xpath, position values, priority,
  mode="primary"), field modifiers (invisible, readonly, required,
  column_invisible), widgets, the <chatter/> element, view records and
  their names, QWeb template rules, and the view changes from 17.0 to 19.0.
  Trigger: When writing or editing ir.ui.view records, view XML, xpath or
  field inheritance, list/form/search/kanban archs, field widgets or
  modifiers, or porting 17.0 views to Odoo 19.0.
license: Apache-2.0
metadata:
  author: AlessandroRLM
  version: "1.0"
---

## When to Use

Use this skill when:

- Writing a form, list, search or kanban view for a model
- Extending a view of another module with `inherit_id`, xpath or `position`
- Deriving a second view from an existing one (`mode="primary"`)
- Showing, hiding or locking fields and buttons depending on record values
- Choosing a widget for a field
- Naming a view record or its `name`
- Porting view XML written for 17.0

---

## Critical Patterns

The examples use the models of Example 1 (`my.module.model` with lines and
tags). Facts below cite `addons/base/models/ir_ui_view.py` as `ir_ui_view.py`
and web client files by their path under `addons/web/static/src/`
(`views/kanban/kanban_record.js`, `core/py_js/py_interpreter.js`).

### Pattern 1: View Records

```xml
<record id="my_module_model_view_form" model="ir.ui.view">
    <field name="name">my.module.model.view.form</field>
    <field name="model">my.module.model</field>
    <field name="arch" type="xml">
        <form>
            <sheet>
                <group>
                    <field name="name"/>
                </group>
            </sheet>
        </form>
    </field>
</record>
```

How a view is found and combined:

- `type` comes from the root tag of `arch`: `list`, `form`, `graph`, `pivot`,
  `calendar`, `kanban`, `search` or `qweb` (`ir_ui_view.py:149`; modules add
  more, such as `activity`). An unknown root tag fails to install with
  `Invalid view type` (`ir_ui_view.py:611`).
- An action without a view for a type opens the model's default view of that
  type: the primary view with the lowest `priority` (default `16`), ties broken
  by `name` (`_order`, `ir_ui_view.py:142`; `default_view`, `:695`). Without
  any view of that type, the ORM generates a basic one
  (`_get_default_<type>_view`, `ir_ui_view.py:3036-3043`).
- Extension views are applied in `(priority, id)` order (`ir_ui_view.py:764`).
- Only `calendar`, `graph`, `pivot`, `search`, `list` and `activity` archs are
  checked against a RelaxNG schema in `addons/base/rng/`
  (`tools/view_validation.py:314`). Form and kanban archs, and lists embedded
  in a form field, are checked only by the Python validators, so a misspelled
  attribute there installs silently.
- Field names, button methods, `<label for>` targets and action xml ids are
  checked at install against the model (`ir_ui_view.py:1927-2096`).

Set `<field name="model">` on an extension view to the parent's model. `model`
is a plain `Char` (`ir_ui_view.py:146`); `create()` derives only `type` from
`inherit_id` (`ir_ui_view.py:602-604`), so nothing copies the model, and
extensions are collected only from views whose `model` equals the parent's
(`ir_ui_view.py:757`). Two outcomes:

- `model` omitted: the install check validates the combined arch with
  `view.model` (`ir_ui_view.py:492`), which is empty, and
  `_validate_view` raises `Model not found: False`
  (`ir_ui_view.py:1811-1812`). The install fails and names the cause.
- ❌ `model` naming another model: on create, the check runs in partial
  mode (`ir_ui_view.py:643`). It applies the extension's own specs to its
  parent chain, so an xpath that matches nothing fails the install, and it
  validates the nodes the extension inserts against the model the extension
  names (`ir_ui_view.py:492`, `:912-935`); a `position="replace"` spec flags
  the whole combined arch instead (`:936-939`). When that model has every
  field being validated (for example a model sharing the same mixin), the
  install passes. At runtime the parent collects extensions only
  where `model` equals its own (`ir_ui_view.py:757`), so the extension is
  never applied and nothing reports it.

Removed in 19: `groups_id` on `ir.ui.view`; the field is `group_ids`
(`ir_ui_view.py:175`). It is accepted on base and primary views; an extension
view with `group_ids` raises `Inherited view cannot have 'groups' defined on
the record` (`ir_ui_view.py:545`). Restrict parts of a view with a `groups`
attribute on its elements; `security.md` owns groups.

Naming, a convention with no runtime effect (Odoo 19 coding guidelines, "XML
IDs and naming" and "Inheriting XML"; OCA CONTRIBUTING, "Naming xml_id" and
"Inherited XML"):

- Xml id `<model_name>_view_<view_type>`; the naming table for actions, menus
  and other records is in `actions.md` (Pattern 4), with the id format rules
  OCA's hooks enforce (`xml-redundant-module-name`, `xml-record-missing-id`,
  `xml-duplicate-record-id`, `xml-duplicate-fields`).
- `name` is the xml id with dots instead of underscores:
  `my.module.model.view.form` (Odoo guidelines).
- An extension view reuses the xml id of the view it extends; the module
  prefix keeps both apart (`my_module_extra.my_module_model_view_form`). Its
  `name` ends with `.inherit.<details>`, usually the module name (Odoo
  guidelines). OCA prefers the original id
  even when that id does not follow the naming pattern, so all extensions of
  one view share it.
- A derived primary view gets its own id and no `.inherit` suffix (Odoo
  guidelines). The guidelines' example writes `id="module2.model_view_form"`;
  drop the module prefix, which `xml-redundant-module-name` flags, and give it
  a suffixed id when the module also extends the original view, because both
  records would otherwise have the same id.
- One file per model, `views/<model>_views.xml` (Odoo guidelines). Indentation
  and attribute order of `<record>` and `<field>` follow `actions.md`
  (Pattern 4).

### Pattern 2: Modifiers

`invisible`, `readonly`, `required` and `column_invisible` hold Python
expressions that the web client evaluates; the server only checks them
(`ir_ui_view.py:34,2157`).

```xml
<field name="date_deadline" required="state == 'confirmed'" readonly="state == 'done'"/>
<button name="action_done" type="object" string="Mark as Done" invisible="state != 'confirmed'"/>
<field name="partner_id" invisible="not partner_id and state == 'done'"/>
```

- Names available: the record's fields (a many2one is its id or `False`, an
  x2many a list of ids), `parent` (the record holding an x2many line),
  `context`, `uid`, `allowed_company_ids`, `current_company_id`
  (`model/relational_model/utils.js:343`), plus builtins such as
  `context_today()`.
- An unknown field name fails the install (`ir_ui_view.py:3513`). A field
  that the expression uses but the view does not show is added to the view as
  an invisible field by the server (`_add_missing_fields`,
  `ir_ui_view.py:1532`); a hidden `<field>` only to feed a modifier is not
  needed.
- A field node without the attribute takes `readonly`/`required` from the
  field definition (`views/fields/field.js:255`).
- Removed in 17: `attrs` and `states`. A view that uses them fails to install with `Since 17.0, the
  "attrs" and "states" attributes are no longer used.` (`ir_ui_view.py:497`).

❌ Relying on `readonly` or `invisible` to stop a user from changing a value:
the modifiers are evaluated only in the browser (`ir_ui_view.py:2157`), so
`write()` over RPC, imports and other views still change the field. A
`readonly=True` field attribute is no different: it is a UI default too.
Enforce rules on the server (`@api.constrains`, checks in `write()`, field
`groups`, access rules); `security.md` owns them.

In a list, `invisible` blanks the cell of each record for which it is true;
`column_invisible` removes the whole column. Use `column_invisible` when the
condition does not depend on the row, because it is evaluated once for the
list, with `parent`, `context` and `uid` only
(`views/list/list_renderer.js:1073`); use `invisible` for a per-row condition.

❌ A record field in `column_invisible` (`column_invisible="state == 'done'"`):
the install check only verifies the name exists, then the list has no record
to read it from and fails to render with `Name 'state' is not defined`
(`core/py_js/py_interpreter.js:385`). Use only constants, `parent.*`,
`context` and `uid` there.

### Pattern 3: Form View

Example 2 shows a complete form. Its parts:

- `<header>`: action buttons and the `statusbar` widget on the state field.
- `<sheet>`: the record body. Inside it, a `<div name="button_box">` holds
  smart buttons (the compiler selects it by `name`, `views/form/form_compiler.js:53`,
  and removes its `oe_button_box` class, `:131`), `<widget name="web_ribbon">`
  shows a banner, `<div class="oe_title">` holds the main field in `<h1>`, and
  `<group>`/`<notebook>`/`<page>` lay out the fields.
- `<chatter/>` after `</sheet>`: messages, followers and activities of a model
  inheriting `mail.thread`. Its attributes and the model side are in
  `mixins.md` (Pattern 1). The old `<div class="oe_chatter">` markup is
  flagged by OCA's `xml-deprecated-oe-chatter`.

Buttons:

- `type="object"`: `name` is a method of the model. A missing method fails the
  install, and so does a private one (leading `_` or `@api.private`):
  `... is private and cannot be called from a button` (`ir_ui_view.py:2017,2024`).
  The method stays callable over RPC with any arguments; validate state and
  access in it (`actions.md` Pattern 3, `security.md` Pattern 7).
- `type="action"`: `name="%(xml_id)d"` or the action's xml id; an unknown
  action fails the install.
- `confirm="..."` asks for confirmation before running.

❌ A `Monetary` field without its currency field in the same view: the amount
renders without currency symbol and with default decimals. The widget reads
the currency from the record's loaded fields
(`views/fields/monetary/monetary_field.js:52-75`), and the server does not add it
the way it adds fields used by modifiers. Add the currency field, with
`invisible="1"` in a form or `column_invisible="True"` in a list when it is
not shown.

### Pattern 4: List View

```xml
<list decoration-muted="state == 'done'" default_order="sequence, id" multi_edit="1" sample="1">
    <field name="sequence" widget="handle"/>
    <field name="name"/>
    <field name="partner_id" optional="show"/>
    <field name="amount" sum="Total"/>
    <field name="currency_id" column_invisible="True"/>
</list>
```

| Attribute | Effect |
| --- | --- |
| `editable="top"` / `"bottom"` | Edit rows in place; new rows at the top or bottom. Any other value fails validation. |
| `decoration-<style>` | On `<list>` or a `<field>`: style a row or cell when the expression is true. Styles: `bf`, `it`, `danger`, `info`, `muted`, `primary`, `success`, `warning`. |
| `default_order` | Order of the list, overriding `_order`. |
| `multi_edit="1"` | Edit a field on all selected records at once. |
| `sample="1"` | Show sample data when the list is empty. |
| `create`, `edit`, `delete`, `import`, `export_xlsx`, `duplicate` | `"0"` hides the action. They do not grant or remove rights. |
| `optional="show"` / `"hide"` on a field | The user can toggle the column; the value is the default. |
| `sum="Label"` / `avg="Label"` on a field | Footer total of the selected rows, otherwise of the loaded rows or groups (`views/list/list_renderer.js:692`). |
| `widget="handle"` on an integer | Drag-and-drop reordering on that field. |

Removed in 19 (`addons/base/rng/list_view.rng`; the 17.0 schema was
`tree_view.rng`):

- `<tree>`: the view fails to install; use `<list>`. View modes, xpaths and
  context keys renamed with it; see Pattern 8.
- `colors`, `fonts` and `banner_route` on `<list>`: the schema rejects them;
  use `decoration-*`.

Do not set `string` on `<list>`: the schema keeps it only so old views load
and marks it "deprecated, has no effect anymore" (`list_view.rng:37`) (OCA
CONTRIBUTING, "Views"). OCA's `xml-deprecated-tree-attribute` only matches
`<tree>` elements, which no longer install in 19, so it never fires on 19
code.

### Pattern 5: Search View

```xml
<search>
    <field name="name" filter_domain="['|', ('name', 'ilike', self), ('partner_id', 'ilike', self)]"/>
    <field name="partner_id" operator="child_of"/>
    <filter name="my_records" string="My Records" domain="[('user_id', '=', uid)]"/>
    <separator/>
    <filter name="late" string="Late" domain="[('date_deadline', '&lt;', 'today'), ('state', '!=', 'done')]"/>
    <filter name="date_deadline" string="Deadline" date="date_deadline"/>
    <group>
        <filter name="group_by_state" string="Status" context="{'group_by': 'state'}"/>
    </group>
</search>
```

- `<field>` adds a search-as-you-type entry; `filter_domain` replaces the
  default `ilike` (with `self` as the typed value) and `operator` changes the
  operator.
- `<filter>` requires `name` (schema); actions enable it by default with
  `search_default_<name>` in their context (`actions.md`, Example 4).
  Consecutive filters are OR-ed; a `<separator/>` starts a group that is
  AND-ed with the others.
- `date="<field>"` makes a period filter (month, quarter, year).
- A filter with `context="{'group_by': '<field>'}"` is a group-by option;
  `'group_by': '<field>:month'` groups a date by period.
- New in 19: a date value in a domain can be a relative string, evaluated on
  the server in the user's timezone: `'today'`, `'now'`, offsets such as
  `'today -30d'` or `'today =1d'` (first day of the month)
  (`tools/date_utils.py:116`). `context_today()` expressions still work. Write
  the relative form in filter domains (Convention: `upgrade_code/18.5-00-domain-dynamic-dates.py`
  rewrites the old form into it).

Removed in 19: `expand` and `string` on `<group>`. The schema of a search view
rejects `<group expand="0" string="Group By">`, so the module fails to install
(`addons/base/rng/common.rng`, `group`; 17.0 allowed both). Use a bare
`<group>`.

### Pattern 6: Kanban View

```xml
<kanban default_group_by="state" highlight_color="color" sample="1">
    <field name="currency_id"/>
    <templates>
        <t t-name="menu">
            <field name="color" widget="kanban_color_picker"/>
        </t>
        <t t-name="card">
            <field name="name" class="fw-bold fs-5"/>
            <div t-if="record.amount.raw_value">
                <field name="amount"/>
            </div>
        </t>
    </templates>
</kanban>
```

- `<t t-name="card">` is the card; `<t t-name="menu">` the dropdown menu
  of each card.
- `<field>` inside the templates renders the formatted value or its widget;
  a `<field>` outside `<templates>` only loads the value.
- `highlight_color="<integer field>"` colors each card by that value
  (`views/kanban/kanban_record.js:259`).
- Cards open the record on click unless `can_open="0"`
  (`views/kanban/kanban_arch_parser.js:15`).
- `default_group_by`, `group_create`, `records_draggable` and
  `<progressbar field=... colors=...>` control grouping; `quick_create_view`
  and `on_create` control creation.
- Allowed QWeb directives: `t-name`, `t-out`, `t-esc`, `t-set`, `t-value`,
  `t-if`/`t-elif`/`t-else`, `t-foreach`/`t-as`, `t-key`, `t-att*`, `t-call`,
  `t-debug`, and `t-translation` (allowed in every view type). Any other
  (`t-raw`, OWL directives) fails the install with `Forbidden owl directive
  used in arch` (`ir_ui_view.py:2352-2377`).

❌ Reading `record.<field>.value` or `.raw_value` in a template expression for
a field that has no `<field>` node in the arch: the card's `record` holds only
the fields the arch declares (`views/kanban/kanban_record.js:90`), so the
expression throws a `TypeError` when the kanban renders, not at install.
Declare the field, outside `<templates>` if it is not displayed. A field
shown under `groups` may be absent for users outside the group; guard such a read with
`record.x and record.x.raw_value`.

Renamed in 19 (17.0 `views/kanban/kanban_arch_parser.js:23-24,154`; 19.0
`views/kanban/kanban_arch_parser.js:8-9,154`):

- `kanban-box` → `card`. A view with `t-name="kanban-box"` installs, because
  kanban archs have no schema, and fails when opened with `Missing 'card'
  template.` (`views/kanban/kanban_arch_parser.js:141`).
- `kanban-menu` → `menu`. A `kanban-menu` template is silently not shown
  (`views/kanban/kanban_record.js:197`).
- The card color moved from a `color="..."` attribute inside the card to
  `highlight_color` on `<kanban>`.
- `oe_kanban_global_click` is no longer needed; it is the default
  (`views/kanban/kanban_record.js:248`).

### Pattern 7: View Inheritance

| `mode` | Meaning |
| --- | --- |
| `extension` (default with `inherit_id`, `ir_ui_view.py:569`) | Modifies the parent view in place: every user of the parent sees the change. |
| `primary` | A new view: the parent's combined arch plus this view's changes. The parent is unchanged; open the new view with an action's `view_id`/`views` or `<type>_view_ref` in a context. |

Locate the node to change with a spec element; the first match wins:

- `<xpath expr="..."/>`: the first node matching the XPath
  (`tools/template_inheritance.py:93`). `hasclass('a', 'b')` matches classes.
- `<field name="x"/>`: the first `<field name="x">` in document order,
  at any depth (`template_inheritance.py:98`).
- Any other tag (`<page name="notes"/>`, `<button name="action_done"/>`): the
  first element of that tag whose attributes all match.

A spec that matches nothing fails the install with `Element ... cannot be
located in parent view` (`template_inheritance.py:146,343`).

| `position` | Effect |
| --- | --- |
| `inside` (default) | Append the spec's children inside the node. |
| `after` / `before` | Insert the children as siblings. |
| `attributes` | Set attributes with `<attribute name="...">value</attribute>`; an empty value removes the attribute. `add`/`remove` with `separator` edit a list or an expression. |
| `replace` | Replace the node with the children; a child element whose text is `$0` receives a copy of the original node, to wrap it. `mode="inner"` replaces only its content (`template_inheritance.py:163,214`). |
| `move` | On a child of an `inside`, `after`, `before` or `replace` spec: move an existing node there. The child must be a bare locator, without content. |

❌ A `<field name="x" position="...">` spec when an embedded list or form of an
x2many field also contains a field `x` earlier in the arch: the spec applies to
the first one in document order, even inside the subview
(`template_inheritance.py:98`), so your change lands in the wrong place
without error. Use an xpath with the path,
`//sheet//field[@name='x']` or `//field[@name='line_ids']//field[@name='x']`,
when the name is not unique in the combined arch.

Selectors on text, translated attributes and classes:

- An xpath or spec that selects by a translated attribute (`string`, `help`,
  `placeholder`, `title`, `confirm`, ...) fails the install with `View
  inheritance may not use attribute 'string' as a selector.`
  (`ir_ui_view.py:412,423`).
- ❌ Selecting by text, `//span[text()='Total']` or `contains(text(), ...)`:
  the arch is translated per language (`ir_ui_view.py:162,208`), so the spec
  finds its node in English and fails with `cannot be located` for users of
  another language. Select by `name`, `id` or structure. OCA's
  `xml-xpath-translatable-item` flags it.
- ❌ Selecting by `@class='a'` or `contains(@class, 'a')`: the first breaks when
  any module adds a class to the node, the second also matches `ab`; Odoo logs
  `Error-prone use of @class` (`ir_ui_view.py:416`). Use `hasclass('a')`.

Modifiers in extensions. Use `add` with `separator="or"`/`"and"` when you
extend a condition, because the value of `<attribute name="invisible">` with
text replaces the parent's expression entirely; set the text when you mean to
replace it. The result of `add` is `(<old>) or (<new>)`
(`template_inheritance.py:270,292`).

```xml
<xpath expr="//button[@name='action_done']" position="attributes">
    <attribute name="invisible" add="not reference" separator="or"/>
</xpath>
```

❌ `position="replace"` on a node of a shared view: another module's spec that
targets the node, or something inside it, fails to install with `cannot be
located` when it is applied after yours, and its additions inside the node
disappear silently when it is applied before yours. Extensions apply in
`(priority, id)` order (`ir_ui_view.py:764`), so priority only chooses which
of the two happens. To hide a node, set `invisible="1"` with
`position="attributes"`; to relocate it, use `position="move"`. OCA's
`xml-view-dangerous-replace-low-priority` flags a `replace` in a view with
`priority` below 99 (OCA CONTRIBUTING recommends above 100 and a comment
explaining why the replace is needed); `xml-dangerous-qweb-replace-low-priority`
does the same for `<template>`.

❌ A primary view derived from a model's default view, for the same model and
view type, without a higher `priority`: when both keep priority 16, the default
view becomes whichever `name` sorts first (`ir_ui_view.py:142,695`), and every
action without `view_id` may open your derived view. Give it a priority above
the original's.

`<type>_view_ref` in a context (`form_view_ref`, `list_view_ref`, ...) picks
the view of that type opened from a field or action. In a view of
`my.module.model.line`, this opens the derived form of Example 6 from the
line's many2one:

```xml
<field name="model_id" context="{'form_view_ref': 'my_module.my_module_model_view_form_simple'}"/>
```

❌ A `<type>_view_ref` value without the module (`'my_module_model_view_form_simple'`):
the server logs a warning and opens the default view instead
(`ir_ui_view.py:3013-3027`).

OCA CONTRIBUTING ("Inherited XML"): "A module can extend a view only one
time." No check enforces it. Follow it: one extension per module and parent
view keeps every change of the module to that view in one place and one
priority. Use a second extension only when part of the change needs a
different `priority`, for example to run after another module's extension.

### Pattern 8: Porting Views From 17.0

| 17.0 | 19.0 | Failure when left as is |
| --- | --- | --- |
| `<tree>`, view type `tree` | `<list>`, type `list` (`ir_ui_view.py:149`) | Fails to install. |
| `view_mode` `tree`, xpath `//tree` | `list`, `//list` | Opening the action raises `No default view of type 'tree' could be found!` (`actions.md` Pattern 1); the xpath fails with `cannot be located`. |
| `tree_view_ref` in a context | `list_view_ref` (the key is `<type>_view_ref`, `ir_ui_view.py:3010`) | Silently ignored: the default list opens. |
| `groups_id` on `ir.ui.view` | `group_ids` (`ir_ui_view.py:175`) | Fails to install (`Invalid field`). |
| Search `<group expand="0" string="...">` | `<group>` | Fails to install (schema). |
| `<list colors/fonts/banner_route>` | `decoration-*`; `banner_route` removed | Fails to install (schema). |
| `t-name="kanban-box"` | `t-name="card"` | Kanban fails when opened. |
| `t-name="kanban-menu"` | `t-name="menu"` | Menu silently missing. |
| `color="..."` on a card element | `highlight_color` on `<kanban>` | No card color. |
| `<div class="oe_chatter">` with `mail_*` widgets | `<chatter/>` (`mixins.md` Pattern 1) | No chatter; `Missing widget` in the browser console. |

The upgrade script `odoo/upgrade_code/17.5-01-tree-to-list.py` rewrites the
`tree` renames in a module's XML, JS and Python.

### QWeb Templates in Views

Rules OCA's hooks enforce on QWeb templates (the first is also in OCA
CONTRIBUTING, "QWeb"):

- `xml-deprecated-qweb-directive`: write `t-options="{...}"` or
  `t-options-<key>`, not `t-field-options`/`t-esc-options`/`t-raw-options`. In
  19 those are unknown attributes: QWeb only logs `Unknown directives or
  unused attributes` and ignores them (`ir_qweb.py:1831`).
- `xml-oe-structure-missing-id`: give every element with class
  `oe_structure` an `id` containing `oe_structure`. The website editor saves
  content dropped into such an element as its own inheriting view keyed by
  that id (`addons/html_editor/models/ir_ui_view.py:55,97`); without it, the
  edit is written into the template's arch.
- `xml-duplicate-template-id`: a `<template>` id appears once per module.

### Widgets

`widget="<name>"` picks the component of a field; without it the field type
decides. `options="{...}"` passes widget options.

| Widget | Field types | Notes |
| --- | --- | --- |
| `statusbar` | selection, many2one | In `<header>`; `statusbar_visible="a,b"`, `options="{'clickable': '1'}"`. |
| `many2many_tags` | many2many | `options="{'color_field': 'color'}"`. Default in kanban. |
| `many2one_avatar_user` | many2one to `res.users` | From `mail`. |
| `handle` | integer | Drag-and-drop order in lists. |
| `badge` | selection, many2one, char | |
| `selection_badge`, `radio` | selection, many2one | |
| `priority` | selection | Stars; one per value after the first. |
| `monetary` | monetary, float, integer | Default for Monetary; `options="{'currency_field': ...}"` when the currency is not `currency_id`. |
| `remaining_days` | date, datetime | |
| `boolean_toggle` | boolean | |
| `percentage` | integer, float | |
| `image` | binary | |
| `url`, `email`, `phone` | char | |
| `statinfo` | integer, float, monetary, ... | Value and label of a smart button. |
| `kanban_color_picker` | integer | Kanban `menu` template. |
| `list_activity`, `kanban_activity` | `activity_ids` | From `mail`; see `mixins.md`. |

Many2one options: `no_create`, `no_quick_create`, `no_create_edit`, `no_open`
(`views/fields/many2one/many2one_field.js:76-81`). They change the UI only.

❌ A widget registered by a module that is not in the manifest's `depends`
(for example `many2one_avatar_user` from `mail` in a module that only depends
on `base`): on a
database where that module happens to be installed it works; elsewhere the
web client logs `Missing widget: ... for field of type ...` in the browser
console and renders the field with its default component
(`views/fields/field.js:140`). Install passes in both cases.

---

## Decision Tree

```
New screen for a model?             → form + list + search (+ kanban) views in
                                      views/<model>_views.xml
Change a view of another module?    → extension view: inherit_id + model, no mode
Another layout of an existing view? → mode="primary" + priority above the original
                                      + view_id or <type>_view_ref to open it
Show/hide depending on the record?  → invisible="<expression>"
Hide a list column for all rows?    → column_invisible (parent/context only)
Add to an existing condition?       → <attribute name="invisible" add="..." separator="or"/>
Remove an element of a shared view? → position="attributes" + invisible="1",
                                      not position="replace"
Move an element?                    → <field name="x" position="move"/> inside an
                                      after/before/inside spec
Field name not unique in the arch?  → xpath with its path, not <field position>
Locate by CSS class?                → xpath with hasclass('...')
Data rule (not just UI)?            → required=True on the field, constraint, write()
                                      check or access rule (security.md), not a view
                                      modifier
```

---

## Code Examples

### Example 1: Models Used by the Examples

```python
from typing import Any

from odoo import api, fields, models
from odoo.exceptions import UserError


class MyModel(models.Model):
    _name = 'my.module.model'
    _description = 'My Model'
    _inherit = ['mail.thread', 'mail.activity.mixin']
    _order = 'sequence, id'

    name = fields.Char(required=True, tracking=True)
    sequence = fields.Integer(default=10)
    active = fields.Boolean(default=True)
    state = fields.Selection(
        selection=[('draft', 'Draft'), ('confirmed', 'Confirmed'), ('done', 'Done')],
        default='draft',
        required=True,
        tracking=True,
    )
    priority = fields.Selection(selection=[('0', 'Normal'), ('1', 'Urgent')], default='0')
    color = fields.Integer()
    partner_id = fields.Many2one('res.partner')
    user_id = fields.Many2one('res.users', string='Responsible', default=lambda self: self.env.user)
    company_id = fields.Many2one('res.company', required=True, default=lambda self: self.env.company)
    currency_id = fields.Many2one(related='company_id.currency_id')
    amount = fields.Monetary()
    date_deadline = fields.Date()
    tag_ids = fields.Many2many('my.module.tag')
    line_ids = fields.One2many('my.module.model.line', 'model_id')
    line_count = fields.Integer(compute='_compute_line_count')
    note = fields.Html()

    @api.depends('line_ids')
    def _compute_line_count(self) -> None:
        for record in self:
            record.line_count = len(record.line_ids)

    def action_confirm(self) -> None:
        if any(record.state != 'draft' for record in self):
            raise UserError(self.env._("Only draft records can be confirmed."))
        self.write({'state': 'confirmed'})

    def action_done(self) -> None:
        if any(record.state != 'confirmed' for record in self):
            raise UserError(self.env._("Only confirmed records can be marked as done."))
        self.write({'state': 'done'})

    def action_view_lines(self) -> dict[str, Any]:
        self.ensure_one()
        return {
            'type': 'ir.actions.act_window',
            'name': self.env._("Lines"),
            'res_model': 'my.module.model.line',
            'view_mode': 'list,form',
            'domain': [('model_id', '=', self.id)],
        }


class MyModelLine(models.Model):
    _name = 'my.module.model.line'
    _description = 'My Model Line'
    _order = 'sequence, id'

    model_id = fields.Many2one('my.module.model', required=True, ondelete='cascade')
    sequence = fields.Integer(default=10)
    name = fields.Char(required=True)
    quantity = fields.Float(default=1.0)


class MyTag(models.Model):
    _name = 'my.module.tag'
    _description = 'My Tag'

    name = fields.Char(required=True)
    color = fields.Integer()
```

The module depends on `mail` (chatter, `many2one_avatar_user`, activity
widgets).

### Example 2: Form View

```xml
<record id="my_module_model_view_form" model="ir.ui.view">
    <field name="name">my.module.model.view.form</field>
    <field name="model">my.module.model</field>
    <field name="arch" type="xml">
        <form>
            <header>
                <button name="action_confirm" type="object" string="Confirm"
                        class="btn-primary" invisible="state != 'draft'"/>
                <button name="action_done" type="object" string="Mark as Done"
                        invisible="state != 'confirmed'"/>
                <field name="state" widget="statusbar" statusbar_visible="draft,confirmed,done"/>
            </header>
            <sheet>
                <div class="oe_button_box" name="button_box">
                    <button name="action_view_lines" type="object" class="oe_stat_button" icon="fa-list">
                        <field name="line_count" widget="statinfo" string="Lines"/>
                    </button>
                </div>
                <widget name="web_ribbon" title="Archived" bg_color="text-bg-danger" invisible="active"/>
                <div class="oe_title">
                    <label for="name"/>
                    <h1><field name="name" placeholder="e.g. Spring campaign"/></h1>
                </div>
                <group>
                    <group>
                        <field name="partner_id" readonly="state == 'done'"/>
                        <field name="user_id" widget="many2one_avatar_user"/>
                        <field name="tag_ids" widget="many2many_tags" options="{'color_field': 'color'}"/>
                    </group>
                    <group>
                        <field name="date_deadline" required="state == 'confirmed'"/>
                        <field name="amount"/>
                        <field name="currency_id" invisible="1"/>
                        <field name="company_id" groups="base.group_multi_company"/>
                    </group>
                </group>
                <notebook>
                    <page string="Lines" name="lines">
                        <field name="line_ids" readonly="state == 'done'">
                            <list editable="bottom">
                                <field name="sequence" widget="handle" column_invisible="parent.state == 'done'"/>
                                <field name="name"/>
                                <field name="quantity"/>
                            </list>
                        </field>
                    </page>
                    <page string="Notes" name="notes">
                        <field name="note"/>
                    </page>
                </notebook>
            </sheet>
            <chatter/>
        </form>
    </field>
</record>
```

`active` is not in the form; the server adds it for the ribbon's modifier. `name="lines"`/`name="notes"` on pages give other
modules a stable locator.

### Example 3: List and Search Views

```xml
<record id="my_module_model_view_list" model="ir.ui.view">
    <field name="name">my.module.model.view.list</field>
    <field name="model">my.module.model</field>
    <field name="arch" type="xml">
        <list decoration-muted="state == 'done'" decoration-bf="priority == '1'"
              default_order="sequence, id" multi_edit="1" sample="1">
            <field name="sequence" widget="handle"/>
            <field name="name"/>
            <field name="partner_id" optional="show"/>
            <field name="user_id" widget="many2one_avatar_user" optional="show"/>
            <field name="date_deadline" widget="remaining_days" invisible="state == 'done'" optional="show"/>
            <field name="amount" sum="Total"/>
            <field name="currency_id" column_invisible="True"/>
            <field name="company_id" groups="base.group_multi_company" optional="hide"/>
            <field name="activity_ids" widget="list_activity" optional="show"/>
            <field name="state" widget="badge"
                   decoration-info="state == 'confirmed'" decoration-success="state == 'done'"/>
        </list>
    </field>
</record>

<record id="my_module_model_view_search" model="ir.ui.view">
    <field name="name">my.module.model.view.search</field>
    <field name="model">my.module.model</field>
    <field name="arch" type="xml">
        <search>
            <field name="name" filter_domain="['|', ('name', 'ilike', self), ('partner_id', 'ilike', self)]"/>
            <field name="partner_id" operator="child_of"/>
            <field name="tag_ids"/>
            <filter name="my_records" string="My Records" domain="[('user_id', '=', uid)]"/>
            <separator/>
            <filter name="draft" string="Draft" domain="[('state', '=', 'draft')]"/>
            <filter name="confirmed" string="Confirmed" domain="[('state', '=', 'confirmed')]"/>
            <separator/>
            <filter name="late" string="Late" domain="[('date_deadline', '&lt;', 'today'), ('state', '!=', 'done')]"/>
            <filter name="date_deadline" string="Deadline" date="date_deadline"/>
            <separator/>
            <filter name="inactive" string="Archived" domain="[('active', '=', False)]"/>
            <group>
                <filter name="group_by_state" string="Status" context="{'group_by': 'state'}"/>
                <filter name="group_by_user" string="Responsible" context="{'group_by': 'user_id'}"/>
                <filter name="group_by_deadline" string="Deadline" context="{'group_by': 'date_deadline:month'}"/>
            </group>
        </search>
    </field>
</record>
```

"Draft" and "Confirmed" are OR-ed; each separated block is AND-ed with the
others.

### Example 4: Kanban View

```xml
<record id="my_module_model_view_kanban" model="ir.ui.view">
    <field name="name">my.module.model.view.kanban</field>
    <field name="model">my.module.model</field>
    <field name="arch" type="xml">
        <kanban default_group_by="state" highlight_color="color" sample="1">
            <field name="currency_id"/>
            <templates>
                <t t-name="menu">
                    <a t-if="widget.editable" role="menuitem" type="open" class="dropdown-item">Edit</a>
                    <a t-if="widget.deletable" role="menuitem" type="delete" class="dropdown-item">Delete</a>
                    <field name="color" widget="kanban_color_picker"/>
                </t>
                <t t-name="card">
                    <field name="name" class="fw-bold fs-5"/>
                    <field name="partner_id"/>
                    <field name="tag_ids" widget="many2many_tags" options="{'color_field': 'color'}"/>
                    <div t-if="record.amount.raw_value">
                        <field name="amount"/>
                    </div>
                    <footer>
                        <field name="priority" widget="priority"/>
                        <field name="activity_ids" widget="kanban_activity"/>
                        <field name="user_id" widget="many2one_avatar_user" class="ms-auto"/>
                    </footer>
                </t>
            </templates>
        </kanban>
    </field>
</record>
```

`amount` is read in `t-if` and declared in the card; `currency_id` is only
loaded, for the monetary display.

### Example 5: Extending a View From Another Module

`my_module_extra` adds a Char field `reference` to `my.module.model`, shows it
after the partner, blocks "Mark as Done" until it is set, moves the deadline
under the responsible user and hides the notes page.

```xml
<record id="my_module_model_view_form" model="ir.ui.view">
    <field name="name">my.module.model.view.form.inherit.my_module_extra</field>
    <field name="model">my.module.model</field>
    <field name="inherit_id" ref="my_module.my_module_model_view_form"/>
    <field name="arch" type="xml">
        <field name="partner_id" position="after">
            <field name="reference"/>
        </field>
        <xpath expr="//header/button[@name='action_done']" position="attributes">
            <attribute name="invisible" add="not reference" separator="or"/>
        </xpath>
        <field name="user_id" position="after">
            <field name="date_deadline" position="move"/>
        </field>
        <page name="notes" position="attributes">
            <attribute name="invisible">1</attribute>
        </page>
    </field>
</record>
```

The combined button reads `invisible="(state != 'confirmed') or (not
reference)"`. `partner_id` and `user_id` appear once in the form, so the
`<field>` locator is safe here.

### Example 6: Derived Primary View

```xml
<record id="my_module_model_view_form_simple" model="ir.ui.view">
    <field name="name">my.module.model.view.form.simple</field>
    <field name="model">my.module.model</field>
    <field name="inherit_id" ref="my_module_model_view_form"/>
    <field name="mode">primary</field>
    <field name="priority">32</field>
    <field name="arch" type="xml">
        <xpath expr="//form" position="attributes">
            <attribute name="create">0</attribute>
        </xpath>
        <xpath expr="//notebook" position="attributes">
            <attribute name="invisible">1</attribute>
        </xpath>
    </field>
</record>
```

The view also receives every extension of `my_module_model_view_form`,
including Example 5's: they are applied to the parent before this view's
changes (`ir_ui_view.py:976-1046`). Open it with
`form_view_ref` as in Pattern 7 or with an action's `view_id`.

---

## Commands

```bash
# Load new or changed views
./odoo-bin -d mydb -u my_module --stop-after-init

# Read view archs from the XML files instead of the database while developing
./odoo-bin -d mydb --dev=xml

# Print the combined arch the web client receives (the shell runs code piped on stdin)
echo "print(env['my.module.model'].get_views([(False, 'form')])['views']['form']['arch'])" | ./odoo-bin shell -d mydb
```

---

## Related

- `actions.md`: xml id naming table and XML format (Pattern 4), window actions
  and `view_mode` (Pattern 1), `search_default_*` in action contexts
  (Example 4)
- `mixins.md`: `<chatter/>` attributes, the `mail.thread` side and activity
  widgets (Pattern 1)
- `orm-fields.md`: field types behind each widget, `readonly`/`required` on
  the field
- `security.md`: groups (Pattern 2), field `groups` (Pattern 4), public button
  methods (Pattern 7)
- `manifest.md`: listing view files in `data` and their load order (Example 4)
