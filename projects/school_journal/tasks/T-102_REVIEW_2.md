# T-102 part 2 — Claude review round 2 (2026-12-26, PR #56 head `ad5fc43`): REWORK

CI is green. Review by reading the code; tests and browser were not run by Claude.
Round 1 items 1–6 are addressed. Remaining:

1. **Required:** `getScheduleChangeDates` uses `ends <= to`. A normally saved schedule has `valid_to = term end`, so every later edit warns about "other versions" and asks to confirm replacement. Use `ends < to`. Also refresh `weekdayRangeEntries` after a successful save (it stays stale). Add a test: saved schedule ending on the term end gives no warning and no confirm.
2. **Check (from code, not reproduced):** «Діє з» reloads and redraws on every `change`; typing a two-digit day or a year by keyboard can be interrupted. Apply on blur / Enter or with a button.

Still open: 360 / ≥1024 px checks and a live `set_weekly_schedule` call through the Data API.
