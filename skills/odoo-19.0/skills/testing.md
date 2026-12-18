---
name: odoo-testing
description: >
  Complete testing guide for Odoo 19.0. Covers Python tests (TransactionCase,
  SingleTransactionCase, HttpCase), test tags and selection, testing with the
  lowest permissions, deterministic tests (freeze_time, mocked services),
  wizard and controller tests, UI tours, Hoot JavaScript unit tests, and how
  to run tests.
  Trigger: When writing tests for any new model, method, wizard, controller,
  or OWL component in Odoo 19.0. Always triggered after generating new code.
license: Apache-2.0
metadata:
  author: AlessandroRLM
  version: "1.0"
---

## When to Use

Use this skill when:

- Writing unit tests for new models, methods, or constraints
- Testing wizards (TransientModel) and their results
- Testing HTTP or JSON-RPC controllers
- Writing integration tests (tours) that simulate full user workflows
- Testing OWL components or JS logic with Hoot
- Setting up test data with `setUpClass` for fast, shared fixtures
- Checking access rights by running tests as a restricted user
- Running tests from the command line or in CI

---

## Critical Patterns

The examples test a custom `my.task` model with `name` (unique),
`deadline` (Date, may not be in the past), `state` (`draft`/`done`),
`days_remaining` (computed), `project_id` (Many2one to `my.project`;
changing it clears `deadline`), `action_set_done()`, and an `unlink()` that
refuses done tasks. Its users belong to the group `my_task_group_user`
(XML id convention: `security.md`).

### Pattern 1: Standard Python Unit Test (TransactionCase)

```python
# my_module/tests/test_my_task.py
from datetime import timedelta

from psycopg2 import IntegrityError

from odoo import fields
from odoo.exceptions import AccessError, UserError, ValidationError
from odoo.tests import TransactionCase, freeze_time, new_test_user, tagged
from odoo.tools import mute_logger


@freeze_time('2025-03-10')
@tagged('post_install', '-at_install')
class TestMyTask(TransactionCase):

    @classmethod
    def setUpClass(cls) -> None:
        super().setUpClass()
        cls.user = new_test_user(cls.env, login='task_user', groups='my_module.my_task_group_user')
        # TransactionCase starts as superuser, which skips access rights and
        # record rules; a real user would hit them.
        cls.env = cls.env(user=cls.user)
        cls.today = fields.Date.today()

    def test_create_starts_in_draft(self) -> None:
        task = self.env['my.task'].create({'name': 'Draft task'})
        self.assertEqual(task.state, 'draft')

    def test_action_set_done(self) -> None:
        task = self.env['my.task'].create({'name': 'Task to close'})
        task.action_set_done()
        self.assertEqual(task.state, 'done')

    def test_cannot_delete_done_task(self) -> None:
        task = self.env['my.task'].create({'name': 'Done task'})
        task.action_set_done()
        with self.assertRaises(UserError) as error:
            task.unlink()
        # AccessError subclasses UserError: a missing unlink right would pass too.
        self.assertNotIsInstance(error.exception, AccessError)
        self.assertTrue(task.exists())

    def test_deadline_in_the_past_is_rejected(self) -> None:
        with self.assertRaises(ValidationError):
            self.env['my.task'].create({
                'name': 'Late task',
                'deadline': self.today - timedelta(days=1),
            })

    def test_name_is_unique(self) -> None:
        self.env['my.task'].create({'name': 'Unique name'})
        # models.Constraint is enforced by PostgreSQL, so the driver error
        # reaches the test; mute_logger keeps the expected SQL error out of the log.
        with mute_logger('odoo.sql_db'), self.assertRaises(IntegrityError):
            self.env['my.task'].create({'name': 'Unique name'})

    def test_days_remaining(self) -> None:
        deadline = self.today + timedelta(days=5)
        task = self.env['my.task'].create({'name': 'Future task', 'deadline': deadline})
        self.assertEqual(task.days_remaining, (deadline - self.today).days)
```

How `TransactionCase` behaves in 19:

- One transaction per class, one savepoint per test method. Data created in
  `setUpClass` is shared by every test and rolled back after the class.
- Put fixtures in `setUpClass`: they are built once, and each test can
  still modify them because its savepoint is rolled back. Records created
  in `setUp` are created again before every test, because
  `TransactionCase.setUp` opens the test's savepoint first
  (`odoo/tests/common.py:1143`). Use `setUp` only for per-test state the
  savepoint does not undo, such as a mock whose calls each test asserts
  (`self.startPatcher()`): a mock started in `setUpClass` keeps the calls
  of every earlier test.
- ❌ `self.env` starts as `SUPERUSER_ID` (superuser mode). Switch to a real
  user with `cls.env = cls.env(user=...)` (see Pattern 4).
- `assertRaises` opens a flushing savepoint and releases it before the
  block exits, so a `write()` that violates a SQL constraint is flushed and
  raises inside the block; no explicit flush is needed
  (`odoo/tests/common.py` `_assertRaises`, `odoo/sql_db.py`
  `_FlushingSavepoint._close`). When the expected exception is raised, the
  savepoint is rolled back and the test can keep using the database.
- ❌ `assertRaises(X)` also passes for every subclass of `X`. `AccessError`,
  `MissingError` and `ValidationError` subclass `UserError`
  (`odoo/exceptions.py`), so under a restricted user
  `assertRaises(UserError)` also passes when the user simply lacks the
  access right, and `assertRaises(Exception)` passes on the `AttributeError`
  of a typo. Assert the narrowest class; when that class has subclasses that
  could also be raised, check `error.exception` as in
  `test_cannot_delete_done_task`.
- SQL constraints raise `psycopg2.IntegrityError` in tests; the
  translation into a user message happens in the RPC layer
  (`odoo/service/model.py`), not in the ORM.
- `self.cr.commit()` and `self.cr.rollback()` raise `AssertionError`
  inside a test. Code that commits must be patched in the test (pylint-odoo
  `invalid-commit` already flags `cr.commit()` in module code).
- There is no `SavepointCase`: `from odoo.tests import SavepointCase`
  raises `ImportError`. `TransactionCase` already gives a savepoint per test.
- `res.users.groups_id` is renamed `group_ids` in 19. Creating a user with
  `groups_id` raises `ValueError: Invalid field 'groups_id' in 'res.users'`.
  Use `new_test_user()`, which fills `group_ids` from its `groups` argument
  (comma-separated XML ids).

### Pattern 2: Wizard Test (TransientModel)

```python
from datetime import timedelta

from odoo import fields
from odoo.tests import Form, TransactionCase, freeze_time, new_test_user, tagged


@freeze_time('2025-03-10')
@tagged('post_install', '-at_install')
class TestRescheduleWizard(TransactionCase):

    @classmethod
    def setUpClass(cls) -> None:
        super().setUpClass()
        cls.user = new_test_user(cls.env, login='task_user', groups='my_module.my_task_group_user')
        cls.env = cls.env(user=cls.user)
        cls.tasks = cls.env['my.task'].create([{'name': 'Task A'}, {'name': 'Task B'}])

    def test_wizard_moves_deadline_of_selected_tasks(self) -> None:
        new_deadline = fields.Date.today() + timedelta(days=7)
        wizard = self.env['my.task.reschedule.wizard'].with_context(
            active_model='my.task',
            active_ids=self.tasks.ids,
        ).create({'deadline': new_deadline})
        wizard.action_apply()
        self.assertEqual(set(self.tasks.mapped('deadline')), {new_deadline})

    def test_wizard_opened_from_button(self) -> None:
        action = self.tasks[0].action_open_reschedule_wizard()
        # Form runs the view's defaults and onchanges the way the web client does.
        with Form.from_action(self.env, action) as wizard_form:
            wizard_form.deadline = fields.Date.today() + timedelta(days=3)
        wizard_form.record.action_apply()
        self.assertEqual(self.tasks[0].deadline, wizard_form.record.deadline)
```

- Creating the wizard directly with `active_ids` in the context tests the
  business method. `Form` is the right tool when defaults, onchanges or
  view modifiers matter.
- `Form.from_action(env, action)` builds the form from an
  `ir.actions.act_window` dict (it uses its `res_model`, `context`,
  `res_id` and form view). The action must open a form first.
- `Form(record)` edits, `Form(env['model'])` creates; leaving the `with`
  block saves, then `form.record` is the saved record.

### Pattern 3: HTTP Controller Test

```python
from odoo.tests import HttpCase, new_test_user, tagged


@tagged('post_install', '-at_install')
class TestMyController(HttpCase):

    @classmethod
    def setUpClass(cls) -> None:
        super().setUpClass()
        cls.user = new_test_user(cls.env, login='task_user', groups='my_module.my_task_group_user')

    def test_public_page_is_reachable(self) -> None:
        response = self.url_open('/my_module/public-page')
        self.assertEqual(response.status_code, 200)

    def test_private_page_redirects_anonymous_users(self) -> None:
        response = self.url_open('/my_module/private-page', allow_redirects=False)
        self.assertEqual(response.status_code, 303)
        self.assertIn('/web/login', response.headers['Location'])

    def test_private_page_for_logged_user(self) -> None:
        self.authenticate(self.user.login, self.user.login)
        response = self.url_open('/my_module/private-page')
        self.assertEqual(response.status_code, 200)

    def test_jsonrpc_route(self) -> None:
        task = self.env['my.task'].create({'name': 'Remote task'})
        self.authenticate(self.user.login, self.user.login)
        result = self.make_jsonrpc_request('/my_module/task_info', {'task_id': task.id})
        self.assertEqual(result['name'], task.name)
```

- `HttpCase` runs a real server in the test transaction: records created in
  the test are visible to the request, and everything is rolled back after.
- An `auth='user'` HTTP route answers an anonymous request with a 303
  redirect to `/web/login`.
- `make_jsonrpc_request()` targets `type='jsonrpc'` routes and raises
  `JsonRpcException` when the response holds an error. In 19,
  `@route(type='json')` is a deprecated alias of `type='jsonrpc'`.
- `url_open()` takes `data`, `json`, `files`, `params`, `headers`,
  `cookies`, `method` and `allow_redirects`. Passing `data`, `json` or
  `files` makes it a POST.

### Pattern 4: Test With the Lowest Permissions

```python
from odoo.exceptions import AccessError
from odoo.tests import TransactionCase, new_test_user, tagged, users


@tagged('post_install', '-at_install')
class TestMyTaskAccess(TransactionCase):

    @classmethod
    def setUpClass(cls) -> None:
        super().setUpClass()
        cls.task = cls.env['my.task'].create({'name': 'Shared task'})
        new_test_user(cls.env, login='task_user', groups='my_module.my_task_group_user')
        new_test_user(cls.env, login='portal_user', groups='base.group_portal')

    @users('task_user')
    def test_task_user_can_set_done(self) -> None:
        task = self.task.with_env(self.env)
        task.action_set_done()
        self.assertEqual(task.state, 'done')

    @users('portal_user')
    def test_portal_user_cannot_read_tasks(self) -> None:
        # self.task keeps the superuser env of setUpClass; reading through it
        # would succeed and hide the missing access.
        task = self.task.with_env(self.env)
        with self.assertRaises(AccessError):
            task.read(['name'])
```

When to restrict the user (OCA "Test with the lowest permissions
possible"): superuser mode skips access rights, record rules and field
`groups`, so a flow that real users cannot run still passes. Run the action
under test as the least-privileged user expected to trigger it whenever
access rules, groups or multi-company rules could affect it. Building
fixtures as superuser is fine: the access checks the test is about are the
ones on the action, so switch the user for that action (`with_user`,
`@users`) rather than for the setup. A superuser-only test is enough for
code that never runs as a normal user, such as crons, install hooks or
methods that call `sudo()` first.

- `new_test_user(env, login, groups, context=None, **values)` creates a
  user with only the given groups. Its password is its login padded with
  `x` up to 8 characters, and its email is the login when the login is an
  email.
- `@users('login_a', 'login_b')` runs the method once per login, each
  inside `self.subTest(login=...)`, with `self.env` switched to that user.
- ❌ A record stored on the class keeps the env it was created with (cursor,
  user, superuser flag, context). Under `@users`, re-bind it with
  `record.with_env(self.env)` before acting on it; otherwise the test acts
  as the user of `setUpClass` and an expected `AccessError` never comes.
- ❌ Subtests share the transaction, whether from `@users` or a plain
  `with self.subTest(...)` loop: data created in one iteration is still
  there in the next one, so creating a record with a unique value fails on
  the second login. `@users` only invalidates the cache between logins.
- `with self.with_user('login'):` switches the test env for a block.
- ❌ To restrict the whole class, assign `cls.env = cls.env(user=user)` in
  `setUpClass`. `uid` is an instance property of the test case; assigning
  `cls.uid` replaces the property instead of switching the user, so the
  tests keep running as superuser. OCA's advice to "set the `uid` or `env`
  attributes" in `setUpClass` is outdated on `uid` for 19; set `env`.

### Pattern 5: Deterministic Tests

```python
from unittest.mock import patch

import requests

from odoo import fields
from odoo.tests import TransactionCase, freeze_time, tagged


@tagged('post_install', '-at_install')
class TestMyTaskSync(TransactionCase):

    @freeze_time('2025-03-10 08:00:00')
    def test_sync_stores_remote_status(self) -> None:
        task = self.env['my.task'].create({'name': 'Synced task'})
        remote_status = 'accepted'
        self.patch(self.registry['my.task'], '_fetch_remote_status', lambda self: remote_status)
        task.action_sync()
        self.assertEqual(task.remote_status, remote_status)
        self.assertEqual(task.synced_at, fields.Datetime.now())

    def test_sync_handles_timeouts(self) -> None:
        task = self.env['my.task'].create({'name': 'Timeout task'})
        with patch('odoo.addons.my_module.models.my_task.requests.get', side_effect=requests.exceptions.Timeout):
            task.action_sync()
        self.assertFalse(task.remote_status)
```

- Dates (OCA "Avoid dynamic dates"): freeze time when the expected value
  depends on the day the test runs: weekdays, month or year ends, fiscal
  periods, lock dates, a deadline computed from today and asserted against
  a fixed value, or code that reads the clock again later than the test.
  Using `fields.Date.today()` only to fill an input, where any day gives the
  same result, needs no freeze.
- `odoo.tests.freeze_time` wraps freezegun; used on a `TransactionCase`
  class it is started in `setUpClass`, so fixtures created there see the
  frozen time too. It also works as a method decorator and as a context
  manager. Odoo rebinds `freezegun.freeze_time` to this wrapper, so OCA's
  `from freezegun import freeze_time` behaves the same; import it from
  `odoo.tests`.
- ❌ `create_date` and `write_date` do not follow `freeze_time`: the ORM takes
  them from `self.env.cr.now()`, PostgreSQL's `now()` cached for the whole
  transaction (`odoo/sql_db.py` `BaseCursor.now`), and freezegun does not
  reach the database. OCA's example that asserts `create_date` under
  `freeze_time` fails in 19. Patch the cursor as well:
  `self.patch(self.env.cr, 'now', fields.Datetime.now)`.
- ❌ External services (OCA "Avoid contacting external services"): tests
  tagged `standard` block un-mocked HTTP requests made through `requests`
  to anything but localhost, raising `BlockedRequest` (a
  `requests.exceptions.ConnectionError`). Code that catches
  `ConnectionError` silently takes its error path in tests, so mock the
  call explicitly. Only `requests.Session.send` is blocked: clients built
  on `urllib`, `http.client`, `smtplib` or other HTTP libraries still reach
  the network.
- Patch helpers clean up after themselves: `self.patch(obj, attr, value)`,
  `self.startPatcher(patcher)`, `cls.classPatch(...)`,
  `cls.startClassPatcher(...)`, `self.enterContext(cm)` and
  `cls.enterClassContext(cm)`. A patcher started with `.start()` and never
  stopped stays active for the rest of the class until `BaseCase` stops it
  with a warning.
- Patch model methods on the model class, `self.registry['my.task']` or
  `type(self.env['my.task'])`. Recordsets have `__slots__`, so patching a
  method on a recordset (OCA's `classPatch(env["res.partner"], ...)`
  example) raises `AttributeError: ... object attribute ... is read-only`
  in 19.
- Tests that must reach the real service: tag them
  `@tagged('-standard', 'external')` and run them on purpose; add
  `external_l10n` for localization services. `-standard` keeps them out of
  every default run (see Example 1); the tag names are a convention (OCA
  "Avoid contacting external services").
- ❌ Demo data (OCA "Avoid relying on demo data"): create the records the
  test needs. In 19, databases are created without demo data unless
  `--with-demo` is passed (`odoo/tools/config.py`), so a test that reads a
  demo XML id passes on a developer database and fails with `ValueError`
  on CI; and on a database with demo data, demo records change counts and
  searches. For a test whose subject is the demo data itself, start with
  `if not loaded_demo_data(self.env): self.skipTest(...)`
  (`odoo/tests/common.py` `loaded_demo_data`, which checks
  `base.user_demo`). Use that guard only there: elsewhere it turns a
  missing fixture into a skip that nobody reads. Records from data files
  (groups, UoMs, currencies, countries) are not demo data and are safe to
  reference.

### Pattern 6: Cron Job and Onchange Tests

```python
from odoo.tests import Form, TransactionCase


class TestMyTaskCron(TransactionCase):

    @classmethod
    def setUpClass(cls) -> None:
        super().setUpClass()
        cls.task = cls.env['my.task'].create({'name': 'Stale task'})
        cls.cron = cls.env.ref('my_module.ir_cron_close_stale_tasks')

    def test_cron_closes_stale_tasks(self) -> None:
        with self.enter_registry_test_mode():
            self.cron.method_direct_trigger()
        self.assertEqual(self.task.state, 'done')

    def test_project_onchange_clears_deadline(self) -> None:
        self.task.deadline = '2030-01-01'
        project = self.env['my.project'].create({'name': 'Project'})
        with Form(self.task) as task_form:
            task_form.project_id = project
            self.assertFalse(task_form.deadline)
```

- `method_direct_trigger()` runs the job's server action as the scheduler
  would, in the cron's progress context
  (`odoo/addons/base/models/ir_cron.py:150`, `:821`). It flushes and
  invalidates the cache first (`:162`), so assert on the records afterwards.
- ❌ Do not call `method_direct_trigger()` outside
  `enter_registry_test_mode()`. The job runs in a new cursor
  (`ir_cron.py:480`) that commits for real and cannot see the test's
  uncommitted fixtures, so the test either finds nothing to process or leaves
  committed rows behind, with no error. Inside the context manager every new
  cursor on the registry reuses the test's cursor
  (`odoo/tests/common.py:1146-1161`). `HttpCase` already enters this mode in
  `setUpClass` (`:2213`, `:2224`), so the wrapper is for `TransactionCase`.
- Calling a method that uses `_commit_progress()` directly, outside a cron,
  fails with an `AssertionError`, because `TransactionCase` patches
  `cr.commit` to raise (`odoo/tests/common.py:1069-1074`). Trigger the cron
  record as above.
- `Form(record)` on a saved record runs the onchanges for each field you set,
  as the web client does; assert on the form (`task_form.deadline`) inside the
  `with` block, before it saves.

### Pattern 7: Query Budget

```python
from odoo.tests import TransactionCase, new_test_user, users, warmup


class TestMyTaskQueries(TransactionCase):

    @classmethod
    def setUpClass(cls) -> None:
        super().setUpClass()
        new_test_user(cls.env, login='task_user', groups='my_module.my_task_group_user')

    @users('admin', 'task_user')
    @warmup
    def test_task_listing_queries(self) -> None:
        tasks = self.env['my.task'].search([], limit=80)
        with self.assertQueryCount(admin=4, task_user=6):
            tasks.mapped('project_id.name')
```

- `assertQueryCount(default, flush=True, **counters)` fails when the block
  runs more queries than expected and only logs when it runs fewer. A named
  counter is matched against the login of `self.env.user`, so
  `admin=4, task_user=6` works with `@users('admin', 'task_user')`
  (`odoo/tests/common.py:604-645`, `:2653`). Create the second user with
  `new_test_user` (`odoo/tests/common.py:195`) instead of relying on the
  `demo` login, which exists only when demo data is loaded.
- `@warmup` runs the test once to fill the ormcaches, discards its changes,
  then runs it again with the cache invalidated, so the count does not depend
  on test order (`odoo/tests/common.py:2684-2708`). During the first run the
  assertion is skipped (`self.warm` is `False`).
- The flush before and after the block counts the `UPDATE`/`INSERT` queries
  the block caused; `flush=False` counts only what the block issues itself.
- Why batching and prefetching keep the count flat: `performance.md`.

### Pattern 8: Tracking and Messages

```python
from odoo.addons.mail.tests.common import MailCase


class TestMyTaskTracking(MailCase):

    def test_rename_is_tracked(self) -> None:
        task = self.env['my.task'].with_context(
            **self._test_context,
        ).create({'name': 'Task'})
        task = self._reset_mail_context(task)
        task.name = 'Renamed'
        self.flush_tracking()
        self.assertTracking(task.message_ids[0], [('name', 'char', 'Task', 'Renamed')])
```

- `MailCase` (`odoo/addons/mail/tests/common.py:1111`) defines `_test_context`
  as a class-level dict (`mail_create_nolog`, `mail_create_nosubscribe`,
  `mail_notrack`, `no_reset_password`; `:1125-1130`). `MailCase` does not
  apply it to `self.env`: a record created without
  `.with_context(**self._test_context)` logs its creation message and tracks
  changes. `_reset_mail_context(record)` returns the record with
  `mail_create_nolog`, `mail_create_nosubscribe` and `mail_notrack` set to
  `False` (`:1145-1151`), so the change under test is tracked.
- Tracking values are created when the transaction flushes: call
  `self.flush_tracking()` (`:1153`) before reading `message_ids` or
  `tracking_value_ids`. `setUp` already calls it, so only the test's own
  changes remain.
- `assertTracking(message, data, strict=False)` takes
  `(field_name, type, old, new)` tuples (`:1068-1109`).
- `with self.mock_mail_gateway():` captures outgoing mail (`:96`); check it
  with `assertMailMail`, `assertSentEmail` and `assertNoMail` (`:715`,
  `:901`, `:858`). `MailCommon` (`:1819`) adds an admin and company setup for
  a ready base class.

---

## Decision Tree

```
Testing Python model logic?        → TransactionCase
Testing wizards?                   → TransactionCase (create with active_ids, or Form.from_action)
Defaults/onchanges/view modifiers? → odoo.tests.Form
Testing HTTP or JSON-RPC routes?   → HttpCase (url_open, make_jsonrpc_request)
Flow that only the browser runs?   → HttpCase + self.start_tour() (see Example 2 for when)
Testing JS component/view logic?   → Hoot *.test.js in static/tests/ (web.assets_unit_tests)
Action a restricted user triggers? → new_test_user + with_user / @users / cls.env(user=...)
Expected value depends on the day? → @freeze_time (from odoo.tests); patch cr.now for create_date
Calls an external service?         → self.patch / unittest.mock; real calls tagged -standard,external
Data shared by the class's tests?  → setUpClass (built once, savepoint per test undoes changes)
Data only one test needs?          → create it in the test method (savepoint rolls it back)
Steps must share state in order?   → SingleTransactionCase (no savepoint per test; order-dependent)
Needs every module installed?      → @tagged('post_install', '-at_install')
HttpCase or tour?                  → @tagged('post_install', '-at_install')
```

---

## Code Examples

### Example 1: Test Tags and When to Use Them

```python
from odoo.tests import TransactionCase, tagged


@tagged('post_install', '-at_install')
class MyTest(TransactionCase): ...


class MyInstallTest(TransactionCase): ...


@tagged('-standard', 'my_custom_tag')
class MySlowTest(TransactionCase): ...
```

- Every `BaseCase` subclass in an addon starts with the tags `standard` and
  `at_install`, so an undecorated class (`MyInstallTest`) runs right after
  its module is installed or updated, before modules that depend on it.
- ❌ `post_install` runs after all modules are loaded. Pair it with
  `-at_install`. A class left with neither tag (for example
  `@tagged('-at_install')` alone) is never selected by the loader
  (`odoo/tests/loader.py` `make_suite`), and only a warning at import time
  shows it; a class with both runs twice.
- ❌ Tag `HttpCase` classes `post_install`: assets of modules installed later
  are missing at install time, and `browser_js`/`start_tour` log
  `HttpCase test should be in post_install only` when the registry is not
  fully loaded.
- `-standard` removes the class from the default selection; it runs only
  when a tag selects it (`--test-tags my_custom_tag`).
- `@tagged` is a class decorator and has no effect on methods. Tags are
  inherited by subclasses.
- ❌ Test files must be named `test_*.py` and imported from
  `tests/__init__.py`, and methods must start with `test`: the loader
  collects only the `test_*` submodules that `tests/__init__.py` imported
  and only the methods named `test*` (`odoo/tests/loader.py`
  `_get_tests_modules`, `get_module_test_cases`). Anything else is skipped
  without a warning.
- The module's own `__init__.py` must not import `tests`: pylint-odoo
  `test-folder-imported`.

### Example 2: UI Tour (JavaScript integration test)

A tour starts a browser and walks the real web client, so it is the slowest
test and the only one that proves views, actions, assets and server code
work together. Write one when the behavior exists only in that combination
(a button wired to an action, a client action, a view that must load with
real data). Test business rules with `TransactionCase` and widget or view
behavior with Hoot; a tour that re-checks them adds a browser run and
breaks on unrelated UI changes.

```python
# my_module/tests/test_ui.py
from odoo.tests import HttpCase, RecordCapturer, new_test_user, tagged


@tagged('post_install', '-at_install')
class TestMyTaskTour(HttpCase):

    @classmethod
    def setUpClass(cls) -> None:
        super().setUpClass()
        cls.user = new_test_user(cls.env, login='task_user', groups='my_module.my_task_group_user')

    def test_create_task_tour(self) -> None:
        with RecordCapturer(self.env['my.task'], []) as capture:
            self.start_tour(
                '/odoo/action-my_module.action_my_task',
                'my_module_create_task_tour',
                login=self.user.login,
            )
        self.assertEqual(len(capture.records), 1)
        self.assertEqual(capture.records.create_uid, self.user)
```

```js
// my_module/static/tests/tours/my_module_create_task_tour.js
import { registry } from "@web/core/registry";
import { stepUtils } from "@web_tour/tour_utils";

registry.category("web_tour.tours").add("my_module_create_task_tour", {
    url: "/odoo/action-my_module.action_my_task",
    steps: () => [
        {
            trigger: ".o_list_button_add",
            content: "Create a task",
            run: "click",
        },
        {
            trigger: ".o_field_widget[name='name'] input",
            content: "Name the task",
            run: "edit Tour task",
        },
        ...stepUtils.saveForm(),
    ],
});
```

```python
# __manifest__.py (other keys omitted)
{
    'assets': {
        'web.assets_tests': [
            'my_module/static/tests/tours/**/*',
        ],
    },
}
```

- Tour files go in the `web.assets_tests` bundle; without it
  `start_tour` cannot find the tour.
- The tour schema is `steps` (a function returning the list), optional
  `url` and optional `wait_for`. The 17 `test: true` key is not part of it:
  outside debug mode it is ignored, in debug mode registering the tour
  throws `unknown key 'test'`. Drop it.
- A step needs a `trigger`; the tour waits until it exists and is visible.
  A step without `run` only waits for its trigger. `run` is a helper name
  with arguments (`"click"`, `"edit text"`, `"fill text"`, `"clear"`,
  `"check"`, `"uncheck"`, `"select value"`, `"press Enter"`, `"hover"`,
  `"drag_and_drop target"`) or a function receiving the helpers.
  Helpers can be chained with `&&`.
- `edit` clears the input and types the text; `fill` types without
  clearing. The 17 `"text ..."` action does not exist in 19: the step fails
  because the helper is undefined.
- ❌ End the tour in a stable state (saved form, no pending request), for
  example with `...stepUtils.saveForm()`. A tour that ends on a dirty form
  fails with `Tour finished with a dirty form view being open`, because
  closing the page would save it with stray requests.
- The web client lives under `/odoo` (`/web` redirects there);
  `/odoo/action-<module.xmlid>` opens an action directly.
- `start_tour(url_path, tour_name, login=..., watch=True)` opens a visible
  Chrome window, `debug=True` adds devtools and `debug=assets`.
- ❌ Tours need Chrome or Chromium on the test machine. When it is missing
  the test is skipped, not failed: check the log for skips.

### Example 3: Hoot JS Unit Test

Odoo 19 runs JS unit tests with Hoot. QUnit remains only for the
deprecated legacy suite of `web`; a QUnit file is not picked up by the
Hoot runner, and the 17 helper paths (`@web/../tests/helpers/mock_env`,
`@web/../tests/helpers/utils`) no longer resolve.

```js
// my_module/static/tests/my_component.test.js
import { expect, test } from "@odoo/hoot";
import { mountWithCleanup } from "@web/../tests/web_test_helpers";
import { MyComponent } from "@my_module/components/my_component";

test("renders the title prop", async () => {
    const title = "Hello";
    await mountWithCleanup(MyComponent, { props: { title } });
    expect(".my-component").toHaveCount(1);
    expect(".my-component-title").toHaveText(title);
});
```

```js
// my_module/static/tests/my_task_form.test.js
import { expect, test } from "@odoo/hoot";
import {
    clickSave,
    defineModels,
    fieldInput,
    fields,
    models,
    mountView,
    onRpc,
} from "@web/../tests/web_test_helpers";

class MyTask extends models.Model {
    _name = "my.task";

    name = fields.Char();

    _records = [{ id: 1, name: "First task" }];
}

defineModels([MyTask]);

test("saving the form sends the new name", async () => {
    const newName = "Renamed task";
    onRpc("my.task", "web_save", ({ args }) => {
        expect.step(args[1].name);
    });
    await mountView({
        type: "form",
        resModel: "my.task",
        resId: 1,
        arch: `<form><field name="name"/></form>`,
    });
    await fieldInput("name").edit(newName);
    await clickSave();
    expect.verifySteps([newName]);
});
```

```python
# __manifest__.py (other keys omitted)
{
    'assets': {
        'web.assets_unit_tests': [
            'my_module/static/tests/**/*',
            ('remove', 'my_module/static/tests/tours/**/*'),
        ],
    },
}
```

- Test files end in `.test.js`; the runner loads only those as test
  modules. Other files in the bundle can hold shared helpers.
- Tests run against a mock server: `defineModels()` declares the models and
  records, `onRpc(model, method, callback)` intercepts calls,
  `mountView()` / `mountWithCleanup()` render, `contains()` and
  `fieldInput()` interact. All come from `@web/../tests/web_test_helpers`.
- `test`, `describe`, `expect`, DOM helpers (`click`, `edit`,
  `queryAllTexts`) and time helpers (`animationFrame`, `advanceTime`,
  `mockDate`) all come from `@odoo/hoot`. The `@odoo/hoot-mock` exports are
  deprecated aliases.
- Each file is a suite named after its module path (`@my_module/...`).
- `test.only` / `test.debug` left in a file fail `web`'s suite check.

---

## Commands

```bash
# Install on a fresh database and run the module's tests (at_install + post_install)
./odoo-bin -d mydb -i my_module --test-tags /my_module

# Update the module and run its tests again
./odoo-bin -d mydb -u my_module --test-tags /my_module

# Run a specific test class
./odoo-bin -d mydb -u my_module --test-tags /my_module:TestMyTask

# Run a specific test method
./odoo-bin -d mydb -u my_module --test-tags /my_module:TestMyTask.test_action_set_done

# Run the classes tagged my_custom_tag in my_module (also selects -standard ones)
./odoo-bin -d mydb -u my_module --test-tags my_custom_tag/my_module

# Run the standard tests of every module being installed/updated
./odoo-bin -d mydb -u my_module --test-enable

# Run the tour test
./odoo-bin -d mydb -u my_module --test-tags /my_module:TestMyTaskTour

# Run the Hoot unit tests of my_module (headless Chrome, no -i/-u)
./odoo-bin -d mydb --test-tags '/web:WebSuite.test_unit_desktop[@my_module]'

# Interactive Hoot runner: open /web/tests in a browser logged into mydb
```

- There is no `test` subcommand: `./odoo-bin test ...` exits with
  `Unknown command 'test'`. Tests run through the server command with
  `--test-enable` or `--test-tags` (`-t`).
- `--test-tags` implies `--test-enable`, and both imply
  `--stop-after-init`.
- Spec format: `[-][tag][/module][:class][.method][[params]]`, comma-
  separated and additive. An include spec without a tag means `standard`;
  `-` excludes. `--test-tags my_module,post_install` therefore selects tests
  of `my_module` **or** any `post_install` test, not their intersection.
- `at_install` tests run only while their module is installed or updated
  (`-i`/`-u`). `post_install` tests run for the modules installed or
  updated in that run, or for every installed module when the run has no
  `-i`/`-u` (that is why the Hoot command above has none).
- Browser tests save screenshots on failure under
  `/tmp/odoo_tests/<db>/screenshots` (`--screenshots DIR` changes it,
  `--screencasts DIR` records them).

---

## Related

- `orm-models.md`: `models.Constraint` and `@api.constrains` under test
- `orm-fields.md`: computed fields and their dependencies
- `orm-decorators.md`: `@api.constrains`, `@api.onchange`, `@api.model_create_multi`
- `orm-recordsets.md`: `with_env`, `with_user`, `sudo`, flush and invalidation
- `actions.md`: action dicts consumed by `Form.from_action`
- `manifest.md`: `web.assets_tests` and `web.assets_unit_tests` bundles
- `mixins.md`: `mail.thread` tracking, tested in Pattern 8
- `performance.md`: why batching and prefetching keep a query budget flat
- `security.md`: groups, access rights and record rules tested in Pattern 4
