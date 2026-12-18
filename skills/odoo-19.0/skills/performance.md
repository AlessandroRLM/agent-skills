---
name: odoo-performance
description: >
  Performance best practices for Odoo 19.0 development. Covers prefetching,
  N+1 query prevention, search_fetch and fetch, batch creates and writes,
  aggregation with _read_group and formatted_read_group, field indexes and
  models.Index, computed field storage strategy, raw SQL and what it costs
  (flushing, cache invalidation, skipped access rules), processing large
  volumes in batches, and query profiling.
  Trigger: When writing loops over recordsets, designing compute fields with store,
  aggregating data, optimizing slow views or reports, writing raw SQL, or any
  code that processes many records at once.
license: Apache-2.0
metadata:
  author: AlessandroRLM
  version: "1.0"
---

## When to Use

Use this skill when:

- Writing any `for rec in self:` loop, or any loop that calls `browse()`, `search()` or `search_count()` per record
- Designing computed fields and deciding `store=True` vs `store=False`
- Adding fields that will be used in `search()` domains, `order=` clauses or groupings
- Writing code that creates, writes, or reads many records at once
- Aggregating data (sums, counts, groupings) for computes, reports or dashboards
- Experiencing slow list views, kanban views, or report generation
- Choosing between ORM operations and raw SQL for heavy data processing

Most rules here are trade-offs: each one says when it pays off and what it
costs. Measure before and after (see Commands).

---

## Critical Patterns

### Pattern 1: Avoid N+1 — Keep the Prefetch Set, Batch the Lookups

Reading a field on one record fetches that field for every record of the
recordset's prefetch set, at most 1000 ids per query, together with the other
stored fields of the same prefetch group. Records reached through a Many2one or
x2many field get a prefetch set built from all the records they come from, so
`order.partner_id.name` inside a loop costs one query for all the partners.
Non-stored computed fields are computed in batches over the prefetch set too.

A plain loop over `self` is therefore not N+1. N+1 appears when the prefetch
set is lost, or when the loop body runs its own query:

```python
# One query per id: browse() gives each record a prefetch set of its own id
for order_id in order_ids:
    order = self.env['my.order'].browse(order_id)
    total += order.amount_total

# One query per 1000 ids: the records share the prefetch set of one browse()
for order in self.env['my.order'].browse(order_ids):
    total += order.amount_total
```

❌ `browse()` per id in a loop: `browse()` sets the prefetch ids of the new
record to its own ids (`odoo/orm/models.py`, `browse()`), so each field access
fetches that one record. Both forms return the same result and nothing at the
call site shows the cost, which grows with the number of ids and surfaces only
on large data. Browse the id list once. Split the ids into batches only to
bound memory on very large sets (Example 6).

A count or sum per record is the other source of N+1. ❌ `search_count()`
inside a compute whose field appears in list or kanban views: the compute runs
on the prefetch set, up to 1000 records at once (`odoo/orm/fields.py`,
`Field.__get__` and `_to_prefetch()`), so it runs one query per row. The
compute does not show which views display the field, and a list view that adds
it later, in any module, multiplies the queries without an error. Run one
`_read_group()` over `self.ids` instead. A query per record is acceptable when
the field only shows on a form, where the compute runs on the one record the
form reads, or when each record queries a different model, which one
`_read_group()` cannot cover.

```python
from odoo import fields, models


class MyOrder(models.Model):
    _name = 'my.order'
    _description = 'My Order'

    ticket_count = fields.Integer(compute='_compute_ticket_count')

    def _compute_ticket_count(self) -> None:
        counts = dict(self.env['my.ticket']._read_group(
            [('order_id', 'in', self.ids)], ['order_id'], ['__count'],
        ))
        for order in self:
            # The group key is a real record; during onchange `order` is a
            # new record whose _origin is that record.
            order.ticket_count = counts.get(order._origin, 0)
```

When the counted records are a One2many of the model, `len(order.line_ids)`
also costs one query for the whole batch, because x2many values are fetched
for the prefetch set. It loads every line id and counts unsaved lines during
onchange; `_read_group()` loads only the counts and sees only what is in the
database. Use `len()` when records have tens of lines, `_read_group()` when
they have thousands.

Recordset helpers work on the prefetched cache:

```python
partners = orders.partner_id              # union of partners, duplicates removed
names = orders.mapped('partner_id.name')  # one name per distinct partner, not per order
open_lines = orders.line_ids.filtered(lambda line: line.qty_open > 0)
by_partner = orders.grouped('partner_id')
```

`mapped()` and `filtered()` run in Python. They only query the database for
fields not yet in cache, once per field and per 1000 records, never once per
record. `grouped()` partitions a recordset in memory without aggregating;
use `_read_group()` when you need sums or counts.

### Pattern 2: Fetch What the Loop Needs — `search_fetch()` and `fetch()`

```python
# search() selects ids only; the first field access then runs a second query
orders = self.env['my.order'].search([('state', '=', 'confirmed')])

# One query: search and load the listed fields into the cache
orders = self.env['my.order'].search_fetch(
    [('state', '=', 'confirmed')], ['partner_id', 'amount_total'],
)

# Existing recordset: load fields up front, including those with prefetch=False
orders.fetch(['partner_id', 'amount_total', 'attachment_data'])
```

`search_fetch(domain, field_names, offset, limit, order)` combines `search()`
and `fetch()` with the minimum number of queries. With `field_names=None` it
loads every accessible field marked `prefetch=True`. Both methods are private:
they are not callable over RPC.

Fields excluded from automatic prefetching: non-stored fields, fields without
a database column (x2many), manual (`x_`) fields, `Binary` fields, and any
field declared with `prefetch=False`. They are fetched on access, still for
the whole prefetch set.

`read(fields)` returns a list of dicts and also fetches only the listed fields.
Use it to serialize data; use `fetch()` when the code keeps working with
records.

`search([])` without a `limit` loads every id of the table. pylint-odoo
reports it as `no-search-all` (W8163, in the OCA mandatory set).

### Pattern 3: Batch Creates and Writes

```python
# One create() call per record: the whole create() pipeline runs per call
for vals in vals_list:
    self.env['my.order'].create(vals)

# One call: create() takes a list and inserts the rows 100 per INSERT
self.env['my.order'].create(vals_list)

# One write() per record: access checks, overrides and triggers run per call
for order in orders:
    order.write({'state': 'done'})

# One write() for the recordset
orders.write({'state': 'done'})
```

Pass the list to `create()` and call `write()` on the whole recordset when the
records get the same treatment, because the per-call work then runs once:
access rights and record rules, every override in the inheritance chain
(business logic, mail tracking), and dependency triggers. Call them per record
when each record needs its own step between calls, or when each record must
fail on its own inside a savepoint (`security.md`, Pattern 13).

The SQL changes less than the per-call work. `write()` only fills the cache;
the next flush sends one `UPDATE ... FROM (VALUES ...)` per set of changed
columns, 100 rows per query, even when every record got a different value
(`odoo/orm/models.py`, `_flush` and `_write_multi`). Writing a different value
per record in a loop therefore costs only the per-call work; group the records
by value and call `write()` once per group when that work is heavy.

A `search()` or `_read_group()` inside a write loop flushes the pending writes
on the fields it filters, sorts or groups by, which splits the batched UPDATE
into one per iteration. `cr.execute()` flushes nothing (Example 4).

### Pattern 4: Indexes for Searched, Sorted and Grouped Fields

```python
from odoo import fields, models


class MyOrder(models.Model):
    _name = 'my.order'
    _description = 'My Order'

    partner_id = fields.Many2one('res.partner', index=True)
    state = fields.Selection([('draft', 'Draft'), ('done', 'Done')], index=True)
    date_order = fields.Datetime(index=True)
    # most rows have no external reference
    external_ref = fields.Char(index='btree_not_null')
    # searched with ilike from the UI
    name = fields.Char(index='trigram')

    _partner_state_idx = models.Index('(partner_id, state)')
```

| `index=` value          | Index created                                                                 |
| ----------------------- | ----------------------------------------------------------------------------- |
| `True` or `'btree'`     | Standard B-tree. Equality, ranges, `ORDER BY`, Many2one lookups.              |
| `'btree_not_null'`      | B-tree `WHERE col IS NOT NULL`. Most values are NULL, or NULL is never searched. |
| `'trigram'`             | GIN with `gin_trgm_ops`, for `ilike` searches. Needs the `pg_trgm` extension; without it no index is created. |
| `False` / `None`        | No index (default).                                                           |

Every index slows down `INSERT`, `UPDATE` and `DELETE` and takes disk space.
Index a column when queries filter, sort or group on it and the table is large
enough for a sequential scan to show up (see Commands); leave it out on small
tables and on columns only displayed.

- Many2one fields are not indexed automatically, and PostgreSQL does not index
  foreign key columns either. Set `index=True` when the field is used in
  domains or groupings on a large table, or when its comodel records get
  deleted: without an index, each delete scans the whole referencing table to
  apply `ondelete`.
- On translated fields only `'trigram'` is supported; any other value is
  ignored with a warning.
- `company_dependent` fields default to `'btree_not_null'`.
- `index` has no effect on non-stored fields.
- Removing `index=` from a field does not drop the existing index: the
  registry keeps it and logs "Keep unexpected index". Drop it in a migration
  script.
- Composite and partial indexes are declared with `models.Index` (see
  `orm-models.md`).

---

## Decision Tree

```
Loop over self in a compute?             → Rely on prefetch; query per record only for a form-only field or a different model per record
Per-record count or sum shown in lists?  → One _read_group() over self.ids, then a dict lookup
Fields needed right after a search?      → search_fetch(domain, field_names)
Fields needed on an existing recordset?  → fetch(field_names)
Creating many records?                   → create(vals_list); per record only when each needs its own step or savepoint
Same value on many records?              → One write() on the recordset
Counting only?                           → search_count(domain); len(records) when the records are needed anyway
Only checking existence?                 → search_count(domain, limit=1) or search(domain, limit=1)
search([]) on a growing table?           → Add a domain or a limit (pylint-odoo no-search-all)
Aggregation in server code?              → _read_group(domain, groupby, aggregates)
Aggregation in web-client format?        → formatted_read_group(...)
Calling read_group()?                    → Deprecated in 19: _read_group() or formatted_read_group()
Query the ORM cannot express, or a measured hot path? → Raw SQL (Example 4); query safety in security.md
Computed field sorted or grouped?        → store=True, or a non-stored related field (19 joins through it)
Computed field searched only?            → store=True, or a search= method when its inputs change often
Computed field read in lists more often than its inputs change? → store=True
Computed field cheap, or its inputs written often? → store=False
Model with heavy columns, loop reads one field? → with_context(prefetch_fields=False)
Records browsed one by one?              → with_prefetch(ids) to share one prefetch set
Hundreds of thousands of records?        → Batches of ids: browse, fetch, invalidate per batch (Example 6)
```

`store=True` moves the cost from reading to writing: the value is recomputed
whenever a dependency is written, the column takes disk space, and the field
becomes searchable, sortable and groupable in SQL. `store=False` recomputes the
value on each read after the cache is invalidated, in batches over the
prefetch set.

---

## Code Examples

### Example 1: `search_count` vs `search` for Counting

```python
# Loads every id, then counts in Python
count = len(self.env['my.order'].search([('state', '=', 'done')]))

# Runs SELECT COUNT(*)
count = self.env['my.order'].search_count([('state', '=', 'done')])

# Stops counting at 1: enough to know whether any record matches
has_done = bool(self.env['my.order'].search_count([('state', '=', 'done')], limit=1))
```

Use `search_count()` when only the number is needed. When the code uses the
records afterwards, `len(records)` costs nothing more than the search it
already ran.

### Example 2: `_read_group` for Aggregation

`read_group()` is deprecated in 19 (`@api.deprecated` on
`odoo/orm/models.py:2754`): it still returns its old list of dicts and logs a
`DeprecationWarning` once per call site. Server code uses `_read_group()`:

```python
groups = self.env['my.order']._read_group(
    domain=[('state', '=', 'done')],
    groupby=['partner_id', 'date_order:month'],
    aggregates=['amount_total:sum', '__count'],
    order='amount_total:sum desc',
    limit=20,
)
for partner, month, total, order_count in groups:
    ...
```

- Each row is a tuple: the groupby values in order, then the aggregate values
  in order. A relational group value is a recordset that shares its prefetch
  set with the other rows.
- Aggregates are `'field:function'`, where function is one of `sum`, `avg`,
  `max`, `min`, `bool_and`, `bool_or`, `count`, `count_distinct`, `array_agg`,
  `array_agg_distinct` or `recordset`, plus the bare `'__count'`. `recordset`
  only applies to relational fields and `id`: `'id:recordset'` returns the
  records of each group.
- Date groupings take `hour`, `day`, `week`, `month`, `quarter` or `year`, and
  integer parts: `year_number`, `quarter_number`, `month_number`,
  `iso_week_number`, `day_of_year`, `day_of_month`, `day_of_week`,
  `hour_number`, `minute_number`, `second_number`.
- `order` may sort on aggregates; `having` filters groups with a domain over
  the aggregates.
- Access rights and record rules apply. `_read_group()` is private, so it is
  not exposed over RPC.

`formatted_read_group()` (defined by the `web` module) takes the same
arguments and returns the web client format: a list of dicts keyed by each
groupby and aggregate spec, plus `__extra_domain` for every group. Use it when
an RPC caller or a controller needs that format, and override it, not
`read_group()`, to change grouped list or pivot results.

### Example 3: Prefetch Control

```python
# Fetch only the accessed field instead of its whole prefetch group,
# still for every record of the prefetch set
names = [rec.name for rec in large_recordset.with_context(prefetch_fields=False)]

# Load the needed fields once, keep working with records
records.fetch(['name', 'state'])

# Re-attach records browsed one by one to a common prefetch set
messages = [self.browse(values['id']).with_prefetch(self.ids) for values in values_list]
```

Use `prefetch_fields=False` when the model has many or heavy stored columns
(`Text`, `Html`, JSON) and the loop reads one or two of them; otherwise keep
the default, which loads the prefetch group in the same query at no extra
round trip.

`with_prefetch(ids)` is a method, not a context key: it sets which record ids
are fetched together with the record (by default its own ids).

### Example 4: Raw SQL for Heavy Reports

Raw SQL is justified when the query needs what domains and `_read_group()`
cannot express (window functions, CTEs, recursive queries, joins between
unrelated tables, set-based updates over many rows), or when a measured hot
path spends its time in the ORM's per-record work. Otherwise use the ORM: the
OCA guideline "Do not bypass the ORM" has no lint message, so these criteria
are the check. Check `_read_group()` first: the report below is Example 2
grouped by partner only, plus a `RANK()` that `_read_group()` cannot compute.

```python
from odoo import models
from odoo.tools import SQL


class MyOrder(models.Model):
    _inherit = 'my.order'

    def _get_partner_ranking(self) -> list[dict]:
        # Raw SQL reads the database, not the cache: pending writes on these
        # fields would be missed without a flush
        self.flush_model(['partner_id', 'amount_total', 'state', 'company_id', 'active'])
        return self.env.execute_query_dict(SQL(
            """
            SELECT partner_id,
                   SUM(amount_total) AS total,
                   RANK() OVER (ORDER BY SUM(amount_total) DESC) AS ranking
              FROM %s
             WHERE state = %s
               AND active
               AND company_id = ANY(%s)
             GROUP BY partner_id
             ORDER BY ranking
             LIMIT %s
            """,
            SQL.identifier(self._table),
            'done',
            self.env.companies.ids,
            20,
        ))
```

What raw SQL costs, and what the code must do instead of the ORM:

- Flush before reading. `env.execute_query(sql)` (list of tuples) and
  `env.execute_query_dict(sql)` (list of dicts) flush only the fields attached
  to the `SQL` object with `to_flush=`; `cr.execute()` flushes nothing. Pass
  `to_flush=` or call `flush_model()` as above.
- Invalidate and notify after writing (Example 5).
- Access rights, record rules, field groups, translations and the `active`
  filter do not apply. Filter by company and visibility yourself, as the
  `WHERE` clause does above, or check access first (`security.md`, Pattern 8).
- Building the query safely (`SQL`, `SQL.identifier()`, `%%`) is in
  `security.md`, Pattern 8. pylint-odoo `sql-injection` (E8103, OCA mandatory)
  fails CI on queries built with `+`, `%` or f-strings.
- `= ANY(%s)` with a list also works with an empty list, where `IN %s` with an
  empty tuple is a syntax error.

### Example 5: Cache Consistency After a Raw SQL Write

```python
from odoo import models
from odoo.tools import SQL


class MyOrder(models.Model):
    _inherit = 'my.order'

    def _archive_stale_orders(self) -> None:
        # Flush before the UPDATE: invalidation flushes pending ORM writes,
        # and done afterwards they would overwrite the rows just updated
        self.flush_model(['active'])
        rows = self.env.execute_query(SQL(
            """
            UPDATE %s
               SET active = FALSE
             WHERE active
               AND create_date < NOW() - INTERVAL '90 days'
            RETURNING id
            """,
            SQL.identifier(self._table),
        ))
        orders = self.browse([order_id for order_id, in rows])
        orders.invalidate_recordset(['active'])
        # stored computed fields depending on `active` are recomputed only
        # if the framework is told which records changed
        orders.modified(['active'])
```

❌ Skipping `invalidate_recordset()` leaves the old value in the cache for the
rest of the transaction, and skipping `modified()` leaves stored computed
fields that depend on the column stale in the database. Nothing fails at the
UPDATE: the wrong values surface later, in other code.

The UPDATE also skips everything `write()` does: `write_date` and `write_uid`,
`write()` overrides, constraints, mail tracking. Use
`orders.write({'active': False})` when those matter; the raw UPDATE pays off
only when a measurement shows `write()`'s per-record work as the bottleneck.

`invalidate_model(fnames)`, `invalidate_recordset(fnames)` and
`env.invalidate_all()` flush pending writes before invalidating unless called
with `flush=False`. Invalidate only the fields and records the SQL touched:
invalidating a whole model or the whole cache makes every later access query
again.

### Example 6: Processing a Large Volume in Batches

The cache keeps every fetched value until the transaction ends or the cache is
invalidated. On hundreds of thousands of records, one recordset holds them all
in memory. Process the ids in batches and drop each batch from the cache:

```python
from odoo import models
from odoo.tools import split_every


class MyOrder(models.Model):
    _inherit = 'my.order'

    def _get_large_order_ids(self, order_ids: list[int], threshold: float) -> list[int]:
        large_ids: list[int] = []
        for batch_ids in split_every(10000, order_ids):
            orders = self.browse(batch_ids)
            orders.fetch(['amount_total', 'state'])
            large_ids.extend(
                order.id
                for order in orders
                if order.state == 'done' and order.amount_total > threshold
            )
            self.invalidate_model(['amount_total', 'state'])
        return large_ids
```

The batch size bounds memory, not queries: prefetching already reads 1000
records per query. Use batches when the set does not fit comfortably in a
worker's memory; otherwise one recordset is simpler.

A scheduled job over many records commits per batch with
`self.env['ir.cron']._commit_progress()` (see `actions.md`). It commits even
when called outside a cron, so call it from cron code only. Transaction
correctness is in `security.md`, Pattern 13: pylint-odoo `invalid-commit`
(E8102, OCA mandatory) reports `cr.commit()`. The OCA snippet that opens an
isolated cursor with `api.Environment.manage()` and `odoo.registry()` is
outdated: neither exists in 19; use `self.env.registry.cursor()`.

---

## Commands

```bash
# Log every SQL query with its duration (odoo.sql_db at DEBUG)
./odoo-bin -d mydb --log-sql
./odoo-bin -d mydb --log-level=debug_sql

# Count the queries of a code path (the shell runs code piped on stdin)
./odoo-bin shell -d mydb <<'EOF'
orders = env['my.order'].search([], limit=500)
before = env.cr.sql_log_count
orders.mapped('partner_id.name')
print(env.cr.sql_log_count - before)
EOF

# Tables scanned sequentially most often: candidates for an index
psql -d mydb -c "SELECT relname, seq_scan, idx_scan FROM pg_stat_user_tables ORDER BY seq_scan DESC LIMIT 20;"

# Slowest queries; needs pg_stat_statements in shared_preload_libraries
# and CREATE EXTENSION pg_stat_statements in the database
psql -d mydb -c "SELECT query, calls, total_exec_time, mean_exec_time FROM pg_stat_statements ORDER BY mean_exec_time DESC LIMIT 10;"
```

Odoo's profiler records queries and stack traces into `ir.profile` and shows
them as a speedscope flamegraph:

- Web requests: enable developer mode, then toggle **Enable profiling** in the
  developer tools (or set **Profiling enabled until** in Settings > General
  Settings > Performance), and toggle it again to profile your session.
- Python code: `with Profiler(): ...` from `odoo.tools.profiler`.
- Tests: `with self.profile(): ...`, and `with self.assertQueryCount(N): ...`
  to pin a query budget (see `testing.md`).

---

## Related

- `security.md`: building raw SQL safely, access rights and record rules that raw SQL bypasses, transactions and savepoints
- `actions.md`: scheduled actions and `_commit_progress()` for batch jobs
- `orm-models.md`: `models.Index` and `models.UniqueIndex` for composite and partial indexes
- `orm-fields.md`: `index`, `store`, `prefetch` and `compute` field options
- `orm-decorators.md`: `@api.depends` and `@api.model_create_multi`
- `orm-recordsets.md`: `mapped()`, `filtered()`, `grouped()`, domains, `sudo()`
- `testing.md`: `assertQueryCount()` and `@warmup` for query-budget tests (Pattern 7)
