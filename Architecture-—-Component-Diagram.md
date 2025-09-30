# Component Diagram — Architecture Overview

Диаграмма компонентов приложения:  

```mermaid
graph LR
    TelegramBot["Telegram Bot"] -->|calls| RecController
    RecController --> RecommendationService
    RecommendationService --> StaticRules["Static RuleSets"]
    RecommendationService --> DynamicRuleEvaluator
    RecommendationService --> RuleStatsService
    RecommendationService --> BankRepository["BankRepository / JdbcTemplate"]

    DynamicRuleEvaluator --> DynamicRuleRepo["Postgres: DynamicRuleRepository"]
    RuleStatsService --> RuleStatsRepo["Postgres: RuleStatsRepository"]

    BankRepository -->|JDBC| H2["H2 (read-only DB)"]
    BankRepository -->|cache| Caffeine["Caffeine Cache"]

    DynamicRuleRepo -->|JPA| PostgreSQL
    RuleStatsRepo --> PostgreSQL
    Liquibase --> PostgreSQL
