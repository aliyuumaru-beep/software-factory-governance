<!--
oais:version: 17
oais:edition: Community
oais:domain: Functional
oais:status: AI_GENERATED
oais:source: SRC-019,SRC-017
oais:lab_verified: true
oais:lab_date: 2026-12-14
oais:date: 2026-12-12
-->

# Odoo 17 — Human Resources (Functional)

**Status:** AI_GENERATED — derived from official-docs/v17/functional/hr/ (SRC-019) and OCA hr index (SRC-017). NOT official Odoo documentation.
**Decision:** DEC-025
**Last updated:** 2026-12-12

---

## Overview

Odoo HR covers the full employee lifecycle: hiring, onboarding, attendance, leave management, appraisals, referrals, and fleet management. The Community edition covers all these modules; Payroll (`hr_payroll`) is **Enterprise-only** and is excluded from this OAIS (see `DOWNLOAD_FAILURES.md`).

---

## Employees (`hr`)

Employees (`hr.employee`) are the central HR record. Key fields:
- Personal info: name, job position, department, manager, work address.
- Work info: work location, work schedule, timezone.
- Private info (access-restricted): address, marital status, certificate, visa/permit.
- Resume tab: skills, experience, education.
- Settings tab: HR responsible, time zone, PIN (for kiosk).

**Departments** (`hr.department`): hierarchical org chart; each department has a manager.

**Job Positions** (`hr.job`): define roles; link to recruitment pipeline.

**Employee sub-pages (SRC-019):**
- `employees/new_employee` — full employee form walkthrough
- `employees/departments` — department management
- `employees/certifications` — certificate tracking
- `employees/offboarding` — archiving employees
- `employees/retention_report` — employee retention analytics

---

## Attendances (`hr_attendance`)

The Attendances app functions as a digital time clock:
- **Check-in/out**: employees can check in from the database or a kiosk device (kiosk mode).
- Every user can check in/out without needing Attendances app access; Attendances Administrator role required for full app access and reporting.
- **Kiosk Mode**: tablet/terminal interface at the workplace; employees check in by PIN, badge, or face recognition.
- **Reports**: hours worked, overtime, early departures.
- **Overtime**: configurable per employee work schedule; alerts on overtime or early departure.

**Access roles:** blank (no app access) vs Administrator (full access).

---

## Time Off (`hr_holidays`)

Centralised hub for all time-off:

| Feature | Description |
|---------|------------|
| Time off types | Leave types (annual, sick, etc.) with allocation and approval modes |
| Allocation | Manual or accrual-based; per employee, team, or company |
| Accrual plans | Progressive accrual (e.g. 1 day/month); configurable caps |
| Requests | Employee self-service request → manager approval flow |
| Public holidays | Country-specific holidays set company-wide |
| Reports | Days used, balance remaining, by leave type |

Time off types configuration: approval level (no validation, manager, HR), allocation mode (no allocation required, manager, HR, public), paid vs unpaid.

---

## Recruitment (`hr_recruitment`)

Kanban-based applicant pipeline (`hr.applicant`):

| Stage | Typical action |
|-------|---------------|
| New | Resume review |
| Initial Qualification | Phone screen |
| First Interview | Interview |
| Second Interview | Technical assessment |
| Contract Proposal | Offer sent |
| Contract Signed | Hired → employee created |

Stages are global (apply to all job positions) unless configured as job-specific. Automated emails per stage. The applicant flow is fully configurable.

**Job positions** (`hr.job`): define the opening; link to department; track expected new employees vs current headcount.

---

## Appraisals (`hr_appraisal`)

360° appraisal system:
- Appraisal templates with configurable question types.
- Employee self-assessment + manager assessment.
- Scheduled appraisals (periodic reminders to managers).
- Appraisal goals linked to employee's key objectives.
- Activity integration: each appraisal creates a scheduled activity.

---

## Referrals (`hr_referral`)

Employee referral program:
- Employees share job postings via social media or email.
- Referral points earned at each stage of the referred applicant's pipeline.
- Points redeemable for rewards configured in the app.
- Leaderboard for referral gamification.

---

## Fleet (`hr_fleet`)

Vehicle/fleet management:
- Track company vehicles (`fleet.vehicle`): model, state, licence plate, driver.
- **Contract alerts**: configurable days-before-end-of-contract email alert.
- **New Vehicle Request**: employee self-service vehicle request workflow.
- Costs tracking (fuel, services, contracts).
- Odometer logs.

---

## OCA extensions (SRC-017)

OCA `hr 17.0` adds 24 modules including: `hr_employee_firstname`, `hr_contract_reference`, `hr_employee_id`, `hr_holidays_public`, `hr_work_entry_overtime`, `hr_skills_survey`. Useful for extended employee fields, public holiday management, and skill survey integration.

---

## SF Project Guidance

- For WamaCare/NGO use case: configure **Time Off** with custom leave types (e.g. field work, training) and **Accrual Plans** for annual leave.
- Recruitment pipeline stages should be agreed with HR before deployment; stage names are global across all job positions.
- Always restrict access to the `Private Information` tab using `hr.group_hr_user` and `hr.group_hr_manager` groups.
- For attendance tracking in fieldwork contexts: enable kiosk mode on a dedicated tablet; configure a PIN for each employee.
- Payroll (Enterprise-only) is NOT available in Community builds; for payroll processing in Community, use OCA `l10n_ng_payroll` or similar localisation modules.

---

## Lab Evidence

LAB_VERIFIED — 2026-12-14 (oais_lab, Odoo 17.0):

- **CLAIM-A**: `hr.employee` present; job_id field confirmed
- **CLAIM-B**: `hr.department` present
- **CLAIM-C**: `hr.leave` NOT available from `hr` alone — requires `hr_holidays`

See `verified-findings/lab-verified/LAB-HR-002.md`.

## Sources

- SRC-019: `official-docs/v17/functional/hr/` (employees, attendances, time_off, recruitment, appraisals, referrals, fleet — 42 RST files)
- SRC-017: `oca/v17/hr/README.md` — OCA hr module index (24 modules)
