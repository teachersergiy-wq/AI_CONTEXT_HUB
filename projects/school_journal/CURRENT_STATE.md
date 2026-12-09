# Current State — School Journal

**Status:** the class-journal MVP-1 runs against the NEW Supabase project `jhvlgjjpwtxpxmshdqza`. Schema, security hardening, demo data, the schedule dictionaries (T-070) and the weekly schedule (T-071) are applied. The journal grid (T-061) is merged and works on the deployed site. Auth settings of the new project (signup disabled) are not yet verified.
**Last updated:** 2026-12-10 (Europe/Kyiv)

## Repository
- `teachersergiy-wq/school_journal` — PUBLIC. `main` requires pull requests and forbids force pushes (T-008). Start commit messages with an agent tag such as `[claude]`, `[codex]`, `[grok]`.
- GitHub Pages is deployed via Actions at `https://teachersergiy-wq.github.io/school_journal/` and runs in live mode against the NEW database (owner-verified sign-in, 2026-12-08).
- Merged 2026-12-09: PR #26 (DATA_CONTRACT fixes and owner decisions 17–19, replaces PR #24) and PR #27 (T-061 journal grid, replaces PR #17, rebased onto the current `main`: grid model, repository `getJournalGrid`, `journal-grid.css`, `main.js` screen, tests; CI passed).
- PR #17 and PR #24 were closed without merge on 2026-12-09 (task T-090, ChatGPT; closure and comments verified by Claude).
- The owner confirmed on 2026-12-09 that the "Відкрити таблицю журналу" button appears and the grid works. Not checked by Claude in a browser.

## Database — NEW project (VERIFIED read-only by Claude, 2026-12-10)
- Project: `school_journal` / ref `jhvlgjjpwtxpxmshdqza`; organization `pnpmwnmaxvnsgtlgsema`; Free; `eu-west-2` (London). The old project `dtpyvyedcptdkdsowmco` is lost; see `MIGRATION_TO_NEW_SUPABASE.md`.
- 13 migrations in history: `core_schema`, `save_lesson_record_rpc`, `v_lesson_window`, `handle_new_user`, `security_hardening`, `board_exclusivity`, `assessment_kinds_independent_control`, `revoke_trigger_fn_execute`, `keepalive`, `assessment_in_journal` (versions `20261206112625`–`20261206113004`), `schedule_dictionaries` (`20261206113124`), `revoke_private_fn_execute` (`20261206210152`), `schedule_entries` (`20261208012058`).
- 15 public tables, RLS enabled on all 15, 41 policies, none targeting role `public`.
- `anon`: no table or function privileges in `public`; the only exception is `ops.keepalive()` (intended).
- `authenticated` cannot update `profiles.role` and cannot insert into `profiles`.
- One Auth user (email confirmed) with a matching profile of role `owner`. Email and UUID are not stored in the Hub.
- Demo data (all fictional): 10 students, 1 journal, 5 lessons with `[ДЕМО]` prefix, 50 lesson records, 10 assessments (the earlier check on 2026-12-08 found 8; the difference is presumably from owner testing), 1 demo schedule entry.
- Security Advisor: one WARN only, leaked-password protection disabled (may be unavailable on Free).
- NOT VERIFIED: Auth settings of the new project (signup, manual linking, anonymous sign-ins), Data API exposed schemas, whether `ops` is exposed, full behavioural RLS re-run (owner, anon, no-profile user), two-teacher isolation (T-050).

## Auth
- Owner signed in on the NEW database on 2026-12-08 (password was reset through the SQL Editor because the old one did not carry over).
- The recovery email on the NEW project redirected to `localhost:3000` (2026-12-08): Auth `Site URL` and Redirect URLs are still the default.
- Never insert rows into `auth.users` by SQL and never share service-role or secret keys.

## Next
1. Owner: check Authentication → Sign In / Providers on the NEW project (new-user signup, manual linking and anonymous sign-ins off; confirm email on) and send a screenshot without keys (T-007 on the new project).
2. Owner: set Auth `Site URL` and Redirect URLs to the Pages address; expose `ops` in Data API; run the keep-alive workflow manually (T-006).
3. Claude: behavioural RLS re-run on the new project (T-023B) and review of the applied T-071 objects; Owner: confirm DATA_CONTRACT v1.3 (status PROPOSED).
4. Codex: T-064 (student-by-lesson dialog, replaces the temporary grid-cell navigation) and T-033 (edit/delete lessons, export).
5. Grok: T-072 (lesson status/type, generation, continuous number).
6. Define the free backup/export cadence (T-043).
