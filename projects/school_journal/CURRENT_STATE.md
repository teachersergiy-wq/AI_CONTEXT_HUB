# Current State — School Journal

**Last updated:** 2026-12-27 19:04 (Europe/Kyiv). Only the present state is kept here; earlier versions are in git history.

**Status:** the class journal runs against the Supabase project `jhvlgjjpwtxpxmshdqza`. Code merged up to T-110 (PR #64, squash `894d385`), including T-100, T-101, the PC quick-entry grid (T-106), plan-inherited work types (T-107, T-109) and settings with themes (T-108); contract section 13 merged (PR #52). The data contract is `DATA_CONTRACT.md` (v1.4 + section 13) plus `docs/DATA_CONTRACT_T-097.md` in the app repository.

**Open now:**
- T-110 (start screen, week view, setup badge, theme cycle) DONE: PR #64 merged 2026-12-27. Pages deploy and the live screens are not verified.
- T-111 (journal list and larger grid, D14) PLANNED, no longer blocked.
- T-109 DONE (PR #63, `913625d`, migration applied 2026-12-27): day/week schedule return the work type from the lesson plan.
- T-105 (summary columns: topic, semester, year, attendance) — contract [PR #62](https://github.com/teachersergiy-wq/school_journal/pull/62) on `DATA_CONTRACT.md` adds section 14 (tables `topic_marks`, `summary_marks`, `grade_formulas`, column `lessons.control_weight`), marked PROPOSED. **Blocked on 5 owner decisions** (section 14.6, listed in `TASKS.md`). Grok does not start the migration before these are answered.
- T-108 (settings gear, sign-out, themes) DONE: PR #61 merged. The owner has not approved the palettes yet.
- T-101, T-102, T-103, T-104, T-106, T-107 DONE and merged; their live screens are not all verified (see below).
- Urgent: semester II starts 2027-01-11; its weekly schedule and non-working days were not entered at the last check (2026-12-26 22:31). Both can be entered in the app.
- Next coordinator: start with `HANDOFF_CLAUDE.md`.

## Setup data and app coverage (checked by Claude, 2026-12-26)
- `main` has forms for classes, students (add/rename/deactivate, paste/CSV import) and journals/subjects (T-100); forms for terms, non-working days and bells (T-101); the weekly schedule screen (T-102). Lesson generation and the topic editor work.
- Live data (counts read 2026-12-26 22:31): 6 classes, 81 active students, 4 subjects, 9 journals, 909 plan topics (all 9 journals have topics), 2 terms, 11 non-working days, 14 bell slots, 3 weekly schedule rows, 48 lessons. Earlier the same day: the weekly rows and non-working days covered semester I only.

## Repository and hosting
- `teachersergiy-wq/school_journal` — public; `main` requires pull requests. Commit messages start with an agent tag.
- GitHub Pages via Actions: `https://teachersergiy-wq.github.io/school_journal/`.
- Weekly database backup (T-043) confirmed working on 2026-12-23. The `SJ_BACKUP_DB_URL` secret must be a Session pooler URI (GitHub runners have no IPv6).

## Database (checked by Claude, 2026-12-26)
- Project `school_jurnal_supabase`, ref `jhvlgjjpwtxpxmshdqza`, Free, `eu-west-2`. The old project `dtpyvyedcptdkdsowmco` is lost (`MIGRATION_TO_NEW_SUPABASE.md`).
- At that check: 27 migrations, the last `20261226090000_t102_set_weekly_schedule` (applied on the owner's signal «застосовуй»). The T-109 migration was applied later (2026-12-27). T-105's migration is proposed only.
- `set_weekly_schedule`: SECURITY INVOKER; `authenticated` can execute, `anon` cannot. `supabase/tests/t102_set_weekly_schedule.sql` passed in a rolled-back transaction. A call through the Data API (with `safeupdate`) has not been tested.
- Security Advisor: only the leaked-password warning.
- `get_day_schedule` and `get_week_schedule` return every lesson of the date; `anon` cannot execute them (checked 2026-12-25).
- No unique constraint on `students` (nor on `classes` with an empty letter); not blocking for single-user access.

## Database (checked 2026-12-24, not rechecked)
- 20 public tables, all with Row-Level Security; all policies target `authenticated`; `anon` has no table privileges in `public`.
- One profile, role `owner`.

## Auth (owner's statement, 2026-12-09; not verified by Claude)
- New-user signup, manual linking and anonymous sign-ins are off; email confirmation is on; Site URL and Redirect URLs point to the Pages address.

## Not verified
- T-110: week cards on the phone, bottom «Тиждень», setup badge and theme cycle on the live app.
- T-105: contract (PR #62) not yet accepted by the owner.
- T-108: header and themes at 360px/≥1024px, sign-out and sign-in on the live app.
- T-106 live Supabase writes (quick journal entry) and owner's ≥1024px smoke test.
- Behavioural Row-Level Security re-run (T-023B).
- SQL test files `t072_lessons.sql`, `t094_replacements.sql` and `t097_outside_schedule.sql`.
- Two-teacher isolation (T-050).
- Whether a deactivated student disappears from the lesson window and the journal grid.
