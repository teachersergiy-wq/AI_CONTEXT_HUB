# Current State — School Journal

**Status:** the class-journal MVP-1 runs against the NEW Supabase project `jhvlgjjpwtxpxmshdqza`. Schema, security hardening, demo data, schedule dictionaries (T-070), the weekly schedule (T-071) and lesson status/generation (T-072) are applied. The journal grid (T-061) is merged and works on the deployed site. DATA_CONTRACT v1.3 is ACCEPTED (2026-12-10).
**Last updated:** 2026-12-10 (Europe/Kyiv)

## Repository
- `teachersergiy-wq/school_journal` — PUBLIC. `main` requires pull requests and forbids force pushes (T-008). Start commit messages with an agent tag such as `[claude]`, `[codex]`, `[grok]`.
- GitHub Pages is deployed via Actions at `https://teachersergiy-wq.github.io/school_journal/` and runs in live mode against the NEW database (owner-verified sign-in, 2026-12-08).
- Merged 2026-12-09: PR #26 (DATA_CONTRACT fixes and owner decisions 17–19, replaces PR #24) and PR #27 (T-061 journal grid, replaces PR #17; CI passed). PR #28 (v1.3 ACCEPTED) merged 2026-12-09. PR #29 (T-072) merged 2026-12-10.
- PR #17 and PR #24 were closed without merge on 2026-12-09 (task T-090).
- The owner confirmed on 2026-12-09 that the "Відкрити таблицю журналу" button appears and the grid works. Not checked by Claude in a browser.

## Database — NEW project (VERIFIED by Claude, 2026-12-10)
- Project: `school_journal` / ref `jhvlgjjpwtxpxmshdqza`; organization `pnpmwnmaxvnsgtlgsema`; Free; `eu-west-2` (London). The old project `dtpyvyedcptdkdsowmco` is lost; see `MIGRATION_TO_NEW_SUPABASE.md`.
- 14 migrations in history: `core_schema`, `save_lesson_record_rpc`, `v_lesson_window`, `handle_new_user`, `security_hardening`, `board_exclusivity`, `assessment_kinds_independent_control`, `revoke_trigger_fn_execute`, `keepalive`, `assessment_in_journal` (versions `20261206112625`–`20261206113004`), `schedule_dictionaries` (`20261206113124`), `revoke_private_fn_execute` (`20261206210152`), `schedule_entries` (`20261208012058`), `lesson_status_generation` (`20261210061551`, applied by Claude 2026-12-10 after verdict ACCEPTED and the owner's signal).
- 15 public tables, RLS enabled on all 15, no policy targets role `public`.
- `anon`: no table or function privileges in `public`; the only exception is `ops.keepalive()` (intended). The four T-072 functions are executable by `authenticated` only and have a pinned `search_path`.
- `authenticated` cannot update `profiles.role` and cannot insert into `profiles`.
- `lessons` now has `status` (planned/held/cancelled/replaced), `kind` (regular/extra/substitution), `work_type` (independent/control or NULL) and `note`. `v_lesson_window` exposes `lesson_status` and `lesson_work_type` (`security_invoker=true`, no `anon`).
- One Auth user (email confirmed) with a matching profile of role `owner`. Email and UUID are not stored in the Hub.
- Demo data (all fictional): 10 students, 1 journal, 5 lessons with `[ДЕМО]` prefix (all `held`), 50 lesson records, 10 assessments, 1 demo schedule entry. `generate_lessons` has not been called; a dry run in a rolled-back transaction created 16 planned lessons for the demo term (1 calendar day skipped), and a second run created none.
- Security Advisor after T-072: one WARN only, leaked-password protection disabled (may be unavailable on Free).
- Keep-alive workflow runs #12 and #13 succeeded with HTTP 200 on 2026-12-07 (per DATA_CONTRACT §12.2, S10).

## Auth (owner's statements, per DATA_CONTRACT §9 and §12.2)
- On 2026-12-09 the owner disabled "Allow new users to sign up" on the NEW project (it had stayed enabled since the project was created on 2026-12-05) and saved it; manual linking and anonymous sign-ins were always off, Confirm email on. Site URL and Redirect URLs were set to the Pages address the same day. On 2026-12-10 the owner repeated that these checks were done. No settings screenshot is stored in the Hub, so this is the owner's statement, not VERIFIED by Claude (Claude cannot read Auth settings).
- Owner signed in on the NEW database on 2026-12-08 (password reset through the SQL Editor).
- Never insert rows into `auth.users` by SQL and never share service-role or secret keys.

## NOT VERIFIED
- Full behavioural RLS re-run on the NEW database (owner, anon, user without a profile) after T-072; only the static state and the T-072 dry run are confirmed.
- Two-teacher isolation (T-050).
- Grok's own test script `t072_lessons.sql` (not run by the executor, not read line by line by Claude).
- The new `lessons` columns in the app: the app does not use them yet.

## Next
1. Owner: pass T-064 to Codex (card in the Hub, once the card PR is merged); T-033 follows.
2. Grok: T-073 (lesson plan and topic shifting; card to be written) and the O-3 trigger ("an absent student has no assessments"; card to be written).
3. Codex: T-061b (grid highlighting by `lessons.work_type`, UI to set lesson status and work type; card to be written), then the schedule screens T-074–T-077.
4. Claude: update the contract's "current database state" with T-072; behavioural RLS re-run (T-023B) on the NEW database.
5. Owner: decide the free backup/export cadence (T-043).
