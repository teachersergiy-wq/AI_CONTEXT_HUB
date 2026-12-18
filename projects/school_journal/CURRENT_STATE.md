# Current State — School Journal

**Status:** the class-journal MVP-1 runs against the NEW Supabase project `jhvlgjjpwtxpxmshdqza`. Schema, security hardening, demo data, schedule dictionaries (T-070), the weekly schedule (T-071), lesson status/generation (T-072), the lesson plan (T-073), the "absent student has no assessments" triggers (T-091) automatic lesson numbering (T-092), and replacements, reports and the automatic held rule (T-094) are applied. The journal grid (T-061), the student-by-lesson dialog (T-064), edit/delete lessons and export (T-033) and the grid highlighting and lesson status/type UI (T-061b) are merged. DATA_CONTRACT v1.3 is ACCEPTED (2026-12-10).
**Last updated:** 2026-12-19 (Europe/Kyiv)

## T-078 merged (2026-12-19)
- PR #41 (`grok/T-078`, head `c217b339`) squash-merged into `main` as commit `354dac20` after CI green and `mergeable_state: clean`. Claude's verdict was ACCEPTED and the migrations were already applied to the live database on 2026-12-14 (see the 2026-12-14 entry below for the applied details); the merge only brings the repository in line with what is already live.
- Grok's database queue (T-092 → T-094 → T-078) is now fully DONE. No new Grok card exists yet.
- T-076 part 2 (semester generation) is now fully unblocked end-to-end (schema in `main`, already applied).
- Follow-up opened: **T-081** (Claude) — bring `DATA_CONTRACT.md` from v1.3 (still describes 4.6/4.16/4.19/4.20 as "not implemented") up to v1.4, matching what T-072…T-078 actually applied and decisions D5–D8. Card written in `tasks/T-081.md`.

## T-078 applied (2026-12-14, verified by Claude)
- Day overrides, shortened bells, `get_bell_schedule`, `copy_standard_day`, `generate_lessons` + `generate_lessons_preview` are applied to the live database on the owner's signal: migrations `t078_p1`…`t078_p5` (history `20261214095651`–`20261214095756`), from branch `grok/T-078` head `eaf62c0` (PR #41). Verdict ACCEPTED (REWORK 6).
- New column `lessons.status_from_override` (technical; to be added to DATA_CONTRACT in T-081).
- Verified after applying: 13 function bodies match the repository files; 20 public tables, 57 policies, RLS on all; `anon` has no table access and no EXECUTE in `public`/`private`; the 20 existing lessons and their statuses unchanged; Security Advisor shows only the leaked-password warning; `get_week_schedule`, `get_bell_schedule` and the preview run on live (rolled back).
- `generate_lessons` has still not been run on live. NOT TESTED: two-teacher isolation (T-050).
- Before applying: T-078 tests and 8 of 9 regression scripts passed on a throwaway local Postgres 16 with Supabase stubs. `t072_lessons.sql` fails with and without T-078 (outdated test).

## Repository
- `teachersergiy-wq/school_journal` — PUBLIC. `main` requires pull requests and forbids force pushes (T-008). Start commit messages with an agent tag such as `[claude]`, `[codex]`, `[grok]`.
- GitHub Pages is deployed via Actions at `https://teachersergiy-wq.github.io/school_journal/` and runs in live mode against the NEW database (owner-verified sign-in, 2026-12-08).
- Merged 2026-12-09: PR #26 (DATA_CONTRACT fixes and owner decisions 17–19), PR #27 (T-061 journal grid), PR #28 (v1.3 ACCEPTED). Merged 2026-12-10: PR #29 (T-072). Merged 2026-12-11: PR #30 (T-064, ChatGPT, head `24e6f53`), PR #32 (T-091, Grok, head `f9295d7`), PR #31 (T-073, Grok, head `3aa49e5`). Merged 2026-12-12: PR #33 (T-033), PR #35 (T-092, Grok). Merged 2026-12-13 00:05: PR #34 (T-061b, ChatGPT, head `01294340`, CI run #124 green, Claude verdict ACCEPTED after one REWORK round).
- Merged 2026-12-13: PR #36 (T-094, squash `724ff91`), Claude's verdict ACCEPTED; its three migrations were applied to the live database the same day on the owner's signal.
- Merged 2026-12-19: PR #41 (T-078, squash `354dac20`), CI green, `mergeable_state: clean`; migrations already applied to live on 2026-12-14.
- PR #17 and PR #24 were closed without merge on 2026-12-09 (task T-090).
- The owner confirmed on 2026-12-09 that the "Відкрити таблицю журналу" button appears and the grid works. Not checked by Claude in a browser.
- T-064 (PR #30) is app code only: the student-by-lesson dialog opened from the grid, setting the journal mark through the existing RPCs `set_journal_mark` / `clear_journal_mark`; tests included; no migration needed. The owner confirmed on 2026-12-11 that on the deployed site a mark can be set and changed in the journal grid. Clearing a mark was not reported. Not checked by Claude in a browser.
- T-061b (PR #34) is app code only: grid highlighting only by non-NULL `lessons.work_type`; the grid hides `cancelled` and `replaced` lessons; «Позначити проведеним» calls `mark_lesson_held`; «Урок замінено» only for `regular` lessons; the «Тип уроку» selector. Claude reviewed by reading the code and CI, not in a browser. The owner's smoke test at 360 px is still to be done.

## Database — NEW project (migration history VERIFIED by Claude, 2026-12-13)
- Project: `school_jurnal_supabase` / ref `jhvlgjjpwtxpxmshdqza`; organization `pnpmwnmaxvnsgtlgsema`; Free; `eu-west-2` (London); Postgres 17; status ACTIVE_HEALTHY (as of 2026-12-11). The old project `dtpyvyedcptdkdsowmco` is lost; see `MIGRATION_TO_NEW_SUPABASE.md`.
- 20 migrations in history (the last three, applied 2026-12-13 for T-094: `replacements_held_rule` `20261213010000`, `reports_and_columns` `20261213010050`, `held_rule` `20261213010100`); the earlier 17: `core_schema`, `save_lesson_record_rpc`, `v_lesson_window`, `handle_new_user`, `security_hardening`, `board_exclusivity`, `assessment_kinds_independent_control`, `revoke_trigger_fn_execute`, `keepalive`, `assessment_in_journal` (versions `20261206112625`–`20261206113004`), `schedule_dictionaries` (`20261206113124`), `revoke_private_fn_execute` (`20261206210152`), `schedule_entries` (`20261208012058`), `lesson_status_generation` (`20261210061551`, applied 2026-12-10), `lesson_plan` (`20261211104820`, T-073, applied 2026-12-11), `absent_without_assessments` (`20261211104944`, T-091, applied 2026-12-11), `t092_lesson_numbering` (`20261212210000`, T-092, applied 2026-12-12). Each was applied after a dry run in a rolled-back transaction and verdict ACCEPTED. T-078's five migrations (`20261214095651`–`20261214095756`) were applied 2026-12-14 and are not yet re-counted into this list's totals.
- 16 public tables (as of 2026-12-11; new: `lesson_plan_items`, 0 rows), RLS enabled on all 16; 45 policies, none targets role `public`. Not re-counted after T-092 or T-078 (T-078's own post-apply check found 20 tables, 57 policies — see the 2026-12-14 entry above).
- `anon`: no table privileges in `public` and no EXECUTE on any `public` or `private` function; the only exception is `ops.keepalive()` (intended). Last checked 2026-12-14 (T-078 post-apply).
- `authenticated` cannot update `profiles.role` and cannot insert into `profiles`.
- `lessons` has `status` (planned/held/cancelled/replaced), `kind` (regular/extra/substitution), `work_type` (independent/control or NULL), `note`, `other_teacher_name` (T-094) and `status_from_override` (T-078, technical). `v_lesson_window` exposes `lesson_status` and `lesson_work_type` (`security_invoker=true`, no `anon`).
- T-073 added `lesson_plan_items` (topic plan for a journal in a term, position 1..n), `effective_topic` and `save_lesson_plan`.
- T-091 added triggers `lesson_records_absent_without_assessments` and `assessments_absent_without_assessments` (SECURITY INVOKER, advisory lock as in O-1): a student marked absent («н») on a lesson cannot have an assessment on it, in either order of entry. The pre-check before applying found no violations in existing data.
- T-092 added automatic continuous numbering (view `v_lesson_numbers`, whole school year, only regular planned/held lessons) and the lesson kind and number in the grid view (D5).
- T-094 (verified 2026-12-13 after applying): `authenticated` has SELECT only on `v_lesson_numbers` and `v_lesson_window`; no `public`/`private` function is executable by `anon`; all have a pinned `search_path`. Security Advisor: only the leaked-password warning. Lessons with marks become `held` after their end time (triggers); the app does not call `sync_held_lessons` yet.
- T-078 added `day_overrides`, `day_override_entries`, `bell_day_exceptions`, `bell_day_exception_slots`, and functions `get_bell_schedule`, `copy_standard_day`, `generate_lessons_preview`; extended `get_day_schedule`/`get_week_schedule` and `generate_lessons`. See the 2026-12-14 entry above for what was verified after applying.
- One Auth user (email confirmed) with a matching profile of role `owner`. Email and UUID are not stored in the Hub.
- Demo data (all fictional): 10 students, 1 journal, 5 lessons with `[ДЕМО]` prefix (all `held`), 50 lesson records, 10 assessments (as of the check before the owner's T-064 test; the owner may have changed marks since), 1 demo schedule entry, 0 plan items. `generate_lessons` has not been called on the live project. Not re-counted on 2026-12-13 or since.
- Security Advisor on 2026-12-14 (T-078 post-apply): only the leaked-password warning.
- Keep-alive workflow runs #12 and #13 succeeded with HTTP 200 on 2026-12-07 (per DATA_CONTRACT §12.2, S10).

## Auth (owner's statements, per DATA_CONTRACT §9 and §12.2)
- On 2026-12-09 the owner disabled "Allow new users to sign up" on the NEW project (it had stayed enabled since the project was created on 2026-12-05) and saved it; manual linking and anonymous sign-ins were always off, Confirm email on. Site URL and Redirect URLs were set to the Pages address the same day. On 2026-12-10 the owner repeated that these checks were done. No settings screenshot is stored in the Hub, so this is the owner's statement, not VERIFIED by Claude (Claude cannot read Auth settings).
- Owner signed in on the NEW database on 2026-12-08 (password reset through the SQL Editor).
- Never insert rows into `auth.users` by SQL and never share service-role or secret keys.

## NOT VERIFIED
- Full behavioural RLS re-run on the NEW database (owner, anon, user without a profile) after T-072/T-073/T-091/T-092/T-078; only the static state and the dry runs are confirmed.
- SQL tests `t094`, `t073`, `t092`, `t091` passed in rolled-back transactions on 2026-12-13, before T-094 was applied.
- Two-teacher isolation (T-050).
- Grok's own test script `t072_lessons.sql` (not run by the executor, not read line by line by Claude). The same holds for `t094_replacements.sql` (NOT RUN by Grok, not read line by line by Claude).
- T-064: clearing a mark on the deployed site (setting and changing are owner-confirmed).
- T-061b: not checked in a browser by Claude; the owner's phone smoke test is pending.
- The app does not yet show lesson numbers, kinds or colleague names, the lesson plan, or the T-091 trigger error in a friendly way.

## Next
1. Claude: T-081 — bring `DATA_CONTRACT.md` to v1.4 (card written in `tasks/T-081.md`), matching the live database and decisions D5–D8; then the behavioural RLS re-run (T-023B).
2. ChatGPT / Codex: cards for T-074, T-075, T-077 are not written yet.
3. Owner: smoke test of T-061b at 360 px; decide the CSV export of cancelled/replaced/future lessons; decide the free backup/export cadence (T-043).
4. Grok: no card queued; next database task to be decided once T-081 clarifies what's actually live (e.g. the exact name/shape of `status_from_override`).
