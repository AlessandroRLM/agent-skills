---
name: odoo-manifest
description: >
  Complete guide for writing correct Odoo 19.0 __manifest__.py files.
  Covers required and optional keys, how Odoo 19 validates and defaults them,
  version format, dependency resolution, data file order, asset bundles,
  install/uninstall hooks, module naming and layout, the OCA conventions and
  pylint-odoo checks for manifests, and the mistakes that make a module
  uninstallable or silently skip files.
  Trigger: When creating a new Odoo module, adding a dependency, registering
  a new XML/CSV/JS file, adding a hook, porting a module to 19.0, or debugging
  "module cannot be installed" / "not installable, skipped" errors.
license: Apache-2.0
metadata:
  author: AlessandroRLM
  version: "1.0"
---

## When to Use

Use this skill when:

- Creating a new Odoo 19.0 custom module from scratch
- Adding new XML views, CSV data, or JS assets that need to be registered
- Adding or fixing module dependencies that prevent installation
- Adding a `pre_init_hook`, `post_init_hook` or `uninstall_hook`
- Porting a module from a previous Odoo version to 19.0

---

## Critical Patterns

### Pattern 1: Minimal Valid Manifest

```python
# __manifest__.py
{
    'name': 'My Module',
    'version': '19.0.1.0.0',
    'category': 'Uncategorized',
    'summary': 'One-line description of the module.',
    'author': 'Your Company',
    'website': 'https://yourcompany.com',
    'license': 'LGPL-3',

    # Every module whose models, fields, XML IDs or assets this module uses
    'depends': ['base'],

    # Loaded in the listed order, on install and on every upgrade
    'data': [
        'security/my_model_security.xml',
        'security/ir.model.access.csv',
        'data/my_model_data.xml',
        'views/my_model_views.xml',
        'views/my_module_menus.xml',
    ],

    # Loaded only in databases created with demo data
    'demo': [
        'demo/my_model_demo.xml',
    ],

    'installable': True,
    'application': False,
    'auto_install': False,
}
```

How Odoo 19 reads this file:

- The file is parsed with `ast.literal_eval`. It must be a single dict literal:
  no imports, variables, function calls or f-strings. A file that does not
  parse is ignored with only a debug log, and the module looks missing
  ("manifest not found") (`odoo/modules/module.py:306-313`).
- `name`, `author` and `license` have no real default. A missing `author`
  falls back to `contributors` or `maintainer` and logs a warning; a missing
  `license` becomes `LGPL-3` and logs a warning (`module.py:425-434`).
- Valid `license` values: `GPL-2`, `GPL-2 or any later version`, `GPL-3`,
  `GPL-3 or any later version`, `AGPL-3`, `LGPL-3`,
  `Other OSI approved licence`, `OEEL-1`, `OPL-1`, `Other proprietary`.
- `depends: []` is replaced by `['base']` for every module except `base`.
- Defaults: `version` `'1.0'`, `category` `'Uncategorized'`,
  `installable` `True`, `application` `False`, `auto_install` `False`,
  `sequence` `100`.
- The folder name is the technical name and must match `^\w{1,256}$`.
- Files in `data` and `demo` may be `.xml`, `.csv` or `.sql`; `.js` entries are
  accepted and ignored; any other extension raises "Can't load unknown file
  type" on install (`odoo/tools/convert.py:688-700`).

Choosing the optional keys:

- `description`: leave it out and put the long description in `README.rst`
  or `README.md`; Odoo 19 shows the README when the key is empty
  (`module.py:199-210`). OCA's pylint-odoo flags the key
  (`manifest-deprecated-key`, mandatory). Odoo 19 reads the key too, so
  leaving it out is OCA's convention, not a runtime requirement.
- `license`: always set it (`manifest-required-key`, mandatory). The default
  labels the code LGPL-3, which is wrong for proprietary code. OCA's
  `license-allowed` accepts only the open-source licences; a private
  repository that ships `OPL-1` or `Other proprietary` modules needs its own
  allowed list in its pylintrc.
- `application`: `True` lists the module as an app in the Apps menu. Use it for
  a module a user installs on its own; an extension of another app stays
  `False`.
- `auto_install`: see Example 5. Use it when the module only connects modules
  that are already installed; a module that adds a feature someone must
  choose stays opt-in.
- Keys left at their default value (`installable: True`) are allowed: the
  OCA 19.0 configs do not enable `manifest-superfluous-key`. OCA does ask to
  avoid keys with empty values (`'data': []`); they add nothing.
- `images` (OCA asks for it) only matters for a listing on apps.odoo.com.

pylint-odoo checks on manifests that block OCA CI (one line each; CI states
the rest): `manifest-required-key` (license), `manifest-version-format`
(see Example 1), `manifest-author-string` (author is one comma-separated
string), `manifest-maintainers-list`, `website-manifest-key-not-valid-uri`,
`manifest-data-duplicated`, `resource-not-exist` (a listed file is missing),
`manifest-behind-migrations` (Example 1), `development-status-allowed`.
`manifest-required-author` and `missing-readme` enforce OCA hosting rules
(OCA author, generated `README.rst`); a private repository configures or
disables them.

### Pattern 2: Module With JS Assets (OWL Components)

```python
{
    'name': 'My Module With Frontend',
    'version': '19.0.1.0.0',
    'license': 'LGPL-3',
    'depends': ['web'],
    'data': [
        'security/ir.model.access.csv',
        'views/my_model_views.xml',
    ],
    'assets': {
        # Main web client bundle: for most OWL components
        'web.assets_backend': [
            'my_module/static/src/components/my_component/my_component.js',
            'my_module/static/src/components/my_component/my_component.xml',
            'my_module/static/src/components/my_component/my_component.scss',
        ],
        # Public/portal/website pages bundle
        'web.assets_frontend': [
            'my_module/static/src/interactions/portal_interaction.js',
        ],
        # Hoot unit tests (*.test.js), run at /web/tests
        'web.assets_unit_tests': [
            'my_module/static/tests/**/*',
            ('remove', 'my_module/static/tests/tours/**/*'),
        ],
        # Test tours, run from Python HttpCase tests
        'web.assets_tests': [
            'my_module/static/tests/tours/**/*',
        ],
    },
}
```

Asset rules in Odoo 19:

- Paths start with the module name and accept globs (`**/*`).
- A plain string appends. Tuples apply a directive:
  `('prepend', path)`, `('include', 'other.bundle')`, `('remove', path)`,
  `('after', target, path)`, `('before', target, path)`,
  `('replace', target, path)` (`odoo/addons/base/models/ir_asset.py:17-25`).
- ❌ Do not add new JS tests to `web.qunit_suite_tests`. That bundle is only
  rendered by `/web/tests/legacy`, which only `web`'s deprecated
  `test_qunit_desktop` runs, filtered to `mod=web`
  (`odoo/addons/web/tests/test_js.py:198-201`): tests added there never run in
  your module's test run, and nothing reports it. Hoot tests go in
  `web.assets_unit_tests`.
- Tours: a tour that only a Python `HttpCase` test runs goes in
  `web.assets_tests`, which pages load only in test mode or with
  `debug=tests` (`odoo/addons/web/views/webclient_templates.xml:6`), so
  production users do not download it. An onboarding tour that real users
  start must be in a bundle their pages load: `web.assets_backend` or
  `web.assets_frontend`.
- Dark-mode overrides for the backend go in `web.assets_web_dark`.
- Ship every asset inside the module; do not reference CDN URLs. OCA:
  "Don't link data (image, libraries) outside Odoo"; pylint-odoo reports it as
  `manifest-external-assets` (optional, non-blocking).

### Pattern 3: Install and Uninstall Hooks

The manifest names a function that the module's package exposes. Odoo 19
calls `pre_init_hook`, `post_init_hook` and `uninstall_hook` with a single
`env` argument, as superuser (`odoo/modules/loading.py:185`, `:243`, `:544`).
Odoo looks the hook up as an attribute of the module's package
(`getattr(py_module, pre_init)`, `loading.py:181-185`), so it loads the same
way wherever it is defined, as long as `__init__.py` exposes it. OCA puts the
hooks in `hooks.py` and imports them in `__init__.py` ("Installation hooks"),
which keeps `__init__.py` to imports; follow OCA.

```python
# __manifest__.py
{
    # ...
    'pre_init_hook': 'pre_init_hook',
    'post_init_hook': 'post_init_hook',
    'uninstall_hook': 'uninstall_hook',
}
```

```python
# __init__.py
from . import models
from .hooks import post_init_hook, pre_init_hook, uninstall_hook
```

```python
# hooks.py
from odoo.api import Environment


def pre_init_hook(env: Environment) -> None:
    # Runs before this module's models are registered: only the tables of its
    # dependencies exist. When the column of a new stored computed field
    # already exists, the ORM does not compute it record by record on install,
    # which is slow on large tables.
    env.cr.execute(
        "ALTER TABLE res_partner"
        " ADD COLUMN IF NOT EXISTS loyalty_points integer NOT NULL DEFAULT 0"
    )


def post_init_hook(env: Environment) -> None:
    env['ir.config_parameter'].set_param('my_module.enabled', 'True')


def uninstall_hook(env: Environment) -> None:
    # Runs before Odoo deletes this module's records, fields and tables,
    # so the module's data is still readable here.
    env['ir.config_parameter'].search([('key', '=like', 'my_module.%')]).unlink()
```

- `pre_init_hook` and `post_init_hook` run on install only, never on
  upgrade (`loading.py:180-185`, `:239-243`). Data changes on upgrade belong
  in migration scripts (Example 1).
- The pre-created column skips the compute because the ORM computes a stored
  field on existing rows only when it creates the column itself
  (`odoo/orm/fields.py:1128`). The SQL value must be what the compute would
  give, or existing rows keep a wrong value.
- Old signatures no longer work in 19: a hook written as `(cr, registry)`
  raises `TypeError` on install; one written as `(cr)` receives an
  `Environment`, so `cr.execute` fails with `AttributeError`. Take `env` and
  use `env.cr` for SQL.
- `post_load` is called with no argument, once per process, when the module's
  package is first imported (`module.py:501-512`). OCA uses it for monkey
  patches. The patch then applies to every database that process serves,
  including databases where the module is not installed. Use it only for a
  patch that is harmless there.

### Pattern 4: Module Name, Directories and Files

The module name cannot be changed later without migrating data: XML IDs and
`ir.model.data` rows are keyed by it. OCA's naming rules (not linted):

- Singular names (`sale_order_type`), unless a part is already plural in Odoo.
- Prefix with the module you extend (`mail_forward`); when you combine an Odoo
  module with a third-party one, the Odoo name goes first
  (`crm_partner_firstname`).
- `l10n_<cc>_` for localization modules (`l10n_pe_...`), `base_` for modules
  that only serve as a base for others.

Directories (OCA "Directories and files"): `controllers/`, `data/`, `demo/`,
`i18n/`, `migrations/`, `models/`, `security/`, `static/`, `tests/`, `views/`,
`wizards/`, `reports/`, plus `hooks.py`. Core and the Odoo coding guidelines
write `wizard/` and `report/`; this skill follows OCA. The name has no runtime
effect (Odoo imports what `__init__.py` imports); one spelling per repository
lets a reader find transient models in the same place. Only the separation is
checked: a `TransientModel` in `models/` raises `no-wizard-in-models`
(mandatory), except `res.config.settings` extensions.

File names (OCA "File naming"), one file per model, created or inherited:

- `models/<model>.py`, `views/<model>_views.xml`, `data/<model>_data.xml`,
  `demo/<model>_demo.xml`, `wizards/<wizard_model>.py` with its views in
  `wizards/<wizard_model>.xml`, `security/ir.model.access.csv`, and groups and
  record rules in `security/<main_model>_security.xml`.
- Menus: OCA names no file for them; the Odoo coding guidelines put them in
  `views/<module>_menus.xml`.
- Controllers: a single controller file is `controllers/main.py`; split into
  several files only when there are several controller classes.
- A one2many line model may share its parent's file
  (`sale.order.line` in `models/sale_order.py`).
- Names use `[a-z0-9_]`, with one exception OCA's text misses: a CSV data file
  is named after the model it loads, so it contains dots
  (`ir.model.access.csv`). Odoo takes the model from the file name, up to an
  optional `-suffix` (`odoo/tools/convert.py:721-722`).
- OCA's static file pattern (`static/src/js/<module>.js`, `less/`) and its
  `.rml`, `.mako` and `.yml` entries are outdated: 19 uses one folder per OWL
  component (Pattern 2), SCSS, QWeb reports and Python tests.
- OCA also asks for folders `755` and files `644`.

---

## Decision Tree

```
New module?               → Start with Pattern 1 (minimal manifest), name it per Pattern 4
Has OWL components?       → Add 'assets' key using Pattern 2
Has JS unit tests?        → 'web.assets_unit_tests' (Hoot); never 'web.qunit_suite_tests'
Has new models?           → Add security/ir.model.access.csv to 'data', after the groups it references
Extends another module?   → Add that module to 'depends'
Uses a Python library?    → Declare it in 'external_dependencies' and in the repository's requirements.txt
One-time setup SQL/data?  → pre_init_hook / post_init_hook (install only)
Data change on upgrade?   → Bump 'version' + migrations/<version>/ script
Module won't install?     → Check: version series / missing dependency / file not in 'data' / CSV syntax error / manifest not a dict literal
Top-level app?            → Set 'application': True
Auto-install glue?        → Set 'auto_install': True, list both parents in 'depends'
Country-specific module?  → Add 'countries': ['pe', ...]
```

---

## Code Examples

### Example 1: Version Number Convention

```python
# Format: {odoo_series}.{x}.{y}.{z}
{'version': '19.0.1.0.0'}  # first release on Odoo 19
{'version': '19.0.1.1.0'}  # y: new feature, backward compatible
{'version': '19.0.1.1.1'}  # z: bug fix
{'version': '19.0.2.0.0'}  # x: data model or view change that may need a migration
```

The five-part `19.0.x.y.z` format is OCA's convention ("Version numbers"),
enforced by `manifest-version-format` (mandatory). Odoo itself accepts shorter
versions or none (validation below).
OCA also expects a migration script for every breaking change
("Migrations").

How Odoo 19 validates the version:

- It accepts 2 to 5 dot-separated integers. A version with 2 or 3 parts that
  does not start with `19.0` gets the series prepended: `'1.0'` becomes
  `'19.0.1.0'`. A 4- or 5-part version is not prefixed
  (`module.py:550-566`).
- ❌ A version that starts with another series, such as `'17.0.1.0.0'`, or a
  4- or 5-part version without the series, makes the module uninstallable:
  Odoo only logs "has an incompatible version, setting installable=False"
  and skips it (`module.py:465-467`). The module just disappears from the
  install list. Bump the series when porting.
- A non-numeric version raises `ValueError: invalid manifest` for an
  installable module.
- `-u` reloads data files whatever the version. Only a version bump runs
  `migrations/<version>/pre-*.py`, `post-*.py` and `end-*.py`, and
  `odoo-bin module upgrade --outdated` compares it.
- ❌ A migration script runs only when installed version < folder version <=
  manifest version (`odoo/modules/migration.py:196-209`). Forget the bump
  and `-u` succeeds without running the script; pylint-odoo catches a folder
  ahead of the manifest (`manifest-behind-migrations`, mandatory).
- Each script defines `migrate(cr, version)`; the parameters must be named
  `cr`/`_cr` and `version`/`_version`, or the upgrade raises `TypeError`
  (`migration.py:241-249`). Scripts never run on install.

### Example 2: Common Dependency Chains

```python
# Module extending sale orders
{'depends': ['sale_management']}

# Module extending accounting
{'depends': ['account']}

# Module extending payroll (hr_payroll is Enterprise; it already depends on hr)
{'depends': ['hr_payroll']}

# Module only needing base ORM (no UI)
{'depends': ['base']}

# Module adding to the website/eCommerce (website_sale already depends on website)
{'depends': ['website_sale']}
```

A dependency that is not in the addons path blocks the module: the loader logs
"some depends are not loaded (...), skipped", and installing from Apps raises
"depends on module ... not available in your system". A dependency loop skips
every module in the loop.

❌ A module you use but do not list in `depends` can still work on your
database: modules load in `(phase, depth, name)` order
(`odoo/modules/module_graph.py:224-225`), so an undeclared module may happen
to load first. On another database, or when that module is not installed,
the install fails with "External ID not found" or your override of its model
is lost. Declare every module whose models, fields, XML IDs or assets you
use; modules it already depends on need not be repeated.

### Example 3: External / Community Module Dependency

```python
{
    # OCA or other third-party modules follow the same pattern: use their technical name
    'depends': ['base', 'partner_firstname'],

    # Python packages and system binaries the code needs
    'external_dependencies': {
        'python': ['openpyxl', 'requests>=2.31'],
        'bin': ['wkhtmltopdf'],
    },
}
```

`python` entries are PyPI distribution names checked with
`importlib.metadata`, and accept a version specifier and environment markers
(`'pyopenssl; python_version < "3.12"'`). An import name that is not a
distribution name still works but logs a warning (`module.py:588-614`). A
missing package, a version mismatch or a binary not in `PATH` blocks install
and upgrade (`odoo/addons/base/models/ir_module.py:352-358`).

Version bounds (OCA "External dependencies"): pinning is the integrator's
job, so a module never pins an exact version (`==`). Add a lower bound only
when you use a feature of that release, and an upper bound only when a newer
release is known to break the module and fixing it is not feasible. Tight
bounds cause unresolvable conflicts with other modules.

Odoo only checks these entries; it does not install anything. OCA lists the
Python packages in a `requirements.txt` at the repository root so CI and
deployments install them; keep it in step with the manifests.

OCA's `try: import ... except ImportError` guard is outdated: OCA's own text
says it does not apply from 12.0 on. An uninstalled module's Python is never
imported, and the check above runs before install. Import at the top of the
file. OCA's `python -c "import X"` check is outdated too: 19 checks the
distribution name.

### Example 4: File Load Order Rules

```python
{
    'data': [
        'security/my_model_security.xml',
        'security/ir.model.access.csv',
        'security/ir_rules.xml',
        'data/my_model_data.xml',
        'views/my_model_views.xml',
        'views/my_module_menus.xml',
    ],
}
```

❌ A file can only reference XML IDs loaded before it, in this module or in a
dependency. A wrong order often works on your database: on `-u` the record
already exists from the previous install, so the lookup succeeds. On a fresh
install the same order fails with "External ID not found in the system"
(`odoo/addons/base/models/ir_model.py:2306`). Install the module on a new
database before you merge a reordered `data` list.

The order above (groups, access, rules, data, views, menus) is the usual
convention, because each file refers to the previous ones: access lines and
rules refer to groups, menus to actions. Only the references decide: the
`model_<model>` XML IDs an access line refers to are created when the models
are registered, before any `data` file loads (`odoo/modules/loading.py:194`,
`:217`), so an access CSV may also come after the views as long as its groups
load first.

A file listed twice is loaded twice and logs a warning
(`manifest-data-duplicated`, mandatory). A new model without access lines
logs "have no access rules" on install (`loading.py:257`) and only the
superuser can use it; see `security.md`.

### Example 5: Auto-Install and Country Scope

```python
# Glue module: installs itself when both parents are installed
{'depends': ['sale', 'crm'], 'auto_install': True}

# Installs when 'account' is installed; 'payment' is then installed with it
{'depends': ['account', 'payment'], 'auto_install': ['account']}

# Only auto-installs if a company is located in one of these countries
{'depends': ['account'], 'auto_install': True, 'countries': ['pe']}
```

A list `auto_install` must be a subset of `depends`, or loading the manifest
fails with "auto_install triggers must be dependencies". An empty list
installs the module when a database is created (`odoo/modules/db.py:90-108`).

### Example 6: Keys That No Longer Load Files

```python
{
    'init_xml': [...],    # still loaded, logs "key 'init_xml' is deprecated in Odoo 19"
    'update_xml': [...],  # ignored: files never load
    'demo_xml': [...],    # ignored: files never load
}
```

Removed in 19: `update_xml` and `demo_xml` are still accepted keys, but no
file in them loads and no warning is logged (`loading.py:47-52`). Move every
entry to `data` or `demo`, and `init_xml` entries to `data`.

New databases are created without demo data unless the server runs with
`--with-demo`, so files in `demo` do not load on a default database.

---

## Commands

```bash
# Install a module (server-option form; stops once the install finishes)
./odoo-bin -d mydb -i my_module --stop-after-init

# Upgrade a module (picks up manifest/data changes)
./odoo-bin -d mydb -u my_module --stop-after-init

# The same through the module command
./odoo-bin module install -d mydb my_module
./odoo-bin module upgrade -d mydb my_module
./odoo-bin module upgrade -d mydb all --outdated   # only modules with a newer version on disk

# Create a database with demo data
./odoo-bin -d mydb -i my_module --with-demo --stop-after-init

# Check the manifest parses the way Odoo parses it
python -c "import ast; ast.literal_eval(open('__manifest__.py').read())"

# Generate a module skeleton
./odoo-bin scaffold my_module /path/to/addons

# List installed modules (the shell runs code piped on stdin)
echo "print(env['ir.module.module'].search([('state', '=', 'installed')]).mapped('name'))" | ./odoo-bin shell -d mydb
```

---

## Related

- `orm-models.md`: model classes the `data` files and access CSV refer to
- `security.md`: groups, access CSV and record rules loaded first in `data`
- `actions.md`: actions, menus and XML ID conventions
- `testing.md`: Python tests, tours in `web.assets_tests`, Hoot unit tests
- `mixins.md`: modules to add to `depends` (`mail`, `portal`, `rating`)
- `orm-fields.md`, `orm-decorators.md`, `orm-recordsets.md`: framework APIs used by hook code
- `views.md`: view records and their XML ids in `data` files
