# KAN-31. [Android] Клик по 2-му, 7-му и последующим товарам работает как кнопка «Назад» и приводит к падению приложения

| Поле | Значение |
|---|---|
| Тип | Баг |
| Серьёзность | Blocker |
| Приоритет | Highest |
| Окружение | Android Emulator (Pixel 10, API 37.0, x86_64), приложение My Demo App v2.3.0 |
| Связанные задачи | KAN-25 — тот же `java.lang.NullPointerException` в `ProductCatalogFragment` (строка 156) при нажатии на карточку товара; вероятно, общая причина |

**Примечание.** Поведение зависит именно от позиции товара в списке: при смене сортировки сбой сохраняется не за конкретным товаром, а за позицией.

## Предусловия

Приложение My Demo App установлено и запущено на экране каталога товаров.

## Шаги воспроизведения

1. Перейти в другой пункт бокового меню
2. Вернуться в каталог
3. Нажать на 2-й товар или любой товар начиная с 7-го
4. Вернуться в каталог и повторить шаг 3
5. Повторить шаг 4

## Фактический результат

При первом и втором нажатии на 2-ю или 7-ю (и последующие) карточку товара вместо открытия страницы товара происходит возврат на предыдущий экран из истории навигации, как при нажатии системной кнопки «Назад». На третий раз приложение аварийно завершает работу.

## Ожидаемый результат

При нажатии на любую карточку товара открывается экран с описанием товара.

## Логи (logcat)

```text
FATAL EXCEPTION: main
Process: com.saucelabs.mydemoapp.android, PID: 15007
java.lang.NullPointerException: Attempt to invoke virtual method 'int java.lang.Integer.intValue()' on a null object reference
	at com.saucelabs.mydemoapp.android.view.fragments.ProductCatalogFragment.lambda$setAdapter$0$com-saucelabs-mydemoapp-android-view-fragments-ProductCatalogFragment(ProductCatalogFragment.java:162)
	at com.saucelabs.mydemoapp.android.view.fragments.ProductCatalogFragment$$ExternalSyntheticLambda1.OnClick(D8$$SyntheticClass:0)
	at com.saucelabs.mydemoapp.android.view.adapters.ProductsAdapter$1.onClick(ProductsAdapter.java:57)
	at android.view.View.performClick(View.java:8241)
	at android.view.View.performClickInternal(View.java:8218)
	at android.view.View.-$$Nest$mperformClickInternal(View.java:0)
	at android.view.View$PerformClick.run(View.java:32182)
	at android.os.Handler.handleCallback(Handler.java:1095)
	at android.os.Handler.dispatchMessageImpl(Handler.java:135)
	at android.os.Handler.dispatchMessage(Handler.java:125)
	at android.os.Looper.loopOnce(Looper.java:296)
	at android.os.Looper.loop(Looper.java:397)
	at android.app.ActivityThread.main(ActivityThread.java:9523)
	at java.lang.reflect.Method.invoke(Native Method)
	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:575)
	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:939)
```

**Разбор:** падение происходит в обработчике нажатия на карточку (`ProductsAdapter.onClick` → `ProductCatalogFragment`, строка 162): код получает `null` вместо числа (`Integer.intValue()` на `null`) — вероятно, идентификатор или позиция товара не определены.

## Вложения

Запись экрана с воспроизведением — в задаче Jira (`Screen_recording_20261215_022436.webm`), предоставлю по запросу.
