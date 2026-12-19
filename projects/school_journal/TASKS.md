# Task board — School Journal

Priority: **class journal first**, attendance and meals second. Everything must be free. Single user for now, ready for several teachers; repository stays public.
Status legend: PLANNED, IN PROGRESS, REVIEW, ACCEPTED, REWORK, BLOCKED, DEFERRED, DONE, PARTIAL.
Last updated: 2026-12-19 (T-081 PR #42 open, CI green, mergeable clean, Claude ACCEPTED — awaiting owner's merge signal). Previous: 2026-12-19 (T-078 squash-merged, PR #41, commit `354dac20`; Grok queue T-092→T-094→T-078 fully DONE).
**Old vs new database:** dates marked "OLD DB" were achieved on the lost project `dtpyvyedcptdkdsowmco` and do not prove anything for the new project. "NEW DB" marks what was confirmed on `jhvlgjjpwtxpxmshdqza`.

## Next up (as of 2026-12-19) — check here before starting anything
Already DONE, do **not** redo: T-033 (PR #33), T-064 (PR #30), T-072 (PR #29, applied), T-073 (PR #31, applied), T-091 (PR #32, applied), T-092 (PR #35, applied), T-061b (PR #34), T-061c (PR #37), T-093 (PR #38), T-095 (PR #39), T-094 (PR #36, applied), T-076 (PR #40, applied), T-078 (PR #41, applied and merged).

**Database queue (Grok):** empty. T-092 → T-094 → T-078, strictly in that order, are all **DONE**. No new Grok card yet — waiting on T-081 to confirm exactly what's live before scoping the next one.

**Claude queue:**

| Order | ID | Status |
|---|---|---|
| 1 | [T-081](tasks/T-081.md) | **ACCEPTED, awaiting merge** — PR #42 (`claude/T-081`, CI green, `mergeable_state: clean`, diff only `DATA_CONTRACT.md`). Claude's verdict: ACCEPTED — every change verified against the live database (columns, function signatures, grants, RLS), not just against task cards. |

**Application queue (ChatGPT or Codex):**

| Order | ID | Starts when |
|---|---|---|
| 1 | [T-061b](tasks/T-061b.md) | **DONE** — PR #34 |
| 2 | [T-093](tasks/T-093.md) | **DONE** — PR #38 |
| 3 | [T-095](tasks/T-095.md) | **DONE** — PR #39 |
| 4 | [T-076](tasks/T-076.md) | **DONE** — PR #40 squash-merged (commit `64f31de6`), 14.12.2026. Parts 1 and 2 live on prod (https://teachersergiy-wq.github.io/school_journal/). Claude ACCEPTED both parts before merge (head `ff16866`). Owner's 360 px/keyboard smoke test now happens directly on prod; if it finds a problem, revert the squash commit. |
| 5 | T-074, T-075, T-077 | cards not written yet |

**Open small items (not blocking):**
- Owner decision needed: CSV export still includes cancelled, replaced and future lessons (T-033 behaviour).
- Owner: browser/mobile smoke test of T-095 at 360 px with fictional demo data.
- Owner: browser/mobile/keyboard smoke test of T-076 now on prod (live Supabase — confirming generation on prod creates real lesson rows, not a sandbox); revert commit `64f31de6` if a problem turns up.
- Owner: merge signal for PR #42 (T-081).

**Owner decisions:** D5–D8 in `DECISIONS.md`. No open owner questions block T-081.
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
| [T-081](tasks/T-081.md) | Claude | Update `DATA_CONTRACT.md` to v1.4 (T-072…T-078, D5–D8) | **ACCEPTED, awaiting merge** — PR #42, CI green, mergeable clean |
