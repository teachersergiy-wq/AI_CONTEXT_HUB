# Current State — School Journal

**Last updated:** 2026-12-24 (Europe/Kyiv). Only the present state is kept here; earlier versions are in git history.

**Status:** the class journal runs against the Supabase project `jhvlgjjpwtxpxmshdqza`. Merged up to T-075 (PR #45, squash `5c42399`). `DATA_CONTRACT.md` in the app repository is v1.4.

## Repository and hosting
- `teachersergiy-wq/school_journal` — public; `main` requires pull requests. Commit messages start with an agent tag.
- GitHub Pages via Actions: `https://teachersergiy-wq.github.io/school_journal/`.
- Weekly database backup (T-043) confirmed working on 2026-12-23. The `SJ_BACKUP_DB_URL` secret must be a Session pooler URI (GitHub runners have no IPv6).

## Database (checked by Claude, 2026-12-24)
- Project `school_jurnal_supabase`, ref `jhvlgjjpwtxpxmshdqza`, Free, `eu-west-2`. The old project `dtpyvyedcptdkdsowmco` is lost (`MIGRATION_TO_NEW_SUPABASE.md`).
- 25 migrations, the last is `t078_p5`. 20 public tables, all with Row-Level Security; all policies target `authenticated`.
- `anon` has no table privileges in `public`; the only function it can execute in `public`, `private` or `ops` is `ops.keepalive`.
- One profile, role `owner`.
- Demo term: 2026-09-01 to 2026-12-24.

## Auth (owner's statement, 2026-12-09; not verified by Claude)
- New-user signup, manual linking and anonymous sign-ins are off; email confirmation is on; Site URL and Redirect URLs point to the Pages address.

## Known gap
- "Today" is built from weekly schedule entries, so lessons without a matching entry are not shown there. The week view is likely to behave the same way (not tested).

## Not verified
- Behavioural Row-Level Security re-run (T-023B) after T-072 to T-094 and T-078.
- SQL tests `t072_lessons.sql` and `t094_replacements.sql`.
- Two-teacher isolation (T-050).
- Browser checks: T-061b, T-095, T-076, T-075; clearing a mark in the grid (T-064).
- `generate_lessons` has not been run on the live database (as of 2026-12-14; not rechecked).
- Deployment after PR #45.
