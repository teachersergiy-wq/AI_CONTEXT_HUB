# Міграція school_journal на новий Supabase

Репозиторій: https://github.com/teachersergiy-wq/school_journal (гілка `main`)
Хаб контексту (цей файл): https://github.com/teachersergiy-wq/AI_CONTEXT_HUB, `projects/school_journal/`
Старий проєкт (доступ втрачено, не використовувати): `dtpyvyedcptdkdsowmco`
Новий проєкт: ref `jhvlgjjpwtxpxmshdqza` · URL `https://jhvlgjjpwtxpxmshdqza.supabase.co` · акаунт cergiussecret@gmail.com
Важливих даних у старій базі не було: відновлюємо лише схему (13 міграцій) і демо-дані.

## Правила для кожного акаунта Claude
1. Бери перший незавершений крок (`[ ]`). Один крок за сесію, далі не йди.
2. Читай лише файли, названі в кроці.
3. Помилка → зупинись, запиши в «Журнал», не імпровізуй, міграції не змінюй.
4. `service_role` ключ, пароль БД і токени не вставляй у чат чи репозиторій. URL та `anon` ключ — можна.
5. Після кроку: познач `[x]` і додай рядок у «Журнал» (дата, акаунт, результат). Якщо запис у GitHub недоступний (403), видай рядок для вставки власнику.
6. Старт-промпт: «Прочитай projects/school_journal/MIGRATION_TO_NEW_SUPABASE.md у репозиторії AI_CONTEXT_HUB, виконай перший незавершений крок, звіт ≤ 5 рядків».

## Адреси
| Що | Адреса |
|---|---|
| Supabase Dashboard | https://supabase.com/dashboard |
| SQL Editor | https://supabase.com/dashboard/project/jhvlgjjpwtxpxmshdqza/sql/new |
| Auth → Users | https://supabase.com/dashboard/project/jhvlgjjpwtxpxmshdqza/auth/users |
| API (URL, anon key) | https://supabase.com/dashboard/project/jhvlgjjpwtxpxmshdqza/settings/api |
| Конектори Claude | https://claude.ai/settings/connectors |
| GitHub Secrets | https://github.com/teachersergiy-wq/school_journal/settings/secrets/actions |
| GitHub Actions | https://github.com/teachersergiy-wq/school_journal/actions |
| Міграції (raw) | https://raw.githubusercontent.com/teachersergiy-wq/school_journal/main/supabase/migrations/`<файл>` |

## Кроки

### [x] S0 · Власник · Створити проєкт
- Supabase (акаунт cergiussecret@gmail.com) → New project, регіон EU (бажано eu-central-1), пароль БД збережи окремо.
- Впиши `ref` і URL у цей файл (верх).
- Готово, коли: проєкт у статусі Healthy.

### [x] S1 · Кожен акаунт Claude · Підключити Supabase
- Конектори Claude → Supabase → підключити акаунт cergiussecret@gmail.com
- Перевірка: `list_projects` повертає новий `ref`.
- Готово, коли: проєкт видно. Якщо ні → зупинка, запис у журнал.

### [x] S2 · Claude · Перевірка порожньої бази
- SQL: `select count(*) from information_schema.tables where table_schema='public';`
- Очікується: `0`. Якщо ні → зупинка (база не чиста).

### [x] S3 · Claude · Міграції, пакет M1 (ядро)
Застосувати по черзі через `apply_migration` (`name` = ім'я файлу без часового префікса, `query` = вміст з GitHub `supabase/migrations/`):
1. `20261101190138_core_schema.sql`
2. `20261101190500_save_lesson_record_rpc.sql`
3. `20261101215100_v_lesson_window.sql`
4. `20261101220000_handle_new_user.sql`
- Готово, коли: усі 4 без помилок; `list_tables` (schema public) показує таблиці.

### [x] S4 · Claude · Міграції, пакет M2 (безпека)
1. `20261101230224_security_hardening.sql` — ПРОПУЩЕНО: файл superseded (no-op `select 1;`, у ньому «Do not apply»)
2. `20261101232000_security_hardening.sql`
3. `20261114220000_board_exclusivity.sql`
- Перевірка: `select tablename, rowsecurity from pg_tables where schemaname='public';`
- Готово, коли: без помилок; результат перевірки записано в журнал (будь-яке `false` — повідомити власника перед S8).

### [x] S5 · Claude · Міграції, пакет M3
1. `20261117010000_assessment_kinds_independent_control.sql`
2. `20261117120000_keepalive.sql` — ПРОПУЩЕНО: superseded no-op (`select 1;`)
3. `20261118000000_revoke_trigger_fn_execute.sql`
4. `20261118000100_keepalive.sql`
5. `20261122000000_assessment_in_journal.sql`
- Готово, коли: без помилок; `select ops.keepalive();` повертає без помилки (якщо схема/функція називається інакше — записати фактичну назву).

### [x] S6 · Claude · Міграція T-070
- `20261201090000_schedule_dictionaries.sql`
- Перевірка: `select count(*) from public.terms;` (очікується `0`), те саме для `bell_slots`, `calendar_days`.
- Готово, коли: без помилок, 3 таблиці існують.

### [x] S7 · Власник + Claude · Власник у Auth
- Власник: Auth → Users → Add user (email + пароль, Auto Confirm).
- Claude: `select * from public.profiles;`
- Очікується: 1 рядок з роллю `owner`. Якщо рядка немає або роль інша → прочитати `20261101220000_handle_new_user.sql` і `20261101232000_security_hardening.sql`, описати, як призначається роль, і зупинитись (вручну роль не змінювати без перевірки захисту).

### [x] S8 · Claude · Seed
- Спершу `supabase/seed.sql` (стартовий: клас 8-А, предмети, позначки, 10 учнів; `seed_demo.sql` без нього не працює), потім `supabase/seed_demo.sql` через `execute_sql`.
- Готово, коли: скрипт завершився без помилки. Якщо файл завеликий для одного виклику — зупинитись і записати розмір у журнал.

### [x] S9 · Claude · Тести (по одному файлу за виклик)
1. `supabase/tests/security.sql`
2. `supabase/tests/in_journal.sql`
3. `supabase/tests/t070_dictionaries.sql`
- Готово, коли: жодного `FAIL`/помилки; для T-070 — повідомлення `ALL PASSED`. Результати в журнал.
- Примітка: `execute_sql` повертає лише останній запит і не показує NOTICE, тому тести проганяються одним блоком (in_journal — у транзакції з відкатом). Окрім того, п. 11 у `security.sql` спочатку падав; виправлено міграцією `20261206120000_revoke_private_fn_execute.sql` (Grok, T-023C), застосовано 06.12.2026.

### [x] S10 · Власник · Змінні GitHub і keepalive
- Settings → API: скопіювати Project URL та `anon` ключ.
- Workflow `.github/workflows/keepalive.yml` бере значення зі **змінних репозиторію** (Variables, не Secrets): `SJ_SUPABASE_URL` і `SJ_SUPABASE_ANON_KEY`.
- Actions → Supabase keep-alive → Run workflow.
- Готово, коли: запуск зелений, у журналі запуску `HTTP status: 200`, без попередження «будильник ще не налаштований».

### [x] S11 · Claude · Прибрати старий ref
- `school_journal`: PR #22 злито — ref/регіон замінено в `docs/APPLY_CHECKLIST.md` і `docs/NEXT_STEPS.md`; історичні `docs/RLS_TEST_REPORT.md` і `docs/T-023A_HANDOFF.md` навмисно не змінено; решта файлів чисті.
- `AI_CONTEXT_HUB`: PR #19 злито — ref/організацію/регіон замінено в `PROJECT_CONTEXT.md`, `CURRENT_STATE.md`, `TODO.md`, `tasks/T-005.md`, `tasks/T-023A.md`; історичні `DECISIONS.md`, `CHANGELOG.md`, `DATABASE_APPLY_REPORT.md` навмисно не змінено.
- Готово, коли: обидва PR створено і злито. **Виконано.**

### [x] S12 · Власник · Сигнал Grok
- Повідомити Grok: T-070 застосовано й перевірено на новій базі, можна починати T-071.
- **Виконано:** власник дав сигнал; Grok підготував T-071 (гілка `grok/T-071`), міграцію застосовано до нової бази 08.12.2026 (див. журнал). Перенесення завершено.

## Після перенесення (поза кроками S0–S12)
- T-071 застосовано на новій базі (08.12.2026). Файл міграції лежить у гілці `grok/T-071` і ще не злитий у `main` school_journal: потрібне злиття, щоб репозиторій відповідав базі.
- Наступні міграції (T-072+) приймає Claude і застосовує після сигналу власника; журнал для них — у `TASKS.md`.

## Журнал
| Дата | Крок | Акаунт | Результат |
|---|---|---|---|
| 06.12.2026 | S0 | власник | проєкт school_jurnal_supabase, eu-west-2, Healthy |
| 06.12.2026 | S1 | Claude | list_projects бачить jhvlgjjpwtxpxmshdqza |
| 06.12.2026 | S2 | Claude | public: 0 таблиць, auth.users: 0, міграцій: 0 |
| 06.12.2026 | S3 | Claude | M1: 4 міграції застосовано без помилок, у public 11 таблиць, RLS увімкнено на всіх |
| 06.12.2026 | S4 | Claude | M2: security_hardening і board_exclusivity застосовано; 230224 пропущено (superseded, no-op); RLS true на всіх 11 таблицях |
| 06.12.2026 | S5 | Claude | M3: 4 міграції застосовано; 20261117120000 пропущено (superseded no-op); ops.keepalive() працює, повертає 17 |
| 06.12.2026 | S6 | Claude | T-070 schedule_dictionaries застосовано; terms/bell_slots/calendar_days = 0 рядків |
| 06.12.2026 | S7 | Claude | profiles: 1 рядок, роль owner |
| 06.12.2026 | S8 | Claude | застосовано seed.sql (додатково, потрібен для demo) і seed_demo.sql; classes 1, students 10, subjects 2, behavior_marks 6, journals 1, lessons 5, lesson_records 50, assessments 8, terms 1, bell_slots 7, calendar_days 3 |
| 06.12.2026 | S9 | Claude | security.sql: спершу FAIL п.11 (anon EXECUTE на 4 функції private через PUBLIC, USAGE немає); in_journal.sql 6/6 PASS (з відкатом); t070_dictionaries.sql ALL PASSED, залишків 0 |
| 06.12.2026 | S9 | Claude | T-023C (Grok) прийнято, міграція 20261206120000 застосована; security.sql п.13: 9/9 pass; RLS під JWT власника читає дані, сторонній бачить 0. S9 закрито |
| 07.12.2026 | S10 | власник + Claude | Workflow keepalive.yml використовує vars (не Secrets) `SJ_SUPABASE_URL` і `SJ_SUPABASE_ANON_KEY`. Запуск #12 (ручний) і #13: success, HTTP status: 200, попередження про ненастроєний будильник немає (перевірено GPT у журналах Actions). У логах Supabase нової бази виклики POST /rest/v1/rpc/keepalive зі статусом 200 (перевірено Claude). Вкладку Variables напряму не переглядали. S10 закрито |
| 07.12.2026 | S11 | Claude | school_journal PR #22 злито (ref/регіон у APPLY_CHECKLIST.md, NEXT_STEPS.md; історичні RLS_TEST_REPORT.md, T-023A_HANDOFF.md не чіпались). AI_CONTEXT_HUB PR #19 злито 22:02 UTC (ref/організація/регіон у PROJECT_CONTEXT.md, CURRENT_STATE.md, TODO.md, tasks/T-005.md, tasks/T-023A.md; історичні DECISIONS.md, CHANGELOG.md, DATABASE_APPLY_REPORT.md не чіпались). S11 закрито |
| 08.12.2026 | S12 / T-071 | власник + Claude | Власник дав вказівку застосувати T-071. Міграцію `20261208090000_schedule_entries.sql` (гілка grok/T-071, прийнята Claude після перегляду) застосовано до нової бази під іменем `schedule_entries`: таблиця `schedule_entries`, `btree_gist` у схемі `extensions`, тригери (збіг вчителя, O-1), RLS, функції `get_day_schedule(date, uuid)` і `get_week_schedule(date, uuid)`. Демо-запис: вівторок, слот 3, «[ДЕМО] 101», 2026-09-01…2026-12-24 (1 рядок). `t071_schedule.sql`: виконався без виключень (тимчасових рядків не лишилося); перевірки безпеки: 9 пунктів `security.sql` + 4 додаткові T-071 = 13/13 pass. S12 закрито, перенесення завершено |
Кінець.
