# Current State — School Journal

**Last updated:** 2026-12-25 (Europe/Kyiv). Only the present state is kept here; earlier versions are in git history.

**Status:** the class journal runs against the Supabase project `jhvlgjjpwtxpxmshdqza`. Merged up to T-097 (PR #49, squash `ba80393`); no open pull requests. The data contract is `DATA_CONTRACT.md` v1.4 plus `docs/DATA_CONTRACT_T-097.md` in the app repository.

## Repository and hosting
- `teachersergiy-wq/school_journal` — public; `main` requires pull requests. Commit messages start with an agent tag.
- GitHub Pages via Actions: `https://teachersergiy-wq.github.io/school_journal/`.
- Weekly database backup (T-043) confirmed working on 2026-12-23. The `SJ_BACKUP_DB_URL` secret must be a Session pooler URI (GitHub runners have no IPv6).

## Database (checked by Claude, 2026-12-25)
- Project `school_jurnal_supabase`, ref `jhvlgjjpwtxpxmshdqza`, Free, `eu-west-2`. The old project `dtpyvyedcptdkdsowmco` is lost (`MIGRATION_TO_NEW_SUPABASE.md`).
- 26 migrations; the last is `20261225090000_t097_lessons_outside_schedule` (history version `20261225071020`).
- `get_day_schedule` and `get_week_schedule` return every lesson of the date; for 2026-12-24 both return 4 lessons. `anon` cannot execute them.
- Demo term ends on 2026-12-24.

## Database (checked 2026-12-24, not rechecked)
- 20 public tables, all with Row-Level Security; all policies target `authenticated`; `anon` has no table privileges in `public`.
- One profile, role `owner`.

## Auth (owner's statement, 2026-12-09; not verified by Claude)
- New-user signup, manual linking and anonymous sign-ins are off; email confirmation is on; Site URL and Redirect URLs point to the Pages address.

## Not verified
- Behavioural Row-Level Security re-run (T-023B).
- SQL test files `t072_lessons.sql` (updated, PR #48), `t094_replacements.sql` and the whole `t097_outside_schedule.sql` (the T-097 migration was checked with Claude's own rolled-back checks).
- Two-teacher isolation (T-050).
- Browser checks: T-061b, T-095, T-076, T-075, T-097; clearing a mark in the grid (T-064).
- `generate_lessons` has not been run on the live database (as of 2026-12-14; not rechecked).
- Pages deployment after PR #49.
