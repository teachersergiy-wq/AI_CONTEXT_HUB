# Current State — School Journal

**Status:** the class-journal MVP-1 runs against the NEW Supabase project `jhvlgjjpwtxpxmshdqza`. Schema, security hardening, demo data, schedule dictionaries (T-070) and the weekly schedule (T-071) are applied. The journal grid (T-061) is merged and works on the deployed site. DATA_CONTRACT v1.3 is ACCEPTED (2026-12-10). The next database task is T-072 (card ready).
**Last updated:** 2026-12-10 (Europe/Kyiv)

## Repository
- `teachersergiy-wq/school_journal` — PUBLIC. `main` requires pull requests and forbids force pushes (T-008). Start commit messages with an agent tag such as `[claude]`, `[codex]`, `[grok]`.
- GitHub Pages is deployed via Actions at `https://teachersergiy-wq.github.io/school_journal/` and runs in live mode against the NEW database (owner-verified sign-in, 2026-12-08).
- Merged 2026-12-09: PR #26 (DATA_CONTRACT fixes and owner decisions 17–19, replaces PR #24) and PR #27 (T-061 journal grid, replaces PR #17; rebased onto the current `main`: grid model, repository `getJournalGrid`, `journal-grid.css`, `main.js` screen, tests; CI passed).
- PR #17 and PR #24 were closed without merge on 2026-12-09 (task T-090, ChatGPT; closure and comments verified by Claude).
- The owner confirmed on 2026-12-09 that the "Відкрити таблицю журналу" button appears and the grid works. Not checked by Claude in a browser.

## Database — NEW project (VERIFIED read-only by Claude, 2026-12-10)
- Project: `school_journal` / ref `jhvlgjjpwtxpxmshdqza`; organization `pnpmwnmaxvnsgtlgsema`; Free; `eu-west-2` (London). The old project `dtpyvyedcptdkdsowmco` is lost; see `MIGRATION_TO_NEW_SUPABASE.md`.
- 13 migrations in history: `core_schema`, `save_lesson_record_rpc`, `v_lesson_window`, `handle_new_user`, `security_hardening`, `board_exclusivity`, `assessment_kinds_independent_control`, `revoke_trigger_fn_execute`, `keepalive`, `assessment_in_journal` (versions `20261206112625`–`20261206113004`), `schedule_dictionaries` (`20261206113124`), `revoke_private_fn_execute` (`20261206210152`), `schedule_entries` (`20261208012058`).
- 15 public tables, RLS enabled on all 15, 41 policies, none targeting role `public`.
- `anon`: no table or function privileges in `public`; the only exception is `ops.keepalive()` (intended).
- `authenticated` cannot update `profiles.role` and cannot insert into `profiles`.
- One Auth user (email confirmed) with a matching profile of role `owner`. Email and UUID are not stored in the Hub.
- Demo data (all fictional): 10 students, 1 journal, 5 lessons with `[ДЕМО]` prefix, 50 lesson records, 10 assessments (8 right after the seed; two added by test runs), 1 demo schedule entry.
- Security Advisor: one WARN only, leaked-password protection disabled (may be unavailable on Free).
- Keep-alive workflow runs #12 and #13 succeeded with HTTP 200 on 2026-12-07 (per DATA_CONTRACT §12.2, S10).

## Auth (owner's statements, per DATA_CONTRACT §9 and §12.2)
- On 2026-12-09 the owner disabled "Allow new users to sign up" on the NEW project (it had stayed enabled since the project was created on 2026-12-05) and saved it; manual linking and anonymous sign-ins were always off, Confirm email on. Site URL and Redirect URLs were set to the Pages address the same day (they were `http://localhost:3000`). On 2026-12-10 the owner repeated that these checks were done. No settings screenshot is stored in the Hub, so this is the owner's statement, not VERIFIED by Claude (Claude cannot read Auth settings).
- Owner signed in on the NEW database on 2026-12-08 (password reset through the SQL Editor).
- Never insert rows into `auth.users` by SQL and never share service-role or secret keys.

## NOT VERIFIED
- Full behavioural RLS re-run on the NEW database (owner, anon, user without a profile); only the static state is confirmed.
- Two-teacher isolation (T-050).
- The applied T-071 objects have not been re-tested by Claude (tests were run by the executor and the 2026-12-09 re-run by Claude is recorded in DATA_CONTRACT §9).

## Next
1. Grok: T-072 (card `tasks/T-072.md`), then T-073; separate task for the owner's decision O-3 (trigger "absent student has no assessments").
2. Codex: T-064 (student-by-lesson dialog, replaces the temporary grid-cell navigation) and T-033 (edit/delete lessons, context menu, export); cards still to be written.
3. Claude: review T-072 when delivered; behavioural RLS re-run (T-023B) on the NEW database.
4. Owner: decide the free backup/export cadence (T-043).
