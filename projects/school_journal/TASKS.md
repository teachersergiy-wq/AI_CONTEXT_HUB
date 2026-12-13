# Task board — School Journal

Priority: **class journal first**, attendance and meals second. Everything must be free. Single user for now, ready for several teachers; repository stays public.
Status legend: PLANNED, IN PROGRESS, REVIEW, ACCEPTED, REWORK, BLOCKED, DEFERRED, DONE, PARTIAL.
Last updated: 2026-12-14 (T-095 PR #39 opened for Claude review at head `4699237a`; CI PASS: 70/70 tests, static checks, build and Pages subpath; browser/mobile 360 px NOT RUN. T-093 PR #38 merged by owner authorization after Claude verdict ACCEPTED at exact head `aa1015c1`; squash merge `251aa92c`; #34 (T-061b) merged 2026-12-13 00:05 Europe/Kyiv after Claude's verdict ACCEPTED at head `01294340`; #37 (T-061c) merged 2026-12-13 after owner authorization and Claude ACCEPTED; database migration history checked on the new project `jhvlgjjpwtxpxmshdqza`: 20 migrations, the last one `held_rule` (T-094); cards T-078, T-061b, T-092, T-093, T-094, T-095, T-076 written or revised 2026-12-12 and cross-checked against owner decisions D5, D6 and D7 in `DECISIONS.md`; **T-093 revised again 2026-12-13 to align its topic-field rule with D8 — read it before starting**).
**Old vs new database:** dates marked "OLD DB" were achieved on the lost project `dtpyvyedcptdkdsowmco` and do not prove anything for the new project. "NEW DB" marks what was confirmed on `jhvlgjjpwtxpxmshdqza`.

## Next up (as of 2026-12-13) — check here before starting anything
Already DONE, do **not** redo: T-033 (PR #33), T-064 (PR #30), T-072 (PR #29, applied), T-073 (PR #31, applied), T-091 (PR #32, applied), T-092 (PR #35, migration `t092_lesson_numbering` applied), **T-061b (PR #34) and T-061c (PR #37, both merged 2026-12-13).**

**Database queue (Grok), strictly in this order** (all three change the same views and functions; each is accepted and applied before the next starts, and each rebases on the previous migration):

| Order | ID | Why |
|---|---|---|
| 1 | [T-092](tasks/T-092.md) | Automatic continuous numbering (whole school year, only regular planned/held lessons), `lesson_kind` and the number in the grid view. **DONE — PR #35 merged, migration `t092_lesson_numbering` applied to the live database (12.12.2026).** |
| 2 | [T-094](tasks/T-094.md) | Colleague's name on replaced and substitution lessons, `add_substitution_lesson`, `set_lesson_replaced`, two replacement reports, the automatic "held" rule, **and (D7) the kind change extra ↔ regular; an extra lesson no longer takes a plan topic** (section I). **DONE — PR #36 merged, migrations applied to the live database (13.12.2026).** |
| 3 | [T-078](tasks/T-078.md) | Day overrides, shortened bells, `get_bell_schedule`, `generate_lessons` update and its preview |

**T-094 DONE** (13.12.2026): `20261213010000`, `20261213010050`, `20261213010100` applied (20 migrations in history); `authenticated` has SELECT only on `v_lesson_numbers` and `v_lesson_window`. Not blocking: `t073` no longer checks day-schedule `effective_topic` or `generate_lessons`. Next in the Grok queue: T-078.

**Application queue (ChatGPT or Codex)** — one executor per task; the tasks edit the same screens, so each PR rebases on the previous merge:

| Order | ID | Starts when |
|---|---|---|
| 1 | [T-061b](tasks/T-061b.md) | **DONE — PR #34 merged 2026-12-13** (REWORK, fixes, ACCEPTED at head `01294340`, CI run #124 green). Owner smoke test on a phone (360 px) is still to be done. |
| 2 | [T-093](tasks/T-093.md) | **DONE — PR #38 squash-merged 2026-12-13**; Claude ACCEPTED at head `aa1015c1`; CI PASS (63/63 tests, static checks/build/subpath). Browser/mobile smoke test NOT RUN. |
| 3 | [T-095](tasks/T-095.md) | **REVIEW — ChatGPT, PR #39** (`chatgpt/T-095`, head `4699237a`); CI PASS (70/70 tests, static checks/build/subpath). Claude review pending; browser/mobile 360 px NOT RUN. |
| 4 | [T-076](tasks/T-076.md) | T-092 (done), T-094, T-078 applied, T-093 merged: planned lesson list and «Сформувати уроки семестру» |
| 5 | T-074, T-075, T-077 | cards not written yet (T-077 plan editor is needed for topics to appear in the planned list) |

Claude: T-081 (contract text: D5, D6 and D7, plus T-072, T-073, T-091, T-092) stays open and follows the Grok queue.

**Open small items (not blocking):**
- Owner decision needed: CSV export still includes cancelled, replaced and future lessons (T-033 behaviour).
- Owner: smoke test of T-061b at 360 px and with the keyboard, using fictional demo data.

**Owner decisions behind the queues:** D5 (two numbers), D6 (replacements, display, reports, held rule), D7 (topic of an extra lesson is typed by hand; an extra lesson can be switched to a planned one and back), D8 (the typed topic of a regular planned lesson wins over the plan topic) — all in `DECISIONS.md`.
**T-095 is in REVIEW on PR #39; T-094 is applied and T-093/T-061b are merged. CI is green (70/70 tests, static checks/build/subpath); browser/mobile smoke test NOT RUN. No database changes are in scope.** D6 clarification for T-061b: its task card explicitly requires both cancelled and replaced lessons to be hidden from the grid; PR #34 implements that grid rule.
Only one executor per task. Before taking a task, the executor sets it to IN PROGRESS here with the branch name.

## Note
Full historical rows for Phases 0–4 and the Schedule table remain as last reviewed by Claude (2026-12-12).

| ID | Who | Task | Status |
|---|---|---|---|
| [T-092](tasks/T-092.md) | Grok | Automatic lesson numbering (D5) | **DONE** — PR #35, applied 12.12.2026 |
| [T-061b](tasks/T-061b.md) | ChatGPT | Grid highlighting by `work_type`, lesson status and type UI | **DONE** — PR #34, merged 13.12.2026 |
| [T-094](tasks/T-094.md) | Grok | Replacements, reports, auto-held (D6), kind extra↔regular (D7) | **DONE** — PR #36, applied 13.12.2026 |

| [T-061c](tasks/T-061c.md) | ChatGPT | Preserve focus during lesson-management save | **DONE** — PR #37, Claude ACCEPTED, squash-merged 13.12.2026 (`5c404582`) |
| [T-093](tasks/T-093.md) | ChatGPT | Continuous lesson numbering, lesson kinds and unnumbered lessons | **DONE** — PR #38, Claude ACCEPTED, squash-merged 13.12.2026 (`251aa92c`) |
