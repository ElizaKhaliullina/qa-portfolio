# CAT-2. [API] GET /api/products?search=% отвечает 500

| Поле | Значение |
|---|---|
| Требование | CAT-2 — поиск работает с любыми символами, включая кавычки, апострофы и `%`; GEN-3 — сервер никогда не отвечает 500 на некорректные входные данные |
| Серьёзность | Critical — нарушено GEN-3 |
| Окружение | BugShop v1.4.2, localhost (Docker) |

## Шаги воспроизведения

1. Отправить запрос `GET /api/products?search=%`

## Фактический результат

`500 Internal Server Error`, тело ответа: `{"detail": "Внутренняя ошибка сервера"}`

## Ожидаемый результат

`200 OK`: список товаров, в названии или описании которых есть символ `%`, или пустой список, если таких товаров нет.

## Доказательства

```bash
curl --location 'localhost:8080/api/products?search=%&category=&page=1&size=10&sort=id' \
--header 'Accept: application/json'
```

- **Kibana:** запись `GET /api/products → 500`, уровень ERROR, `request_id = 735c0cea9f4246af` — тот же, что в ответе API на скриншоте ([выгрузка лога](logs/CAT-2-kibana.json))
- **GlitchTip:** событие с исключением на локальном стенде (issue #6)

![Postman: поиск по % возвращает 500](images/CAT-2-1.png)

*Postman: `search=%` → 500, request_id 735c0cea9f4246af*
