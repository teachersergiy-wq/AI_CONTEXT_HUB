# Decisions — School Journal

## 2026-10-31 — D1: Merge into one project
**Decision:** `school-attendance` and `school-gradebook` are merged into one project named **School Journal**, slug `school_journal`.
**Supersedes:** the 2026-09-27 decision to keep them separate and the "boundary rule" derived from it.
**Consequence:** the old project records stay as historical context; new work happens in `projects/school_journal/`.
**Decided by:** owner.

## 2026-10-31 — D2: Platform and accounts
**Decision:** web application (PWA) with Supabase. Code in GitHub `teachersergiy-wq/school_journal`; database in the Supabase organization `yijbifjfvujcwzeqwzfd`.
**Decided by:** owner.

## 2026-10-31 — D3: AI write access
**Decision:** Grok and ChatGPT may commit to GitHub themselves.
**Consequence:** a branch + review workflow is needed so Claude can check work before it reaches `main` (see `WORKFLOW.md`).
**Decided by:** owner.

## 2026-10-31 — Team roles
**Decision:** Owner controls and takes important decisions; Claude coordinates, plans, creates tasks and controls quality; Grok owns the database; ChatGPT owns the code.
**Decided by:** owner.

## 2026-10-31 — Priority: the class journal first
**Decision:** the class journal (gradebook) is built first; attendance and meals follow. The data core is still designed for both modules from the start.
**Decided by:** owner.

## 2026-10-31 — The project must be fully free
**Decision:** the whole project must run at no cost. No paid plans or paid APIs.
**Consequence:** Supabase Free plan and a free hosting option; backups and keep-alive handled by us (see PROJECT_CONTEXT.md, T-006, T-043).
**Decided by:** owner.

## 2026-10-31 — Absence marker: variant A (T-010, question 1)
**Decision:** the absence marker `н` is set by the teacher on the lesson in the journal. Daily attendance (used for meals) is a separate, independent record. Linking the two (daily attendance feeding the journal automatically) is not part of the first version and can be added later.
**Decided by:** owner.

## 2026-11-01 — Data contract accepted (T-010 and T-013)
**Decision:** the owner accepted the data contract. The journal decisions are recorded in `DATA_CONTRACT.md` of the app repository (sections 1 and 8) and are authoritative there: homework in three levels (done / partial / not done); notebook and textbook as two separate indicators; behaviour as a list of marks (starting set of 6, extendable through a dictionary); exits from the classroom with a reason only (toilet / phone / other, several per lesson, no duration); 12-point grading scale with kinds `current`, `thematic`, `board`; board work is either a grade (`kind = 'board'`) or a refusal flag, never both; no class-move history in stage 1; one teacher per journal; `н` and grades in the lesson window; columns ГР1–ГР3 cancelled.
**Decided by:** owner (recorded here by the coordinator on 2026-11-02; the Hub previously held these only in the contract).

## 2026-11-02 — Single user now, ready for several teachers (variant A)
**Decision:** for now only the owner uses the system and no teacher accounts are created. The data model and the owner/teacher policies stay, so several teachers can be enabled later (T-050). Public signup must be disabled in Supabase Auth (T-007).
**Consequence:** the teacher policies are hardened, not removed (T-023A). App code never filters by teacher, only RLS does. Multi-teacher isolation tests wait for T-050.
**Open:** whether attendance and meals also stay single-user (the earlier requirements assumed several submitters: homeroom teachers, kitchen, administration).
**Decided by:** owner.

## 2026-11-02 — The repository stays public
**Decision:** `teachersergiy-wq/school_journal` stays PUBLIC; there will be no switch to a private repository. The app is published for free.
**Consequence:** the repository must never contain real student data, service-role keys or passwords. The public site exposes the Supabase URL and the public (anon) key by design, so security rests entirely on RLS, disabled signup (T-007) and the hardening migration (T-023A). Secret scanning and branch protection are enabled (T-008).
**Decided by:** owner.

## 2026-11-12 — Stage 1 "Close security" approved
**Decision:** the owner approved this order of work: (1) Owner: T-007, disable public signup in Supabase Auth, and check in Settings → API that the schema `private` is not exposed; the owner sends Claude a screenshot of the Auth settings without any keys. (2) Grok: pull request from `grok/T-023A` into `main` with a handoff; nothing is applied to the live database before the verdict ACCEPTED. (3) Claude: formal verdict on the pull request. (4) Owner: merges the pull request and allows applying the migration. (5) Claude applies the migration to the live Supabase project through the connected integration, only after the merge and the verdict ACCEPTED, then runs the Security Advisor. (6) Grok and Claude: T-023B, including the attempt of a non-owner role change, which must fail on the column privilege, tested in a rolled-back transaction. (7) Claude updates the state in the Hub.
**Consequence:** the migration is applied by one party only (Claude), so the repository and the database do not drift. T-030 and the answers for T-014 do not wait for stage 1.
**Decided by:** owner.

## 2026-11-14 — T-007 and T-023A completed
**T-007 — Supabase Auth:** The owner's screenshot showed “Allow new users to sign up”, “Allow manual linking”, and “Allow anonymous sign-ins” disabled; “Confirm email” enabled; and the Save button inactive. This verified that the settings were saved. In the Data API settings screenshot, the exposed schemas were `graphql_public` and `public`; `private` was not exposed. The owner disabled “Automatically expose new tables”.

**T-023A — security hardening:** Pull request #2 in `teachersergiy-wq/school_journal` was merged after Claude's verdict ACCEPTED at head `06dddbb`. On 2026-11-14, Claude applied migration `20261101232000_security_hardening` to the live Supabase project `dtpyvyedcptdkdsowmco` through the Supabase integration. The migration history records version `20261114200113`.

**Verified results:** Catalog reads and tests run in a transaction that was rolled back showed that `anon` has no privileges on any table, view, or the `public` schema. Row-Level Security is enabled on all 11 tables, and all 31 policies apply only to `authenticated`. Helper functions are in the `private` schema; no old copies remain in `public`. Changing a role through the API is rejected by the column privilege, including for the owner. The owner can see 10 students and the owner's own profile; a user without a profile sees zero rows. The Security Advisor reports one warning: protection against compromised passwords is disabled and may be unavailable on the Free plan.

**Rule for future migrations:** After “Automatically expose new tables” was disabled, newly created tables and functions owned by `postgres` do not grant privileges to `authenticated` or `service_role` by default. Migrations that need access must specify grants, Row-Level Security, and policies explicitly.

**Recorded by:** Claude from the owner's screenshot and the verified migration and database checks.
 
## 2026-11-15 — Assessment kinds (part of T-014)
**Decision:** the assessment kinds are `current`, `independent`, `control`, `thematic`, and `board`, with `current` as the default. All kinds use the 1–12 scale. The rule that a board assessment and refusal are mutually exclusive applies only to `board`.
**Decided by:** owner.

## 2026-11-16 — Journal uniqueness (part of T-014)
**Decision:** a journal is unique per (class, subject, teacher), as in the current database constraint. No schema change.
**Consequence:** several teachers can later have separate journals for the same class and subject; with one user it is one journal. The journal picker must show the teacher's name when more than one journal is visible for a class and subject (T-050).
**Decided by:** owner.

## 2026-11-17 — Supabase access without a library; hosting on GitHub Pages
**Decision:** the app talks to Supabase through its own small zero-dependency client (no `supabase-js`). Hosting is GitHub Pages, deployed by GitHub Actions, with a scheduled keep-alive against the Supabase Free auto-pause. The keep-alive method is not decided yet.
**Consequence:** T-031 and T-032 use `src/data/supabase-client.js`; a Pages workflow is added (T-006); the first deployment uses mock data; Supabase Auth `Site URL` is set to the Pages address after deployment.
**Decided by:** owner.

## 2026-11-17 — Keep-alive method: ops.keepalive()
**Decision:** the owner chose a tiny function against the Supabase Free auto-pause. It lives in a separate schema `ops` (not `public`), is SECURITY INVOKER, reads only the system catalog, and is the only thing `anon` may execute. A scheduled GitHub Actions workflow calls it every 3 days.
**Consequence:** a deliberate, documented exception to "anon has nothing"; `public` stays fully closed to `anon`. The owner adds `ops` to the exposed schemas in Data API settings after the migration is applied.
**Decided by:** owner.

## 2026-11-21 — DATA_CONTRACT v1.1 accepted
**Decision:** the owner confirmed contract v1.1 (assessment kinds, journal uniqueness, teacher-ready single-user access model, public repository notes).
**Decided by:** owner.

## 2026-11-22 — Schedule and journal navigation plan approved
**Decision:** the owner approved the plan for the daily work area: today's schedule on the home screen, week view, lesson sequence per class and subject, journal grid (students by dates) and navigation Journals → Class → Subject → Journal. Lessons are generated in advance for a whole semester from the weekly schedule. There is one bell schedule per semester with per-date exceptions (shortened lessons). Periods are semesters only. A table of non-teaching days (holidays, breaks inside and between semesters) prevents lesson creation. Cancelled and replaced lessons do not count in the continuous lesson number. The teacher alone chooses which assessment goes into a journal cell, or none. Control and independent works are shown as highlighted date columns.
**Replacement rules:** (1) when the owner is replaced, the lesson is removed from the owner's schedule but stays visible as replaced; its planned topic moves to the next planned lesson of the same journal and later topics shift one lesson later; (2) an extra lesson in the same journal takes the next planned topic and later topics shift one lesson earlier; (3) a lesson the owner teaches for another teacher is an extra lesson with its own topic, outside the plan, recorded in a journal of that class and subject under the owner (default, to be confirmed). Held lessons are never changed by shifting.
**Decided by:** owner.

## 2026-11-23 — Absence, cancelled lessons and substitution rules confirmed
**Decision:** (1) A student marked absent cannot have assessments for that lesson, and a student with assessments cannot be marked absent; the application enforces this and shows a friendly message. (2) A cancelled lesson behaves like a replaced one: it is not counted in the continuous lesson number and does not consume a planned topic. (3) A lesson the owner teaches for another teacher is recorded in a journal for that class and subject under the owner's name, with its own topic, outside the plan; a "conducted by" field is considered with T-050.
**Decided by:** owner.

## Not decided yet
- Who merges into `main` after a task is accepted.
- `WORKFLOW.md` v1 is proposed by Claude and applies unless the owner objects.

## 2026-12-08 — D4: Absence and assessments
**Decision:** A student cannot be marked absent ("н") for a lesson while the student has assessments for that lesson. The teacher must delete the assessments first, then mark the student absent. The app shows: "Спочатку видаліть оцінки, потім позначайте учня відсутнім."
**Enforcement:** in the application (UI) only. The database enforces a different rule: `lesson_records_absent_clears_marks` (an absent student has no homework, notebook, textbook, notes, board refusal, or late minutes). No trigger links assessments to absence.
**Verified:** observed by the owner on the live site (NEW DB) on 2026-12-08.
**Follow-up (not scheduled):** add a database trigger if several clients or teachers appear (T-050).
**Source:** owner confirmation 2026-12-08.
**Update 2026-12-10/11:** the owner chose variant (a), a database trigger (contract O-3); done in T-091 (PR #32, applied 2026-12-11).

## 2026-12-12 — D5: Automatic lesson numbering
**Request (owner):** the lesson number must be set automatically by chronology: the earliest lesson is №1, the next is №2 and so on. Adding a lesson in the past, changing a lesson's date, or deleting a lesson must renumber the rest. Numbering is continuous inside one journal (class + subject), whether lessons fall on the same day or on different days. A replacement lesson or an extra (unplanned) lesson has no number and must stand out in the journal grid. The manual choice of the number in the forms should go.
**Decisions:**
1. The visible "lesson number" is the **continuous number** (DATA_CONTRACT 10.3): computed, never typed. It is recalculated by the database from the order of lessons (date, then slot), so every add, delete, or date change renumbers by itself.
2. Lessons that have **no number**: `kind = 'extra'` (extra, unplanned lesson), `kind = 'substitution'` (a lesson for another teacher), and, as before, `cancelled` and `replaced`. They remain visible and are highlighted in the grid.
3. The numbering runs **through the whole school year** of the journal and does **not** restart in the second semester. This changes contract 10.3, which counted inside one semester.
4. The field `lessons.lesson_number` (1–10) is the **slot in the day's schedule** (bell time and the unique key journal + date + slot). It is not the order number. Its labels in the app must say so.
**Supersedes:** in contract 10.3 the counting inside a semester, and the counting of `extra` lessons (10.3, 4.6). Everything else in 10.3 stays.
**Open (owner not yet answered):** (a) whether the manual 1–10 control for the slot is removed (the slot would then be assigned automatically as the next free one on that date) or kept and relabelled; until the owner answers, it is kept and relabelled; (b) whether an `extra` lesson still takes the next planned topic of the plan (contract 10.4, T-073 as applied); until the owner answers, plan logic is not changed.
**Work:** T-092 (Grok, database), T-093 (app). Contract text is updated with T-081.
**Decided by:** owner (2026-12-12), recorded by Claude.
