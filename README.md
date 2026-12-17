# QA-портфолио — Элиза Халиуллина

Начинающий QA-инженер (ручное тестирование: Web, API, Mobile). Тестирую по требованиям, оформляю баг-репорты с доказательствами из API, логов и базы данных.

**Связаться:** Telegram [@eliza36k](https://t.me/eliza36k)

## Проекты

| Проект | Что делала | Инструменты |
|---|---|---|
| [BugShop — API интернет-магазина](bugshop-api/) | Тестирование REST API и UI по спецификации с пронумерованными требованиями, чек-листы в [Miro](https://miro.com/app/board/uXjVEKOHkKM=/?share_link_id=799344906925), коллекция Postman с автотестами, баг-репорты с логами. Учебный стенд, подготовленный с помощью ИИ и запущенный локально через Docker Compose: REST API, PostgreSQL, Kafka, Kibana, GlitchTip. | Postman, Swagger, DBeaver (PostgreSQL), Kibana, GlitchTip, Chrome DevTools, Miro |
| [Realbugz — веб-форма, статья, интернет-магазин](realbugz/) | Чек-листы по требованиям (таблица и [Miro](https://miro.com/app/board/uXjVERqt_-A=/?share_link_id=184405397288): смоук-тест, регистрация и вход в магазине), баг-репорты по валидации полей, загрузке файлов и вёрстке | Chrome DevTools, кроссбраузерная проверка (Chrome, Edge, Firefox), Miro |
| [My Demo App — Android-приложение](mobile-my-demo-app/) | Чек-листы в [Miro](https://miro.com/app/board/uXjVESovOIQ=/?share_link_id=394387171412), исследовательское тестирование на эмуляторе, баги навигации, жизненного цикла и адаптивности, разбор падений по logcat | Android Studio, ADB, logcat, Database Inspector, Jira, Miro |

## Избранные баг-репорты

Всего оформлено 57 баг-репортов, здесь — лучшие из каждого проекта.

| Баг-репорт | Тип | Что показывает |
|---|---|---|
| [BR1GEN-3 — 500 при имени длиннее 100 символов](bugshop-api/bug-reports/BR1GEN-3.md) | API | Обход клиентской валидации, curl, лог Kibana по request_id |
| [CAT-2 — 500 при поиске по символу %](bugshop-api/bug-reports/CAT-2.md) | API | Спецсимволы во входных данных, связка ответа API и лога |
| [CAT-3 — страницы каталога пересекаются](bugshop-api/bug-reports/CAT-3.md) | API | Логика пагинации |
| [LOG-3 — админ-панель после подмены role в Local Storage](bugshop-api/bug-reports/LOG-3.md) | Безопасность / UI | Проверка, где проходит граница защиты: интерфейс или API |
| [Bug 20 — дата рождения не проверяет возраст](realbugz/bug-reports/Bug-20.md) | Web | Граничные значения |
| [Bug 26 — загрузка файлов недопустимых форматов](realbugz/bug-reports/Bug-26.md) | Web | Исследование причины через атрибут `accept` |
| [Bug 4 — вёрстка статьи на смартфонах](realbugz/bug-reports/Article-mobile-layout.md) | Web / адаптивность | DevTools Device Mode |
| [KAN-31 — падение приложения при нажатии на товар](mobile-my-demo-app/bug-reports/KAN-31.md) | Mobile | Stack trace из logcat |
| [KAN-36 — потеря рисунка и дубли экранов в Back Stack](mobile-my-demo-app/bug-reports/KAN-36.md) | Mobile | Навигация и жизненный цикл экранов |
| [KAN-35 — интерфейс не адаптируется к размеру шрифта и split-screen](mobile-my-demo-app/bug-reports/KAN-35.md) | Mobile | Системные настройки Android |
