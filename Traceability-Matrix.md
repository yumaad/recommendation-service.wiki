# Traceability Matrix

| Требование (описание) | Issue | Реализация (файл/компонент) |
|---|---:|---|
| Настройка проекта и базовая архитектура | #4  | `RecommendationServiceApplication`, `application.properties` |
| Реализация фиксированных правил (Invest500, TopSaving, SimpleCredit) | #5 | `rules/*.java`, `BankRepository` (JdbcTemplate) |
| REST API GET /recommendation/{user_id} | #6 | `controller/RecommendationController` |
| Unit-тесты (MockMvc / Mockito) | #7 | `src/test/.../RecommendationControllerTest` |
| Документация и орг. артефакты (README, Wiki, Project Board) | #8 | `README.md`, Wiki pages, Project Board |
