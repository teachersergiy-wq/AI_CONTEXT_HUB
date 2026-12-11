# Current State — School Journal

**Status:** the class-journal MVP-1 runs against the NEW Supabase project `jhvlgjjpwtxpxmshdqza`. Schema, security hardening, demo data, schedule dictionaries (T-070), the weekly schedule (T-071), lesson status/generation (T-072), the lesson plan (T-073) and the "absent student has no assessments" triggers (T-091) are applied. The journal grid (T-061) and the student-by-lesson dialog (T-064) are merged and work on the deployed site (owner-confirmed). DATA_CONTRACT v1.3 is ACCEPTED (2026-12-10).
**Last updated:** 2026-12-11 (Europe/Kyiv)

## Repository
- `teachersergiy-wq/school_journal` — PUBLIC. `main` requires pull requests and forbids force pushes (T-008). Start commit messages with an agent tag such as `[claude]`, `[codex]`, `[grok]`.
- GitHub Pages is deployed via Actions at `https://teachersergiy-wq.github.io/school_journal/` and runs in live mode against the NEW database (owner-verified sign-in, 2026-12-08).
- Merged 2026-12-09: PR #26 (DATA_CONTRACT fixes and owner decisions 17–19), PR #27 (T-061 journal grid), PR #28 (v1.3 ACCEPTED). Merged 2026-12-10: PR #29 (T-072). Merged 2026-12-11: PR #30 (T-064, ChatGPT, head `24e6f53`), PR #32 (T-091, Grok, head `f9295d7`), PR #31 (T-073, Grok, head `3aa49e5`).
- PR #17 and PR #24 were closed without merge on 2026-12-09 (task T-090).
- The owner confirmed on 2026-12-09 that the "Відкрити таблицю журналу" button appears and the grid works. Not checked by Claude in a browser.
- T-064 (PR #30) is app code only: the student-by-lesson dialog opened from the grid, setting the journal mark through the existing RPCs `set_journal_mark` / `clear_journal_mark`; tests included; no migration needed. It replaces the temporary grid-cell navigation from T-061. The owner confirmed on 2026-12-11 that on the deployed site a mark can be set and changed in the journal grid. Clearing a mark was not reported. Not checked by Claude in a browser.

## Database — NEW project (VERIFIED by Claude, 2026-12-11)
- Project: `school_jurnal_supabase` / ref `jhvlgjjpwtxpxmshdqza`; organization `pnpmwnmaxvnsgtlgsema`; Free; `eu-west-2` (London); Postgres 17; status ACTIVE_HEALTHY. The old project `dtpyvyedcptdkdsowmco` is lost; see `MIGRATION_TO_NEW_SUPABASE.md`.
- 16 migrations in history: `core_schema`, `save_lesson_record_rpc`, `v_lesson_window`, `handle_new_user`, `security_hardening`, `board_exclusivity`, `assessment_kinds_independent_control`, `revoke_trigger_fn_execute`, `keepalive`, `assessment_in_journal` (versions `20261206112625`–`20261206113004`), `schedule_dictionaries` (`20261206113124`), `revoke_private_fn_execute` (`20261206210152`), `schedule_entries` (`20261208012058`), `lesson_status_generation` (`20261210061551`, applied 2026-12-10), `lesson_plan` (`20261211104820`, T-073, applied by Claude 2026-12-11), `absent_without_assessments` (`20261211104944`, T-091, applied by Claude 2026-12-11). Each was applied after Claude's dry run in a rolled-back transaction and verdict ACCEPTED.
- 16 public tables (new: `lesson_plan_items`, 0 rows), RLS enabled on all 16; 45 policies, none targets role `public`.
- `anon`: no table privileges in `public` and no EXECUTE on any `public` or `private` function; the only exception is `ops.keepalive()` (intended).
- `authenticated` cannot update `profiles.role` and cannot insert into `profiles`.
- `lessons` has `status` (planned/held/cancelled/replaced), `kind` (regular/extra/substitution), `work_type` (independent/control or NULL) and `note`. `v_lesson_window` exposes `lesson_status` and `lesson_work_type` (`security_invoker=true`, no `anon`).
- T-073 added `lesson_plan_items` (topic plan for a journal in a term, position 1..n), `effective_topic` and `save_lesson_plan`.
- T-091 added triggers `lesson_records_absent_without_assessments` and `assessments_absent_without_assessments` (SECURITY INVOKER, advisory lock as in O-1): a student marked absent («н») on a lesson cannot have an assessment on it, in either order of entry. The pre-check before applying found no violations in existing data.
- One Auth user (email confirmed) with a matching profile of role `owner`. Email and UUID are not stored in the Hub.
- Demo data (all fictional): 10 students, 1 journal, 5 lessons with `[ДЕМО]` prefix (all `held`), 50 lesson records, 10 assessments (as of the check before the owner's T-064 test; the owner may have changed marks since), 1 demo schedule entry, 0 plan items. `generate_lessons` has not been called on the live project.
- Security Advisor on 2026-12-11: one WARN only, leaked-password protection disabled (may be unavailable on Free).
- Keep-alive workflow runs #12 and #13 succeeded with HTTP 200 on 2026-12-07 (per DATA_CONTRACT §12.2, S10).

## Auth (owner's statements, per DATA_CONTRACT §9 and §12.2)
- On 2026-12-09 the owner disabled "Allow new users to sign up" on the NEW project (it had stayed enabled since the project was created on 2026-12-05) and saved it; manual linking and anonymous sign-ins were always off, Confirm email on. Site URL and Redirect URLs were set to the Pages address the same day. On 2026-12-10 the owner repeated that these checks were done. No settings screenshot is stored in the Hub, so this is the owner's statement, not VERIFIED by Claude (Claude cannot read Auth settings).
- Owner signed in on the NEW database on 2026-12-08 (password reset through the SQL Editor).
- Never insert rows into `auth.users` by SQL and never share service-role or secret keys.

## NOT VERIFIED
- Full behavioural RLS re-run on the NEW database (owner, anon, user without a profile) after T-072/T-073/T-091; only the static state and the dry runs are confirmed.
- Two-teacher isolation (T-050).
- Grok's own test script `t072_lessons.sql` (not run by the executor, not read line by line by Claude).
- T-064: clearing a mark on the deployed site (setting and changing are owner-confirmed).
- The app does not yet use `lessons.status` / `work_type`, the lesson plan, or show the T-091 trigger error in a friendly way.

## Next
1. Claude: write the T-061b card; update the contract's "current database state" with T-072, T-073, T-091 (T-081); behavioural RLS re-run (T-023B).
2. Codex: T-061b (grid highlighting by `lessons.work_type`, UI for lesson status and work type), T-033 (edit/delete lesson, context menu, export), then the schedule screens T-074–T-077 (backend ready).
3. Grok: T-078 (day exceptions; card to be written).
4. Owner: decide the free backup/export cadence (T-043).
