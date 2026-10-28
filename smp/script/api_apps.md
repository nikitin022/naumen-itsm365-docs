# api.apps Работа с контентом типа "Встроенное приложение"

- **api.apps.listContents(applicationCode)**

  Получение списка контентов, на которые выведено встроенное приложение.

  Параметр метода:

  - applicationCode — код встроенного приложения.

  Возвращает список контентов.
- **api.apps.contentParameters(fqn, formType, contentUuid)**

  Получение параметров контента встроенного приложения.

  Параметры метода:

  - fqn — метакласс или тип для поиска контента. String
  - formType — тип формы на которую выведен контент. String:

    - _window_ — для карточки объекта;
    - newEntryForm — для формы добавления;
    - editForm — для формы редактирования);
  - contentUuid — идентификатор контента. String.

  Возвращает параметры контента.

---

© NAUMEN. Все права защищены.
<!-- source: https://itsm365.com/smp/Content/script/api_apps.htm -->
<!-- last-modified: Fri, 18 Sep 2026 13:25:42 GMT -->
