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

## Semester setup — owner's vision (2026-12-26)
At the start of a semester the teacher enters, in separate forms:
1. semester dates, weekends and holidays;
2. school classes and their student lists;
3. class journals (several subjects per class);
4. the bell schedule, constant for the school year, editable for single days;
5. the weekly schedule: 5 days × 7 lessons. Current load: mathematics grades 5 and 6 (5 per week each); algebra 7, 8, 9 (3 each); geometry 8, 9, 11 (2 each); algebra 11 (1) — 26 per week, 9 journals;
6. planned lessons with date and start time are created from the weekly schedule to the end of the semester;
7. the list of planned topics binds to the planned lessons.

Result: for any day the teacher sees how many lessons, in which classes, on which topics.

Coverage on 2026-12-26: 6 and 7 work, the day view works; 1–5 have no forms (cards T-100…T-102). Week view: D12.

## PC journal grid (D13, 2026-12-27)
Cards T-104 (compact grid) and T-105 (summary columns).

| Place | Columns |
|---|---|
| Right after each control work | «Зошит», «Повед.», «Д/З», «сер.», «Тема» |
| End of semester I | «Пропуски», «сер.», «І семестр» |
| End of semester II | «Пропуски», «сер.», «ІІ семестр», «сер.», «Рік» |
