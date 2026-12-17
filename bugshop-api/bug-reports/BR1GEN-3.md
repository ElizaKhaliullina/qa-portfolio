# BR1GEN-3. [API] POST /api/auth/register отвечает 500 при имени длиннее 100 символов

| Поле | Значение |
|---|---|
| Требование | REG-3, GEN-3, GEN-2 |
| Серьёзность | Critical — нарушено GEN-3: сервер никогда не должен отвечать 500 на некорректные входные данные |
| Окружение | BugShop v1.4.2, localhost (Docker) |

**Примечание.** В интерфейсе поле «Имя» не даёт ввести больше 100 символов (`maxlength="100"`), но это не решает проблему: ограничение обходится в DevTools, а API длину имени не проверяет и отвечает 500.

## Шаги воспроизведения

**Через API (Postman / curl):**

1. Ввести email `example-2@mail.ru`
2. Ввести пароль от 8 до 64 символов
3. Ввести в поле `name` более 100 символов (например, 101 символ)
4. Отправить запрос `POST /api/auth/register`

**Альтернативный способ через UI:**

1. Открыть страницу регистрации BugShop
2. Открыть DevTools (F12)
3. Найти `<input>` поля «Имя» и удалить атрибут `maxlength="100"`
4. Ввести в поле «Имя» более 100 символов (например, 101 символ)
5. Заполнить остальные поля валидными данными
6. Нажать «Зарегистрироваться»

## Фактический результат

`500 Internal Server Error`, тело ответа: `{"detail": "Внутренняя ошибка сервера"}`

## Ожидаемый результат

`422 Unprocessable Entity`, в теле `{"detail": "..."}` с понятным текстом ошибки валидации имени: допустимая длина от 1 до 100 символов (REG-3). По GEN-2 код 422 означает ошибку валидации входных данных.

## Доказательства

```bash
curl --location 'localhost:8080/api/auth/register' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--data-raw '{
  "email": "example10@mail.ru",
  "password": "123123123",
  "name": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx1x"
}'
```

- **Kibana:** запись `POST /api/auth/register → 500`, уровень ERROR, `request_id = 1c795fccbebe4adb` — тот же, что в ответе API на скриншоте ниже ([выгрузка лога](logs/BR1GEN-3-kibana.json))
- **GlitchTip:** событие с исключением на локальном стенде (issue #3)

![Запрос в Postman: 500 Internal Server Error](images/BR1GEN-3-1.jpeg)

*Postman: имя длиннее 100 символов → 500, request_id 1c795fccbebe4adb*

![Регистрация через UI после удаления maxlength](images/BR1GEN-3-2.png)

*UI: после удаления maxlength форма отправляет длинное имя, сервер отвечает 500*
