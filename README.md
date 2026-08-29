# Student Record Management System (SRMS)

A relational database for managing core academic data at an educational institution: students, teachers, courses, grades, and daily attendance. Built as a foundation a front-end app (web or desktop) can sit on top of, and as a practice project for relational modelling, joins, and referential integrity.

- **Database:** MySQL 8.0 (Community Edition)
- **Storage engine:** InnoDB
- **Character set:** utf8mb4 / utf8mb4_general_ci
- **Environment:** Development / Test

## Entity-Relationship Diagram

![ER Diagram](docs/er_diagram.png)

## Features

- Five core tables: `students`, `teachers`, `courses`, `grades`, `attendance`
- Foreign keys with sensible cascade rules (e.g. deleting a student cascades to their grades and attendance; removing a teacher just unassigns their courses)
- Composite and unique indexes tuned for the most common query patterns
- Three reporting views: student summary, course performance, attendance dashboard
- Stored procedures for enrollment, GPA estimation, and report card generation
- Triggers for auto-filling enrollment dates and validating referential integrity on grade entry
- A three-tier role setup (`admin`, `app_user`, `report_viewer`)

## Repo structure

```
sql/
  01_schema.sql                    -- database, tables, indexes
  02_seed_data.sql                 -- sample teachers, students, courses, grades, attendance
  03_views_procedures_triggers.sql -- reporting views, stored procedures, triggers
  04_sample_queries.sql            -- example reports and ad-hoc queries
  05_security_setup.sql            -- user roles and permissions
docs/
  documentation.docx               -- full technical documentation
  er_diagram.png                   -- entity-relationship diagram
```

## Setup

```bash
mysql -u root -p < sql/01_schema.sql
mysql -u root -p < sql/02_seed_data.sql
mysql -u root -p < sql/03_views_procedures_triggers.sql
mysql -u root -p < sql/05_security_setup.sql   # edit the CHANGE_ME_* passwords first
mysql -u root -p < sql/04_sample_queries.sql   # optional: run the example reports
```

## Scope

**In scope:** students, teachers, courses, grades, attendance.
**Out of scope (for now):** billing/fees, timetabling, and front-end user authentication — noted as future extensions.

## Full documentation

See [`docs/documentation.docx`](docs/documentation.docx) for the complete data dictionary, cascade rules, index rationale, security model, and backup/retention policy.

## Notes

- `estimated_gpa` in `sp_calculate_gpa` is a simple placeholder scale (`average / 10`), not a real institutional GPA formula.
- The passwords in `05_security_setup.sql` are placeholders — replace them before running.
- `sp_backup_database` logs a backup request; the actual `mysqldump` still needs to run from a terminal or scheduled job outside MySQL.
