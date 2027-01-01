# Task board — School Journal

Priority: **class journal first**, attendance and meals second. Everything must be free. Single user for now, ready for several teachers; repository stays public.
Status legend: PLANNED, IN PROGRESS, REVIEW, ACCEPTED, REWORK, BLOCKED, DEFERRED, DONE, PARTIAL.
Last updated: 2027-01-02 (T-127 REWORK merged, PR #87 `703cd57`; T-128 merged; T-130 merged in app PR #88 `49f72c0`; T-129 PLANNED).
**Old vs new database:** dates marked "OLD DB" were achieved on the lost project `dtpyvyedcptdkdsowmco` and do not prove anything for the new project. "NEW DB" marks what was confirmed on `jhvlgjjpwtxpxmshdqza`.

**Browser checks (owner, 2026-12-25):** treat as done; defects will be handled if found. Earlier "manual check pending" notes are closed.

## Next up — check here before starting anything
Already DONE, do **not** redo: T-033 (PR #33), T-064 (PR #30), T-072 (PR #29, applied), T-073 (PR #31, applied), T-091 (PR #32, applied), T-092 (PR #35, applied), T-061b (PR #34), T-061c (PR #37), T-093 (PR #38), T-095 (PR #39), T-094 (PR #36, applied), T-076 (PR #40, applied), T-078 (PR #41, applied and merged), T-081 (PR #42, merged — `DATA_CONTRACT.md` is now **v1.4**), T-043 (PR #43, merged `7e039dd`), T-074 (PR #44), T-075 (PR #45, merged `5c42399`), T-097 (PR #46, #47 applied, #49 merged `ba80393`), T-077 (PR #50, merged `a2e03ad`), T-098 and T-099 (PR #51, merged 2026-12-26), T-100 (PR #53, merged squash `b3ea527`), T-102 part 1 (PR #54, merged `0d9ce79`, applied), T-106 (PR #59, merged `514fc65`), T-107 (PR #60, merged squash `26acd09`), T-108 (PR #61, merged squash `4ceddb7`), T-110 (PR #64, merged squash `894d385`), T-111 (PR #65, merged squash `f00b84a`), T-105 app part (PR #69, merged `8384449`; Claude review not recorded).

**Database queue (Grok):** [T-118](tasks/T-118.md) lesson delete guard and restore — **DONE (applied 2026-12-30 to NEW DB)**. T-105 migration DONE (PR #67, `4191ba4`, applied 2026-12-27). [T-109](tasks/T-109.md) done, PR #63, applied.

**Claude queue:** 1) T-023B live run (`t072_lessons.sql`, `t094_replacements.sql`, `rls_checks.sql` in rolled-back transactions, report in `docs/RLS_TEST_REPORT.md`).

**Setup forms (D11, 2026-12-26):** T-100 — **DONE**, PR #53. [T-101](tasks/T-101.md) — DONE, [PR #55](https://github.com/teachersergiy-wq/school_journal/pull/55). [T-102](tasks/T-102.md) — **DONE**, PR #54 and #56 (`28fa59c`). [T-103](tasks/T-103.md) (wizard) **DONE** — [PR #57](https://github.com/teachersergiy-wq/school_journal/pull/57), `cd00a65`. Contract section 13 merged (PR #52, `40feeea`).

**PC journal (D13, 2026-12-27):** [T-104](tasks/T-104.md) compact grid **DONE** (PR #58, `6de4909`); [T-106](tasks/T-106.md) quick entry **DONE** (PR #59, `514fc65`); [T-107](tasks/T-107.md) work type from the plan **DONE** (PR #60, `26acd09`); [T-105](tasks/T-105.md) summary columns — contract **[PR #62](https://github.com/teachersergiy-wq/school_journal/pull/62) merged 2026-12-27**; database part DONE (PR #67), app part merged ([PR #69](https://github.com/teachersergiy-wq/school_journal/pull/69)).

**Application queue (ChatGPT or Codex):** [T-125](tasks/T-125.md) — **DONE**, app [PR #81](https://github.com/teachersergiy-wq/school_journal/pull/81), squash `dd2d941`; visual checks not performed (owner rule 2026-12-25).  [T-111](tasks/T-111.md) (D14) — **DONE** ([PR #65](https://github.com/teachersergiy-wq/school_journal/pull/65), `f00b84a`). [T-112](tasks/T-112.md) document sync — **DONE** ([PR #66](https://github.com/teachersergiy-wq/school_journal/pull/66)). [T-110](tasks/T-110.md) start screen and week view — **DONE** (PR #64, `894d385`). T-105 app part: merged ([PR #69](https://github.com/teachersergiy-wq/school_journal/pull/69)), review not recorded. [T-113](tasks/T-113.md) — **ACCEPTED** ([PR #70](https://github.com/teachersergiy-wq/school_journal/pull/70), `9b1155a`). [T-114](tasks/T-114.md) — **ACCEPTED** ([PR #71](https://github.com/teachersergiy-wq/school_journal/pull/71), `e63c955`); D16 is implemented. Later stages: `UI_REQUIREMENTS.md`.

**Navigation (owner, 2026-12-29):** [T-116](tasks/T-116.md) journal tabs and shared context — DONE (PR #73, `809dcfa`); [T-117](tasks/T-117.md) previous/next — DONE (PR #74, `2bbffbf`).

**Data safety (owner, 2026-12-29):** deleting held lessons or lessons with marks is **forbidden**. [T-118](tasks/T-118.md) (Grok) — **DONE (applied 2026-12-30)**; [T-119](tasks/T-119.md) (ChatGPT/Codex) — **DONE** (PR #76, `25ed722`).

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

**Owner decisions:** D5–D9 in `DECISIONS.md`, D10 in `UI_REQUIREMENTS.md`, D11–D16 (2026-12-26/28), D17–D19 (2026-12-31/2027-01-01).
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
| [T-101](tasks/T-101.md) | ChatGPT / Codex | Semesters, non-working days, bells | **DONE** — PR #55 squash `d331789` |
| [T-102](tasks/T-102.md) | Part 1: Grok; Part 2: ChatGPT/Codex | Weekly schedule grid | Part 1 **DONE** — PR #54, applied; part 2 **DONE** — PR #56 merged |
| [T-043](tasks/T-043.md) | Grok (PR opened by ChatGPT) | Free backup/export | **DONE** — PR #43 squash `7e039dd`; weekly run confirmed green 23.12.2026 |
| [T-104](tasks/T-104.md) | ChatGPT / Codex | Compact desktop journal grid | **DONE** — PR #58 `6de4909` |
| [T-106](tasks/T-106.md) | ChatGPT / Codex | PC quick journal entry | **DONE** — PR #59, merged `514fc65` |
| [T-107](tasks/T-107.md) | ChatGPT / Codex | Work type from the lesson plan | **DONE** — PR #60, squash `26acd09` |
| [T-108](tasks/T-108.md) | ChatGPT / Codex | Settings gear and theme switch | **DONE** — PR #61, squash `4ceddb7` |
| [T-105](tasks/T-105.md) | Claude (contract), Grok (database), ChatGPT/Codex (app) | Summary columns: topic, semester, year, attendance | Contract and database **DONE** — PR #62, PR #67 (`4191ba4`, applied); app **merged** — PR #69 `8384449`, Claude review not recorded |
| [T-109](tasks/T-109.md) | Grok | Work type from the plan in day/week schedule | **DONE** — PR #63, squash `913625d`, applied |
| [T-110](tasks/T-110.md) | ChatGPT / Codex | Start screen, week view, setup badge, theme cycle | **DONE** — PR #64, squash `894d385` |
| [T-111](tasks/T-111.md) | ChatGPT / Codex | Journal list and larger grid | **DONE** — PR #65, squash `f00b84a` |
| [T-112](tasks/T-112.md) | Codex | Align documents after T-105 | **DONE** — app PR #66, Hub PR #32 |
| [T-113](tasks/T-113.md) | ChatGPT / Codex | One journal grid for phone and PC | **ACCEPTED** — [PR #70](https://github.com/teachersergiy-wq/school_journal/pull/70), `9b1155a`, merged |
| [T-114](tasks/T-114.md) | ChatGPT / Codex | Quick entry panel for the phone, narrow column headers | **ACCEPTED** — [PR #71](https://github.com/teachersergiy-wq/school_journal/pull/71), `e63c955`, merged |
| [T-115](tasks/T-115.md) | ChatGPT / Codex | Topic grades must ignore lessons not yet held | **ACCEPTED** — [PR #72](https://github.com/teachersergiy-wq/school_journal/pull/72), `20bfce7`, merged |
| [T-116](tasks/T-116.md) | ChatGPT / Codex | Journal tabs and shared context | **DONE** — PR #73, `809dcfa` |
| [T-117](tasks/T-117.md) | ChatGPT / Codex | Previous/next for lessons and students | **DONE** — PR #74, `2bbffbf` |
| [T-118](tasks/T-118.md) | Grok | Lesson delete guard and restore (database) | **DONE (applied 2026-12-30)** |
| [T-119](tasks/T-119.md) | ChatGPT / Codex | Lesson delete guard and restore (app) | **DONE** — PR #76, `25ed722` |
| [T-120](tasks/T-120.md) | ChatGPT / Codex | Control cell is the weighted control grade in topic average (D17) | **DONE** — PR #77, squash `7d3163c`; Hub PR #39 |
| [T-121](tasks/T-121.md) | Grok | Lesson homework text; no holding of future lessons (D18) | **DONE** — PR #78 `094790e`, applied 2027-01-01 |
| [T-122](tasks/T-122.md) | ChatGPT / Codex | Lessons screen: header, buttons, add-lesson window (D18) | **DONE** — [app PR #79](https://github.com/teachersergiy-wq/school_journal/pull/79), merged `3b7e985`; CI 256/256, demo check at 360px and 1280px |
| [T-123](tasks/T-123.md) | ChatGPT / Codex | Lessons screen: list, homework, status (D18) | **DONE** — [app PR #80](https://github.com/teachersergiy-wq/school_journal/pull/80), merged `554c135`; CI 269/269, demo check at 360px and 1280px |
| [T-125](tasks/T-125.md) | ChatGPT / Codex | Semester and annual averages, summary columns (D19) | **DONE** — [app PR #81](https://github.com/teachersergiy-wq/school_journal/pull/81), squash `dd2d941` |
| [T-126](tasks/T-126.md) | ChatGPT / Codex | Topic, semester and year grades +10% font without changing cell dimensions | **ACCEPTED** — [review](tasks/T-126_REVIEW.md); app PR #83 squash-merged `a9578f8` |
| [T-127](tasks/T-127.md) | ChatGPT / Codex | Term column labels, absent-cell borders, footer font (D20) | **DONE** — [review](tasks/T-127_REVIEW.md); [app PR #84](https://github.com/teachersergiy-wq/school_journal/pull/84), squash `f55c208`; CI #508 passed |
| [T-127 REWORK](tasks/T-127.md#rework) | ChatGPT / Codex | Average footer headings and buttons must match footer typography | **DONE** — [app PR #87](https://github.com/teachersergiy-wq/school_journal/pull/87), merged `703cd57`; CI #528 passed (303/303); demo font check at 360px/1280px |
| [T-128](tasks/T-128.md) | ChatGPT / Codex | Homework field in lesson window (D20) | **DONE** — [app PR #86](https://github.com/teachersergiy-wq/school_journal/pull/86), merged `ae48dd0`; CI #519 passed, 302/302 tests |
| [T-129](tasks/T-129.md) | ChatGPT / Codex | List of grades behind each average (D20) | **IN PROGRESS** — [app PR #89](https://github.com/teachersergiy-wq/school_journal/pull/89), CI #537 passed (310/310); browser checks 360px/1280px and review pending |
| [T-130](tasks/T-130.md) | ChatGPT / Codex | Complete offline file list in the service worker | **DONE** — [app PR #88](https://github.com/teachersergiy-wq/school_journal/pull/88), squash `49f72c0`; CI 305/305 passed; browser offline reload not manually verified |

| [T-124](tasks/T-124.md) | ChatGPT / Codex | Planned list: table header overlaps the first row | **DONE** — [app PR #82](https://github.com/teachersergiy-wq/school_journal/pull/82), squash `f0d8c37`; CI passed, browser check not performed |
