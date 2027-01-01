# Current State — School Journal

**Last updated:** 2027-01-02 (Europe/Kyiv). Only the present state is kept here; earlier versions are in git history.

**Status:** the class journal runs against the Supabase project `jhvlgjjpwtxpxmshdqza`. App `main` includes T-128 (PR #86, merge `ae48dd0`) and the T-127 REWORK (PR #87, merge `703cd57d3b4ad3368c002cf63ddd16b0d152220c`, 2027-01-02); CI #528 passed on the PR head. The GitHub Pages deployment after these merges is not verified. The data contract on `main` is v1.7.

**Open now:**
- T-129 (list of grades behind each average) and T-130 (complete offline file list) are PLANNED.
- T-127 REWORK DONE: [school_journal PR #87](https://github.com/teachersergiy-wq/school_journal/pull/87) merged; footer font confirmed in demo, semester I, at 360px/1280px. See [task card](tasks/T-127.md).
- T-128 DONE: [school_journal PR #86](https://github.com/teachersergiy-wq/school_journal/pull/86) merged as `ae48dd0` after Claude's code review; 302/302 tests in CI. Caret position on a real phone is not verified. See [task handoff](tasks/T-128.md). No schema changes.
- T-127 DONE: [review](tasks/T-127_REVIEW.md); [school_journal PR #84](https://github.com/teachersergiy-wq/school_journal/pull/84) squash-merged as `f55c2085872ae6bc01bca833d4358596d574dd0d`. CI #508 passed (static checks, unit tests, build and Pages subpath). GitHub Pages deployment #75 succeeded on merge commit `f55c208`. No database/schema changes.
- T-126 ACCEPTED and merged: [school_journal PR #83](https://github.com/teachersergiy-wq/school_journal/pull/83), squash `a9578f8`.
- D19 (2027-01-01) defines semester and annual averages. T-125 DONE: [school_journal PR #81](https://github.com/teachersergiy-wq/school_journal/pull/81) merged after Claude's review; CI passed. Visual checks at 360px/1280px, the Pages deploy and live screens are not verified. No database/schema changes.
- T-105: contract (PR #62), database (PR #67, applied 2026-12-27) and app part MERGED ([PR #69](https://github.com/teachersergiy-wq/school_journal/pull/69), `8384449`; it includes the topic columns of PR #68, which was closed without merge). Claude reviewed #69 on 2026-12-28: the defect found (topic grades counted lessons not yet held) is fixed by [T-115](tasks/T-115.md) ([PR #72](https://github.com/teachersergiy-wq/school_journal/pull/72), `20bfce7`). Live screens not verified. Semester and year «сер.» formulas were subsequently defined by owner decision D19 (2027-01-01).
- D16 (journal grid on phone and PC): [T-113](tasks/T-113.md) and [T-114](tasks/T-114.md) ACCEPTED and merged ([PR #71](https://github.com/teachersergiy-wq/school_journal/pull/71), `e63c955`); checked by Claude in demo mode, not on a real phone or with live data.
- T-112 DONE: contract v1.5 merged.
- Term names no longer carry «[ДЕМО]»: «I семестр», «II семестр» (owner's request, 2026-12-27).
- T-111 DONE: PR #65 merged 2026-12-27 (208/208 tests run by Claude before the merge). The Pages deploy and the look at 360px/≥1024px are not verified.
- T-110 DONE: PR #64 merged. Pages deploy and the live screens are not verified.
- T-109 DONE (PR #63, `913625d`, migration applied 2026-12-27).
- T-108 DONE (PR #61). The owner has not approved the palettes yet.
- T-101, T-102, T-103, T-104, T-106, T-107 DONE and merged; their live screens are not all verified.
- Semester II starts 2027-01-11; its weekly schedule and non-working days were not entered at the last check (2026-12-26 22:31). The owner's priority (2026-12-27) is semester I; filling in semester II can wait until February.
- Next coordinator: start with `HANDOFF_CLAUDE.md`.

## Setup data and app coverage (checked by Claude, 2026-12-26)
- `main` has forms for classes, students (add/rename/deactivate, paste/CSV import) and journals/subjects (T-100); forms for terms, non-working days and bells (T-101); the weekly schedule screen (T-102). Lesson generation and the topic editor work.
- Live data (counts read 2026-12-26 22:31): 6 classes, 81 active students, 4 subjects, 9 journals, 909 plan topics (all 9 journals have topics), 2 terms, 11 non-working days, 14 bell slots, 3 weekly schedule rows, 48 lessons.
- Later read (2026-12-27, recorded in `tasks/T-105.md`): all 9 journals have weekly schedules and semester I lessons (405 up to 2026-12-31); no lesson records at that time.

## Repository and hosting
- `teachersergiy-wq/school_journal` — public; `main` requires pull requests. Commit messages start with an agent tag.
- GitHub Pages via Actions: `https://teachersergiy-wq.github.io/school_journal/`.
- Weekly database backup (T-043) confirmed working on 2026-12-23. The `SJ_BACKUP_DB_URL` secret must be a Session pooler URI (GitHub runners have no IPv6).

## Database (checked by Claude, 2026-12-26)
- Project `school_jurnal_supabase`, ref `jhvlgjjpwtxpxmshdqza`, Free, `eu-west-2`. The old project `dtpyvyedcptdkdsowmco` is lost (`MIGRATION_TO_NEW_SUPABASE.md`).
- At that check: 27 migrations, the last `20261226090000_t102_set_weekly_schedule`. The T-109 and T-105 migrations were applied later (2026-12-27).
- T-105 (2026-12-27): `lessons.control_weight`, `topic_marks`, `summary_marks`; `supabase/tests/t105_topic_summary_marks.sql` passed on the live database; afterwards 0 rows in both tables, no `control_weight` values, 405 lessons; `authenticated` has no TRUNCATE on the new tables. Security Advisor not rechecked after it.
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
- T-111: journal cards, the 1.5× desktop grid and the sticky student column and date row in a real browser.
- T-110: week cards on the phone, bottom «Тиждень», setup badge and theme cycle on the live app.
- T-108: header and themes at 360px/≥1024px, sign-out and sign-in on the live app.
- T-106 live Supabase writes (quick journal entry) and owner's ≥1024px smoke test.
- Behavioural Row-Level Security re-run (T-023B).
- SQL test files `t072_lessons.sql`, `t094_replacements.sql` and `t097_outside_schedule.sql`.
- Two-teacher isolation (T-050).
- Whether a deactivated student disappears from the lesson window and the journal grid.
