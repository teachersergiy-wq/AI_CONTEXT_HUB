# TODO — School Journal

Open items only. Task statuses are in `TASKS.md`; the earlier list is in git history.

**Last updated:** 2027-01-01

## Owner
- [ ] Decide whether CSV export should include cancelled, replaced and future lessons.
- Second semester: `terms` row created (2027-01-11 – 2027-05-28), bell schedule corrected and copied to it — 1) 8:30–9:15 2) 9:25–10:10 3) 10:30–11:15 4) 11:35–12:20 5) 12:30–13:15 6) 13:25–14:10 7) 14:20–15:05 (owner, 2026-12-25; same for the whole year, first semester's slots 3–7 were wrong and have been corrected to match).
- First semester's weekly schedule (`schedule_entries`) replaced with the owner's real pattern (2026-12-26): Monday slot 2, Tuesday slot 4, Friday slot 1, for 2026-09-01–2026-12-24. The owner had only added three individual lessons by hand for the first week, which does not define a recurring pattern — there is no screen yet for editing `schedule_entries` (see stage 2 of `UI_REQUIREMENTS.md`); Claude entered it directly.
- [ ] Second semester's weekly schedule will be different from the first (owner, 2026-12-26) — not yet specified. Needed before `generate_lessons` can create any regular lessons for the second semester.
- [ ] Non-working days (`calendar_days`) for the second semester (holidays, spring break) not yet given.
- Browser checks: closed by the owner's decision on 2026-12-25; defects will be handled if found.
- D10 work order (desktop foundation → schedule/bell setup → desktop journal → desktop topics → phone polish): confirmed by the owner 2026-12-25. See `UI_REQUIREMENTS.md`.
- 2026-12-26: 5 leftover trial lessons in status cancelled/replaced (04.12, 07.12, 12.12, 13.12×2) deleted directly in the database at the owner's request — there is no delete action anywhere in the app for a lesson once it is cancelled or replaced (see the Quality item below).

- [ ] Check the weekly schedule screen (T-102) in the live app.
- [x] D19 (2027-01-01): semester and annual «сер.» formulas and presentation rules decided; see `DECISION_D19.md`.
- [x] T-125: merged ([school_journal PR #81](https://github.com/teachersergiy-wq/school_journal/pull/81), `dd2d941`, 2027-01-01). Visual check not performed (owner rule 2026-12-25).
- [ ] T-126: app implementation submitted for review ([PR #83](https://github.com/teachersergiy-wq/school_journal/pull/83)); CI passed. Browser verification at 360px/1280px remains unavailable.

- [ ] (Recheck: 909 plan topics in total on 2026-12-26.) Semester I: 105 plan topics for 48 lessons (algebra 8) — the list looks like a year plan; the owner decides whether part moves to semester II.

- [ ] Decide: remove the database account address from the current version of `MIGRATION_TO_NEW_SUPABASE.md` (public repository; git history would keep it). Offered by Claude 2026-12-26, not answered.

## Quality
- [ ] Minor from the T-101 review, not rechecked: the preview term picker disappears after the first preview; the shortened-day form may keep old times after a year or bell change; on wide screens the date field touches the «Назва» label.
- [ ] T-023B: behavioural Row-Level Security re-run, including `rls_checks.sql`.
- [ ] Run `t072_lessons.sql`, `t094_replacements.sql` and `t097_outside_schedule.sql` in rolled-back transactions.
- [ ] Move `docs/DATA_CONTRACT_T-097.md` into `DATA_CONTRACT.md` in the next contract version.
- [ ] Review Supabase Performance Advisor findings (not rechecked on the new database).
- [ ] Remove TRUNCATE, TRIGGER and REFERENCES from `authenticated` where not needed (Grok).
- [ ] Week-view bug (lessons spread across days): fixes merged in T-098 PR #51. Browser checks were closed by the owner on 2026-12-25; report a defect if the bug is still seen after the merge.
- [ ] No way in the app to delete a lesson once its status is cancelled or replaced: `getLessons` (the list used by the lesson-dates screen and its delete action) filters to `planned`/`held` only, and the planned-lessons screen that does show inactive lessons has no delete button. Needs a task card once T-098 clears.

## Deferred
- [ ] T-050: several teachers, including the two-teacher isolation test.
- [ ] Attendance and meals (T-011 and later).

## Known and accepted by the owner (2026-12-25)
- Pasted lesson-plan topics are not limited to 300 characters, and a leading number with a dot (for example «2.5») is partly removed. No change requested.
