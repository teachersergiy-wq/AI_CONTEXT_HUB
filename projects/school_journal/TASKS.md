# Task board — School Journal

Priority: **class journal first**, attendance and meals second. Everything must be free. Single user for now, ready for several teachers; repository stays public.
Status legend: PLANNED, IN PROGRESS, REVIEW, ACCEPTED, REWORK, BLOCKED, DEFERRED, DONE, PARTIAL.
Last reviewed by Claude: 2026-12-13 (GitHub states checked: PRs #29–#35 merged, #34 (T-061b) merged 2026-12-13 00:05 Europe/Kyiv after Claude's verdict ACCEPTED at head `01294340`; the only open PR is #36 (T-094, verdict REWORK); database migration history checked on the new project `jhvlgjjpwtxpxmshdqza`: 17 migrations, the last one `t092_lesson_numbering`; cards T-078, T-061b, T-092, T-093, T-094, T-095, T-076 written or revised 2026-12-12 and cross-checked against owner decisions D5, D6 and D7 in `DECISIONS.md`).
**Old vs new database:** dates marked "OLD DB" were achieved on the lost project `dtpyvyedcptdkdsowmco` and do not prove anything for the new project. "NEW DB" marks what was confirmed on `jhvlgjjpwtxpxmshdqza`.

## Next up (as of 2026-12-13) — check here before starting anything
Already DONE, do **not** redo: T-033 (PR #33), T-064 (PR #30), T-072 (PR #29, applied), T-073 (PR #31, applied), T-091 (PR #32, applied), T-092 (PR #35, migration `t092_lesson_numbering` applied), **T-061b (PR #34, merged 2026-12-13).**

**Database queue (Grok), strictly in this order** (all three change the same views and functions; each is accepted and applied before the next starts, and each rebases on the previous migration):

| Order | ID | Why |
|---|---|---|
| 1 | [T-092](tasks/T-092.md) | Automatic continuous numbering (whole school year, only regular planned/held lessons), `lesson_kind` and the number in the grid view. **DONE — PR #35 merged, migration `t092_lesson_numbering` applied to the live database (12.12.2026).** |
| 2 | [T-094](tasks/T-094.md) | Colleague's name on replaced and substitution lessons, `add_substitution_lesson`, `set_lesson_replaced`, two replacement reports, the automatic "held" rule, **and (D7) the kind change extra ↔ regular; an extra lesson no longer takes a plan topic** (section I). **REWORK — PR #36, branch `grok/T-094`, Claude's verdict 2026-12-13 (blockers B1–B5, see the PR comment). Not applied; dry-run follows the fixes.** |
| 3 | [T-078](tasks/T-078.md) | Day overrides, shortened bells, `get_bell_schedule`, `generate_lessons` update and its preview |

**T-094 REWORK, short form** (details in the PR #36 comment): B1 `private.try_hold_lesson` lacks `grant execute` to `authenticated` (would break `sync_held_lessons` and mark saving); B2 `private.school_now()` shifts time by the UTC offset; B3 excess `authenticated` rights on `v_lesson_numbers` and `v_lesson_window` are not removed (live database today: `v_lesson_numbers` has INSERT/UPDATE/DELETE/TRUNCATE/…, `v_lesson_window` has REFERENCES/TRIGGER/TRUNCATE beside SELECT); B4 extra → regular does not take a plan topic (D7 §I.1) — Grok must describe 2–3 options before writing; B5 `enforce_lesson_kind_rules` silently nulls `other_teacher_name` and rejects every update of an extra lesson with an empty topic. Also: `mergeable: false` (rebase on `main`); the migration file `20261212210000_replacements_held_rule.sql` has the same version number as the live T-092 history entry `20261212210000` — use later timestamps for the T-094 files.

**Application queue (ChatGPT or Codex)** — one executor per task; the tasks edit the same screens, so each PR rebases on the previous merge:

| Order | ID | Starts when |
|---|---|---|
| 1 | [T-061b](tasks/T-061b.md) | **DONE — PR #34 merged 2026-12-13** (REWORK, fixes, ACCEPTED at head `01294340`, CI run #124 green). Owner smoke test on a phone (360 px) is still to be done. |
| 2 | [T-093](tasks/T-093.md) | T-092 (done), T-061b (done) and T-094 applied: №N, lesson kind (Звичайний / Додатковий / Заміна), topic field per kind (D7), colleague name, unnumbered lessons, «За розкладом» with bell times |
| 3 | [T-095](tasks/T-095.md) | T-094 applied, T-093 merged: «Мене замінили», «Додати заміну», the «Заміни» reports |
| 4 | [T-076](tasks/T-076.md) | T-092 (done), T-094, T-078 applied, T-093 merged: planned lesson list and «Сформувати уроки семестру» |
| 5 | T-074, T-075, T-077 | cards not written yet (T-077 plan editor is needed for topics to appear in the planned list) |

Claude: T-081 (contract text: D5, D6 and D7, plus T-072, T-073, T-091, T-092) stays open and follows the Grok queue.

**Open small items (not blocking):**
- T-061c: **REWORK** — PR #37, branch `chatgpt/T-061c`; Claude's REWORK (13.12.2026), both findings fixed in the same PR; awaiting CI and repeat review.
- Owner decision needed: CSV export still includes cancelled, replaced and future lessons (T-033 behaviour).
- Owner: smoke test of T-061b at 360 px and with the keyboard, using fictional demo data.
- Claude: re-run the SQL tests of T-092 after its application (part of the T-094 dry-run regression).

**Owner decisions behind the queues:** D5 (two numbers), D6 (replacements, display, reports, held rule), D7 (topic of an extra lesson is typed by hand; an extra lesson can be switched to a planned one and back) — all in `DECISIONS.md`.
**No open owner questions block T-094, T-078 or T-093.** D6 clarification for T-061b: its task card explicitly requires both cancelled and replaced lessons to be hidden from the grid; PR #34 implements that grid rule.
Only one executor per task. Before taking a task, the executor sets it to IN PROGRESS here with the branch name.

## Note
Full historical rows for Phases 0–4 and the Schedule table remain as last reviewed by Claude (2026-12-12).

| ID | Who | Task | Status |
|---|---|---|---|
| [T-092](tasks/T-092.md) | Grok | Automatic lesson numbering (D5) | **DONE** — PR #35, applied 12.12.2026 |
| [T-061b](tasks/T-061b.md) | ChatGPT | Grid highlighting by `work_type`, lesson status and type UI | **DONE** — PR #34, merged 13.12.2026 |
| [T-094](tasks/T-094.md) | Grok | Replacements, reports, auto-held (D6), kind extra↔regular (D7) | **REWORK** — PR #36, branch `grok/T-094`, verdict 13.12.2026 (B1–B5) |

| [T-061c](tasks/T-061c.md) | ChatGPT | Preserve focus during lesson-management save | **REWORK** — PR #37, branch `chatgpt/T-061c`; fixes pushed, CI/re-review pending |
