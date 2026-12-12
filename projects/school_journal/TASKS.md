# Task board — School Journal

Priority: **class journal first**, attendance and meals second. Everything must be free. Single user for now, ready for several teachers; repository stays public.
Status legend: PLANNED, IN PROGRESS, REVIEW, ACCEPTED, REWORK, BLOCKED, DEFERRED, DONE, PARTIAL.
Last reviewed by Claude: 2026-12-12 (GitHub states checked against PR history, PRs #29–#33 merged, no open PRs; database migration history checked on the new project `jhvlgjjpwtxpxmshdqza`: 16 migrations, the last one `absent_without_assessments`; cards T-078, T-061b, T-092 and T-093 written 2026-12-12; owner decision D5 recorded in `DECISIONS.md`).
**Old vs new database:** dates marked "OLD DB" were achieved on the lost project `dtpyvyedcptdkdsowmco` and do not prove anything for the new project. "NEW DB" marks what was confirmed on `jhvlgjjpwtxpxmshdqza`.

## Next up (as of 2026-12-12) — check here before starting anything
Already DONE, do **not** redo: T-033 (PR #33), T-064 (PR #30), T-072 (PR #29, applied), T-073 (PR #31, applied), T-091 (PR #32, applied).

| Order | ID | Who | Why now |
|---|---|---|---|
| 1 | [T-092](tasks/T-092.md) | Grok | Card ready (2026-12-12): automatic lesson numbering in the database (owner decision D5). Must go BEFORE T-078, because both change `get_day_schedule` and `get_week_schedule` |
| 2 | [T-078](tasks/T-078.md) | Grok | Card ready; start after T-092 is accepted, and rebase on its migration |
| 3 | [T-061b](tasks/T-061b.md) | ChatGPT or Codex | Card ready; unblocked (T-033 merged): grid highlighting by `lessons.work_type`, lesson status and type UI |
| 4 | [T-093](tasks/T-093.md) | ChatGPT or Codex | Card ready; starts only after T-092 is applied and T-061b is merged: show №N, lesson kind, unnumbered lessons highlighted |
| 5 | T-074–T-077 | Codex | Backend ready: T-072 and T-073 live; cards not written yet |
| — | T-081 | Claude | Record T-072, T-073, T-091 and decision D5 (numbering through the school year, `extra` not numbered) in the contract |

**Open owner questions (D5):** (a) remove or keep the manual slot select 1–10 in the forms (kept and relabelled «Слот за розкладом» until decided); (b) whether an `extra` lesson still takes the next plan topic (plan logic unchanged until decided).
Only one executor per task. Before taking a task, the executor sets it to IN PROGRESS here with the branch name. T-061b and T-093 change the same screens: the second PR to merge must rebase; each executor stays inside its own card.

## Phase 0 — Decisions and foundation
| ID | Who | Task | Status |
|---|---|---|---|
| T-001 | Owner + Claude | Decide D1–D3, priority and the free-only rule | DONE (2026-10-31) |
| T-002 | Claude | Create `projects/school_journal/`, update `PROJECTS.md`, mark old projects as merged | DONE (2026-10-31) |
| [T-003](tasks/T-003.md) | Owner | Locate legacy sources, without real student data | PLANNED |
| [T-004](tasks/T-004.md) | Owner | Create the repository `school_journal` | DONE (2026-11-01; stays PUBLIC, see DECISIONS) |
| [T-005](tasks/T-005.md) | Owner + Claude | Create the separate free Supabase project | DONE (2026-11-01; migrated to a new free project 2026-12-06/07, see `MIGRATION_TO_NEW_SUPABASE.md`) |
| [T-006](tasks/T-006.md) | Claude proposes, Owner decides | Free hosting and keep-alive | DONE (Pages deployed in live mode against the NEW DB, checked 2026-12-08; keep-alive workflow runs #12/#13 succeeded with HTTP 200 on 2026-12-07 per DATA_CONTRACT §12.2; anon can execute `ops.keepalive()`, checked by Claude 2026-12-10) |
| — | Owner + Claude | Site URL and redirect URLs | DONE per owner (set to the Pages address on 2026-12-09, per DATA_CONTRACT §12.2; the owner repeated on 2026-12-10 that it was done; not verified by Claude, no screenshot) |
| [T-007](tasks/T-007.md) | Owner | Disable public signup in Supabase Auth | DONE on OLD DB (verified 2026-11-14 from the owner's screenshot). NEW DB: done per owner (signup was found enabled and was disabled and saved on 2026-12-09, per DATA_CONTRACT §9; the owner repeated on 2026-12-10 that it was verified); not verified by Claude, no screenshot |
| [T-008](tasks/T-008.md) | Owner | Public-repository safeguards: secret scanning, push protection, branch protection on `main` | DONE (VERIFIED 2026-11-08) |

## Phase 1 — Requirements (journal first)
| ID | Who | Task | Status |
|---|---|---|---|
| [T-010](tasks/T-010.md) | Claude + Owner | Open journal questions | DONE in the contract (2026-11-01); UI points (edit/delete, context menu) delivered in T-033 (PR #33, 2026-12-12) |
| [T-012](tasks/T-012.md) | Claude | Roles and permissions matrix | PARTIAL (contract section 5; to be simplified for one user in T-014) |
| [T-013](tasks/T-013.md) | Claude (Grok reviews) | `DATA_CONTRACT.md` v0 | DONE (ACCEPTED 2026-11-01) |
| [T-014](tasks/T-014.md) | Claude + Owner | Contract v1.1: teacher-ready single user, journal uniqueness, assessment kinds, record decisions | DONE (owner accepted DATA_CONTRACT v1.1 on 2026-11-21; since updated to v1.3, see T-081 row) |
| [T-011](tasks/T-011.md) | Claude + Owner | Attendance and meals details | DEFERRED |

## Phase 2 — Database (Grok)
| ID | Task | Status |
|---|---|---|
| T-020 | Core schema, RPC, view, Auth trigger, starter seed | DONE (OLD DB: live schema with hardening. NEW DB: all migrations re-applied 2026-12-06, 12 migrations through `revoke_private_fn_execute`; 16 in total as of 2026-12-11 with `schedule_entries`, `lesson_status_generation`, `lesson_plan` and `absent_without_assessments`, checked by Claude 2026-12-11) |
| T-021 | Journal schema | DONE (delivered in T-020; hardened after T-023A; board_exclusivity applied; NEW DB: applied 2026-12-06) |
| [T-023A](tasks/T-023A.md) | **Security hardening migration (P0), keeps teacher policies** | DONE (OLD DB: applied 2026-11-14, history version `20261114200113`. NEW DB: `security_hardening` applied 2026-12-06, history version `20261206112808`) |
| T-023C | Revoke anon/PUBLIC EXECUTE on `private` functions | DONE (school_journal PR #20 merged 2026-12-06; NEW DB: `revoke_private_fn_execute` applied 2026-12-06; anon has no EXECUTE on `private` functions, checked 2026-12-08) |
| [T-023B](tasks/T-023B.md) | Row-Level Security verification: owner, anonymous user, non-owner | DONE on OLD DB (Claude verified 2026-11-17 and 2026-11-21). NEW DB: static state re-checked 2026-12-10 after T-072 (RLS on for all 15 public tables at that time, `anon` has no grants except `ops.keepalive()`, `authenticated` cannot update `profiles.role`); after T-073 there are 16 public tables, RLS is on for all of them including `lesson_plan_items` (checked 2026-12-11); the T-091 dry run confirmed anon has no rights on the new paths; `security.sql` 9/9 and the T-069/T-070/T-071 tests were re-run by Claude on 2026-12-09 per DATA_CONTRACT §9; a full behavioural re-run of the owner/anon/no-profile matrix is NOT done. Two-teacher isolation remains untested under T-050 |
| [T-024](tasks/T-024.md) | Synthetic demo data | DONE (OLD DB: applied 2026-11-17. NEW DB: present, checked 2026-12-10: 1 journal, 5 lessons with `[ДЕМО]` prefix (now all `held`), 50 records, 10 assessments (8 on 2026-12-08), 10 students; no absent student with an assessment, pre-check for T-091 on 2026-12-11) |
| T-022 | Attendance and meals schema | DEFERRED (after T-011) |
| T-025 | Report views | DEFERRED (after T-022) |
| T-050 | Enable several teachers: custom SMTP, invitations, owner screen to assign journals, two-teacher RLS test, privacy requirements | DEFERRED (when the owner decides) |

## Phase 3 — Application (ChatGPT or Codex)
| ID | Task | Status |
|---|---|---|
| [T-030](tasks/T-030.md) | PWA skeleton on mock data | DONE (PR #3 merged 2026-11-15; CI passed) |
| T-031 | MVP-1 journal: journals list and lesson dates from Supabase | ACCEPTED (code merged in PR #8; live sign-in on the NEW DB verified 2026-12-08, see T-031L) |
| T-032 | MVP-1 journal: lesson window with the characteristics, `н`, save through RPC | ACCEPTED (PR #14 merged 2026-11-28; CI passed, 17 tests; awaits live-database verification on the NEW DB, see T-031L) |
| [T-033](tasks/T-033.md) | MVP-1 journal: edit/delete lesson, context menu, export | DONE (PR #33 merged 2026-12-12 06:55 UTC, branch `chatgpt/T-033`, head `6dbba86`; Claude verdict ACCEPTED, CI passed; the owner's smoke test on the deployed site is not yet reported; follow-up remarks: export student order as in the grid and the CSV header numbering (both in T-093), CSV formula-injection guard, modal focus handling, wording of the date-change confirmation) |
| T-034 | MVP-2: attendance submission | DEFERRED |
| T-035 | MVP-2: meals and reports | DEFERRED |

## Phase 4 — Quality and launch
| ID | Who | Task | Status |
|---|---|---|---|
| T-040 | Claude | End-to-end acceptance on synthetic data | PLANNED |
| T-041 | Claude + Grok | Security and personal-data review | PLANNED |
| T-042 | Owner | Pilot in one class | PLANNED |
| T-043 | Grok | Free backup/export | PARTIAL (docs on branch `grok/T-023-docs`) |

## Schedule and navigation (approved 2026-11-22)
Schedule-model review: ACCEPTED as input to DATA_CONTRACT v1.2. T-070 and later migrations begin after v1.2 is approved.
PR numbers below are in `school_journal` unless written as `hub#N`.

| Stage | ID | Who | Task | Status |
|---|---|---|---|---|
| A | T-069 | Grok | Add `assessments.in_journal` | DONE (PR #15 merged 2026-11-28; migration `20261122000000_assessment_in_journal.sql` applied to the NEW DB in package M3, 2026-12-06) |
| A | T-031L | Owner | Live sign-in check on the NEW DB | DONE (owner verified 2026-12-08: sign-in on the NEW DB works, journals list and lesson window open without errors; Auth log shows last sign-in 2026-12-08 10:25 UTC, role owner; the owner set a new password through the SQL Editor because the old one did not carry over) |
| A | T-060 | Codex | Navigation to journals | DONE (PR #11 merged 2026-11-27) |
| A | T-062 | Codex | Lesson-to-journal link | DONE (PR #12 merged 2026-11-28) |
| A | T-063 | Codex | Add a lesson manually | DONE (PR #13 merged 2026-11-28) |
| A | T-032 | Codex | Lesson window save | ACCEPTED (PR #14; see Phase 3 row above) |
| A | T-061 | Codex | Journal grid | DONE (PR #17 closed 2026-12-09 as superseded; the work was rebased onto the current `main` by Claude and merged as PR #27 on 2026-12-09, CI passed; the owner confirmed on 2026-12-09 that the button and the grid work; grid highlighting is still temporary, based on `assessments.kind`; `lessons.work_type` now exists, see the T-061b row) |
| A | [T-061b](tasks/T-061b.md) | ChatGPT or Codex (owner assigns) | Grid highlighting by `lessons.work_type`; UI to set lesson status and work type | PLANNED, card written 2026-12-12, unblocked (T-072 applied 2026-12-10; T-033 merged 2026-12-12) |
| A | [T-064](tasks/T-064.md) | ChatGPT | Student-by-lesson dialog | DONE (PR #30 merged 2026-12-11, branch `chatgpt/T-064`, head `24e6f53`; reviewed by Claude: app code only, uses the existing RPCs `set_journal_mark`/`clear_journal_mark`, tests included, no migration needed; replaces the temporary grid-cell navigation from T-061; the owner confirmed on 2026-12-11 that on the deployed site a mark is set and changed from the grid; clearing a mark was not reported; not checked by Claude in a browser) |
| A | [T-033](tasks/T-033.md) | ChatGPT | Edit/delete lessons, context menu and export | DONE (PR #33 merged 2026-12-12; see Phase 3 row) |
| A | [T-093](tasks/T-093.md) | ChatGPT or Codex (owner assigns) | Show the automatic lesson number (№N), lesson kind (regular / extra / substitution), unnumbered lessons highlighted in the grid; slot relabelled | PLANNED, card written 2026-12-12; starts after T-092 is applied and T-061b is merged (owner decision D5) |
| A | T-090 | ChatGPT | Close superseded PRs #17 and #24 with comments | DONE (2026-12-09; verified by Claude: both closed, not merged, one comment each) |
| B | T-070 | Grok | Terms, bells, and calendar | DONE (PR #18 merged 2026-12-04; migration `20261201090000_schedule_dictionaries.sql` applied to the NEW DB 2026-12-06) |
| B | T-071 | Grok | Weekly schedule and resolvers | DONE (PR #23 merged 2026-12-08; `schedule_entries` migration applied to the NEW DB 2026-12-08, 1 demo entry present; `t071_schedule.sql` without exceptions and security checks 13/13 pass; re-run by Claude 2026-12-09 per DATA_CONTRACT §9; contract: PR #25 (DATA_CONTRACT v1.3) merged 2026-12-08; owner decisions 17–19 merged via PR #26 on 2026-12-09, PR #24 closed as superseded) |
| B | [T-072](tasks/T-072.md) | Grok | Lesson status/type, generation, and continuous number | DONE (PR #29 merged 2026-12-10, head `59d5a3e`; Claude verdict ACCEPTED after a dry run of the migration and checks in a rolled-back transaction on the live project; migration `20261210090000_lesson_status_generation` applied by Claude on 2026-12-10, history version `20261210061551`; the five demo lessons are `held`; `generate_lessons` has NOT been called, so no generated lessons exist yet; Grok's own tests (`t072_lessons.sql`) were not run by the executor and were not read line by line by Claude) |
| B | [T-073](tasks/T-073.md) | Grok | Lesson plan and topic shifting | DONE (PR #31 merged 2026-12-11, branch `grok/T-073`, head `3aa49e5`; Claude verdict ACCEPTED after a dry run in a rolled-back transaction; migration `lesson_plan` applied by Claude on 2026-12-11, history version `20261211104820`; adds `lesson_plan_items` (RLS on, 0 rows), `effective_topic`, `save_lesson_plan`) |
| B | T-074 | Codex | Home screen with today's schedule | PLANNED, backend ready (note: `get_day_schedule` computes the continuous number over the whole term on every call; check speed on a real term; card not written yet; will be affected by T-092) |
| B | T-075 | Codex | Week view | PLANNED, backend ready (card not written yet) |
| B | T-076 | Codex | Lesson sequence view | PLANNED, backend ready (card not written yet) |
| B | T-077 | Codex | Lesson-plan editor | PLANNED, unblocked (T-073 applied 2026-12-11; card not written yet) |
| C | [T-078](tasks/T-078.md) | Grok | Day exceptions: `day_overrides`, bell exceptions, effective-day schedule functions, `generate_lessons` update, `copy_standard_day` | PLANNED, card written 2026-12-12; start after T-092 is accepted (same functions), rebase on its migration |
| C | T-079 | Codex | Day-exceptions editor | PLANNED (after T-078) |
| C | T-080 | Codex | Schedule setup screens | PLANNED |
| C | T-081 | Claude | DATA_CONTRACT: v1.2 then v1.3, Stage C still to come | IN PROGRESS (v1.2 merged 2026-12-04, PR #16; v1.3 merged 2026-12-06, PR #19, ACCEPTED by the owner 2026-12-10, PR #28; PR #21 aligned it with the migration log; PR #25 recorded T-071 in §4.15 and §§5–6; PR #26 (2026-12-09) corrected the rights matrix and recorded decisions 17–19; the contract's "current database state" section should record T-072, T-073 and T-091; owner decision D5 (2026-12-12) must change 10.3: numbering through the school year, `extra` not numbered; full Stage C contract waits on T-078–T-080) |
| — | [T-091](tasks/T-091.md) | Grok | Trigger "an absent student cannot have assessments" (owner decision O-3, variant a, 2026-12-10) | DONE (PR #32 merged 2026-12-11, branch `grok/T-091`, head `f9295d7`; Claude verdict ACCEPTED: triggers use an advisory lock as in O-1, SECURITY INVOKER, pre-check of existing data found no violations; Claude's own dry run in a rolled-back transaction passed all 9 checks a–i (blocking in both directions, release after clearing, other student unaffected, moving an assessment onto an absent pair, compatibility with the board rule, anon without rights, path through `save_lesson_record`); migration `absent_without_assessments` applied by Claude on 2026-12-11, history version `20261211104944`) |
| — | [T-092](tasks/T-092.md) | Grok | Automatic lesson numbering in the database: whole school year, only `regular` planned/held lessons numbered; view `v_lesson_numbers`; `lesson_continuous_number` in `v_lesson_window` | PLANNED, card written 2026-12-12, ready to start (owner decision D5); goes before T-078 |
