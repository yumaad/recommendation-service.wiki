# Recommendation Service — Project Overview

**Кратко:**  
Микросервис для выдачи персонализированных рекомендаций банковских продуктов.  

**Основные возможности:**
- HW1: MVP с фиксированными правилами (использует H2 + JdbcTemplate).
- HW2: Динамические правила, кеширование, вторая БД (PostgreSQL) и Liquibase.
- HW3: Telegram-бот, статистика срабатываний правил, очистка кеша, /management/info.

**Репозиторий:** [вставьте ссылку на репозиторий]

**Структура репозитория (основные папки):**
- `src/main/java/ru/bank/star/recommendation/controller` — REST контроллеры
- `src/main/java/ru/bank/star/recommendation/service` — бизнес-логика
- `src/main/java/ru/bank/star/recommendation/repository` — доступ к данным (JdbcTemplate / JPA)
- `src/main/resources` — application.properties, Liquibase changelog, db

**Контакты / команда:**  
- Юмжана Доржиева — исполнитель/owner (одна в команде)