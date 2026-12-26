# TODO — School Journal

Open items only. Task statuses are in `TASKS.md`; the earlier list is in git history.

**Last updated:** 2026-12-25

## Owner
- [ ] Decide whether CSV export should include cancelled, replaced and future lessons.
- Second semester: `terms` row created (2027-01-11 – 2027-05-28), bell schedule corrected and copied to it — 1) 8:30–9:15 2) 9:25–10:10 3) 10:30–11:15 4) 11:35–12:20 5) 12:30–13:15 6) 13:25–14:10 7) 14:20–15:05 (owner, 2026-12-25; same for the whole year, first semester's slots 3–7 were wrong and have been corrected to match).
- [ ] The weekly schedule (`schedule_entries`) is only valid through 2026-12-24 (`valid_to`) — nothing is set up for the second semester yet. Needs an owner decision: does the Tuesday/slot-3 Algebra lesson continue unchanged into the second semester (just extend `valid_to`), or does the weekly schedule change? Without this, `generate_lessons` will create zero regular lessons for the second semester.
- [ ] Non-working days (`calendar_days`) for the second semester (holidays, spring break) not yet given.
- Browser checks: closed by the owner's decision on 2026-12-25; defects will be handled if found.
- D10 work order (desktop foundation → schedule/bell setup → desktop journal → desktop topics → phone polish): confirmed by the owner 2026-12-25. See `UI_REQUIREMENTS.md`.

## Quality
- [ ] T-023B: behavioural Row-Level Security re-run, including `rls_checks.sql`.
- [ ] Run `t072_lessons.sql`, `t094_replacements.sql` and `t097_outside_schedule.sql` in rolled-back transactions.
- [ ] Move `docs/DATA_CONTRACT_T-097.md` into `DATA_CONTRACT.md` in the next contract version.
- [ ] Review Supabase Performance Advisor findings (not rechecked on the new database).
- [ ] Remove TRUNCATE, TRIGGER and REFERENCES from `authenticated` where not needed (Grok).
- [ ] Investigate reported week-view bug (lessons for one day appearing spread across the following days) — code review (schedule.js, main.js, CSS) found no cause; owner asked to retest after a hard refresh / incognito before filing as a real bug.

## Deferred
- [ ] T-050: several teachers, including the two-teacher isolation test.
- [ ] Attendance and meals (T-011 and later).

## Known and accepted by the owner (2026-12-25)
- Pasted lesson-plan topics are not limited to 300 characters, and a leading number with a dot (for example «2.5») is partly removed. No change requested.
