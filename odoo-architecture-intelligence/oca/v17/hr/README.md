# OCA Modules — Odoo 17 HR

<!--
oais:version: 17
oais:edition: Community
oais:domain: HR
oais:status: RETRIEVED
oais:source: SRC-017
oais:date: 2026-12-04
-->

**Status:** RETRIEVED — verified against `OCA/hr@f4e0c5e1`
**Odoo Version:** 17
**Decision:** DEC-023
**Last updated:** 2026-12-04
**Upstream:** `OCA/hr@f4e0c5e141ddfaca9ba909aa39f90bbaf3f1145f`

---

## Repository: OCA/hr

Module directories at commit `f4e0c5e1`:

| Module | Description |
|--------|-------------|
| `hr_accident` | Track and manage workplace accident records per employee |
| `hr_announcement` | Post internal HR announcements visible to employees |
| `hr_contract_bonus` | Add bonus and commission lines to employee contracts |
| `hr_course` | Track employee training courses and certification history |
| `hr_department_code` | Add a short code/reference field to HR departments |
| `hr_employee_age` | Display employee age computed automatically from birth date |
| `hr_employee_calendar_planning` | Plan and assign individual work schedules per employee |
| `hr_employee_document` | Store and manage documents attached to employee records |
| `hr_employee_document_from_applicant` | Copy applicant attachments to the employee record on hire |
| `hr_employee_firstname` | Split employee name into separate first-name and last-name fields |
| `hr_employee_id` | Add a unique identification number field to employees |
| `hr_employee_language` | Record employee language skills and proficiency levels |
| `hr_employee_medical_examination` | Track periodic medical examination dates and results |
| `hr_employee_partner_external` | Link an employee to an external (non-portal) res.partner |
| `hr_employee_ppe` | Manage personal protective equipment (PPE) assignments per employee |
| `hr_employee_relative` | Record family members and dependants for each employee |
| `hr_employee_second_lastname` | Add a second surname field to employee records |
| `hr_employee_ssn` | Store national ID / social security number on the employee record |
| `hr_job_category` | Classify job positions into named professional categories |
| `hr_personal_equipment_request` | Request personal equipment through a structured HR workflow |
| `hr_personal_equipment_request_tier_validation` | Add multi-tier approval to personal equipment requests |
| `hr_professional_category` | Define and assign professional classification categories to employees |
| `hr_study` | Record employee educational background and study qualifications |
| `hr_work_entry_profile` | Define reusable work-entry type profiles for payroll computation |

**Source:** `gh api repos/OCA/hr/contents?ref=f4e0c5e141ddfaca9ba909aa39f90bbaf3f1145f --jq '.[] | select(.type=="dir") | .name'`

---

### References

SRC-017, DEC-023

## Notes

Modules listed are directory names from `OCA/hr@f4e0c5e141ddfaca9ba909aa39f90bbaf3f1145f`.
Module descriptions are inferred from directory names; not sourced from individual module
`README.md` or `__manifest__.py` files. Suitability for specific projects requires individual
assessment. See `solution-assessment/by-domain/hr/` for project-specific assessments.
