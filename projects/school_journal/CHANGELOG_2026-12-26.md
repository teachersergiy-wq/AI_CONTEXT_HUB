# Changelog — 2026-12-26, evening session (Claude)

Supplement to `CHANGELOG.md`.

## T-102 part 1 — done
- PR #54 first review found a blocker: `DELETE` without `WHERE` on a temporary table would fail through the Data API (`safeupdate`). This replaced the earlier ACCEPTED on `7e609de`.
- Grok reworked it (`fd7375d`); Claude ACCEPTED; squash-merged as `0d9ce79` on the owner's signal.
- Claude applied `20261226090000_t102_set_weekly_schedule` to `jhvlgjjpwtxpxmshdqza` (27 migrations) and ran the SQL test in a rolled-back transaction: passed, data unchanged.

## T-101 — in review
- PR #55: REWORK at the first review (preview term ignored, drafts lost after errors, and smaller items).
- REWORK again at `290c437` (term form sent empty data; year change restored old bell times; tests only searched source strings).
- Codex pushed further fixes (head `f00ac71`, reports 136/136 tests); not yet reviewed by Claude.

## Later the same evening
- T-101: REWORK at `f00ac71` (year switch could write old bells to the new year), fixed by Codex (`fe8b491`); REWORK again at `fe8b491` (no way to create a new school year).
- Owner reports classes with students, journals and topic lists entered; waits for the weekly schedule screen.
