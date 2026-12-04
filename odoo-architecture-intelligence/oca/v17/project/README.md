# OCA Modules — Odoo 17 Project

<!--
oais:version: 17
oais:edition: Community
oais:domain: Project
oais:status: RETRIEVED
oais:source: SRC-018
oais:date: 2026-12-04
-->

**Status:** RETRIEVED — verified against `OCA/project@5dd0fcab`
**Odoo Version:** 17
**Decision:** DEC-023
**Last updated:** 2026-12-04
**Upstream:** `OCA/project@5dd0fcabe8b544ffa88423a72a4c8f20f387d552`

---

## Repository: OCA/project

Module directories at commit `5dd0fcab`:

| Module | Description |
|--------|-------------|
| `project_administrator_restricted_visibility` | Restrict project-admin visibility to only their assigned projects |
| `project_analytic_code` | Add analytic account code to projects for cost/revenue reporting |
| `project_crm_postsale_automation` | Auto-create a project when a CRM opportunity is marked won |
| `project_department` | Associate projects with HR departments |
| `project_group` | Group related projects under a named grouping header |
| `project_group_hr_timesheet` | Show timesheet summary aggregated at the project-group level |
| `project_hr` | Link projects directly to HR employee records |
| `project_key` | Assign a short alphanumeric key/code identifier to each project |
| `project_merge` | Merge two or more projects (and their tasks) into a single project |
| `project_milestone_status` | Add status tracking to project milestones |
| `project_parent` | Organise projects in a parent-child hierarchy |
| `project_parent_task_filter` | Filter tasks by parent project in task kanban/list views |
| `project_portal_task_visibility` | Control which tasks are visible to portal (external) users |
| `project_purchase_link` | Link purchase order lines directly to project tasks |
| `project_risk` | Identify, track, and manage project-level risks |
| `project_role` | Define and assign team-member roles within a project |
| `project_sequence` | Auto-assign a sequence number to projects for ordering |
| `project_status` | Add configurable status stages (e.g. On track / At risk) to projects |
| `project_tag_hierarchy` | Organise project tags in a parent-child hierarchy |
| `project_task_add_very_high` | Add a "Very High" priority level to task priority selection |
| `project_task_code` | Auto-generate a unique code for each task (e.g. PROJ-001) |
| `project_task_default_stage` | Set a default kanban stage for new tasks per project |
| `project_task_description_template` | Populate task description from a reusable template on creation |
| `project_task_material` | Track materials and consumables used on a task |
| `project_task_name_with_id` | Display task name prefixed with its task code/ID |
| `project_task_note` | Add a separate internal-note field to tasks (distinct from description) |
| `project_task_pull_request` | Link tasks to external source-control pull requests |
| `project_task_recurring_activity` | Schedule recurring follow-up activities on tasks |
| `project_task_related` | Mark tasks as related to each other (cross-reference links) |
| `project_task_stage_mgmt` | Manage allowed stage transitions with configurable constraints |
| `project_task_stage_state` | Map kanban stages to standard open/in-progress/done states |
| `project_task_tag` | Add a secondary free-text tag field to tasks |
| `project_template` | Create reusable project templates with predefined task structures |
| `project_timeline` | Gantt/timeline view for visualising task schedules |
| `project_timeline_hr_timesheet` | Overlay timesheet entries on the project timeline view |
| `project_timesheet_time_control` | Start/stop timer button for recording timesheets on tasks |
| `project_type` | Classify projects by type (e.g. internal, customer, R&D) |
| `project_version` | Track project versions and planned release milestones |
| `sale_project_reimbursement_cost` | Reimburse task material costs by linking them to sale order lines |
| `sale_project_task_recurrency` | Recurrently generate sales-linked tasks from subscription orders |

**Source:** `gh api repos/OCA/project/contents?ref=5dd0fcabe8b544ffa88423a72a4c8f20f387d552 --jq '.[] | select(.type=="dir") | .name'`

---

### References

SRC-018, DEC-023

## Notes

Modules listed are directory names from `OCA/project@5dd0fcabe8b544ffa88423a72a4c8f20f387d552`.
Module descriptions are inferred from directory names; not sourced from individual module
`README.md` or `__manifest__.py` files. Suitability for specific projects requires individual
assessment. See `solution-assessment/by-domain/project/` for project-specific assessments.
