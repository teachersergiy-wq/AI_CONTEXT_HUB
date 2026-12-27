# Usability proposals — Claude and Codex (2026-12-26)

Accepted by the owner as directions; order in `DECISIONS.md` D11.

| # | Proposal | Source | Exists | Missing | Card |
|---|---|---|---|---|---|
| 1 | Setup wizard and readiness checklist | Codex 1, Claude 1 | tables | forms, wizard | T-103 |
| 2 | Class and student import (paste, CSV, duplicates) | Codex 2, Claude 1 | tables | app | T-100 |
| 3 | Weekly schedule grid | Codex 3 | table, clash checks, week view | editor, copying, totals | T-102 |
| 4 | Readiness check before generation | Codex 4 | preview with counts | list of problems | T-102 |
| 5 | Changes from a date and their effect | Codex 5 | valid_from/valid_to, date bell exceptions | UI; bells "from a date" need a schema change | T-102 (schedule only) |
| 6 | «My day» and next lesson | Codex 6, Claude 2 | today screen with topic and time | current-lesson highlight, link to journal | later |
| 7 | Lesson mode and quick filling | Codex 7, Claude 3 | lesson window | first-screen actions, bulk action, retry | later |
| 8 | Effects of replacement or cancellation | Codex 8 | confirmation about existing records | topic shift preview | later |
| 9 | Semester summary and programme control | Codex 9, Claude 4 | planned list, "topics without lessons" | totals by status, moving topics | later |
| 10 | Student summary | Claude 5 | grades and marks in the database | screen | later |

## Settings gear and theme switch (owner, 2026-12-27) — PROPOSED, NOT DECIDED

**Owner's idea:** a gear icon at the top right of the main screen opens «Налаштування», which holds important, rarely used actions, so they do not clutter other tabs:
- «Початок семестру»: create, edit, delete; delete students, classes, subject journals; standard bell schedule; permanent weekly schedule for the semester; list of lesson topics;
- sign out or change the teacher's account;
- student management (add, edit, delete one student); journal management;
- statistics; student/class reference extract; attendance; substitutions.

Also a «Тема» icon on the main screen: light, dark, colour.

**Claude's advice (not yet accepted):**
1. Attendance is marked in the lesson window; substitutions stay near «Сьогодні» and «Тиждень»; statistics and extracts go to a separate «Звіти» section.
2. Archive or deactivate instead of delete, so past grades survive; delete only empty records created by mistake.
3. Theme under «Налаштування → Вигляд» (with «як у пристрої»); on the main screen if the owner prefers.
4. The gear is available on the phone too; no existing function is hidden.
5. Stages: A gear and regrouping (no DB); B themes (no DB); C statistics, extracts, printing; D substitutions, archiving and what else is missing. Check the code and database before cards C and D.
6. Start A and B after semester II is entered and the new weekly schedule is checked.

**Open:** the owner has not yet agreed to the structure; no task card.
