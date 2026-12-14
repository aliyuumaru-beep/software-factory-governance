<!--
oais:version: 17
oais:edition: Community
oais:domain: Functional
oais:status: AI_GENERATED
oais:source: SRC-020,SRC-018
oais:lab_verified: true
oais:lab_date: 2026-12-14
oais:date: 2026-12-12
-->

# Odoo 17 — Project Management (Functional)

**Status:** AI_GENERATED — derived from official-docs/v17/functional/project/ (SRC-020) and OCA project index (SRC-018). NOT official Odoo documentation.
**Decision:** DEC-025
**Last updated:** 2026-12-12

---

## Overview

Odoo Project (`project`) implements a Kanban-based project management system. All work is broken down into **Tasks** organized on visual boards by stage. Projects can be linked to customers for profitability tracking, integrated with Timesheets (Enterprise or OCA) for time logging, and scoped with Milestones and planned dates.

---

## Core concepts

### Projects (`project.project`)

Key settings per project:

| Setting | Purpose |
|---------|---------|
| Name | Project label |
| Customer | Billing partner for profitability tracking |
| Project Manager | Responsible team member |
| Planned Date | Start and end date |
| Allocated Hours | Total budgeted hours |
| Tags | For filtering in dashboards |
| Company | Restricts visibility in multi-company setups |
| Favourite | Pin to My Favourites in Kanban |

Additional settings (depending on installed modules): Timesheets, Billing (invoicing tasks), Milestones, Documents integration.

---

### Tasks (`project.task`)

Tasks are the core work unit. Each task belongs to a project and a stage.

| Field | Purpose |
|-------|---------|
| Title | Task description |
| Assignee(s) | Responsible user(s) |
| Deadline | Due date |
| Tags | Categorisation |
| Priority (★) | Mark as important |
| Stage | Kanban column position |
| Planned Hours | Estimated effort |
| Sub-tasks | Hierarchical decomposition |
| Dependencies | Block/unblock by other tasks |

**Task statuses (Odoo 17):** In Progress, Changes Requested, Approved, Cancelled, Done — provide more granularity within a stage without moving the card.

---

### Stages

Stages are the Kanban columns. They are **shared across all projects** (global) unless configured as project-specific. Common default stages: To Do → In Progress → Done.

Stages can trigger:
- Email notifications on entry.
- Stage-specific folded state (collapsed column in Kanban).

---

### Task features

#### Recurring tasks
Tasks can be set to recur at a frequency (daily, weekly, monthly, etc.). On completion the task resets to the original stage and creates/updates the next deadline.

#### Sub-tasks
Tasks support hierarchical breakdown via sub-tasks (`parent_id`). Sub-tasks are shown on the parent task form. Sub-tasks can belong to a different project.

#### Task dependencies
When enabled (`Project → Configuration → Settings → Task Dependencies`), tasks can be blocked by other tasks. A blocked task shows a warning and cannot be moved to Done until blockers are resolved.

---

## Project Dashboard (`project.update`)

The Project Dashboard (`Project Updates`) tracks project health:
- Status: On Track / At Risk / Off Track.
- Progress percentage.
- Description and updates posted by the project manager.
- Timeline of updates visible to stakeholders.

---

## Integration points

| Module | Integration |
|--------|------------|
| Timesheets | Log time on tasks; actual vs planned hours |
| Sales | Link tasks to SO lines; invoice by timesheets |
| Invoicing | Bill customers for project time (hourly rate or fixed price) |
| Helpdesk (Enterprise) | Convert tickets to tasks |
| Documents | Attach documents to projects |
| Calendar | Task deadlines shown on calendar |

---

## OCA extensions (SRC-018)

OCA `project 17.0` adds 40 modules including: `project_stage_closed`, `project_task_default_stage`, `project_last_update`, `project_timeline`, `project_task_link`, `project_role`, `project_key`. Useful for closed stages, timeline views, task linking, and role-based assignment.

---

## SF Project Guidance

- For multi-project delivery contexts (SF governance, client projects): use **Task Dependencies** to link governance milestones.
- Use **Milestones** to mark phase completions (Phase 1 delivery, UAT sign-off) — visible in project reporting.
- Sub-tasks are ideal for breaking down WP-xxx items: each WP is a task; individual deliverables are sub-tasks.
- For time-billed client projects: integrate Timesheets + Sales invoicing with an hourly pricelist.
- Recurring tasks work well for scheduled governance reviews (weekly `gov status` checks, monthly OAIS maintenance).

---

## Lab Evidence

LAB_VERIFIED — 2026-12-14 (oais_lab, Odoo 17.0):

- **CLAIM-A**: `project.project` present; privacy_visibility field confirmed
- **CLAIM-B**: `project.task` present; stage_id confirmed; states: 01_in_progress, 02_changes_requested, 03_approved, 1_done, 1_canceled, 04_waiting_normal
- **CLAIM-C**: `project.task.type` model available

See `verified-findings/lab-verified/LAB-PRJ-002.md`.

## Sources

- SRC-020: `official-docs/v17/functional/project/` (project.rst, project_management.rst, project_dashboard.rst, tasks.rst + 5 task sub-pages — 9 RST files)
- SRC-018: `oca/v17/project/README.md` — OCA project module index (40 modules)
