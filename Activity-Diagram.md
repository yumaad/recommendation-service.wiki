# Activity Diagram — Recommendation Flow

```mermaid
flowchart TD
    A[Пользователь / Telegram Bot] --> B[RecController]
    B --> C[RecommendationService]

    C --> D{Проверка правил}
    D -->|Статические правила| E[BankRepository H2 + JdbcTemplate]
    D -->|Динамические правила| F[DynamicRuleEvaluator]

    F --> G[DynamicRuleRepository Postgres]
    G --> H[Результат проверки правил]

    E --> H
    H --> I{Рекомендации найдены?}

    I -->|Да| J[Формируем RecommendationDto]
    J --> K[RuleStatsService + RuleStatsRepository]
    K --> L[Возврат рекомендаций пользователю]

    I -->|Нет| L
