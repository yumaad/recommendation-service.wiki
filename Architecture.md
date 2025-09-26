# Architecture (high level)

Компоненты:
- Controller (REST) — принимает запросы
- Service — orchestration, объединяет результаты правил
- Rules — набор реализованных RecommendationRuleSet (каждое правило — компонент)
- Repository (BankRepository) — JdbcTemplate для чтения транзакций/продуктов из H2
- Dynamic Rules DB (Postgres) — JPA + Liquibase (для HW2)
- Cache (Caffeine) — кеш на уровне репозитория

Простая схема (ASCII):

[Client] -> [RecommendationController] -> [RecommendationService]
                                  |-> [Rule1, Rule2, Rule3] (components)
                                  |-> [BankRepository (JdbcTemplate) -> H2 DB]
                                  |-> [DynamicRuleRepository -> Postgres (rules)]
                                  |-> [Caffeine Cache]
