# Current State — School Journal

**Last updated:** 2026-12-27 10:57 (Europe/Kyiv). Only the present state is kept here; earlier versions are in git history.

**Status:** the class journal runs against the Supabase project `jhvlgjjpwtxpxmshdqza`. Code merged up to T-108 (PR #61, squash `4ceddb7`), including T-100, T-101, the PC quick-entry grid (T-106), plan-inherited work types (T-107) and settings with themes (T-108); contract section 13 merged (PR #52). The data contract is `DATA_CONTRACT.md` (v1.4 + section 13) plus `docs/DATA_CONTRACT_T-097.md` in the app repository.

**Open now:**
- T-109 DONE (PR #63, `913625d`, migration applied 2026-12-27): day/week schedule return the work type from the lesson plan. D14 app tasks T-110 (start screen, week) and then T-111 (journals, grid) are PLANNED.
- T-105 (summary columns: topic, semester, year, attendance) — contract step: Claude opened [PR #62](https://github.com/teachersergiy-wq/school_journal/pull/62) on `DATA_CONTRACT.md`, adding section 14 (new tables `topic_marks`, `summary_marks`, `grade_formulas`, column `lessons.control_weight`), marked PROPOSED, not ACCEPTED. `mergeable_state: clean`, no `supabase/` changes. **Blocked on 5 owner decisions** (section 14.6, also listed in `tasks/T-105.md` and `TASKS.md`): semester vs. cumulative «Пропуски»; the «Зошит» formula when no homework was set for a topic; whether all cells stay blank for a fully missed topic; whether the formula editor (`grade_formulas`) is needed now or fixed formulas suffice; where the first topic of the year/semester starts. Grok does not start the migration before these are answered.
- T-108 (settings gear, sign-out, light/dark/colour themes) DONE: PR #61 merged. Pages deploy, the screens at 360px/≥1024px and sign-out on the live app are not verified; the owner has not approved the palettes yet.
- T-107 (work type inherited from the lesson plan) merged into `main` (squash `26acd09`). Home and week screens (`get_day_schedule`/`get_week_schedule`) were explicitly out of scope and still don't show the inherited type.
- T-106 (PC quick journal entry) merged into `main` (squash `514fc65`). Live Supabase writes through the quick-entry UI and the owner's ≥1024px smoke test are still not exercised/verified.
- T-101 (semesters/non-working days/bells) DONE: PR #55 merged (`d331789`). 141/141 tests run locally on `main`; Pages deploy and the screen on the live app not checked by Claude.
- T-102 (weekly schedule) DONE: PR #54 (applied) and PR #56 merged. The screen on the live app and a `set_weekly_schedule` call through the Data API are not verified.
- T-103 (setup wizard) DONE: PR #57 merged (`cd00a65`). The live app is not verified.
- PC journal grid (D13): T-104, T-106, T-107, T-108 all DONE and merged; T-105 contract PROPOSED (PR #62), app/database parts PLANNED after.
- Urgent: semester II starts 2027-01-11; its weekly schedule and non-working days were not entered at the last check (2026-12-26 22:31). Both can now be entered in the app.
- Owner still needs to browser-test T-100 screens at 360px and ≥1024px; whether a deactivated student disappears from the lesson window and journal grid is not verified.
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
- 27 migrations; the last is `20261226090000_t102_set_weekly_schedule` (applied 2026-12-26 on the owner's signal «застосовуй»). T-106, T-107 and T-108 (all merged) made no migration changes. T-105's migration (new tables 4.21–4.23, column `lessons.control_weight`) is proposed only (PR #62), not yet accepted or applied.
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
- T-105: contract (PR #62) not yet accepted by the owner; 5 open questions in section 14.6 block Grok's migration.
- T-108: header and themes at 360px/≥1024px, sign-out and sign-in on the live app.
- T-106 live Supabase writes (quick journal entry) and owner's ≥1024px smoke test.
- T-107: home and week screens (`get_day_schedule`/`get_week_schedule`) do not yet show the plan-inherited work type — out of scope for that card.
- Behavioural Row-Level Security re-run (T-023B).
- SQL test files `t072_lessons.sql`, `t094_replacements.sql` and `t097_outside_schedule.sql`.
- Two-teacher isolation (T-050).
- Whether a deactivated student disappears from the lesson window and the journal grid.
