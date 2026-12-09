# r0zklad — CURRENT_STATE

## Overall
- Роль: середовище розробки та експериментів.
- Стабільний застосунок: teachersergiy-wq/Rozklad, Pages з гілки `stable`.
- Поточна дата аудиту: 2026-12-10.

## Frontend
- Гілка `dev` містить app.js, index.html, student-schedule.html, student-schedule.js та style.css з Rozklad@stable без редагування.
- README у `dev` містить попередження, що це середовище розробки.

## Backend
- Інтеграційний код Supabase скопійовано без змін із стабільної версії.
- Не використовувати dev з робочою базою.

## Database
- Тестова база Supabase для розробки НЕ створена.
- Відповідальний за створення: Grok.

## Authentication
- Налаштування скопійовані з Rozklad@stable; зміна ключів відкладена до появи окремої dev-бази.

## API
- Google Apps Script файли скопійовано до `google-apps-script/` без змін.

## Testing
- Перевірено склад дерева імпортованих файлів і джерельний commit.
- Повноцінне тестування проти окремої dev-бази не проводилося, оскільки база ще не створена.

## Known errors
- Не запускати dev до ізоляції Supabase від production.

## Last completed task
2026-12-10: створено `legacy-archive` та `dev`; імпортовано V2 з Rozklad@stable; додано README-попередження.

## Current task
Розділення репозиторіїв та реєстрація контексту.

## Next step
Grok створює тестову базу Supabase; після цього — окреме погодження заміни налаштувань у dev.
