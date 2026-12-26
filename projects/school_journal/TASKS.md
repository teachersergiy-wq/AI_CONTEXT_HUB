# Task board — School Journal

Priority: **class journal first**, attendance and meals second. Everything must be free. Single user for now, ready for several teachers; repository stays public.
Status legend: PLANNED, IN PROGRESS, REVIEW, ACCEPTED, REWORK, BLOCKED, DEFERRED, DONE, PARTIAL.
Last updated: 2026-12-26 17:38 (T-101 REWORK addressed, PR #55 CI green). See `HANDOFF_CLAUDE.md`.
**Old vs new database:** dates marked "OLD DB" were achieved on the lost project `dtpyvyedcptdkdsowmco` and do not prove anything for the new project. "NEW DB" marks what was confirmed on `jhvlgjjpwtxpxmshdqza`.

**Browser checks (owner, 2026-12-25):** treat as done; defects will be handled if found. Earlier "manual check pending" notes are closed.

## Next up — check here before starting anything
Already DONE, do **not** redo: T-033 (PR #33), T-064 (PR #30), T-072 (PR #29, applied), T-073 (PR #31, applied), T-091 (PR #32, applied), T-092 (PR #35, applied), T-061b (PR #34), T-061c (PR #37), T-093 (PR #38), T-095 (PR #39), T-094 (PR #36, applied), T-076 (PR #40, applied), T-078 (PR #41, applied and merged), T-081 (PR #42, merged — `DATA_CONTRACT.md` is now **v1.4**), T-043 (PR #43, merged `7e039dd`), T-074 (PR #44), T-075 (PR #45, merged `5c42399`), T-097 (PR #46, #47 applied, #49 merged `ba80393`), T-077 (PR #50, merged `a2e03ad`), T-098 and T-099 (PR #51, merged 2026-12-26), T-100 (PR #53, merged squash `b3ea527`).

**Database queue (Grok):** T-102 part 1 — ACCEPTED, [PR #54](https://github.com/teachersergiy-wq/school_journal/pull/54), head `7e609de`; awaiting the owner's "зливай №54", then a separate "застосовуй" to apply `set_weekly_schedule` on `jhvlgjjpwtxpxmshdqza`.

**Claude queue:** after T-102 part 1 is merged and applied: T-023B live run (`t072_lessons.sql`, `t094_replacements.sql`, `rls_checks.sql` in rolled-back transactions, report in `docs/RLS_TEST_REPORT.md`).

**Setup forms (D11, 2026-12-26):** T-100 (classes, students, journals, import; priority 1) — **DONE**, PR #53 merged. [T-101](tasks/T-101.md) (semesters, days off, bells) — REVIEW, [PR #55](https://github.com/teachersergiy-wq/school_journal/pull/55), CI green. [T-102](tasks/T-102.md) part 1 (weekly grid DB function, Grok) — ACCEPTED, PR #54, awaiting merge+apply; part 2 (app) PLANNED, blocked until part 1 is applied. [T-103](tasks/T-103.md) (wizard) PLANNED. Contract section 13 merged (PR #52, `40feeea`).

**Application queue (ChatGPT or Codex):** T-101 — REVIEW, [PR #55](https://github.com/teachersergiy-wq/school_journal/pull/55), CI green. T-102 part 2 next, once T-102 part 1 is applied. Later stages: `UI_REQUIREMENTS.md`.

**Open small items (not blocking):**
- Owner decision needed: CSV export still includes cancelled, replaced and future lessons (T-033 behaviour).
- Database hygiene (for Grok, later): `authenticated` also holds TRUNCATE, TRIGGER and REFERENCES on `lesson_plan_items`; check other tables.
- No way in the app yet to delete a lesson once it is cancelled or replaced (see `TODO.md`).
- No unique constraint on students (nor on classes with an empty letter) in the database; found during T-100 review, not blocking (single-user access for now).
- Minor, not blocking: `backup.yml`'s `actions/upload-artifact@v4` emits a Node.js 20 deprecation warning — no action needed unless GitHub makes it a hard failure.
- Owner browser smoke test of T-100 at 360px/≥1024px still pending; whether a deactivated student disappears from the lesson window and journal grid not verified.

**Owner decisions:** D5–D9 in `DECISIONS.md`, D10 in `UI_REQUIREMENTS.md`, D11–D12 (2026-12-26).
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
| [T-081](tasks/T-081.md) | Claude | DATA_CONTRACT v1.4 | **DONE** — PR #42 squash `58a9a86` |
| [T-074](tasks/T-074.md) | ChatGPT/Codex | Home screen | **DONE** — PR #44 |
| [T-075](tasks/T-075.md) | ChatGPT | Week view | **DONE** — PR #45 squash `5c42399` |
| [T-097](tasks/T-097.md) | Claude, Grok, ChatGPT/Codex | Lessons outside the schedule | **DONE** — PR #46, #47 (applied), #49 |
| [T-077](tasks/T-077.md) | ChatGPT | Lesson-plan editor, bulk paste | **DONE** — PR #50 squash `a2e03ad` |
| [T-098](tasks/T-098.md) | ChatGPT / Codex | Desktop interface (≥1024px, top navigation) | **DONE** — PR #51 |
| [T-099](tasks/T-099.md) | ChatGPT / Codex | Five-day week view (hide empty weekend columns) | **DONE** — inside PR #51 |
| [T-100](tasks/T-100.md) | ChatGPT / Codex | Classes, students, journals, import | **DONE** — PR #53 squash `b3ea527` |
| [T-101](tasks/T-101.md) | ChatGPT / Codex | Semesters, non-working days, bells | **IN PROGRESS** — branch `codex/T-101` |
| [T-102](tasks/T-102.md) | Part 1: Grok; Part 2: ChatGPT/Codex | Weekly schedule grid | Part 1 **ACCEPTED** — PR #54, head `7e609de`; awaiting "зливай №54" + "застосовуй" |
| [T-043](tasks/T-043.md) | Grok (PR opened by ChatGPT) | Free backup/export | **DONE** — PR #43 squash `7e039dd`; weekly run confirmed green 23.12.2026 |
