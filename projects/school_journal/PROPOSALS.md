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

## Settings gear and theme switch (owner, 2026-12-27)

**Owner's idea:** a gear icon at the top right of the main screen opens «Налаштування», which holds important, rarely used actions, so they do not clutter other tabs:
- «Початок семестру»: create, edit, delete; delete students, classes, subject journals; standard bell schedule; permanent weekly schedule for the semester; list of lesson topics;
- sign out or change the teacher's account;
- student management (add, edit, delete one student); journal management;
- statistics; student/class reference extract; attendance; substitutions.

Also a «Тема» icon on the main screen: light, dark, colour.

**Status:** the owner asked for a task (2026-12-27). The gear, the settings screen and the themes are in `tasks/T-108.md` (theme button on the main screen, as the owner described).

**Left for later, no card:** statistics, extracts and printing; attendance; substitution improvements; archiving or deleting classes, journals and students. Claude's advice: archive instead of delete; attendance in the lesson window; statistics and extracts in a «Звіти» section.
