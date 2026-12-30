# Task board — School Journal

Priority: **class journal first**, attendance and meals second. Everything must be free. Single user for now, ready for several teachers; repository stays public.
Status legend: PLANNED, IN PROGRESS, REVIEW, ACCEPTED, REWORK, BLOCKED, DEFERRED, DONE, PARTIAL.
Last updated: 2026-12-30 (T-118 DONE, applied to NEW DB; T-119 IN PROGRESS).
**Old vs new database:** dates marked "OLD DB" were achieved on the lost project `dtpyvyedcptdkdsowmco` and do not prove anything for the new project. "NEW DB" marks what was confirmed on `jhvlgjjpwtxpxmshdqza`.

**Browser checks (owner, 2026-12-25):** treat as done; defects will be handled if found. Earlier "manual check pending" notes are closed.

## Next up — check here before starting anything
Already DONE, do **not** redo: T-033 (PR #33), T-064 (PR #30), T-072 (PR #29, applied), T-073 (PR #31, applied), T-091 (PR #32, applied), T-092 (PR #35, applied), T-061b (PR #34), T-061c (PR #37), T-093 (PR #38), T-095 (PR #39), T-094 (PR #36, applied), T-076 (PR #40, applied), T-078 (PR #41, applied and merged), T-081 (PR #42, merged — `DATA_CONTRACT.md` is now **v1.4**), T-043 (PR #43 squash `7e039dd`), T-074 (PR #44), T-075 (PR #45, merged `5c42399`), T-097 (PR #46, #47 applied, #49 merged `ba80393`), T-077 (PR #50, merged `a2e03ad`), T-098 and T-099 (PR #51, merged 2026-12-26), T-100 (PR #53, merged squash `b3ea527`), T-102 part 1 (PR #54, merged `0d9ce79`, applied), T-106 (PR #59, merged `514fc65`), T-107 (PR #60, merged squash `26acd09`), T-108 (PR #61, merged squash `4ceddb7`), T-110 (PR #64, merged squash `894d385`), T-111 (PR #65, merged squash `f00b84a`), T-105 app part (PR #69, merged `8384449`; Claude review not recorded).

**Database queue (Grok):** [T-118](tasks/T-118.md) lesson delete guard and restore — **DONE (applied 2026-12-30 to NEW DB)**. T-105 migration DONE (PR #67, `4191ba4`, applied 2026-12-27). [T-109](tasks/T-109.md) done, PR #63, applied.

**Claude queue:** 1) T-023B live run (`t072_lessons.sql`, `t094_replacements.sql`, `rls_checks.sql` in rolled-back transactions, report in `docs/RLS_TEST_REPORT.md`).

**Setup forms (D11, 2026-12-26):** T-100 — **DONE**, PR #53. [T-101](tasks/T-101.md) — DONE, [PR #55](https://github.com/teachersergiy-wq/school_journal/pull/55). [T-102](tasks/T-102.md) — **DONE**, PR #54 and #56 (`28fa59c`). [T-103](tasks/T-103.md) (wizard) **DONE** — [PR #57](https://github.com/teachersergiy-wq/school_journal/pull/57), `cd00a65`. Contract section 13 merged (PR #52, `40feeea`).

**PC journal (D13, 2026-12-27):** [T-104](tasks/T-104.md) compact grid **DONE** (PR #58, `6de4909`); [T-106](tasks/T-106.md) quick entry **DONE** (PR #59, `514fc65`); [T-107](tasks/T-107.md) work type from the plan **DONE** (PR #60, `26acd09`); [T-105](tasks/T-105.md) summary columns — contract **[PR #62](https://github.com/teachersergiy-wq/school_journal/pull/62) merged 2026-12-27**; database part DONE (PR #67), app part merged ([PR #69](https://github.com/teachersergiy-wq/school_journal/pull/69)).

**Application queue (ChatGPT or Codex):** [T-111](tasks/T-111.md) (D14) — **DONE** ([PR #65](https://github.com/teachersergiy-wq/school_journal/pull/65), `f00b84a`). [T-112](tasks/T-112.md) document sync — **DONE** ([PR #66](https://github.com/teachersergiy-wq/school_journal/pull/66)). [T-110](tasks/T-110.md) start screen and week view — **DONE** (PR #64, `894d385`). T-105 app part: merged ([PR #69](https://github.com/teachersergiy-wq/school_journal/pull/69)), review not recorded. [T-113](tasks/T-113.md) — **ACCEPTED** ([PR #70](https://github.com/teachersergiy-wq/school_journal/pull/70), `9b1155a`). [T-114](tasks/T-114.md) — **ACCEPTED** ([PR #71](https://github.com/teachersergiy-wq/school_journal/pull/71), `e63c955`); D16 is implemented. Later stages: `UI_REQUIREMENTS.md`.

**Navigation (owner, 2026-12-29):** [T-116](tasks/T-116.md) journal tabs and shared context — DONE (PR #73, `809dcfa`); [T-117](tasks/T-117.md) previous/next — DONE (PR #74, `2bbffbf`).

**Data safety (owner, 2026-12-29):** deleting held lessons or lessons with marks is **forbidden**. [T-118](tasks/T-118.md) (Grok) — **DONE (applied 2026-12-30)**; [T-119](tasks/T-119.md) (ChatGPT/Codex) — **IN PROGRESS** on `codex/T-119`.

**Open small items (not blocking):**
- Owner: check T-110 on the live app (week cards on the phone, bottom «Тиждень», setup badge, theme cycle).
- Owner: approve the T-108 palettes (dark, colour) and check the header and themes at 360px/≥1024px, sign-out and sign-in in the live app.
- Owner decision needed: CSV export excludes cancelled and replaced lessons but includes future ones (empty columns; on the PC the default range is the semester).
- Database hygiene (for Grok, later): `authenticated` also holds TRUNCATE, TRIGGER and REFERENCES on `lesson_plan_items`; check other tables.
- No way in the app yet to delete a lesson once it is cancelled or replaced (see `TODO.md`).
- No unique constraint on students (nor on classes with an empty letter) in the database; found during T-100 review, not blocking (single-user access for now).
- Minor, not blocking: `backup.yml`'s `actions/upload-artifact@v4` emits a Node.js 20 deprecation warning — no action needed unless GitHub makes it a hard failure.
- Owner browser smoke test of T-100 at 360px/≥1024px still pending; whether a deactivated student disappears from the lesson window and journal grid not verified.
- T-106 (merged): live Supabase writes through the quick-entry UI still not exercised by the owner.

**Owner decisions:** D5–D9 in `DECISIONS.md`, D10 in `UI_REQUIREMENTS.md`, D11–D16 (2026-12-26/28).
Only one executor per task. Before taking a task, the executor sets it to IN PROGRESS here with the branch name.

## Note
Full historical rows for Phases 0–4 and the Schedule table remain as last reviewed by Claude (2026-12-12).

| ID | Who | Task | Status |
|---|---|---|---|
| [T-118](tasks/T-118.md) | Grok | Lesson delete guard and restore (database) | **DONE (applied 2026-12-30)** |
| [T-119](tasks/T-119.md) | ChatGPT / Codex | Lesson delete guard and restore (app) | **IN PROGRESS** — `codex/T-119` |
