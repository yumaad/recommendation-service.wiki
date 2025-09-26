## Требования
- Java 17+
- Maven 3.8+
- Docker (опционально, для PostgreSQL)
- IntelliJ IDEA или другой IDE

## Шаги запуска

1. Клонировать проект:
```bash
git clone https://github.com/yumaad/recommendation-service.git
cd recommendation-service
```

2. Собрать проект:
```bash
./mvnw clean package
```

3. Запустить сервис:
```bash
./mvnw spring-boot:run
```

4. Доступные порты и консоли:
- REST API: `http://localhost:8080`
- H2 Console: `http://localhost:8080/h2-console` (user: sa, password: empty)

5. Настройка Telegram-бота:
В `src/main/resources/application.properties` указать параметры:
```properties
telegram.bot.username=YourBotName
telegram.bot.token=YourBotToken
```

6. Запуск PostgreSQL для правил (если требуется):
```bash
docker run --name pg-rules -e POSTGRES_PASSWORD=postgres -e POSTGRES_USER=postgres -e POSTGRES_DB=recommendation_rules -p 5432:5432 -d postgres:15
```

7. Проверка эндпоинтов:
```bash
curl http://localhost:8080/management/info
curl http://localhost:8080/rule/stats
```