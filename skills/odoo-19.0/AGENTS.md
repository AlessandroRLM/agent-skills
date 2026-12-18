# Odoo 19.0 — Coding Guidelines for Agents

Read this file before you write or change an Odoo 19 module. It holds the
rules that cut across topics. Each topic guide in `skills/` owns its subject;
where one does, this file states the cross-cutting rule and points to the
guide section instead of repeating it.

Rules that a linter enforces are not restated here: run the linters (see
Lint) and fix what they report. Their messages name the fix.

Markers: ❌ marks a trap, code that works in the usual case and fails
silently or late under the condition stated next to it. Rules without a
marker are trade-offs ("use X when Y") or conventions, and name their source:
OCA CONTRIBUTING ("OCA"), the Odoo 19 coding guidelines ("Odoo guidelines"),
or this skill's own choice. OCA is the coding-style reference: an OCA rule
without a version note applies to 19 and wins over the Odoo guidelines. It
yields only where the Odoo 19 source or OCA's own 19.0 tooling contradicts it,
and the rule then says so. The Odoo guidelines fill in where OCA is silent.

Core code shows how the framework behaves; it is not proof that a pattern is
good. Justify a choice by how it works, not by who else writes it.

---

## Topic Guides

Load the guide before you write code in its area. A task that spans areas
loads every guide it touches.

| Task | Guide |
| --- | --- |
| `__manifest__.py`, dependencies, data file order, assets, hooks, module name and file names | `skills/manifest.md` |
| Model classes, `_name`/`_inherit`/`_order`, SQL constraints and indexes, model member order, class and method names | `skills/orm-models.md` |
| Field types and options, `Command`, field and variable names | `skills/orm-fields.md` |
| `@api.depends`, `constrains`, `onchange`, `ondelete`, `model_create_multi`, `private` | `skills/orm-decorators.md` |
| Domains, search/create/write/unlink, recordset methods, `env`, context, raw SQL API | `skills/orm-recordsets.md` |
| Window, server, URL and client actions, crons, menus, XML ids and data files | `skills/actions.md` |
| Form, list, search and kanban views, inheritance, modifiers, QWeb rules | `skills/views.md` |
| Access rights, groups, record rules, `sudo`, public methods, SQL injection, HTML escaping, transactions | `skills/security.md` |
| Prefetch, N+1, batching, `_read_group`, indexes, stored computes, raw SQL cost | `skills/performance.md` |
| `mail.thread`, activities, `ir.sequence`, portal, rating, website and UTM mixins | `skills/mixins.md` |
| Python tests, tags, lowest-permission tests, determinism, tours, Hoot | `skills/testing.md` |

Common combinations:

- New model: `orm-models` + `orm-fields` + `orm-decorators` + `security` +
  `views` + `actions` + `testing`.
- Change to an existing model: `orm-models` (Pattern 4) + the guides of what
  the change touches.
- Code that loops over records or writes SQL: `orm-recordsets` +
  `performance` + `security` (Patterns 8 and 13).

---

## Lint

### How to run

In a repository with `.pre-commit-config.yaml`, run the hooks on the files
you changed, and on every file of a module you created:

```bash
pre-commit run --files path/to/changed_file.py path/to/other_file.xml
pre-commit run --all-files
```

Without pre-commit, run the tools OCA's configuration runs, from the
repository root (`pip install pylint-odoo ruff`):

```bash
pylint --rcfile=.pylintrc-mandatory my_module            # blocking findings
pylint --rcfile=.pylintrc --exit-zero my_module          # also optional ones
ruff check my_module
ruff format --check my_module
```

The rcfiles and `.ruff.toml` come from OCA's `oca-addons-repo-template`;
copy them into a repository that has none. The same template runs
`oca-checks-odoo-module` (XML, CSV and manifest checks), prettier for XML and
JS, and eslint.

In a repository that is not an OCA repository, three messages of the copied
`.pylintrc-mandatory` check OCA-repository metadata:
`manifest-required-author` fails every module whose manifest author does not
include "Odoo Community Association (OCA)" (set by
`manifest-required-authors`), `missing-readme` fails a module without a
`README.rst`, `README.md` or `README.txt`, and `license-allowed` fails a
manifest license outside the `license-allowed` list (`AGPL-3`, `GPL-2`, `GPL-2 or any later version`, `GPL-3`,
`GPL-3 or any later version`, `LGPL-3`; an exact string match). Remove them from the `enable=` list of the copy, or set
`manifest-required-authors` and `license-allowed` to the repository's own
author and licenses. Do not add OCA as author or OCA README boilerplate to
satisfy them.

### Policy

- Findings of `.pylintrc-mandatory` (with the carve-out above), ruff and the
  OCA hooks block: leave none in the files you hand over. Findings that only `.pylintrc` reports are
  advisory: fix those on the lines you change.
- When a file you change already has findings: in a module the repository
  owns, fix them in a separate commit before your change, so the change's
  diff only shows the change. In code the repository does not own (core, OCA
  or vendor modules), leave them: the Odoo guidelines keep diffs to existing
  files minimal on stable branches, and a cleanup conflicts with every
  upstream update. (Trade-off; this skill.)
- Disable a check only on the line it fires on, with a comment that says why
  the code is correct: `# pylint: disable-next=<symbol>` or
  `# pylint: disable=<symbol>` for pylint, `# noqa: <code>` for ruff.
- In XML, `<!-- oca-hooks:disable=<check> -->` disables the check for the
  whole file, wherever the comment sits (odoo-pre-commit-hooks README). Put
  the record that needs it in a file of its own rather than lose the check
  for the rest.
- Quote style is what the repository's formatter writes; OCA's `ruff format`
  writes double quotes. The examples in this skill use single quotes for
  identifiers and double quotes for text shown to users.

---

## Python

Odoo 19 runs on Python 3.10 to 3.14 (`odoo/release.py:39-40`). ❌ Syntax
added after 3.10 passes on a 3.12 development machine and raises
`SyntaxError` when a 3.10 server imports the module, so the module does not
load: no `type` alias statements and no `def f[T](...)` generics. OCA's ruff
config targets `py310` and reports both. Name a repeated type with
`Pair: TypeAlias = tuple[str, str]` (`from typing import TypeAlias`).

### Readability

Conventions shared by OCA ("Idioms") and the Odoo guidelines ("Idiomatics of
Programming"):

- Write for the reviewer: readability over conciseness. A plain five-line
  block is better than a dense one-liner.
- Comment why, not what: a non-obvious decision, a framework behaviour the
  code depends on, a workaround. When the code needs a comment to say what it
  does, rename or restructure it instead; many comments signal code to
  refactor.
- Split a method that is long or deeply indented, or that has more than one
  responsibility. Ruff's `C901` (complexity above 16 in OCA's config) catches
  only the extreme cases.
- Extract a step into its own method when a submodule is likely to override
  that step (a domain, a filter, a value), so the override does not copy the
  whole method (Odoo guidelines, "Think extendable"). Do not split
  single-use logic that nobody overrides: it spreads one decision across the
  file. (Trade-off; this skill.)
- On recordsets, use `filtered`, `mapped`, `sorted` and `grouped` when they
  express the operation; `skills/orm-recordsets.md` Pattern 7 says which one
  to choose and when a `search()` is better.
- Identifiers, comments, docstrings and log messages are in English (OCA).
  Text shown to users is in English in the code and translated (see
  Translations).

### Naming

The guides own the naming rules; follow them there:

| What | Where |
| --- | --- |
| Model names, class names, method prefixes (`_compute_`, `_check_`, `action_`), model variables | `skills/orm-models.md` Patterns 2 and 5 |
| Field names (`_id`/`_ids`), recordset and id variables | `skills/orm-fields.md` Pattern 5 |
| XML ids of actions, menus, views, rules, crons | `skills/actions.md` Pattern 4 |
| Group XML ids `<model_name>_group_<name>` | `skills/security.md` Pattern 2 |
| Module name, directories and file names | `skills/manifest.md` Pattern 4 |

Context keys your module introduces carry the module name as a prefix
(`my_module_skip_sync`), so they cannot collide with another module's key
(Odoo guidelines, "Propagate the context"). Context keys reach every call
made with the new records; the `default_<field>` trap is in
`skills/orm-recordsets.md` Pattern 8 (`with_context()`).

### Types and docstrings

- Annotate every function signature, private helpers included (this skill's
  convention; no linter in the OCA configs checks it). `odoo.api` exports the
  ORM aliases `Self`, `ValuesType`, `DomainType`, `ContextType` and `IdType`
  (`odoo/api/__init__.py:21`).
- A docstring states purpose and contract (what the method returns or
  changes), not a summary of the body (OCA "Idioms"). Write one when the name
  and signature do not show the purpose; a precisely named single-use private
  method needs none.

### Imports

Ruff (`I`, with OCA's `odoo` and `odoo-addons` sections) enforces the order,
and pylint-odoo `odoo-addons-relative-import` the relative form inside a
module. What they cannot check:

- Import `Command` and `Domain` from `odoo.fields`, as the guides do. `from
  odoo import Command` also works (`odoo/init.py:43`); keep one form per
  module.
- Import from `odoo.addons.<module>` only for a module listed in `depends`,
  and only for helpers; to change another module's model, inherit it with
  `_inherit` instead of importing its class (Odoo guidelines: "rarely, and
  only if necessary").
- Import third-party libraries at the top of the file; see External
  Dependencies for the `try`/`except ImportError` guard.

### Logging

Create the logger once per file, `_logger = logging.getLogger(__name__)`,
and pass values as arguments: `_logger.info("Synced %s tasks", count)`. The
message is formatted only when the level is enabled. Log messages are not
translated: they are for administrators. (Convention; this skill's choice.)

### Exceptions

- Raise `UserError` (`odoo.exceptions`) for a condition the user can fix,
  `ValidationError` from `@api.constrains`, `AccessError` for a missing
  permission, `RedirectWarning` to offer an action. The web client shows these
  in a dialog with the message only, plus the action button for
  `RedirectWarning`
  (`addons/web/static/src/core/errors/error_dialogs.js:230-237`); any other
  exception shows as a server error with a traceback.
- Catch the specific exception, in the smallest block, and chain it when you
  re-raise (`raise UserError(...) from error`). Around ORM or database calls,
  a `try` without a savepoint is a trap: `skills/security.md` Pattern 13.
- When an exception is deliberately ignored, log it with `exc_info=True` and
  say in the message why it is safe (OCA "Exceptions"; pylint-odoo
  `except-pass` flags a bare `pass`).

```python
import logging

import requests

from odoo import models
from odoo.exceptions import UserError

_logger = logging.getLogger(__name__)

TIMEOUT_SECONDS = 10


class MyTask(models.Model):
    _inherit = 'my.task'

    def action_fetch_remote_status(self) -> None:
        # The endpoint comes from configuration, not from a field: a URL stored
        # on the record would let any user who can write it make the server
        # request an address of their choice.
        base_url = self.env['ir.config_parameter'].sudo().get_param('my_module.remote_url')
        if not base_url:
            raise UserError(self.env._("The task service URL is not configured."))
        for task in self:
            try:
                response = requests.get(
                    base_url, params={'task': task.id}, timeout=TIMEOUT_SECONDS
                )
                response.raise_for_status()
            except requests.RequestException as error:
                _logger.warning("Fetching task %s failed: %s", task.id, error)
                raise UserError(
                    self.env._(
                        "The task service did not answer for %(task)s.",
                        task=task.display_name,
                    )
                ) from error
            task.remote_status = response.json().get('status')
```

### Translations

pylint-odoo enforces how to call the translation function (`self.env._`,
named placeholders, no formatting before the call); see
`skills/orm-recordsets.md` Pattern 8 (`self.env._`). What to translate:

- Translate text shown to users that the Python code writes: exception
  messages, notification and wizard texts, labels returned by a
  `_selection_<field>` method, action names built in Python.
- Field `string` and `help`, static selection labels and view XML are
  exported from the model and view records
  (`odoo/tools/translate.py:1240-1252`) and need no `_()` (pylint-odoo
  `translation-field`).
- Record values (product names, descriptions) are translated with
  `translate=True` on the field, not with `_()` (Odoo guidelines, "Use
  translation method correctly").
- Mixing translated text into HTML: `skills/security.md` Pattern 10.

Strings defined at import time:

- ❌ A module-level constant translated with `_()` from `odoo` is translated
  once, at import, when no environment exists: the lookup finds no language,
  logs `no translation language detected, skipping translation` at server
  start and returns the English source (`odoo/tools/translate.py:564`,
  `:574-578`), so the constant stays English for every user.
- Declare such a string with `_lt = LazyTranslate(__name__)` and translate it
  where it is used with `self.env._(CONSTANT)`, which translates a lazy string
  into the environment's language (`odoo/orm/environments.py:334-337`).
  Prefer an inline `self.env._("...")` when the text is used in one place.
- ❌ Name the `LazyTranslate` instance `_lt`: the term export extracts calls
  to `_` and `_lt` only (`odoo/tools/translate.py:1494`), so strings passed
  to an instance with another name never reach the `.pot` file and are never
  translated.
- pylint-odoo `prefer-env-translation` also fires on `_lt(...)`
  (`pylint_odoo/misc.py:42` lists `_` and `_lt`), where `self.env` does not
  exist. That finding is a false positive: disable it on that line.

```python
from odoo import models
from odoo.exceptions import UserError
from odoo.tools.translate import LazyTranslate

_lt = LazyTranslate(__name__)

# No environment exists at import time; self.env._ translates it when raised.
# pylint: disable-next=prefer-env-translation
MISSING_DEADLINE = _lt("Set a deadline on the task first.")


class MyTask(models.Model):
    _inherit = 'my.task'

    def _check_deadline(self) -> None:
        if any(not task.date_deadline for task in self):
            raise UserError(self.env._(MISSING_DEADLINE))
```

### Records and ids

❌ A database id written as a literal (`browse(7)`, `('company_id', '=', 1)`)
works on the database it was copied from. Ids come from each table's
sequence in install order, so on another database the same number is another
record or none, and the code reads or writes the wrong data without an
error. Reference records by XML id: `self.env.ref('my_module.xml_id')` in
Python (`odoo/orm/environments.py:158`), `ref="my_module.xml_id"` or
`eval="ref(...)"` in XML. Pass `raise_if_not_found=False` when the record may
have been deleted and handle the `None`.

---

## Transactions and SQL

`skills/security.md` owns correctness, `skills/orm-recordsets.md` Pattern 9
the API, `skills/performance.md` the cost. The cross-cutting rules:

- Use the ORM. Raw SQL skips access rights, record rules, field groups,
  translations and the cache; write it only when the ORM cannot express the
  query or a measured bottleneck needs it (`skills/security.md` Pattern 8).
- When you write SQL, build it with the `SQL` wrapper and flush and
  invalidate around it (`skills/security.md` Pattern 8,
  `skills/orm-recordsets.md` Pattern 9).
- The framework commits the request or cron transaction. Commits, savepoints,
  separate cursors and `postcommit` hooks: `skills/security.md` Pattern 13;
  cron batches with `_commit_progress`: `skills/actions.md` Example 2.

---

## Security

The model for every module: every concrete model has access lines, every
public method is an API, every `sudo()` is scoped. Each rule and its traps
live in `skills/security.md`:

| Writing | Pattern |
| --- | --- |
| A new model or wizard (access lines; a model without one is unusable for non-superusers) | 1 |
| A groups file | 2 |
| Record rules, multi-company | 3 |
| `groups=` on a field | 4 |
| Checking access in Python (`check_access`, `has_access`) | 5 |
| `sudo()`, `with_user()` | 6 |
| A method without a leading `_` (buttons and RPC can call it with any ids) | 7 |
| SQL | 8 |
| A domain that comes from the client | 9 |
| HTML built in Python, `t-out`/`t-raw` | 10 |
| Evaluating stored text (`safe_eval`, `literal_eval`) | 11 |
| `getattr` with a name from the caller | 12 |

---

## XML and Data Files

The OCA hooks and prettier enforce record ids, `<odoo>` roots, duplicates,
files missing from the manifest and indentation. The rest:

- XML ids, data file conventions and `noupdate`: `skills/actions.md`
  Pattern 4.
- Order of the manifest's `data` list, and why a wrong order passes on your
  database: `skills/manifest.md` Example 4.
- Views, modifiers, inheritance and QWeb: `skills/views.md`.
- Access CSV and groups XML: `skills/security.md` Patterns 1 and 2.

---

## JavaScript and OWL

Odoo 19 ships OWL 2.8 (`addons/web/static/lib/owl/owl.js:5869`). The bundles
a file goes into are in `skills/manifest.md` Pattern 2; client actions in
`skills/actions.md` Example 3; Hoot tests and tours in `skills/testing.md`.

- Files under `static/src` and `static/tests` are ES modules without an
  `@odoo-module` comment (`odoo/tools/js_transpiler.py:726-727`). Import OWL from
  `@odoo/owl` and Odoo code by its alias, `@<addon>/<path under static/src>`
  (`@web/core/registry`).
- One component per file, with its template and SCSS next to it (Odoo
  guidelines, "File naming"). Name the template `<module>.<ComponentName>`
  and set it as `static template` (this skill's convention).
- Declare `static props`. OWL validates them only in debug mode and in tests
  (`addons/web/static/src/env.js:248`), so a wrong prop passes in production
  and fails in the test run.
- ❌ In a component, get services with `useService()` in `setup()`, not from
  `this.env.services`. `useService` wraps the asynchronous methods of
  services such as `orm` so that a result arriving after the component is
  destroyed never resolves (`addons/web/static/src/core/utils/hooks.js:116-131`).
  Through `this.env.services`, the code after `await` still runs once the user
  has left the view. The rule is scoped to components: `useService` starts
  with `useComponent()` (`hooks.js:143`), which reads the component being set
  up (`owl.js:2399-2401`); outside `setup()` there is none and it throws, as
  do the hooks built on `getCurrent()` (`owl.js:2393-2397`). Code that has no component (a
  service, a store, a patch of a non-component class) cannot call hooks and has
  no component lifecycle to protect, so it reads `env.services`.
- ❌ A listener added by hand in `onMounted` keeps firing after the component
  is destroyed unless `onWillUnmount` removes it. Use
  `useExternalListener(target, event, handler)` from `@odoo/owl`, which
  removes it on unmount (`owl.js:6304-6309`), `useBus` for buses, or return a
  cleanup function from `useEffect`.
- Translate with `_t` from `@web/core/l10n/translation`. The term export reads
  `_t` calls only in `static/src` (`odoo/tools/translate.py:1495-1500`).
- Change an existing component or class with
  `patch(Target.prototype, { method() { return super.method(...arguments); } })`
  from `@web/core/utils/patch`. Return what `super` returns: a method that
  returns a value or a promise (an `async` method, a `Promise` the caller
  awaits) would otherwise give its callers `undefined`.
- Website and portal behaviour: subclass `Interaction` from
  `@web/public/interaction` (`addons/web/static/src/public/interaction.js:19`)
  and register it in
  `registry.category("public.interactions")`. An interaction integrates with
  the env and services, has a specified lifecycle, and is destroyed when the
  website editor switches to edit mode, so it must clean up after itself
  (`addons/web/static/src/public/interaction.js:7-17`).
- Prefix CSS classes with `o_<module>` and avoid id selectors (Odoo
  guidelines, "CSS and SCSS"; OCA "CSS").
- OCA's eslint config parses a file as an ES module only when it is named
  `*.esm.js` or `*test.js`; any other file with `import` fails to parse. In a
  repository that uses that config, name JS files `<name>.esm.js`.

```js
import { Component, onWillStart, useState } from "@odoo/owl";
import { _t } from "@web/core/l10n/translation";
import { registry } from "@web/core/registry";
import { useService } from "@web/core/utils/hooks";
import { standardActionServiceProps } from "@web/webclient/actions/action_service";

export class DraftTasks extends Component {
    static template = "my_module.DraftTasks";
    static props = { ...standardActionServiceProps };

    setup() {
        this.orm = useService("orm");
        this.state = useState({ tasks: [] });
        this.title = _t("Draft tasks");
        onWillStart(async () => {
            this.state.tasks = await this.orm.searchRead(
                "my.task",
                [["state", "=", "draft"]],
                ["name"]
            );
        });
    }
}

registry.category("actions").add("my_module.DraftTasks", DraftTasks);
```

```xml
<templates xml:space="preserve">
    <t t-name="my_module.DraftTasks">
        <div class="o_my_module_draft_tasks">
            <h2 t-out="title"/>
            <ul>
                <li t-foreach="state.tasks" t-as="task" t-key="task.id" t-out="task.name"/>
            </ul>
        </div>
    </t>
</templates>
```

---

## External Dependencies

`skills/manifest.md` Example 3 owns the details. The cross-cutting rules:

- Declare every Python package and binary in the manifest's
  `external_dependencies`: install fails with the missing name instead of the
  module failing at import.
- Do not pin exact versions; add a lower bound only for a feature you use, an
  upper bound only for a known incompatibility (OCA "External
  dependencies").
- Import the library at the top of the file. OCA's
  `try: import ... except ImportError` guard is outdated for 19: the
  manifest check runs before install, and an uninstalled module's Python is
  not imported. Keep the guard only for an optional feature, when the module
  must load without the library.
- HTTP calls carry a `timeout` (pylint-odoo `external-request-timeout`), and
  their tests mock them (`skills/testing.md` Pattern 5).

Install hooks, their `env` signature, and the fact that they run on install
only, never on upgrade: `skills/manifest.md` Pattern 3. Data changes on
upgrade go in migration scripts (`skills/manifest.md` Example 1).

---

## Testing

`skills/testing.md` owns how to write and run tests. The discipline:

- A bug fix ships with a test that fails without the fix (OCA "Tests"). Run
  it before the fix and see it fail for the reason of the bug.
- New behaviour gets a test of each rule it adds, through the public
  methods a user or another module calls.
- Run the action under test as the least-privileged user expected to run it
  (`skills/testing.md` Pattern 4).
- No dependency on the run date, the network or demo data
  (`skills/testing.md` Pattern 5).
- Test files are named `test_*.py` and imported from `tests/__init__.py`, or
  they never run (`skills/testing.md` Example 1).

---

## Module Layout

Directories and file names are in `skills/manifest.md` Pattern 4. The
layout in short:

```
my_module/
├── __init__.py
├── __manifest__.py
├── hooks.py              # install/uninstall hooks, only when needed
├── controllers/          # HTTP routes
├── data/                 # data loaded on install and upgrade
├── demo/                 # records loaded only with demo data
├── i18n/                 # .pot and .po files
├── migrations/           # <version>/pre-*.py, post-*.py, end-*.py upgrade scripts
├── models/               # one file per model, created or inherited
├── reports/              # report actions, templates, SQL-view models
├── security/             # ir.model.access.csv, groups, record rules
├── static/
│   ├── description/      # icon.png, the module icon
│   ├── src/              # JS, XML templates and SCSS, one folder per component
│   └── tests/            # Hoot tests and tours
├── tests/                # Python tests
├── views/                # views, menus, templates
└── wizards/              # TransientModel classes and their views
```

Directory and file names follow OCA; core writes `wizard/` and `report/`.
File names are in [manifest.md](skills/manifest.md). A `TransientModel` in
`models/` is flagged by pylint-odoo `no-wizard-in-models`.

---

## Porting a 17.0 Module

Run Odoo's rewrite scripts on the module first, then review the diff:

```bash
./odoo-bin upgrade_code --from 17.0 --glob 'my_module/**/*' --addons-path=/path/to/addons --dry-run
./odoo-bin upgrade_code --from 17.0 --glob 'my_module/**/*' --addons-path=/path/to/addons
```

❌ Without `--glob`, the command rewrites every addons path it loads, core's
included: through `odoo-bin` the addons path is replaced by all the server's
paths (`odoo/cli/upgrade_code.py:245-248`), and every matching file under
them is rewritten (`:117`, `:188-193`).

The scripts rewrite a few mechanical changes (`tree` to `list`,
`_sql_constraints`, `type='json'` routes); they are best effort, so review
every changed file. Each guide lists what breaks in 19 in its area; search them for "Removed in 19",
"Renamed in 19" and "Deprecated in 19":

| Area | Where |
| --- | --- |
| `name_get`, `_sql_constraints`, `_constraints` | `skills/orm-models.md` Patterns 2 and 3 |
| `@api.model` on a single-dict `create`, `@api.returns` | `skills/orm-decorators.md` |
| `auto_join`, `group_operator`, `ir.property` | `skills/orm-fields.md` Pattern 4 |
| `read_group`, `self._cr`, `force_company`, `toggle_active` | `skills/orm-recordsets.md` |
| `res.groups` and `res.users` fields, rule evaluation context | `skills/security.md` Patterns 2 and 3 |
| `groups_id` on actions, `target="inline"`, cron fields, `ir.filters.user_id` | `skills/actions.md` |
| `<tree>`, kanban templates, chatter, search `<group>` | `skills/views.md` Pattern 8 |
| `oe_chatter`, `slug` | `skills/mixins.md` |
| QUnit bundles, `update_xml`/`demo_xml` | `skills/manifest.md` Pattern 2, Example 6 |
| Tour steps, QUnit test helpers | `skills/testing.md` Examples 2 and 3 |

---

## Before Handing Over

1. The linters report nothing blocking on the changed files (Lint).
2. The module installs on a database that never had it, with its tests:
   `./odoo-bin -d <new_db> -i my_module --test-tags /my_module`. The server
   creates the database when it does not exist (`odoo/cli/server.py:101-113`).
   This catches data files in the wrong order and tests that read demo data,
   which pass on a database where the module was installed before.
3. On a database that has the module, it upgrades with its tests:
   `./odoo-bin -d <db> -u my_module --test-tags /my_module`.
4. Every new concrete model has access lines, and every new public method
   checks access and state (`skills/security.md` Patterns 1 and 7).
