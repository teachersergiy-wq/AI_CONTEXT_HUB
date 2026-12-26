# Current State — School Journal

**Last updated:** 2026-12-26 15:30 (Europe/Kyiv). Only the present state is kept here; earlier versions are in git history.

**Status:** the class journal runs against the Supabase project `jhvlgjjpwtxpxmshdqza`. Code merged up to T-077 (PR #50) and T-098 with T-099 (PR #51, merged 2026-12-26 on the owner's signal); contract section 13 merged (PR #52). The data contract is `DATA_CONTRACT.md` (v1.4 + section 13) plus `docs/DATA_CONTRACT_T-097.md` in the app repository.

**Open now:**
- T-100 (PR #53, `codex/T-100`, head `7337413`): Claude review round 3 — ACCEPTED (local `node --test` 125/125, `node scripts/check.mjs` pass, CI green, `mergeable_state: clean`); not merged, awaiting the owner's "зливай №53".
- T-101…T-103 are planned.
- Urgent: semester II starts 2027-01-11; its weekly schedule and non-working days are not entered.
- Next coordinator: start with `HANDOFF_CLAUDE.md`.

## Setup data and app coverage (checked by Claude, 2026-12-26)
- `main` has no forms for terms, non-working days, classes, students, journals, bells or the weekly schedule (tables, grants and RLS exist). Lesson generation and the topic editor work. T-100 (not yet merged) adds the classes/students/journals forms.
- Live data: 2 terms; 11 non-working days (semester I); class 8А (10 students); 1 journal (algebra); bells for both terms; weekly schedule for semester I only; 48 lessons; 105 plan topics in semester I.

## Repository and hosting
- `teachersergiy-wq/school_journal` — public; `main` requires pull requests. Commit messages start with an agent tag.
- GitHub Pages via Actions: `https://teachersergiy-wq.github.io/school_journal/`.
- Weekly database backup (T-043) confirmed working on 2026-12-23. The `SJ_BACKUP_DB_URL` secret must be a Session pooler URI (GitHub runners have no IPv6).

## Database (checked by Claude, 2026-12-25)
- Project `school_jurnal_supabase`, ref `jhvlgjjpwtxpxmshdqza`, Free, `eu-west-2`. The old project `dtpyvyedcptdkdsowmco` is lost (`MIGRATION_TO_NEW_SUPABASE.md`).
- 26 migrations; the last is `20261225090000_t097_lessons_outside_schedule` (history version `20261225071020`).
- `get_day_schedule` and `get_week_schedule` return every lesson of the date; for 2026-12-24 both return 4 lessons. `anon` cannot execute them.
- No unique constraint on `students` (nor on `classes` with an empty letter); found during T-100 review, 2026-12-26 — not blocking for single-user access, noted in `TASKS.md` open items.

## Database (checked 2026-12-24, not rechecked)
- 20 public tables, all with Row-Level Security; all policies target `authenticated`; `anon` has no table privileges in `public`.
- One profile, role `owner`.

## Auth (owner's statement, 2026-12-09; not verified by Claude)
- New-user signup, manual linking and anonymous sign-ins are off; email confirmation is on; Site URL and Redirect URLs point to the Pages address.

## Browser checks
- The owner decided on 2026-12-25 to treat earlier ones as done and to return to any defect found. PR #51 was merged on the owner's signal; no feedback on the screens yet. T-100 (PR #53) still needs an owner smoke test at 360px/≥1024px.

## Not verified
- Behavioural Row-Level Security re-run (T-023B).
- SQL test files `t072_lessons.sql` (updated, PR #48), `t094_replacements.sql` and the whole `t097_outside_schedule.sql`.
- Two-teacher isolation (T-050).
- Whether a deactivated student disappears from the lesson window and the journal grid (outside the T-100 diff).
