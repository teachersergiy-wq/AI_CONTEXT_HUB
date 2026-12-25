# TODO — School Journal

Open items only. Task statuses are in `TASKS.md`; the earlier list is in git history.

**Last updated:** 2026-12-25

## Application
- [ ] T-098: wider week view (blocked until the owner's browser check).

## Owner
- [ ] Browser checks at 360 px: T-061b, T-095, T-076, T-075, T-097, T-077 (T-075 and T-097 also on a computer).
- [ ] Decide whether CSV export should include cancelled, replaced and future lessons.
- [ ] New dates for the demo term and schedule entry (they ended on 2026-12-24).

## Quality
- [ ] T-023B: behavioural Row-Level Security re-run, including `rls_checks.sql`.
- [ ] Run `t072_lessons.sql`, `t094_replacements.sql` and `t097_outside_schedule.sql` in rolled-back transactions.
- [ ] Move `docs/DATA_CONTRACT_T-097.md` into `DATA_CONTRACT.md` in the next contract version.
- [ ] Review Supabase Performance Advisor findings (not rechecked on the new database).
- [ ] Remove TRUNCATE, TRIGGER and REFERENCES from `authenticated` where not needed (Grok).

## Deferred
- [ ] T-050: several teachers, including the two-teacher isolation test.
- [ ] Attendance and meals (T-011 and later).
