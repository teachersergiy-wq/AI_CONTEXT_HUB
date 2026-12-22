# Current State — School Journal

**Status:** the class-journal MVP-1 runs against the NEW Supabase project `jhvlgjjpwtxpxmshdqza`. Schema, security hardening, demo data, schedule dictionaries (T-070), the weekly schedule (T-071), lesson status/generation (T-072), the lesson plan (T-073), the "absent student has no assessments" triggers (T-091), automatic lesson numbering (T-092), replacements/reports/auto-held (T-094), and day overrides/shortened bells/generation preview (T-078) are applied. The journal grid (T-061), the student-by-lesson dialog (T-064), edit/delete lessons and export (T-033), the grid highlighting and lesson status/type UI (T-061b), continuous numbering UI (T-093), replacement flows (T-095) and the planned lesson list + semester generation (T-076) are merged. **`DATA_CONTRACT.md` is v1.4 ACCEPTED (2026-12-19, PR #42).**
**Last updated:** 2026-12-23 (Europe/Kyiv)

## T-043 — free backup/export: PR merged, workflow failing (2026-12-20 → 2026-12-23)
- Grok implemented approach A: GitHub Actions + `pg_dump --schema=public` → Actions artifact (90-day retention), weekly cron (Mon 04:17 UTC) + manual `workflow_dispatch`. Branch `grok/T-043` (head `ff2ab214`): `.github/workflows/backup.yml`, `docs/BACKUP.md`, `docs/T-043_HANDOFF.md`.
- ChatGPT opened PR #43 on Claude's instruction. CI green, diff only those 3 files, doesn't touch `supabase/`, no new `anon` grants, `auth.users` excluded. Claude's static verdict: ACCEPTED.
- Owner added repository secret `SJ_BACKUP_DB_URL` (Supabase Connect → Direct connection URI). Claude merged PR #43 (squash `7e039dd`, 20.12.2026).
- **Both workflow runs since have failed** (red ❌): manual run #1 (20.12, 19s) and scheduled run #2 (21.12, 41s). The owner has not yet shared the failing step's log.
- Leading hypothesis, **unconfirmed**: Supabase's Direct connection is IPv6-only by default; GitHub-hosted runners are IPv4-only, so `pg_dump` can't resolve/reach `db.jhvlgjjpwtxpxmshdqza.supabase.co`. If confirmed by the log, the fix is to put a **Session pooler** connection string (IPv4, same Connect dialog, port 5432, host `aws-0-<region>.pooler.supabase.com`) in the `SJ_BACKUP_DB_URL` secret instead of the Direct connection one — not yet done, pending the log.
- T-043 stays NOT DONE until a run succeeds and Claude verifies the log and artifact.

## New cards written 2026-12-19 (after T-081)
- **T-074** (`tasks/T-074.md`, ChatGPT/Codex): home screen with today's schedule, built on `get_day_schedule` (fully extended by T-078/v1.4). PLANNED.
- **T-075** (`tasks/T-075.md`, ChatGPT/Codex): week view on `get_week_schedule`, reuses T-074's day-cell component; depends on T-074. PLANNED.
- **T-043** (`tasks/T-043.md`, Grok): rewritten/scoped as above; see the T-043 section.
- T-077 (lesson-plan editor, bulk/paste input per DATA_CONTRACT 4.16) still has no card.

## T-081 merged (2026-12-19) — DATA_CONTRACT.md is now v1.4
- PR #42 (`claude/T-081`, head `a44b9e07`) squash-merged into `main` as commit `58a9a86`. CI green, `mergeable_state: clean`, diff only `DATA_CONTRACT.md`.
- Every change was checked against the live database (not just against task cards) via the Supabase integration: `lessons` columns incl. `other_teacher_name` and the technical `status_from_override` (semantics read out of `generate_lessons_core`'s body, since no card describes it literally), `day_overrides`/`day_override_entries`/`bell_day_exceptions`/`bell_day_exception_slots` schemas, 15 function signatures, grants (`authenticated`/`postgres` only, no `anon` anywhere), RLS/policies on the T-078 tables.
- Sections brought from "proposal, not yet implemented" to "implemented": 4.6 `lessons`, 4.16 `lesson_plan_items`, 4.19–4.20 (day overrides / bell exceptions). Section 10 rewritten for D5 (two lesson numbers), D7/D8 (topic rules). New 10.6 (auto-held, D6.6) and 10.7 (substitutions, D6.1–D6.5). O-3 and O-5 in section 11 marked implemented/updated. Decisions 20–23 (D5–D8) added to section 1.
- Known gap, stated explicitly in the contract itself: the behavioural RLS re-run (T-023B) and the `t072_lessons.sql`/`t094_replacements.sql` test scripts are still NOT VERIFIED — T-081 only updated the contract text, it did not run those tests.

## T-078 merged (2026-12-19)
- PR #41 (`grok/T-078`, head `c217b339`) squash-merged into `main` as commit `354dac20` after CI green and `mergeable_state: clean`. Claude's verdict was ACCEPTED and the migrations were already applied to the live database on 2026-12-14 (see the 2026-12-14 entry below for the applied details); the merge only brings the repository in line with what is already live.
- Grok's database queue (T-092 → T-094 → T-078) is now fully DONE.
- T-076 part 2 (semester generation) is now fully unblocked end-to-end (schema in `main`, already applied).

## T-078 applied (2026-12-14, verified by Claude)
- Day overrides, shortened bells, `get_bell_schedule`, `copy_standard_day`, `generate_lessons` + `generate_lessons_preview` are applied to the live database on the owner's signal: migrations `t078_p1`…`t078_p5` (history `20261214095651`–`20261214095756`), from branch `grok/T-078` head `eaf62c0` (PR #41). Verdict ACCEPTED (REWORK 6).
- Column `lessons.status_from_override` added (technical; now documented in DATA_CONTRACT v1.4, section 4.6).
- Verified after applying: 13 function bodies match the repository files; 20 public tables, 57 policies, RLS on all; `anon` has no table access and no EXECUTE in `public`/`private`; the 20 existing lessons and their statuses unchanged; Security Advisor shows only the leaked-password warning; `get_week_schedule`, `get_bell_schedule` and the preview run on live (rolled back).
- `generate_lessons` has still not been run on live. NOT TESTED: two-teacher isolation (T-050).
- Before applying: T-078 tests and 8 of 9 regression scripts passed on a throwaway local Postgres 16 with Supabase stubs. `t072_lessons.sql` fails with and without T-078 (outdated test).

## Repository
- `teachersergiy-wq/school_journal` — PUBLIC. `main` requires pull requests and forbids force pushes (T-008). Start commit messages with an agent tag such as `[claude]`, `[codex]`, `[grok]`.
- GitHub Pages is deployed via Actions at `https://teachersergiy-wq.github.io/school_journal/` and runs in live mode against the NEW database (owner-verified sign-in, 2026-12-08).
- Merged 2026-12-09: PR #26 (DATA_CONTRACT fixes and owner decisions 17–19), PR #27 (T-061 journal grid), PR #28 (v1.3 ACCEPTED). Merged 2026-12-10: PR #29 (T-072). Merged 2026-12-11: PR #30 (T-064, ChatGPT, head `24e6f53`), PR #32 (T-091, Grok, head `f9295d7`), PR #31 (T-073, Grok, head `3aa49e5`). Merged 2026-12-12: PR #33 (T-033), PR #35 (T-092, Grok). Merged 2026-12-13 00:05: PR #34 (T-061b, ChatGPT, head `01294340`, CI run #124 green, Claude verdict ACCEPTED after one REWORK round).
- Merged 2026-12-13: PR #36 (T-094, squash `724ff91`), Claude's verdict ACCEPTED; its three migrations were applied to the live database the same day on the owner's signal.
- Merged 2026-12-14: PR #40 (T-076, squash `64f31de6`), both parts ACCEPTED by Claude; deployed to prod same day on the owner's explicit "merge now" signal.
- Merged 2026-12-19: PR #41 (T-078, squash `354dac20`); PR #42 (T-081, squash `58a9a86`).
- Merged 2026-12-20: PR #43 (T-043, squash `7e039dd`) — see the T-043 section above; the feature itself is not yet working.
- PR #17 and PR #24 were closed without merge on 2026-12-09 (task T-090).
- The owner confirmed on 2026-12-09 that the "Відкрити таблицю журналу" button appears and the grid works. Not checked by Claude in a browser.
- T-064 (PR #30) is app code only: the student-by-lesson dialog opened from the grid, setting the journal mark through the existing RPCs `set_journal_mark` / `clear_journal_mark`; tests included; no migration needed. The owner confirmed on 2026-12-11 that on the deployed site a mark can be set and changed in the journal grid. Clearing a mark was not reported. Not checked by Claude in a browser.
- T-061b (PR #34) is app code only: grid highlighting only by non-NULL `lessons.work_type`; the grid hides `cancelled` and `replaced` lessons; «Позначити проведеним» calls `mark_lesson_held`; «Урок замінено» only for `regular` lessons; the «Тип уроку» selector. Claude reviewed by reading the code and CI, not in a browser. The owner's smoke test at 360 px is still to be done (same for T-095 and T-076, see NOT VERIFIED).

## Database — NEW project (migration history VERIFIED by Claude, last full recount 2026-12-19 for T-081)
- Project: `school_jurnal_supabase` / ref `jhvlgjjpwtxpxmshdqza`; organization `pnpmwnmaxvnsgtlgsema`; Free; `eu-west-2` (London); Postgres 17; status ACTIVE_HEALTHY (as of 2026-12-11). The old project `dtpyvyedcptdkdsowmco` is lost; see `MIGRATION_TO_NEW_SUPABASE.md`.
- 25 migrations in history as of the T-081 check (2026-12-19), the last five being T-078's `t078_p1`…`t078_p5` (`20261214095651`–`20261214095756`); the 20 before that run from `core_schema` through `t092_lesson_numbering` (`20261212210000`) and T-094's three (`20261213010000`/`010050`/`010100`). Each migration was applied after a dry run in a rolled-back transaction and a Claude ACCEPTED verdict.
- `lessons` columns verified live for T-081 (2026-12-19): `status`, `kind`, `work_type`, `plan_item_id`, `note`, `other_teacher_name` (T-094, NN only for `kind='substitution'`), `status_from_override` (T-078, technical — marks whether the current `cancelled`/`replaced` status came from a `day_override` rather than a manual action, so `generate_lessons` knows which ones it may revert automatically). `v_lesson_window` exposes `lesson_status` and `lesson_work_type` (`security_invoker=true`, no `anon`).
- `day_overrides`/`day_override_entries`, `bell_day_exceptions`/`bell_day_exception_slots` schemas and RLS verified live for T-081: RLS on, policies `TO authenticated`, `anon` without access.
- Function grants verified live for T-081: 15 app-facing functions (`get_day_schedule`, `get_week_schedule`, `get_journal_sequence`, `generate_lessons`, `generate_lessons_preview`, `get_bell_schedule`, `copy_standard_day`, `add_substitution_lesson`, `set_lesson_replaced`, `get_substitutions_made`, `get_lessons_replaced`, `sync_held_lessons`, `mark_lesson_held`, `save_lesson_plan`, plus the earlier `save_lesson_record`/`set_journal_mark`/`clear_journal_mark`) all grant EXECUTE only to `authenticated`/`postgres`; `anon` has none of them.
- `anon`: no table privileges in `public` and no EXECUTE on any `public` or `private` function; the only exception is `ops.keepalive()` (intended).
- `authenticated` cannot update `profiles.role` and cannot insert into `profiles`.
- One Auth user (email confirmed) with a matching profile of role `owner`. Email and UUID are not stored in the Hub.
- Demo data (all fictional): last full recount 2026-12-11 (10 students, 1 journal, 5 `[ДЕМО]` lessons, 50 lesson records, 10 assessments, 1 demo schedule entry, 0 plan items); not recounted since — several test dry-runs and T-078/T-094 applications have touched the database, so these numbers are stale. `generate_lessons` has still not been run on the live project.
- Security Advisor last checked 2026-12-14 (T-078 post-apply): only the leaked-password warning.
- Keep-alive workflow (`ops.keepalive()`) still runs on schedule; last explicitly checked 2026-12-07 (HTTP 200).

## Auth (owner's statements, per DATA_CONTRACT §9 and §12.2)
- On 2026-12-09 the owner disabled "Allow new users to sign up" on the NEW project (it had stayed enabled since the project was created on 2026-12-05) and saved it; manual linking and anonymous sign-ins were always off, Confirm email on. Site URL and Redirect URLs were set to the Pages address the same day. On 2026-12-10 the owner repeated that these checks were done. No settings screenshot is stored in the Hub, so this is the owner's statement, not VERIFIED by Claude (Claude cannot read Auth settings).
- Owner signed in on the NEW database on 2026-12-08 (password reset through the SQL Editor).
- Never insert rows into `auth.users` by SQL and never share service-role or secret keys. The `SJ_BACKUP_DB_URL` GitHub secret (T-043) holds a privileged direct-Postgres connection string; it is a repository secret only, never written into the Hub or any file in either repo.

## NOT VERIFIED
- Full behavioural RLS re-run on the NEW database (owner, anon, user without a profile) after T-072/T-073/T-091/T-092/T-094/T-078 (T-023B) — stated explicitly as still open in DATA_CONTRACT v1.4 itself.
- SQL tests `t072_lessons.sql` and `t094_replacements.sql` — never run line by line by either executor or by Claude.
- Two-teacher isolation (T-050).
- T-064: clearing a mark on the deployed site (setting and changing are owner-confirmed).
- T-061b, T-095, T-076: not checked in a browser by Claude; owner's 360 px smoke tests are still pending for all three (T-076 is already live on prod, so its smoke test doubles as a production check — see the Open small items in TASKS.md).
- T-043: the backup workflow itself — both runs so far failed; nothing has been confirmed to work yet (see the T-043 section above).
- The app does not yet show lesson numbers, kinds or colleague names, the lesson plan, or the T-091 trigger error in a friendly way (T-074/T-075/T-077 will cover parts of this).

## Next
1. Owner: paste the failing-step log from the T-043 backup workflow so Claude can diagnose (leading hypothesis: Direct connection is IPv6-only, GitHub runners are IPv4-only — fix would be switching the `SJ_BACKUP_DB_URL` secret to a Session pooler URI, but unconfirmed).
2. ChatGPT/Codex: T-074 (home screen), then T-075 (week view, depends on T-074). T-077 (lesson-plan editor) still has no card.
3. Owner: smoke tests at 360 px for T-061b, T-095, T-076 (live on prod); decide the CSV export of cancelled/replaced/future lessons.
4. Claude/owner: T-023B (behavioural RLS re-run) once T-043 is unblocked, since it's lower priority than getting backups working.
