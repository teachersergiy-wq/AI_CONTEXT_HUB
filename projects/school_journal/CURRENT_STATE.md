# Current State — School Journal

**Last updated:** 2026-12-26 20:00 (Europe/Kyiv). Only the present state is kept here; earlier versions are in git history.

**Status:** the class journal runs against the Supabase project `jhvlgjjpwtxpxmshdqza`. Code merged up to T-100 (PR #53, `b3ea527`) and T-102 part 1 (PR #54, `0d9ce79`); contract section 13 merged (PR #52). The data contract is `DATA_CONTRACT.md` (v1.4 + section 13) plus `docs/DATA_CONTRACT_T-097.md` in the app repository.

**Open now:**
- T-101 (semesters/non-working days/bells): [PR #55](https://github.com/teachersergiy-wq/school_journal/pull/55), head `f00ac71`, not merged. REVIEW: Claude's last verdict was REWORK on `290c437`; the newer fixes are not yet reviewed.
- T-102 part 1 DONE (merged and applied). Part 2 (app grid) PLANNED, unblocked.
- T-103 (setup wizard) PLANNED.
- Urgent: semester II starts 2027-01-11; its weekly schedule and non-working days are not entered.
- Owner still needs to browser-test T-100 screens at 360px and ≥1024px; whether a deactivated student disappears from the lesson window and journal grid is not verified.
- Next coordinator: start with `HANDOFF_CLAUDE.md`.

## Setup data and app coverage (checked by Claude, 2026-12-26)
- `main` has forms for classes, students (add/rename/deactivate, paste/CSV import) and journals/subjects (T-100); no forms yet for terms, non-working days, bells (in PR #55) or the weekly schedule. Lesson generation and the topic editor work.
- Live data: 2 terms; 11 non-working days (semester I); class 8А (10 students); 1 journal (algebra); bells for both terms; 3 weekly schedule rows (semester I only); 48 lessons; 105 plan topics in semester I.

## Repository and hosting
- `teachersergiy-wq/school_journal` — public; `main` requires pull requests. Commit messages start with an agent tag.
- GitHub Pages via Actions: `https://teachersergiy-wq.github.io/school_journal/`.
- Weekly database backup (T-043) confirmed working on 2026-12-23. The `SJ_BACKUP_DB_URL` secret must be a Session pooler URI (GitHub runners have no IPv6).

## Database (checked by Claude, 2026-12-26)
- Project `school_jurnal_supabase`, ref `jhvlgjjpwtxpxmshdqza`, Free, `eu-west-2`. The old project `dtpyvyedcptdkdsowmco` is lost (`MIGRATION_TO_NEW_SUPABASE.md`).
- 27 migrations; the last is `20261226090000_t102_set_weekly_schedule` (applied 2026-12-26 on the owner's signal «застосовуй»).
- `set_weekly_schedule`: SECURITY INVOKER; `authenticated` can execute, `anon` cannot. `supabase/tests/t102_set_weekly_schedule.sql` passed in a rolled-back transaction; schedule rows unchanged (hash compared). A call through the Data API (with `safeupdate`) has not been tested.
- Security Advisor: only the leaked-password warning.
- `get_day_schedule` and `get_week_schedule` return every lesson of the date; `anon` cannot execute them (checked 2026-12-25).
- No unique constraint on `students` (nor on `classes` with an empty letter); not blocking for single-user access.

## Database (checked 2026-12-24, not rechecked)
- 20 public tables, all with Row-Level Security; all policies target `authenticated`; `anon` has no table privileges in `public`.
- One profile, role `owner`.

## Auth (owner's statement, 2026-12-09; not verified by Claude)
- New-user signup, manual linking and anonymous sign-ins are off; email confirmation is on; Site URL and Redirect URLs point to the Pages address.

## Not verified
- Behavioural Row-Level Security re-run (T-023B).
- SQL test files `t072_lessons.sql`, `t094_replacements.sql` and `t097_outside_schedule.sql`.
- Two-teacher isolation (T-050).
- Whether a deactivated student disappears from the lesson window and the journal grid.
