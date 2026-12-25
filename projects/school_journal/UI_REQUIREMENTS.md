# UI requirements — School Journal

## D10 (owner, 2026-12-25): two interfaces with different purposes
Refines D9 in `DECISIONS.md` (two display modes, desktop from `min-width: 1024px`).

### Phone: use during the lesson
Main scenarios:
1. Entering lesson information and grades.
2. Working with the journal (the journal grid).

### PC: administration
All of these must be convenient:
- editing (all options);
- viewing;
- entering topics;
- setting up the lesson schedule and the bell schedule;
- viewing journals.

Not decided by the owner: hiding any existing function on the phone. Until decided, nothing is removed from the mobile mode.

## Work plan (confirmed by the owner, 2026-12-25; task cards are created as each stage starts)
| Stage | Content | Note |
|---|---|---|
| 1 | T-098: desktop foundation (top navigation, wide layout, today and week) | card exists |
| 2 | PC: set up terms, weekly schedule, bell schedule, non-teaching days | `src/data.js` has no write operations for these; `main.js` not checked. Grok checks grants and RLS first |
| 3 | PC: journal grid and lesson editing | |
| 4 | PC: topics (lesson-plan editor, bulk paste) on a wide screen | builds on T-077 |
| 5 | Phone: review lesson entry and journal grid (few taps, large controls) | |
