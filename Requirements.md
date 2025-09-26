# Requirements

## User Stories
1. Как **клиент банка**, я хочу получать персонализированные рекомендации продуктов, чтобы делать выгодные выборы.
2. Как **сотрудник банка**, я хочу видеть рекомендации по клиентам, чтобы предлагать релевантные продукты.
3. Как **разработчик**, хочу простой REST API для интеграции и автоматических тестов.

## Functional Requirements
- `GET /recommendation/{user_id}` — основной endpoint выдачи рекомендаций.
- Поддержка фиксированных правил (HW1).
- CRUD для динамических правил (HW2): `POST /rule`, `GET /rule`, `DELETE /rule/{productId}`.
- Статистика правил: `GET /rule/stats` (HW3).
- Telegram-бот: `/recommend username` (HW3).
- Очистка кешей: `POST /management/clear-caches` (HW3).
- Info: `GET /management/info` — name+version (HW3).

## Non-Functional Requirements (NFR)
- Отвечать быстро (идея: < 500 ms для большинства запросов).
- Для доступа к исходной БД использовать только JdbcTemplate (без ORM) — HW1.
- Кеширование запросов (Caffeine) — HW2.
- Хранение динамических правил в отдельной БД (Postgres) и миграции через Liquibase.
- Логирование запросов и ошибок.
- Проект должен иметь README, минимум 1 unit-test и трекинг задач (Issues/Project).