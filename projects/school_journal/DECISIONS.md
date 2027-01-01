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

## 2026-12-12 — D5: Two lesson numbers (revised after the owner's answers)
**Request (owner):** the lesson number must be automatic and chronological. There are two different numbers, and the project must never mix them up.
1. **Lesson slot — «номер уроку за розкладом дзвінків», form label «За розкладом»** (DB: `lessons.lesson_number`, 1–10). The lesson's place in the day by the bell schedule, for example «3 урок · 10:30–11:15». Every lesson has one, whatever the date, class, subject or journal. It is set when the lesson is created, by choosing the time; the choice list shows the times of the bell schedule that applies on that date (the main schedule or a shortened one). The control stays in the forms. Unique key stays (journal + date + slot).
2. **Continuous number — «наскрізний номер», shown «№N»** (computed by the database, never typed). The order number of the lesson through the whole school year (the owner's example: from 1 September to 1 June), separately for each class and subject (journal). Only `planned` and `held` lessons of kind `regular` are numbered. The number is recalculated by itself whenever a lesson is added (also in the past), deleted, or its date changes. It does not restart in the second semester. Subjects have different lessons per week (2, 3, 5 and so on); each journal counts on its own. Owner's example: 3 lessons a week give 48 lessons in the first semester and 57 in the second, so the second semester starts at №49.
3. **The list of planned lessons.** From the bell schedule, the weekly schedule and the list of planned topics for a class and subject, the app builds a list of planned lessons: continuous number, date, time (the lesson's number in that day by that day's bell schedule), topic, status (planned or held).
4. Lessons without a continuous number: extra (unplanned) lessons, substitutions (lessons for a colleague), cancelled and replaced lessons.
**Supersedes:** in contract 10.3 the counting inside a semester, and the counting of `extra` lessons (10.3, 4.6). Everything else in 10.3 stays.
**Resolved by the owner's answers:** the slot control stays, with the label «За розкладом». The open question about the topic of an extra lesson is closed by D7.
**Work:** T-092 (Grok, numbering), T-093 (app), T-076 (app, planned lesson list). Contract text is updated with T-081.
**Decided by:** owner (2026-12-12), recorded by Claude.

## 2026-12-12 — D6: Replacements, what is displayed, reports, and when a lesson counts as held
**Decision (owner, 2026-12-12):**
1. **The list and the grid show only lessons the teacher really conducted:** planned and held regular lessons, extra lessons, and substitutions. Unnumbered ones are shown like ordinary lessons, only highlighted (dashed border, badge «дод.» or «зам.») and without a number. Owner's example of the list:
   `№23 · дата · Розв'язування вправ` / `— · дата · Повторення вивченого (заміна за Будчик О.М.)` / `№24 · дата · Самостійна робота`.
2. **I replaced a colleague (substitution).** The lesson appears in my journal of that class and subject, with the name (ПІП) of the colleague I replaced. It is not shown in the colleague's journal. «зам.» is used only for this case.
3. **A colleague replaced me (replaced).** The lesson is not shown in my list or grid; it stays in the database with a label for the colleague who replaced me (label «замін.» in reports).
4. **Reports.** A selection of all substitutions I made, and a selection of all lessons where I was replaced, over all classes and subjects, with the colleague's full name.
5. **Storage.** The colleague's name is a text column `lessons.other_teacher_name` (colleagues have no accounts); it supersedes O-5 (free-text note) for the name. For a substitution it is required; for a replaced lesson it is optional. The free-text `note` stays.
6. **A lesson counts as held** when its date and time have passed and at least one student has a mark or an assessment. The manual button «Позначити проведеним» stays for lessons conducted without marks.
7. **The list of planned lessons is built by the system** from the schedules and topics; the screen has a button «Сформувати уроки семестру» with a preview of how many lessons will be created.
8. **Deferred (backlog T-096):** a soft warning when a teacher has two lessons in the same slot (accepted by the owner, to be solved later).
**Interpretation to confirm:** cancelled lessons are treated like replaced ones (not conducted, not shown in the list and grid; visible in reports and by a toggle in the lesson sequence screen). If the owner wants them shown, the cards T-093 and T-061b change.
**Work:** T-094 (Grok), T-095 (app), T-076 (app), T-078 (Grok, extended).
**Decided by:** owner (2026-12-12), recorded by Claude.

## 2026-12-12 — D7: Topic of an extra lesson, and making an extra lesson planned
**Decision (owner, 2026-12-12):**
1. **The topic of an extra (unplanned) lesson is typed by hand.** It does not take the next topic of the plan, and the plan topics do not shift because of it. This changes the earlier replacement rule (2) of 2026-11-22 for the plan (the topic is no longer taken from the plan).
2. **Creating or editing a lesson, the teacher can mark an extra lesson as planned** (kind «Звичайний» instead of «Додатковий»). Then the lesson becomes a regular planned lesson: its topic comes from the list of planned topics, as for any planned lesson, and it gets a continuous number «№N». The reverse is also possible: a regular planned lesson can be marked extra; it loses the number, keeps a topic typed by hand, and the plan topics after it move back.
3. A held lesson keeps the topic it already showed (the rule "held lessons are never changed by shifting" stays); the kind of a held lesson can still be changed, and then only the number changes.
**Work:** T-093 (form: kind, topic field behaviour), T-094 (Grok checks and tests the kind change, section I).
**Decided by:** owner (2026-12-12), recorded by Claude.
**Refined by D8 (2026-12-13):** the typed text of a regular planned lesson wins over the plan topic, also after extra → regular (this replaces "its topic comes from the list" in point 2).

## 2026-12-13 — D8: The topic text of a regular planned lesson is the teacher's (variant 1)
**Owner's statement (2026-12-13):** for regular planned lessons the number of topics equals the number of planned lessons and they form pairs. Topics can be edited (text changed, removed, added), their order can change, and topics can be split or merged, depending on the pupils' progress. Plan topics are the default value; what is finally written is decided by the teacher.
**Decision (owner chose variant 1 of 3, 2026-12-13):**
1. Every regular planned lesson takes its pair from the plan by position (it occupies one plan item), also when the teacher typed its own topic.
2. The topic shown for a regular planned lesson is the teacher's typed text when it is not empty; the plan topic is shown only when the text is empty (the plan topic is a default).
3. After an extra → regular switch the typed text is shown as well. This refines D7 §I.2 (the plan topic no longer hides the typed text).
4. Extra lessons still do not occupy plan items (D7 §I.1). Held lessons keep the topic they showed; `mark_lesson_held` and `try_hold_lesson` must never overwrite a typed topic with the plan topic (they fill it in only when the text is empty).
**Consequence:** it replaces the T-073 behaviour where a typed topic on a regular lesson did not occupy a plan item; the T-073 tests and the planned lesson list (T-076) are aligned with this. T-094 (blocker B4) is reworked accordingly; T-093 shows the plan topic as a placeholder or default in the topic field.
**Decided by:** owner (2026-12-13), recorded by Claude.

## 2026-12-25 — D9: Two interface modes — mobile and desktop
**Decision (owner, 2026-12-25):** the application gets two display modes by window width.
1. **Mobile** (unchanged): the current layout, bottom navigation, content capped around 760px. Applies below the desktop breakpoint, including the owner's own phone (a 720×1650 px, ~268 ppi Android device, HD+ class — its CSS viewport is a narrow width typical of that device class, so it stays in mobile mode under this breakpoint regardless of exact value chosen).
2. **Desktop breakpoint:** `min-width: 1024px`. The 768–1024px range (tablets) stays in mobile layout; there is no separate third mode for now.
3. **Desktop navigation:** a top menu replaces the bottom navigation bar on desktop. Destinations stay the same.
4. **Priority:** immediate — the next task for ChatGPT/Codex, ahead of other non-blocking open items.
**Work:** T-098, redefined from "wider week view" to the general desktop-interface foundation (top nav, wide layout, starting with today/week screens); later tasks extend it to the journal grid, lesson window, replacement reports and the plan editor.
**Decided by:** owner (2026-12-25), recorded by Claude.

## 2026-12-26 — D11: Setup forms and usability work order
**Decision (owner, 2026-12-26):** the usability proposals of Claude and Codex are accepted as directions, in this order: (1) contract update; (2) T-100 classes, students, journals, import; (3) T-101 semesters, non-working days, bells; (4) T-102 weekly grid, changes from a date, readiness check; (5) T-103 setup wizard; (6) daily work: next lesson, quick lesson filling, preview of replacement or cancellation effects; (7) semester and student summaries.
**Consequence:** this replaces the order of stages 2–5 in `UI_REQUIREMENTS.md` where they differ. Cards for items 6–7 are written later. Changing bell times "from a date" (outside single-day exceptions) would need a schema change and is not in T-100…T-103.
**Decided by:** owner (2026-12-26), recorded by Claude.

## 2026-12-26 — D12: Empty lesson slots are shown as «вікно»
**Decision (owner, 2026-12-26):** when a day has no lesson in a slot (for example the 1st), the schedule shows an empty slot there. All lessons with the same number stand on one level across the week.
**How it is applied (Claude):** week grid — rows 1–7 (more only if a later slot is used), every free cell is a marked «вікно»; single-day views (phone week day and «Сьогодні») — free slots from 1 up to the day's last lesson. A day with no lessons at all keeps its current message.
**Decided by:** owner (2026-12-26), recorded by Claude.

## 2026-12-27 — D13: PC journal grid and summary columns
**Decision (owner, 2026-12-26/27):** on the PC the journal looks like the owner's spreadsheet: tightly packed rows, very narrow date columns, continuous lesson number at the bottom, no slot number or times; clicking a date opens the lesson, clicking a cell opens the student's record. Right after each control work come the columns «Зошит», «Повед.», «Д/З», «Тема» (no separate end-of-topic mark). There is an attendance column (missed lessons) and «І семестр», «ІІ семестр», «Рік». Thematic, semester and year grades are set by the teacher; the column before shows a calculated average. Algorithms come later.
**Work:** T-104 (app), T-105 (contract, database, app).
**Decided by:** owner, recorded by Claude.
**Addition (owner, 2026-12-27):** «Зошит», «Повед.», «Д/З», «сер.» are collapsed by default, only «Тема» is shown; clicking the «Тема» header expands them, clicking again collapses (also from the keyboard).
**Addition 2 (owner, 2026-12-27):** «Зошит», «Повед.», «Д/З»: pre-filled by an algorithm from the lesson records of the topic (from the previous control work to this one); the teacher sets the final value by hand and it replaces the default.

## 2026-12-27 — D14: Simpler start, week, journal list and grid
**Decision:** (1) «План уроків» and «Заміни» leave the top navigation on all screens; (2) a journal card (class · subject) opens the grid directly, with a «Уроки і план» button above it; (3) replacements stay reachable through the gear → «Облік»; (4) on schedule cards only «Заплановано» and «Звичайний» status labels go (week view also drops the work-type names), other statuses stay; (5) the setup reminder becomes a count badge on the gear; (6) the theme button cycles themes; (7) pale yellow = independent work, pale red = control work; (8) the grid is 50% larger on PC only, darker grid lines in the light theme.
**Tasks:** T-109 (database), T-110, T-111 (app).
**Decided by:** owner.

## 2026-12-27 — D15: Manual values and fixed formulas for summary columns
**Decision:** manual values for «Зошит», «Повед.», «Д/З» and «Тема» override calculated values. Calculated values are grey; the teacher's values are black and bold. Clearing a manual value restores the calculated one. All four use the 1–12 scale.
**Scope:** fixed formulas first, formula editor later. «Пропуски» counts «н» within each semester. N = 0 leaves calculated topic cells empty. The first topic of the year starts at the first journal lesson; a topic crossing semesters continues from the previous control work.
**Decided by:** owner, 2026-12-27. D14 remains the start/week/journal decision. Owner accepted DATA_CONTRACT v1.5 on 2026-12-27.

## 2026-12-28 — D16: One journal grid for phone and PC
**Decision:** (1) the phone shows dates and continuous lesson numbers as on the PC; (2) month-by-month view is removed, the grid scrolls horizontally and opens with the first not-yet-held lesson at the right edge; (3) semester, quick-entry icon and export icon move into the «Журнали / клас / предмет» line, on phone and PC; (4) the grid hint text and the «Показати майбутні» switch are removed. Accepted with Claude's proposals: topic, semester and year columns are shown on the phone too; the quick-entry icon appears on the phone only together with its touch panel.
**Tasks:** T-113, T-114.
**Decided by:** owner.


## 2026-12-31 — D17: Control grade is the journal cell on a control lesson
**Decision (variant 1):** on a lesson whose effective work type is `control`, the grade in the journal cell is the control grade, regardless of the assessment's `kind`. It receives the control weight W and is excluded from the sum of ordinary lesson grades. If the journal cell is empty, use the first assessment with `kind = 'control'` on that lesson. If the cell and another control assessment outside the cell both exist, use the cell.

**Scope:** no database, schema, existing-record or quick-entry changes. Preserve make-up replacement, absence/unheld control behavior, default W = 1.5, and ordinary lesson calculations.

**Task:** T-120 (ChatGPT / Codex).
**Decided by:** owner, 2026-12-31.

## 2027-01-01 — D18: Вікно «Уроки»
**Decision:** власник подав ТЗ і прийняв («далі») пропозиції Claude: (1) домашнє завдання — текст, заданий на уроці, редагується в рядку списку; (2) повернути в заплановані можна лише урок без позначок (правила D6 і T-118 чинні); (3) майбутній урок не можна позначити проведеним; (4) список показує вибраний семестр; (5) з додаткових позначок у рядку лишаються «дод.»/«зам.», на телефоні допускаються два рядки; (6) дублі заголовків прибираються на всіх вкладках журналу.
**Tasks:** T-121, T-122, T-123.
**Decided by:** owner.


## 2027-01-01 — D19: Семестрові та річні середні оцінки
**Decision:**
- Semester I columns: «Пропуски», «сер. І семестр», «І семестр».
- Semester II columns: «Пропуски», «сер. ІІ семестр», «ІІ семестр», «сер. рік», «сер. тем. рік», «Рік».
- Semester average is the weighted average of topic grades, weights 0.95, 1.00, 1.05, 1.10… (step 0.05), restarting at 0.95 each semester. Use teacher-entered topic grade, otherwise calculated topic grade. A calculated topic grade counts only after the control lesson is held; a manually entered topic grade counts immediately. A topic belongs to the semester in which its control lesson is held. A topic without a grade is skipped and the next topic takes its weight.
- If at least 3 topics are missing in a semester (only topics with a held control lesson count), the semester average and default semester grade are empty; manual entry remains possible.
- Annual semester average = (semester I × 1 + semester II × 1.05) / 2.05 using entered semester grades, otherwise calculated grades. If either semester grade is missing, annual average and default annual grade are empty.
- Annual topic average is the simple average of all topic grades, with no increasing weights; it is empty if either semester has at least 3 missing topics.
- «І семестр», «ІІ семестр», «Рік» and «Тема» default to the corresponding exact average rounded once to an integer (0.5 up, minimum 1). Average columns display two decimal places by truncation, not rounding (e.g. 3.4999 → 3.49).
- Average columns use a font 15% smaller. Entered grades are black/bold; calculated grades are grey/regular, at the same size. Topic blocks and columns expanded by «Тема» use a light-grey background with corresponding darker readable calculated values in dark and colour themes.
**Scope:** no database or schema changes; implement calculations and presentation in the app and keep mock repository behaviour identical.
**Task:** T-125 (ChatGPT / Codex).
**Decided by:** owner, 2027-01-01.
