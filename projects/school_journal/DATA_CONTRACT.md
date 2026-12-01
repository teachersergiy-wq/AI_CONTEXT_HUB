# DATA_CONTRACT — School Journal (Hub summary)

Status: **v0 ACCEPTED (2026-11-01); v1.1 ACCEPTED (2026-11-21); v1.2 ACCEPTED by the owner (2026-11-29).**
Scope: core + class journal (stage 1). Attendance/meals remain later priority.
The full field-level contract is maintained in `teachersergiy-wq/school_journal/DATA_CONTRACT.md`; the app-repository v1.2 replacement is tracked by T-081.

## v1.2 accepted — concise summary

The accepted v1.2 extends the contract with these entities and concepts:
- **Terms / semesters** — the teaching periods used to scope schedules and lessons.
- **Bell schedules** — the standard lesson start/end times for a term.
- **Non-teaching days** — holidays and breaks on which scheduled lessons are not generated.
- **Weekly schedules with effective dates** — recurring teacher/class/subject slots, valid from specified dates.
- **Lesson status, kind, and type** — distinguish held, planned, cancelled, replaced/substituted and the relevant lesson classification.
- **Lesson plans and topic shifting** — planned topics follow the accepted replacement/extra-lesson rules without changing held lessons.
- **Day exceptions** — date-specific schedule and bell-time overrides.

The owner also accepted default decisions O-1…O-5 on 2026-11-29:
1. A database check prevents two subjects of one class occupying the same slot.
2. The journal grid shows held and planned lessons through today; future lessons are available through a switch.
3. The no-assessments-for-an-absent-student rule is enforced in the database as well as the application.
4. Saturday lessons are allowed when the schedule contains entries.
5. A replaced or substituted lesson may have an optional note.

## Stable journal rules carried forward

- The absence marker `н` is lesson-specific and independent of daily attendance.
- Assessment kinds: `current`, `independent`, `control`, `thematic`, `board`; `current` is the default; grades use the 1–12 scale.
- Only the teacher chooses which assessment appears in a journal cell, or chooses none.
- Board assessment and board refusal are mutually exclusive.
- Journal uniqueness remains `(class_id, subject_id, teacher_id)`.
- Student data in development and tests must be synthetic only.
- Access is enforced by Supabase Row-Level Security; the app must not replace database authorization with client-side filtering.

## Database implementation note

Grok owns schema, migrations, RLS, seed data, and SQL views under `supabase/` in the app repository. The reported live T-069 implementation adds `journal_assessment_id`, `journal_value`, `journal_kind` to `v_lesson_window`, `in_journal` to assessment JSON, and authenticated RPCs `set_journal_mark(assessment_id)` and `clear_journal_mark(lesson_id, student_id)`. This implementation state is owner-reported for 2026-11-28 and is not independently re-queried in this Hub update.
