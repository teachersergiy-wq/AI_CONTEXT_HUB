# Task board — School Journal

Priority: **class journal first**, attendance and meals second. Everything must be free. Single user for now, ready for several teachers; repository stays public.
Status legend: PLANNED, IN PROGRESS, REVIEW, ACCEPTED, REWORK, BLOCKED, DEFERRED, DONE, PARTIAL.
Last updated: 2026-12-19 (cards written for T-074, T-075 — ChatGPT/Codex home screen and week view — and T-043 — Grok free backup/export). Previous: 2026-12-19 (T-081 squash-merged, PR #42, commit `58a9a86`; `DATA_CONTRACT.md` is now v1.4).
**Old vs new database:** dates marked "OLD DB" were achieved on the lost project `dtpyvyedcptdkdsowmco` and do not prove anything for the new project. "NEW DB" marks what was confirmed on `jhvlgjjpwtxpxmshdqza`.

## Next up (as of 2026-12-19) — check here before starting anything
Already DONE, do **not** redo: T-033 (PR #33), T-064 (PR #30), T-072 (PR #29, applied), T-073 (PR #31, applied), T-091 (PR #32, applied), T-092 (PR #35, applied), T-061b (PR #34), T-061c (PR #37), T-093 (PR #38), T-095 (PR #39), T-094 (PR #36, applied), T-076 (PR #40, applied), T-078 (PR #41, applied and merged), T-081 (PR #42, merged — `DATA_CONTRACT.md` v1.4).

**Database queue (Grok):**

| Order | ID | Status |
|---|---|---|
| 1 | [T-043](tasks/T-043.md) | PLANNED (card rewritten 19.12.2026) — free backup/export; check branch `grok/T-023-docs` for a possibly still-relevant earlier draft before starting from scratch. |

**Claude queue:** empty. T-081 is DONE.

**Application queue (ChatGPT or Codex):**

| Order | ID | Starts when |
|---|---|---|
| 1 | [T-061b](tasks/T-061b.md) | **DONE** — PR #34 |
| 2 | [T-093](tasks/T-093.md) | **DONE** — PR #38 |
| 3 | [T-095](tasks/T-095.md) | **DONE** — PR #39 |
| 4 | [T-076](tasks/T-076.md) | **DONE** — PR #40 squash-merged (commit `64f31de6`), 14.12.2026. Parts 1 and 2 live on prod (https://teachersergiy-wq.github.io/school_journal/). Claude ACCEPTED both parts before merge (head `ff16866`). Owner's 360 px/keyboard smoke test now happens directly on prod; if it finds a problem, revert the squash commit. |
| 5 | [T-074](tasks/T-074.md) | PLANNED (card written 19.12.2026) — home screen with today's schedule; backend (`get_day_schedule`) fully ready. |
| 6 | [T-075](tasks/T-075.md) | PLANNED (card written 19.12.2026) — week view; depends on T-074 (reuses its day-cell component), start after T-074 is ACCEPTED and merged. |
| 7 | T-077 | card not written yet (lesson-plan editor) |

**Open small items (not blocking):**
- Owner decision needed: CSV export still includes cancelled, replaced and future lessons (T-033 behaviour).
- Owner: browser/mobile smoke test of T-095 at 360 px with fictional demo data.
- Owner: browser/mobile/keyboard smoke test of T-076 now on prod (live Supabase — confirming generation on prod creates real lesson rows, not a sandbox); revert commit `64f31de6` if a problem turns up.

**Owner decisions:** D5–D8 in `DECISIONS.md`. No open owner questions.
Only one executor per task. Before taking a task, the executor sets it to IN PROGRESS here with the branch name.

## Note
Full historical rows for Phases 0–4 and the Schedule table remain as last reviewed by Claude (2026-12-12).

| ID | Who | Task | Status |
|---|---|---|---|
| [T-092](tasks/T-092.md) | Grok | Automatic lesson numbering (D5) | **DONE** — PR #35, applied 12.12.2026 |
| [T-061b](tasks/T-061b.md) | ChatGPT | Grid highlighting by `work_type`, lesson status and type UI | **DONE** — PR #34, merged 13.12.2026 |
| [T-094](tasks/T-094.md) | Grok | Replacements, reports, auto-held (D6), kind extra↔regular (D7) | **DONE** — PR #36, applied 13.12.2026 |
| [T-078](tasks/T-078.md) | Grok | Day overrides, shortened bells, generate_lessons + preview | **DONE** — PR #41 squash-merged `354dac20`, 19.12.2026 |
| [T-061c](tasks/T-061c.md) | ChatGPT | Preserve focus during lesson-management save | **DONE** — PR #37 |
| [T-093](tasks/T-093.md) | ChatGPT | Continuous lesson numbering, lesson kinds and unnumbered lessons | **DONE** — PR #38 |
| [T-095](tasks/T-095.md) | ChatGPT | Replacement flows and «Заміни» reports | **DONE** — PR #39 |
| [T-076](tasks/T-076.md) | ChatGPT | Planned lesson list, term filter, semester generation (preview/confirm/apply) | **DONE** — PR #40 squash-merged `64f31de6`, 14.12.2026 |
| [T-081](tasks/T-081.md) | Claude | Update `DATA_CONTRACT.md` to v1.4 (T-072…T-078, D5–D8) | **DONE** — PR #42 squash-merged `58a9a86`, 19.12.2026 |
| [T-074](tasks/T-074.md) | ChatGPT/Codex | Home screen with today's schedule | PLANNED — card written 19.12.2026 |
| [T-075](tasks/T-075.md) | ChatGPT/Codex | Week view | PLANNED — card written 19.12.2026, depends on T-074 |
| [T-043](tasks/T-043.md) | Grok | Free backup/export | PLANNED — card rewritten 19.12.2026 |
