<!--
oais:version: 17
oais:edition: Community
oais:domain: Testing
oais:status: AI_GENERATED
oais:source: SRC-002
oais:date: 2026-12-12
oais:lab_verified: false
oais:lab_date: 2026-12-13
-->

# Odoo 17 — Testing

**Status:** AI_GENERATED — derived from `official-docs/v17/testing/testing.rst` (SRC-002). NOT official Odoo documentation.
**Decision:** DEC-025

---

## Overview

Odoo 17 provides three testing mechanisms covering different layers of the application stack. Each test type targets a distinct boundary: Python unit tests for model/business logic, JavaScript unit tests for frontend code in isolation, and integration tours for end-to-end user workflow validation. Source: `testing/testing.rst` (SRC-002).

---

## Key Concepts

### Python Unit Tests (`odoo.tests`)

Test modules are placed in a `tests/` sub-package within the module directory. The sub-package must be imported from `tests/__init__.py`; test modules not imported there will not be discovered or run.

Three base test classes are provided:

| Class | Description |
|-------|-------------|
| `odoo.tests.TransactionCase` | Each test method runs in its own transaction, rolled back after. Standard choice for model logic tests. |
| `odoo.tests.SingleTransactionCase` | All test methods share one transaction; not rolled back between methods. For tests that build on each other's state. |
| `odoo.tests.HttpCase` | Provides HTTP client and browser tour capabilities. Used for controller and UI integration tests. |

The `@odoo.tests.tagged` decorator allows selective test execution via `--test-tags` on the CLI.

### JavaScript Unit Tests

JS tests run via QUnit. Test files are discovered automatically from module assets; no special registration is needed beyond placing them in the correct asset bundle location.

### Integration Tours

Tours are JavaScript sequences that simulate user actions (clicks, form fills, navigation). They verify that the Python backend and JavaScript frontend communicate correctly end-to-end. Tours can be triggered from `HttpCase.browser_js()` in Python tests, or run manually from the debug menu.

---

## Architecture Notes

- Test discovery relies on the `tests/` package import chain — missing `__init__.py` entries silently exclude tests.
- `TransactionCase` is the safest default: each test is isolated and cannot corrupt state for subsequent tests.
- `HttpCase` tests are slower (browser startup cost) and should be reserved for critical user workflows, not model logic.
- Tagged tests (`@tagged('post_install', '-at_install')`) control when tests run relative to module installation; `post_install` tests run after all modules are installed, suitable for cross-module integration checks.

---

## SF Project Guidance

- All custom modules must have a `tests/` package with at least one `TransactionCase` covering the main business rule.
- Use `@tagged('post_install', '-at_install')` for tests that depend on modules installed after the custom module (e.g., testing a module that extends `sale.order` after `sale` is installed).
- Tour tests are required for any custom Odoo workflow presented to end users (role-based access, approval flows).

---

## Lab Evidence

Not lab-verified in Phase 5 — test framework classes exist in source but running test suites requires a fully-configured addon module. LAB-ORM-001 indirectly confirms the ORM foundation that tests rely on. Deferred to Phase 5b or Phase 6.

## Sources

- SRC-002 — `official-docs/v17/testing/testing.rst` (odoo/documentation@fbf3e3a6)
