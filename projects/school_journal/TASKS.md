# Task board — School Journal

Priority: **class journal first**, attendance and meals second. Everything must be free. Single user for now, ready for several teachers; repository stays public.
Status legend: PLANNED, IN PROGRESS, REVIEW, ACCEPTED, REWORK, BLOCKED, DEFERRED, DONE, PARTIAL.
Last updated: 2026-12-25 (T-077 merged as PR #50, squash `a2e03ad`; T-098 remains BLOCKED). See `HANDOFF_2026-12-25.md`.
**Old vs new database:** dates marked "OLD DB" were achieved on the lost project `dtpyvyedcptdkdsowmco` and do not prove anything for the new project. "NEW DB" marks what was confirmed on `jhvlgjjpwtxpxmshdqza`.

## Next up (as of 2026-12-25) — check here before starting anything
Already DONE, do **not** redo: T-033 (PR #33), T-064 (PR #30), T-072 (PR #29, applied), T-073 (PR #31, applied), T-091 (PR #32, applied), T-092 (PR #35, applied), T-061b (PR #34), T-061c (PR #37), T-093 (PR #38), T-095 (PR #39), T-094 (PR #36, applied), T-076 (PR #40, applied), T-078 (PR #41, applied and merged), T-081 (PR #42, merged — `DATA_CONTRACT.md` is now **v1.4**), T-043 (PR #43, merged `7e039dd`, workflow confirmed green with artifact 23.12.2026), T-074 (PR #44, merged), T-075 (PR #45, merged `5c42399`), T-097 (PR #46, #47 applied, #49 merged `ba80393`, 25.12.2026), T-077 (PR #50, merged `a2e03ad`, 25.12.2026).

**Database queue (Grok):** empty.

**Claude queue:** T-023B live run (`t072_lessons.sql`, `t094_replacements.sql`, `rls_checks.sql` in rolled-back transactions, report in `docs/RLS_TEST_REPORT.md`).

**Application queue (ChatGPT or Codex):**

| Order | ID | Starts when |
|---|---|---|
| 1 | [T-061b](tasks/T-061b.md) | **DONE** — PR #34 |
| 2 | [T-093](tasks/T-093.md) | **DONE** — PR #38 |
| 3 | [T-095](tasks/T-095.md) | **DONE** — PR #39 |
| 4 | [T-076](tasks/T-076.md) | **DONE** — PR #40 |
| 5 | [T-074](tasks/T-074.md) | **DONE** — PR #44 |
| 6 | [T-075](tasks/T-075.md) | **DONE** — PR #45; manual browser check pending |
| 7 | [T-097](tasks/T-097.md) | **DONE** — PR #49; manual browser check pending |
| 8 | [T-077](tasks/T-077.md) | **DONE** — PR #50; manual browser check pending |
| 9 | [T-098](tasks/T-098.md) | BLOCKED — owner's browser check of the week view |

**Open small items (not blocking):**
- Owner: browser check of T-077 at 360 px, including leaving with unsaved changes via "Профіль" (that button is not guarded; effect not checked).
- Owner: browser check of T-097 (week 21–27.12: lessons of 24.12 carry the "Поза розкладом" mark).
- Owner: browser check of T-075 on a computer and at 360 px.
- Owner decision needed: CSV export still includes cancelled, replaced and future lessons (T-033 behaviour).
- Owner: browser/mobile smoke test of T-095 at 360 px with fictional demo data.
- Owner: browser/mobile/keyboard smoke test of T-076 now on prod; revert commit `64f31de6` if a problem turns up.
- Database hygiene (for Grok, later): `authenticated` also holds TRUNCATE, TRIGGER and REFERENCES on `lesson_plan_items`; check other tables.
- Minor, not blocking: `backup.yml`'s `actions/upload-artifact@v4` emits a Node.js 20 deprecation warning (GitHub forces it onto Node 24 automatically) — no action needed unless GitHub later makes this a hard failure.

**Owner decisions:** D5–D8 in `DECISIONS.md`.
Only one executor per task. Before taking a task, the executor sets it to IN PROGRESS here with the branch name.

## Note
Full historical rows for Phases 0–4 and the Schedule table remain as last reviewed by Claude (2026-12-12).

| ID | Who | Task | Status |
|---|---|---|---|
| [T-092](tasks/T-092.md) | Grok | Automatic lesson numbering (D5) | **DONE** — PR #35 |
| [T-061b](tasks/T-061b.md) | ChatGPT | Grid highlighting | **DONE** — PR #34 |
| [T-094](tasks/T-094.md) | Grok | Replacements, reports, auto-held | **DONE** — PR #36 |
| [T-078](tasks/T-078.md) | Grok | Day overrides, shortened bells | **DONE** — PR #41 |
| [T-061c](tasks/T-061c.md) | ChatGPT | Preserve focus | **DONE** — PR #37 |
| [T-093](tasks/T-093.md) | ChatGPT | Continuous numbering UI | **DONE** — PR #38 |
| [T-095](tasks/T-095.md) | ChatGPT | Replacement flows | **DONE** — PR #39 |
| [T-076](tasks/T-076.md) | ChatGPT | Planned lesson list / generation | **DONE** — PR #40 |
| [T-081](tasks/T-081.md) | Claude | DATA_CONTRACT v1.4 | **DONE** — PR #42 squash `58a9a86`, 19.12.2026 |
| [T-074](tasks/T-074.md) | ChatGPT/Codex | Home screen | **DONE** — PR #44 |
| [T-075](tasks/T-075.md) | ChatGPT | Week view | **DONE** — PR #45 squash `5c42399`, 24.12.2026 |
| [T-097](tasks/T-097.md) | Claude, Grok, ChatGPT/Codex | Lessons outside the schedule | **DONE** — PR #46, #47 (applied), #49 |
| [T-077](tasks/T-077.md) | ChatGPT | Lesson-plan editor, bulk paste | **DONE** — PR #50 squash `a2e03ad`, 25.12.2026 |
| [T-098](tasks/T-098.md) | ChatGPT | Wider week view | BLOCKED |
| [T-043](tasks/T-043.md) | Grok (PR opened by ChatGPT) | Free backup/export | **DONE** — PR #43 squash `7e039dd`, 20.12.2026; weekly run confirmed green 23.12.2026, artifact `school-journal-public-backup` (20.8 KB) |
