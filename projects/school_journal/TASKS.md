# Task board — School Journal

Priority: **class journal first**, attendance and meals second. Everything must be free. Single user for now, ready for several teachers; repository stays public.
Status legend: PLANNED, IN PROGRESS, REVIEW, ACCEPTED, REWORK, BLOCKED, DEFERRED, DONE, PARTIAL.
Last reviewed by Claude: 2026-12-08.

## Phase 0 — Decisions and foundation
| ID | Who | Task | Status |
|---|---|---|---|
| T-001 | Owner + Claude | Decide D1–D3, priority and the free-only rule | DONE (2026-10-31) |
| T-002 | Claude | Create `projects/school_journal/`, update `PROJECTS.md`, mark old projects as merged | DONE (2026-10-31) |
| [T-003](tasks/T-003.md) | Owner | Locate legacy sources, without real student data | PLANNED |
| [T-004](tasks/T-004.md) | Owner | Create the repository `school_journal` | DONE (2026-11-01; stays PUBLIC, see DECISIONS) |
| [T-005](tasks/T-005.md) | Owner + Claude | Create the separate free Supabase project | DONE (2026-11-01; migrated to a new free project 2026-12-06/07, see `MIGRATION_TO_NEW_SUPABASE.md`) |
| [T-006](tasks/T-006.md) | Claude proposes, Owner decides | Free hosting and keep-alive | IN PROGRESS (Pages workflow and keep-alive migrations applied; Owner steps remain: repository variables, expose `ops` in Data API, manual workflow run, Supabase Auth Site URL and Redirect URLs) |
| — | Owner + Claude | Site URL and redirect URLs | IN PROGRESS (GitHub Pages is deployed; Owner still must set Supabase Auth Site URL and Redirect URLs; invitation link previously pointed to localhost) |
| [T-007](tasks/T-007.md) | Owner | Disable public signup in Supabase Auth | DONE (verified 2026-11-14 from the owner's screenshot: new-user signup, manual linking, and anonymous sign-ins disabled; email confirmation enabled; Save inactive) |
| [T-008](tasks/T-008.md) | Owner | Public-repository safeguards: secret scanning, push protection, branch protection on `main` | DONE (VERIFIED 2026-11-08) |

## Phase 1 — Requirements (journal first)
| ID | Who | Task | Status |
|---|---|---|---|
| [T-010](tasks/T-010.md) | Claude + Owner | Open journal questions | DONE in the contract (2026-11-01); UI points (edit/delete, context menu) still open |
| [T-012](tasks/T-012.md) | Claude | Roles and permissions matrix | PARTIAL (contract section 5; to be simplified for one user in T-014) |
| [T-013](tasks/T-013.md) | Claude (Grok reviews) | `DATA_CONTRACT.md` v0 | DONE (ACCEPTED 2026-11-01) |
| [T-014](tasks/T-014.md) | Claude + Owner | Contract v1.1: teacher-ready single user, journal uniqueness, assessment kinds, record decisions | DONE (owner accepted DATA_CONTRACT v1.1 on 2026-11-21; since updated to v1.3, see T-081 row) |
| [T-011](tasks/T-011.md) | Claude + Owner | Attendance and meals details | DEFERRED |

## Phase 2 — Database (Grok)
| ID | Task | Status |
|---|---|---|
| T-020 | Core schema, RPC, view, Auth trigger, starter seed | DONE (live schema; security hardening and board_exclusivity applied) |
| T-021 | Journal schema | DONE (delivered in T-020; hardened after T-023A; board_exclusivity applied) |
| [T-023A](tasks/T-023A.md) | **Security hardening migration (P0), keeps teacher policies** | DONE (applied 2026-11-14; `20261101232000_security_hardening`; history version `20261114200113`) |
| [T-023B](tasks/T-023B.md) | Row-Level Security verification: owner, anonymous user, non-owner | DONE (Claude verified 2026-11-17 and repeated 2026-11-21 after migrations: owner, anon, user without profile, role change, board grade/refusal rule, and `ops.keepalive()` for anon; two-teacher isolation remains untested under T-050) |
| [T-024](tasks/T-024.md) | Synthetic demo data | DONE (applied 2026-11-17: 1 journal, 5 lessons with `[ДЕМО]` prefix, 50 records, assessments of all five kinds) |
| T-022 | Attendance and meals schema | DEFERRED (after T-011) |
| T-025 | Report views | DEFERRED (after T-022) |
| T-050 | Enable several teachers: custom SMTP, invitations, owner screen to assign journals, two-teacher RLS test, privacy requirements | DEFERRED (when the owner decides) |

## Phase 3 — Application (ChatGPT or Codex)
| ID | Task | Status |
|---|---|---|
| [T-030](tasks/T-030.md) | PWA skeleton on mock data | DONE (PR #3 merged 2026-11-15; CI passed) |
| T-031 | MVP-1 journal: journals list and lesson dates from Supabase | IN PROGRESS (code merged in PR #8; live sign-in check not yet performed, see T-031L) |
| T-032 | MVP-1 journal: lesson window with the characteristics, `н`, save through RPC | ACCEPTED (PR #14 merged 2026-11-28; CI passed, 17 tests; awaits live-database verification, see T-031L) |
| T-033 | MVP-1 journal: edit/delete lesson, context menu, assessments, export | PLANNED (no longer blocked: T-032 is merged) |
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

| Stage | ID | Who | Task | Status |
|---|---|---|---|---|
| A | T-069 | Grok | Add `assessments.in_journal` | DONE (PR #15 merged 2026-11-28; migration `20261122000000_assessment_in_journal.sql` applied to the new database in package M3, 2026-12-06) |
| A | T-031L | Owner | Live sign-in check | PLANNED |
| A | T-060 | Codex | Navigation to journals | ACCEPTED (PR #11) |
| A | T-062 | Codex | Lesson-to-journal link | ACCEPTED (PR #12) |
| A | T-063 | Codex | Add a lesson manually | ACCEPTED (PR #13) |
| A | T-032 | Codex | Lesson window save | ACCEPTED (PR #14; see Phase 3 row above) |
| A | T-061 | Codex | Journal grid | PLANNED (no longer blocked: T-069 is done) |
| A | T-064 | Codex | Student-by-lesson dialog | PLANNED (no longer blocked: T-069 is done) |
| A | T-033 | Codex | Edit/delete lessons and export | PLANNED |
| B | T-070 | Grok | Terms, bells, and calendar | DONE (migration `20261201090000_schedule_dictionaries.sql` applied to the new database 2026-12-06) |
| B | T-071 | Grok | Weekly schedule and resolvers | DONE (applied to new database 2026-12-08; school_journal PR #23 (`schedule_entries` migration) merged into `main` 2026-12-08; `t071_schedule.sql` executed without exceptions; security checks 13/13 pass; demo schedule record: Tuesday, 3rd lesson; contract: school_journal PR #25 (DATA_CONTRACT v1.3) merged 2026-12-08) |
| B | T-072 | Grok | Lesson status/type, generation, and continuous number | PLANNED |
| B | T-073 | Grok | Lesson plan and topic shifting | PLANNED |
| B | T-074 | Codex | Home screen with today's schedule | PLANNED |
| B | T-075 | Codex | Week view | PLANNED |
| B | T-076 | Codex | Lesson sequence view | PLANNED |
| B | T-077 | Codex | Lesson-plan editor | PLANNED |
| C | T-078 | Grok | Day exceptions | PLANNED |
| C | T-079 | Codex | Day-exceptions editor | PLANNED |
| C | T-080 | Codex | Schedule setup screens | PLANNED |
| C | T-081 | Claude | DATA_CONTRACT v1.2 (Stage C: day exceptions and schedule setup) | PLANNED (interim update to v1.3 merged 2026-12-08, PR #25, recording T-071 as implemented in §4.15 and §§5–6; full Stage C contract still waits on T-078–T-080) |

