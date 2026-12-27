# Звірка school_journal і AI_CONTEXT_HUB — 28.12.2026

PROJECT: school_journal, звірка стану репозиторіїв.

## Виявлені невідповідності

1. У [CURRENT_STATE](CURRENT_STATE.md), [TASKS](TASKS.md) і [картці T-105](tasks/T-105.md) застосункова частина T-105 ще PLANNED або «наступна». У school_journal [PR #69](https://github.com/teachersergiy-wq/school_journal/pull/69) уже merged у main (`8384449`, 27.12). Він містить також колонки теми з гілки PR #68. [PR #68](https://github.com/teachersergiy-wq/school_journal/pull/68) закритий без злиття. `CHANGELOG.md` у main описує колонки теми, семестру й року та оновлення після швидкого введення. Координатору варто відобразити злиття #69 і закриття #68 у статусі та картці T-105.
2. [Картка T-112](tasks/T-112.md) має статус ACCEPTED і в handoff ще очікує прийняття v1.5 та злиття. [App #66](https://github.com/teachersergiy-wq/school_journal/pull/66), [Hub #32](https://github.com/teachersergiy-wq/AI_CONTEXT_HUB/pull/32) (у claude/T-105-sync) і [Hub #31](https://github.com/teachersergiy-wq/AI_CONTEXT_HUB/pull/31) (у main) злиті. У контракті v1.5 позначено ACCEPTED, а TASKS уже вказує DONE. Оновити поточний статус картки, зберігши історичний handoff.
3. [HANDOFF_CLAUDE](HANDOFF_CLAUDE.md) досі описує T-111 як наступний, а контракт T-105 як такий, що чекає відповідей. [PR #65](https://github.com/teachersergiy-wq/school_journal/pull/65) злитий, v1.5 прийнято, #69 злитий. Оновити розділ «Де зупинились» перед наступною передачею.
4. У [PROJECT_CONTEXT](PROJECT_CONTEXT.md) репозиторій названо private і хостинг ще не визначено. [CURRENT_STATE](CURRENT_STATE.md) описує публічний репозиторій і GitHub Pages. Узгодити опис архітектури з поточним станом.
5. У [TODO](TODO.md) залишено очікування фінального рев’ю T-098 PR #51, хоча [#51](https://github.com/teachersergiy-wq/school_journal/pull/51) злитий і TASKS позначає T-098/T-099 DONE. Відокремити можливу перевірку власником від завершеного рев’ю.

## Межі перевірки

VERIFIED: прочитано документи main обох репозиторіїв та метадані PR #65–69, #31–32. Відомості про застосування міграції T-105 взято з CURRENT_STATE; живу базу та браузер у цій звірці не перевіряли. Автоматичні тести локально не запускали.

DECISIONS: змін застосунку, контракту й бази не внесено. Формули семестрового та річного «сер.» очікують рішення власника.

TODO: координатору узгодити зазначені записи Hub. Окремо актуалізувати історичний docs/T-105_HANDOFF.md у застосунку, якщо потрібен поточний результат застосування міграції.

FILES: цей звіт.
