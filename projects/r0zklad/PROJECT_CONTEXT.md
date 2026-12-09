# r0zklad — PROJECT_CONTEXT

## Goal
Окреме середовище розробки та експериментів для застосунку розкладу.

## Product description
Робоча/експериментальна копія застосунку Rozklad. Старі посилання учнів на r0zklad більше не потрібні.

## Architecture
- Стабільний production-застосунок: [Rozklad](https://github.com/teachersergiy-wq/Rozklad).
- GitHub Pages стабільної версії Rozklad збирається з гілки `stable`.
- Цей репозиторій `r0zklad` використовується лише для розробки.
- Гілка `legacy-archive` зберігає початковий стан r0zklad на момент розділення.
- Гілка `dev` містить точну копію файлів V2 з Rozklad@stable, commit `4d72a8aed66a1378e5c5ba718aac76173817d0d2`.

## Main technologies
- JavaScript, HTML, CSS.
- Google Apps Script у `google-apps-script/`.
- Supabase (окрема тестова база для розробки ще не створена).

## Key rules
- Не змінювати `main` і налаштування GitHub Pages r0zklad без окремої команди власника.
- Не підключати dev до робочої бази даних.
- Не переносити PR #2 автоматично; перенос у r0zklad — окремий наступний етап.
- Не публікувати секрети, service_role ключі або значення ключів у контексті.
- Репозиторій Rozklad та його production Pages не змінювати в межах робіт над r0zklad.

## Implemented
- Створено гілки `legacy-archive` і `dev` від початкової `main`.
- У `dev` імпортовано незмінені файли V2 з Rozklad@stable.
- Додано попередження в README про призначення dev-середовища.

## Current state
- `main` не змінювалася.
- `legacy-archive` — архівний знімок попередньої `main`.
- `dev` — робоча гілка з V2.
- PR #1 і PR #2 у Rozklad залишаються відкритими.
- PR #2 заплановано перенести до r0zklad на окремому етапі.
- Тестова база Supabase для розробки НЕ створена; відповідальний — Grok.

## Known problems
- Код, скопійований із Rozklad@stable, зберігає поточні налаштування Supabase джерела. До створення окремої тестової бази не запускати dev проти робочої бази.

## Current task
Розділення стабільного та робочого репозиторіїв завершено в межах дозволених кроків.

## Next step
Окремо створити тестову базу Supabase (відповідальний — Grok), після чого узгодити заміну конфігурації в `dev`.

## Important files and links
- [r0zklad](https://github.com/teachersergiy-wq/r0zklad)
- [Rozklad stable](https://github.com/teachersergiy-wq/Rozklad/tree/stable)
- [Rozklad PR #1](https://github.com/teachersergiy-wq/Rozklad/pull/1)
- [Rozklad PR #2](https://github.com/teachersergiy-wq/Rozklad/pull/2)
- [Tutor Schedule context](../tutor-schedule/)

## Integrations
- Supabase: окрема dev-база очікується; не створена.

## What must not be changed
- r0zklad `main` та GitHub Pages без окремої команди власника.
- Будь-які гілки, PR та Pages у Rozklad у межах цього завдання.
- Конфігурацію Supabase до окремої команди після створення тестової бази.
