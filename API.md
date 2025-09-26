## GET /recommendation/{user_id}
**Описание:** получить рекомендации для пользователя.

**Response 200**
```json
{
  "user_id": "<user_id>",
  "recommendations": [
    {
      "name": "<имя продукта>",
      "id": "<id продукта>",
      "text": "<описание продукта>"
    }
  ]
}
```

Если рекомендаций нет:
```json
{
  "user_id": "<user_id>",
  "recommendations": []
}
```
---

## POST /rule
**Описание:** добавить динамическое правило.

**Request**
```json
{
  "product_name": "Simple Credit",
  "product_id": "ab138afb-f3ba-4a93-b74f-0fcee86d447f",
  "product_text": "Описание продукта",
  "rule": [
    { "field": "product_type", "condition": "=", "value": "CREDIT" },
    { "field": "amount", "condition": ">", "value": "100000" }
  ]
}
```

**Response 200**
```json
{
  "id": 1,
  "product_name": "Simple Credit",
  "product_id": "ab138afb-f3ba-4a93-b74f-0fcee86d447f",
  "product_text": "Описание продукта",
  "rule": [...]
}
```
---

## GET /rule
**Описание:** получить список всех динамических правил.

**Response 200**
```json
[
  {
    "id": 1,
    "product_name": "Simple Credit",
    "product_id": "ab138afb-f3ba-4a93-b74f-0fcee86d447f",
    "rule": [...]
  }
]
```
---

## DELETE /rule/{product_id}
**Описание:** удалить правило по `product_id`.

**Response**
- 204 No Content — успешно удалено
- 404 Not Found — если правило не найдено

---

## GET /rule/stats
**Описание:** получить статистику срабатывания правил.

**Response 200**
```json
{
  "stats": [
    { "rule_id": "147f6a0f-3b91-413b-ab99-87f081d60d5a", "count": 5 },
    { "rule_id": "59efc529-2fff-41af-baff-90ccd7402925", "count": 0 }
  ]
}
```

---

## POST /management/clear-caches
**Описание:** очистить все кеши.

**Response**
- 200 OK — кеши очищены

---

## GET /management/info
**Описание:** информация о сервисе.

**Response 200**
```json
{
  "name": "recommendation-service",
  "version": "1.0.0"
}
```

---

## Telegram Bot
**Команда:**
```
/recommend username
```

**Ответ (пример):**
```
Здравствуйте Иван Иванов!

Новые продукты для вас:
1. Invest 500 — Откройте свой путь к успеху с ИИС.
2. Top Saving — Начните использовать «Копилку» уже сегодня.
```

Если пользователь не найден:
```
Пользователь не найден
```