# TODO — School Journal

Open items only. Task statuses are in `TASKS.md`; the earlier list is in git history.

**Last updated:** 2026-12-25

## Owner
- [ ] Decide whether CSV export should include cancelled, replaced and future lessons.
- [ ] New dates for the demo term and schedule entry (they ended on 2026-12-24).
- [ ] D10: choose what comes after T-098 (schedule and bell setup, or desktop journal).
- Browser checks: closed by the owner's decision on 2026-12-25; defects will be handled if found.

## Quality
- [ ] T-023B: behavioural Row-Level Security re-run, including `rls_checks.sql`.
- [ ] Run `t072_lessons.sql`, `t094_replacements.sql` and `t097_outside_schedule.sql` in rolled-back transactions.
- [ ] Move `docs/DATA_CONTRACT_T-097.md` into `DATA_CONTRACT.md` in the next contract version.
- [ ] Review Supabase Performance Advisor findings (not rechecked on the new database).
- [ ] Remove TRUNCATE, TRIGGER and REFERENCES from `authenticated` where not needed (Grok).

## Deferred
- [ ] T-050: several teachers, including the two-teacher isolation test.
- [ ] Attendance and meals (T-011 and later).

## Known and accepted by the owner (2026-12-25)
- Pasted lesson-plan topics are not limited to 300 characters, and a leading number with a dot (for example «2.5») is partly removed. No change requested.
