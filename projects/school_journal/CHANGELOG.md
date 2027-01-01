## 2027-01-01 — T-128 REWORK 2
- Persisted lesson-scoped homework save errors in state so they remain visible after the lesson form re-renders.
- Successful saves update the matching `s.lessons` item by ID regardless of the active screen; the open form prefers `d.lesson.homeworkText`.
- Added tests for both behaviors and for draft restoration using the real `captureLessonDrafts` / `restoreLessonDrafts` functions.
- CI #519 passed on `7b2d75627b2474f8b5572c124c7b5f686530476f`: 302/302 tests, static checks, build and Pages subpath. PR #86 remains open and unmerged.

## 2027-01-01 — T-128 REWORK fixes submitted for review
- Fixed the three findings in app PR #86: preserve student-form drafts on lesson-homework save, restore the template caret after native pointer/touch placement, and prevent stale save responses from updating another lesson.
- Added behavioral tests for draft preservation, caret restoration, and stale/matching lesson save responses.
- CI #514 passed on `50657e80d8982b9c781011d8972b35f816f09bb1`: 298/298 tests, static checks, build and Pages subpath. PR #86 remains open and unmerged.

## 2027-01-01 — T-127 DONE; T-126 and T-127 merged
- T-126 app PR #83 squash-merged to `main` (`a9578f8`).
- T-127 accepted per `tasks/T-127_REVIEW.md`; app PR #84 squash-merged to `main` as `f55c2085872ae6bc01bca833d4358596d574dd0d`.
- CI #508 on the merged PR head passed (static checks, unit tests, build and Pages subpath). GitHub Pages deployment #75 succeeded on merge commit `f55c208`.

## 2027-01-01 — T-125 REWORK
- Applied tolerant average truncation, separated manual summary input from calculated placeholder, and skipped no-op summary writes.
- Moved annual lesson loading into the summary error boundary so a failed fetch does not block the journal grid.
- Regression tests added; CI run #53135661629 passed. Visual checks at 360px/1280px in three themes remain pending.

## 2027-01-01 — D19 / T-125 submitted for review
- Recorded D19 and started T-125 on `codex/T-125`; added the app implementation as [school_journal PR #81](https://github.com/teachersergiy-wq/school_journal/pull/81).
- CI passed (run #491: static checks, unit tests, build and Pages subpath). Visual verification remains pending; no merge or database/schema changes.

# Changelog — School Journal

## 2026-12-31 — T-120 implementation submitted for review
- Recorded owner decision D17 and moved T-120 to REVIEW after opening school_journal PR #77.
- No database migration or existing-data rewrite; CI passed on app PR #77 (run 52959864315): 252/252 tests; static checks, build and Pages subpath check all green.

## 2026-12-28 — D16 and record sync
- Hub records aligned with the repository state after the Codex audit (Hub PR #34).
- D16 recorded; cards T-113 and T-114 added.

## 2026-12-26 — D11: setup forms
- Owner approved the work order; cards T-100…T-103 added; contract section 13 proposed in the app repository.
- Owner's setup vision checked against code, contract and live database (`UI_REQUIREMENTS.md`); Claude and Codex proposals merged (`PROPOSALS.md`).
- Contract section 13 merged (school_journal PR #52, `40feeea`).
- T-098 (PR #51) reviewed: REWORK. Week-view bug cause found (CSP blocks inline grid styles).
- D12: empty lesson slots are shown as «вікно»; added to the T-098 rework.
- T-098 round 2: REWORK. Owner confirmed weekend variant A; T-099 merged into T-098.
- `HANDOFF_CLAUDE.md` rewritten for continuation from another account.

## 2026-12-13 — T-094 applied to the live database
- On the owner's signal Claude applied `20261213010000`, `20261213010050`, `20261213010100` from `724ff91` in one transaction (checksums verified; history rows written with the file versions; the temporary `http` extension removed).
- Checked after: 20 migrations; 9 lessons, 40 records, 12 assessments, lesson data unchanged; SELECT-only on the two views; no `anon` EXECUTE; Security Advisor only the leaked-password warning.

## 2026-12-13 — T-094 accepted and merged (not applied)
- Grok delivered rounds 2–5 of PR #36. Claude ran rolled-back dry runs on the live project; no lasting change (17 migrations, 9 lessons).
- On the owner's instruction Claude uploaded the full `t094_replacements.sql` (the branch copy was truncated) and fixed one handoff paragraph. Final run at `25dbd1e`: three migrations apply; `t094`, `t073`, `t092`, `t091` PASS; CI green. Verdict ACCEPTED; squash-merged as `724ff91`.
- Migrations are not applied to the live database; the owner's signal is required.

## 2026-12-13 — T-061b merged; T-094 (PR #36) verdict REWORK; hub resynced
- ChatGPT delivered T-061b (school_journal PR #34). Claude's first verdict (head `4e9f1eda`) was REWORK: unsaved student fields were lost and the status note/confirmation carried over to another lesson. ChatGPT fixed both and added tests (CI run #124 green, head `01294340`); Claude's second verdict was ACCEPTED (code and CI read, not run in a browser). The owner merged the PR at 00:05 Europe/Kyiv. Open small items: focus loss in `saveLessonMutation`, owner decision on CSV export of cancelled/replaced/future lessons, owner smoke test at 360 px.
- Grok delivered T-094 as PR #36 (`grok/T-094`, 3 migrations + `t094_replacements.sql` + handoff; VERIFIED: NOT RUN). Claude read the three migrations and checked the live database read-only (no SQL changes). Verdict REWORK with blockers: B1 missing `grant execute` on `private.try_hold_lesson` for `authenticated` (would break `sync_held_lessons` and mark saving); B2 `private.school_now()` shifts time by the UTC offset; B3 excess rights of `authenticated` on `v_lesson_numbers` and `v_lesson_window` not removed; B4 extra → regular does not take a plan topic (D7 §I.1); B5 `enforce_lesson_kind_rules` silently nulls the colleague's name and rejects updates of extra lessons with an empty topic. The dry-run (three migrations + t094 tests + regression t092/t073/t091 in a rolled-back transaction) follows after the fixes. Nothing was applied to the live database.
- Read-only check of the live project: 17 migrations, last `t092_lesson_numbering` (version `20261212210000`); `private` helper functions executable by `authenticated` are `current_app_role`, `is_class_teacher`, `is_journal_teacher`, `is_owner`, `plan_assignments`. Found that `authenticated` still has excess rights on the views `v_lesson_numbers` (DELETE, INSERT, REFERENCES, SELECT, TRIGGER, TRUNCATE, UPDATE) and `v_lesson_window` (REFERENCES, SELECT, TRIGGER, TRUNCATE) — a leftover of T-092, to be fixed in T-094.
- TASKS.md and CURRENT_STATE.md resynced (PRs #33, #34, #35 merged, #36 open; T-061b DONE; T-094 REWORK). The T-094 migration file `20261212210000_replacements_held_rule.sql` has the same version number as the live T-092 history entry; Grok is asked to use later timestamps.

## 2026-12-12 — T-033 and T-092 merged; D5–D7; task cards
- PR #33 (T-033) and PR #35 (T-092, Grok) merged. T-092 migration `t092_lesson_numbering` was applied to `jhvlgjjpwtxpxmshdqza` (automatic continuous numbering, `lesson_kind`, number in the grid view). The previous Claude session verified it by reading and the Security Advisor; the SQL tests were not re-run after application.
- Owner decisions D5 (two numbers), D6 (replacements, display, reports, held rule) and D7 (topic of an extra lesson typed by hand; extra ↔ regular switch) recorded in `DECISIONS.md`.
- Task cards T-078, T-061b, T-092, T-093, T-094, T-095, T-076 written or revised; queues set in TASKS.md.

## 2026-12-11 — T-064 merged; T-073 and T-091 accepted and applied; task board resynced
- ChatGPT delivered T-064 (school_journal PR #30, merged 2026-12-11, head `24e6f53`): student-by-lesson dialog opened from the journal grid; marks set through the existing RPCs `set_journal_mark` / `clear_journal_mark`; tests included. Claude reviewed it: app code only, no migration needed. The owner's live check on the deployed site is still to be recorded.
- Grok delivered T-073 (PR #31, merged 2026-12-11, head `3aa49e5`). Claude ran the migration in a rolled-back transaction on the live project, verdict ACCEPTED, then applied `lesson_plan` to `jhvlgjjpwtxpxmshdqza` (history version `20261211104820`). Adds `lesson_plan_items`, `effective_topic`, `save_lesson_plan`.
- Grok delivered T-091 (PR #32, merged 2026-12-11, head `f9295d7`): triggers so that a student marked absent cannot have an assessment on that lesson (owner decision O-3, variant a). Claude reviewed the design (advisory lock as in O-1, SECURITY INVOKER, no GRANT needed for trigger functions, pre-check of existing data) and ran its own dry run in a rolled-back transaction: all 9 checks a–i passed (blocking in both directions, release after clearing, other student unaffected, moving an assessment onto an absent pair, compatibility with the board rule, anon without rights, path through `save_lesson_record`). The pre-check found no violations in live data. Verdict ACCEPTED; Claude applied `absent_without_assessments` (history version `20261211104944`).
- Claude re-checked the live project after both migrations: 16 migrations; 16 public tables, RLS on all; 45 policies, none for role `public`; `anon` has no table grants and no EXECUTE on `public`/`private` functions; both T-091 triggers present; demo data unchanged (5 lessons, 50 records, 10 assessments, 0 plan items). Security Advisor: only the leaked-password warning.
- TASKS.md resynced: T-064, T-073, T-091 DONE; T-033, T-061b, T-077 unblocked; T-074–T-076 backend ready; new "Next up" block at the top, with the rule that an executor marks a task IN PROGRESS with its branch name before starting, to prevent duplicate work. CURRENT_STATE.md updated.

## 2026-12-10 (morning) — T-072 accepted and applied; task cards T-064 and T-033
- Grok delivered T-072 (school_journal PR #29, merged 2026-12-10, head `59d5a3e`). Grok reported only a commit; the tests were not run by the executor.
- Claude read the migration and ran it together with checks inside one transaction on the live project, then rolled it back (verified afterwards that nothing had changed): the five existing lessons became `held`; `generate_lessons` created 16 lessons and skipped 1 calendar day, a second call created 0; records and held lessons stayed unchanged; the continuous number had no gaps and gave NULL for cancelled and replaced lessons; bell times were found for all lessons; the day and week schedule returned the new fields; `v_lesson_window` returned the new columns; `anon` could not execute any new function or read the view.
- Verdict ACCEPTED. After the owner's signal Claude applied `20261210090000_lesson_status_generation` to `jhvlgjjpwtxpxmshdqza` (history version `20261210061551`) and re-checked: 14 migrations, 5 lessons `held`, 50 records unchanged, 4 functions executable by `authenticated` only with a pinned `search_path`, RLS on all 15 tables, Security Advisor only the leaked-password warning. `generate_lessons` was not called on the live project.
- Task cards `tasks/T-064.md` (student-by-lesson dialog) and `tasks/T-033.md` (edit/delete lessons, context menu, CSV export) were written for Codex; T-033 starts after T-064. New open items: T-061b (grid highlighting by `lessons.work_type` and UI to set status and work type), T-073 card, card for the owner's O-3 trigger.

## 2026-12-10 — Hub sync after PR #26/#27, NEW database check, T-072 card
- School Journal PR #26 (DATA_CONTRACT fixes and owner decisions 17–19) and PR #27 (T-061 journal grid) were merged on 2026-12-09. PR #27 is the T-061 work rebased onto the current `main` with the missing `journal-grid.css`, `main.js` grid screen and tests added; CI passed. The owner confirmed the grid works on the deployed site.
- PR #17 and PR #24 were closed without merge as superseded (T-090, done by ChatGPT, verified by Claude).
- Claude re-checked the NEW Supabase project `jhvlgjjpwtxpxmshdqza` read-only: 13 migrations through `schedule_entries`; RLS on all 15 public tables; 41 policies, none for role `public`; `anon` has only `ops.keepalive()`; `authenticated` cannot change `profiles.role`; one confirmed owner account; demo data present. Security Advisor: only the leaked-password warning.
- DATA_CONTRACT v1.3 is ACCEPTED by the owner (2026-12-10). Per the contract, signup on the NEW project was found enabled and was disabled on 2026-12-09, and Site URL / Redirect URLs were corrected the same day; the keep-alive workflow runs succeeded on 2026-12-07. The owner repeated on 2026-12-10 that the Auth checks were done; no screenshot is stored, so these are recorded as the owner's statements.
- Task card `tasks/T-072.md` written for Grok (lesson status/type, `generate_lessons`, continuous number, extended schedule functions and grid view columns).

## 2026-11-21 — DATA_CONTRACT v1.1, database verification, demo data, and Pages
- The owner confirmed DATA_CONTRACT v1.1 on 2026-11-21. The acceptance status update in the app repository is proposed in PR #10.
- The live database has nine applied migrations: `20261101190138_core_schema`, `20261101190500_save_lesson_record_rpc`, `20261101215100_v_lesson_window`, `20261101220000_handle_new_user`, `20261101232000_security_hardening` (2026-11-14), `20261114220000_board_exclusivity` (2026-11-17), `20261117010000_assessment_kinds_independent_control` (2026-11-17), `20261118000000_revoke_trigger_fn_execute` (2026-11-21), and `20261118000100_keepalive` (2026-11-21).
- T-024 demo data was applied on 2026-11-17: one journal, five lessons prefixed `[ДЕМО]`, 50 records, and assessments of all five kinds.
- Claude completed T-023B checks on 2026-11-17 and repeated them after migrations on 2026-11-21: owner, `anon`, user without a profile, role change, the board grade/refusal rule, and `ops.keepalive()` for `anon`. Two-teacher isolation was not tested (T-050). The report is `docs/RLS_TEST_REPORT.md` on `main` after PR #9.
- The Security Advisor reports only the compromised-password-protection warning. Data API exposes `graphql_public` and `public`; automatic exposure of new tables is disabled; `ops` has not yet been added to exposed schemas.
- PR #7 was merged and the GitHub Pages deployment workflow succeeded with Source = GitHub Actions. PR #8 merged T-031 code; live sign-in has not been checked. PR #9 merged the keep-alive migration, which is applied to the live database.
- T-006 owner steps remain: create `SJ_SUPABASE_URL` and `SJ_SUPABASE_ANON_KEY` repository variables, expose `ops` in Data API, run the keep-alive workflow manually, and set Supabase Auth `Site URL` / Redirect URLs to the Pages address.

## 2026-11-14 — T-007 and T-023A completed
- The owner's Supabase Auth screenshot verified that new-user signup, manual linking, and anonymous sign-ins are disabled, email confirmation is enabled, and Save is inactive. The Data API screenshot showed `graphql_public` and `public` exposed, with `private` not exposed. The owner disabled “Automatically expose new tables”.
- School Journal pull request #2 was merged after Claude's verdict ACCEPTED at head `06dddbb`. Claude applied migration `20261101232000_security_hardening` to live project `dtpyvyedcptdkdsowmco` through the Supabase integration. Migration history version: `20261114200113`.
- Catalog reads and tests in a rolled-back transaction verified that `anon` has no privileges on any table, view, or the `public` schema; Row-Level Security is enabled on all 11 tables; and all 31 policies apply only to `authenticated`. Helper functions are in `private`, with no old copies in `public`. Role changes through the API are rejected by the column privilege, including for the owner.
- The owner can see 10 students and the owner's own profile; a user without a profile sees zero rows. The Security Advisor reports one warning: protection against compromised passwords is disabled and may be unavailable on the Free plan.
- With “Automatically expose new tables” disabled, newly created tables and functions owned by `postgres` do not grant privileges to `authenticated` or `service_role` by default. Future migrations must explicitly grant needed privileges, enable Row-Level Security, and define policies.

## 2026-11-08 22:00 (Europe/Kyiv) — T-008 GitHub safeguards verified; T-007 blocked
- Verified in `teachersergiy-wq/school_journal` settings: secret scanning and push protection were already enabled; `main` now requires pull requests and forbids force pushes (no approval count required).
- Future commit messages should start with an agent tag such as `[codex]`, `[chatgpt]` or `[grok]`.
- T-007 remains BLOCKED: opening the project Auth page redirected to Supabase Dashboard sign-in. No Auth setting was changed. Resume after owner signs in, disable public signup, and verify the saved value.

## 2026-11-01 22:26 (Europe/Kyiv) — First Auth account confirmed and promoted to owner
- Owner accepted the Dashboard invitation. Verified the exact Auth account exists, email is confirmed, sign-in is recorded, an email identity and password credential exist, and the trigger-created profile is present.
- Updated only the matching `public.profiles` row from `teacher` to `owner`; re-queried and verified `role='owner'`.
- The browser displayed `ERR_CONNECTION_REFUSED` for `localhost` after the invitation link was clicked. Database verification confirms the Auth flow completed; the failure is the post-verification redirect target, not account creation.
- The deployed PWA host has not yet been chosen (T-006), so no production URL was guessed or written to Supabase Auth URL Configuration. Set Site URL / Redirect URLs once the host is deployed.
- Personal email, UUID, password, and any secrets are intentionally excluded from this Hub entry.

## 2026-11-01 22:13 (Europe/Kyiv) — Auth profile trigger applied
- Applied `supabase/migrations/20261101220000_handle_new_user.sql` from `teachersergiy-wq/school_journal` main.
- Supabase migration history recorded version `20261101201315`, name `20261101220000_handle_new_user`.
- Verified `public.handle_new_user()` exists; trigger `on_auth_user_created` on `auth.users` exists and is enabled.
- Trigger inserts a matching `public.profiles` row with default role `teacher` on Auth user creation.
- At the time of applying this migration (22:13), `auth.users` and `public.profiles` were empty. Subsequent owner invitation and role-promotion results are recorded in the 22:26 changelog entry above.
- The available Supabase integration exposes SQL/migration operations but not Auth Admin invite/create-user operations. Owner must use Dashboard → Authentication → Users → Add user → Send invitation; do not insert directly into `auth.users` with SQL or share service-role/secret keys.
- Security Advisor now also reports `public.handle_new_user()` among SECURITY DEFINER functions executable by anon/authenticated. Grok must revoke unnecessary direct EXECUTE while retaining the Auth trigger, and review its search_path, in a corrective migration.
- Details: [DATABASE_APPLY_REPORT.md](DATABASE_APPLY_REPORT.md).

## 2026-11-01 (late evening)
- PR #1 (T-020) merged to main.
- Live Supabase `dtpyvyedcptdkdsowmco` has core schema + RPC.
- Grok added docs branch: T-023 RLS tests, T-006 keep-alive, T-043 backup/export.

## 2026-11-01
- DATA_CONTRACT ACCEPTED; T-005 project created; T-020 delivered.

## 2026-10-31
- Project created by merging school-attendance and school-gradebook.
