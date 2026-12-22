# Task board — School Journal

Priority: **class journal first**, attendance and meals second. Everything must be free. Single user for now, ready for several teachers; repository stays public.
Status legend: PLANNED, IN PROGRESS, REVIEW, ACCEPTED, REWORK, BLOCKED, DEFERRED, DONE, PARTIAL.
Last updated: 2026-12-23 (T-043: PR #43 squash-merged `7e039dd` 20.12.2026, but both the manual and the scheduled run of `Database backup (public schema)` failed — see below; not yet DONE). Previous: 2026-12-19 (Grok started T-043 on branch `grok/T-043`).
**Old vs new database:** dates marked "OLD DB" were achieved on the lost project `dtpyvyedcptdkdsowmco` and do not prove anything for the new project. "NEW DB" marks what was confirmed on `jhvlgjjpwtxpxmshdqza`.

## Next up (as of 2026-12-23) — check here before starting anything
Already DONE, do **not** redo: T-033 (PR #33), T-064 (PR #30), T-072 (PR #29, applied), T-073 (PR #31, applied), T-091 (PR #32, applied), T-092 (PR #35, applied), T-061b (PR #34), T-061c (PR #37), T-093 (PR #38), T-095 (PR #39), T-094 (PR #36, applied), T-076 (PR #40, applied), T-078 (PR #41, applied and merged), T-081 (PR #42, merged — `DATA_CONTRACT.md` is now **v1.4**).

**Database queue (Grok):**

| Order | ID | Status |
|---|---|---|
| 1 | [T-043](tasks/T-043.md) | **PR #43 merged, workflow failing** — squash `7e039dd` into `main` 20.12.2026. Both runs of `Database backup (public schema)` (manual run #1, 20.12; scheduled run #2, 21.12) finished with a red ❌. Owner has not yet pasted the failing step's log. Leading hypothesis (unconfirmed): the `SJ_BACKUP_DB_URL` secret holds a Supabase **Direct connection** URI, which is IPv6-only by default — GitHub-hosted runners are IPv4-only, so `pg_dump` can't reach the host. If confirmed, the fix is to put a **Session pooler** URI (IPv4, same Connect dialog) in the secret instead. Do NOT change the secret until the actual log is seen — this is a hypothesis, not a diagnosis. |
| 2 | [T-096](tasks/T-096.md) | PLANNED — off-schedule lessons missing from day/week schedule (card 23.12.2026) |

**Claude queue:** empty.

**Application queue (ChatGPT or Codex):**

| Order | ID | Starts when |
|---|---|---|
| 1 | [T-061b](tasks/T-061b.md) | **DONE** — PR #34 |
| 2 | [T-093](tasks/T-093.md) | **DONE** — PR #38 |
| 3 | [T-095](tasks/T-095.md) | **DONE** — PR #39 |
| 4 | [T-076](tasks/T-076.md) | **DONE** — PR #40 |
| 5 | [T-074](tasks/T-074.md) | REWORK — PR #44, one remaining fix (topic of off-schedule lessons) |
| 6 | [T-075](tasks/T-075.md) | PLANNED — card written 19.12.2026, depends on T-074 |
| 7 | T-077 | card not written yet (lesson-plan editor, bulk/paste input) |

**Open small items (not blocking):**
- Owner decision needed: CSV export still includes cancelled, replaced and future lessons (T-033 behaviour).
- Owner decision needed: should a manually added lesson on a non-working day or outside a term appear in the day/week schedule (T-096)?
- Owner: browser/mobile smoke test of T-095 at 360 px with fictional demo data.
- Owner: browser/mobile/keyboard smoke test of T-076 now on prod; revert commit `64f31de6` if a problem turns up.
- Owner: paste the failing-step log from the T-043 backup workflow run so Claude can diagnose instead of guessing.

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
| [T-074](tasks/T-074.md) | ChatGPT/Codex | Home screen | REWORK — PR #44 |
| [T-075](tasks/T-075.md) | ChatGPT/Codex | Week view | PLANNED |
| [T-096](tasks/T-096.md) | Grok | Off-schedule lessons in day/week schedule | PLANNED |
| [T-043](tasks/T-043.md) | Grok (PR opened by ChatGPT) | Free backup/export | **PR #43 merged (`7e039dd`), workflow runs failing — not yet DONE** |
