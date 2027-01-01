# Current State — School Journal

**Last updated:** 2027-01-02 00:50 (Europe/Kyiv). Only the present state is kept here; earlier versions are in git history.

**Status:** the class journal runs against the Supabase project `jhvlgjjpwtxpxmshdqza`. App `main` is at `703cd57d3b4ad3368c002cf63ddd16b0d152220c` (T-127 REWORK, PR #87, after T-128, PR #86); CI #528 passed on the PR #87 head. The GitHub Pages deployment after these merges is not verified. The data contract on `main` is v1.7.

**Open now:**
- T-130 (complete offline file list): [school_journal PR #88](https://github.com/teachersergiy-wq/school_journal/pull/88) open, head `e12418eb94218b23cb433e59142059c12a1fd322`, CI green. Not reviewed by Claude, not merged; the offline start in a browser has not been checked by Claude. No schema changes. See [task card](tasks/T-130.md).
- T-129 (list of grades behind each average, [D20](DECISION_D20.md)) is PLANNED.
- Hub [PR #45](https://github.com/teachersergiy-wq/AI_CONTEXT_HUB/pull/45) (moves the T-124 row in `TASKS.md`) is open, accepted by Claude, waits for the owner's «зливай».
- Hub PRs #44, #42, #33 and #30 were closed without merge on 2027-01-02 (obsolete).

**Recently done:**
- T-127 and T-127 REWORK: app PR #84 and PR #87 merged. See [task card](tasks/T-127.md).
- T-128: app PR #86 merged as `ae48dd0`. Caret position on a real phone is not verified.
- T-125 (D19 semester and annual averages, PR #81) and T-126 (PR #83) merged. Visual checks and live screens of T-125 are not verified.
- T-105 to T-124: statuses are in `TASKS.md`. Live screens are not all verified.
- The owner has not approved the T-108 palettes yet.
- Semester II starts 2027-01-11. Its weekly schedule will be known at the end of January 2027 (owner, 2027-01-01); its non-working days were not entered at the last check (2026-12-26). The owner's priority (2026-12-27) is semester I.
- Next coordinator: start with `HANDOFF_CLAUDE.md`.

## Setup data and app coverage (checked by Claude, 2026-12-26)
- `main` has forms for classes, students (add/rename/deactivate, paste/CSV import) and journals/subjects (T-100); forms for terms, non-working days and bells (T-101); the weekly schedule screen (T-102). Lesson generation and the topic editor work.
- Live data (counts read 2026-12-26 22:31): 6 classes, 81 active students, 4 subjects, 9 journals, 909 plan topics (all 9 journals have topics), 2 terms, 11 non-working days, 14 bell slots, 3 weekly schedule rows, 48 lessons.
- Later read (2026-12-27, recorded in `tasks/T-105.md`): all 9 journals have weekly schedules and semester I lessons (405 up to 2026-12-31); no lesson records at that time.

## Repository and hosting
- `teachersergiy-wq/school_journal` — public; `main` requires pull requests. Commit messages start with an agent tag.
- GitHub Pages via Actions: `https://teachersergiy-wq.github.io/school_journal/`.
- Weekly database backup (T-043) confirmed working on 2026-12-23. The `SJ_BACKUP_DB_URL` secret must be a Session pooler URI (GitHub runners have no IPv6).

## Database
- Project `school_jurnal_supabase`, ref `jhvlgjjpwtxpxmshdqza`, Free, `eu-west-2`. The old project `dtpyvyedcptdkdsowmco` is lost (`MIGRATION_TO_NEW_SUPABASE.md`).
- Migration list read by Claude 2027-01-02: 31 migrations, the last `20261231231722_t121_homework_text_hold_future`; it includes T-105, T-109 and T-118.
- T-105 (2026-12-27): `lessons.control_weight`, `topic_marks`, `summary_marks`; `supabase/tests/t105_topic_summary_marks.sql` passed on the live database; `authenticated` has no TRUNCATE on the new tables.
- `set_weekly_schedule` (checked 2026-12-26): SECURITY INVOKER; `authenticated` can execute, `anon` cannot. `supabase/tests/t102_set_weekly_schedule.sql` passed in a rolled-back transaction. A call through the Data API (with `safeupdate`) has not been tested.
- Security Advisor (2026-12-26, not rechecked after later migrations): only the leaked-password warning.
- `get_day_schedule` and `get_week_schedule` return every lesson of the date; `anon` cannot execute them (checked 2026-12-25).
- No unique constraint on `students` (nor on `classes` with an empty letter); not blocking for single-user access.
- Checked 2026-12-24, not rechecked: 20 public tables, all with Row-Level Security; all policies target `authenticated`; `anon` has no table privileges in `public`; one profile, role `owner`.

## Auth (owner's statement, 2026-12-09; not verified by Claude)
- New-user signup, manual linking and anonymous sign-ins are off; email confirmation is on; Site URL and Redirect URLs point to the Pages address.

## Not verified
- T-111: journal cards, the 1.5× desktop grid and the sticky student column and date row in a real browser.
- T-110: week cards on the phone, bottom «Тиждень», setup badge and theme cycle on the live app.
- T-108: header and themes at 360px/≥1024px, sign-out and sign-in on the live app.
- T-106 live Supabase writes (quick journal entry) and owner's ≥1024px smoke test.
- Behavioural Row-Level Security re-run (T-023B).
- SQL test files `t072_lessons.sql`, `t094_replacements.sql` and `t097_outside_schedule.sql`.
- Two-teacher isolation (T-050).
- Whether a deactivated student disappears from the lesson window and the journal grid.
