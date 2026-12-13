<!--
oais:version: 17
oais:edition: Community
oais:domain: Performance
oais:status: AI_GENERATED
oais:source: SRC-006
oais:date: 2026-12-12
oais:lab_verified: false
oais:lab_date: 2026-12-13
-->

# Odoo 17 — Performance

**Status:** AI_GENERATED — derived from `official-docs/v17/performance/performance.rst` (SRC-006). NOT official Odoo documentation.
**Decision:** DEC-025

---

## Overview

Odoo 17 provides a built-in profiling tool (`odoo.tools.profiler.Profiler`) for capturing SQL queries and Python stack traces during execution. The profiler integrates with the Speedscope visualizer for flamegraph analysis and can be used from both the UI (developer mode) and Python code (as a context manager). Source: `performance/performance.rst` (SRC-006).

---

## Key Concepts

### Profiler (`odoo.tools.profiler.Profiler`)

The profiler records execution data into `ir.profile` records grouped by profiling session.

**Two activation modes:**

| Mode | Use Case |
|------|----------|
| UI activation (developer mode) | Profiling web requests; records all requests until disabled |
| Python `with Profiler():` | Profiling a specific method, compute field, or test |

**Collectors** control what is recorded:
- `sql` — records executed SQL queries (default on)
- `PeriodicCollector(interval=0.1)` — samples Python stack traces every 0.1 seconds (default on)
- Additional collectors can be passed to the `Profiler()` constructor

**Test integration:** `self.profile()` shorthand available in test classes. When combined with `@warmup` and `@users` decorators, all test method executions are grouped into a single profiling session.

**Execution context:** Use `ExecutionContext(key=value)` as a nested context manager to break down repeated calls into distinct named frames in Speedscope output.

### Speedscope Integration

Profiling results stored in `ir.profile` can be opened in the integrated Speedscope flamegraph viewer, allowing visual identification of hot code paths and slow queries.

### `assertQueryCount`

Test utility for asserting SQL query count thresholds:

```python
with self.profile():
    with self.assertQueryCount(__system__=1211):
        do_stuff()
```

Note: `Profiler` must wrap `assertQueryCount` to capture queries made during context manager exit (flush).

---

## Architecture Notes

- The profiler is **disabled** on Odoo Online (SaaS) — available on Community self-hosted and Odoo.sh only.
- Profiling is enabled per-database (global) and then per-session (user). Both must be active.
- `ir.profile` records accumulate; they should be pruned or archived after analysis.
- Flamegraph analysis is the recommended first step when investigating a performance regression — identify the hottest function or SQL query before making any change.

---

## Common Performance Patterns

- **Computed field dependency chain:** Excessive `@api.depends` chains trigger cascading recomputation. Profile to identify the trigger.
- **N+1 query problem:** `for record in records: record.related_field` causes one query per record. Use `records.mapped('related_field')` or prefetch.
- **Prefetch groups:** Odoo's ORM batches field reads in groups of 1000 by default. Custom `_prefetch_ids` overrides this for custom batch sizes.
- **Search performance:** Avoid `domain` with Python-side filtering (`filtered()`) when a database index on the field can resolve it. Check `source-code-refs/v17/community/models.py` for index annotations.

---

## SF Project Guidance

- Run `gov review` with performance-sensitive modules enabled in a profiling session before shipping.
- Any custom module that adds computed fields to high-volume models (e.g., `stock.move`, `account.move.line`) must include a query-count assertion in its test suite.
- When a custom view loads slowly, profile before optimising — the bottleneck is usually SQL, not Python.

---

## Lab Evidence

Not lab-verified in Phase 5 — the Odoo profiler (`odoo.tools.profiler`) requires a configured database with workload to generate meaningful data. Deferred to Phase 5b or Phase 6.

## Sources

- SRC-006 — `official-docs/v17/performance/performance.rst` (odoo/documentation@fbf3e3a6)
- SRC-001 — `source-code-refs/v17/community/models.py` (odoo/odoo@396bbff) — ORM prefetch patterns
