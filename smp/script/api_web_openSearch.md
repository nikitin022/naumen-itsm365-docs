# api.web Ссылка на вкладку с результатами расширенного поиска в веб-интерфейсе

- **api.web.openSearch(classFqn, values)**

  **api.web.openSearch(classFqn, values, accessKey)**

  **api.web.openSearch(classFqn, values, mode, accessKey)**

  **api.web.openSearch(classFqn, values, username)**

  **api.web.openSearch(classFqn, values, mode, username)**

  Генерация ссылки на вкладку с результатами расширенного поиска в интерфейсе оператора с возможностью указания логина или ключа доступа.

  Параметры метода:

  - classFqn — идентификатор метакласса. Object или строковое представление идентификатора метакласса;
  - values — набор атрибутов для поиска. [КодАтрибута:Значение]. Map<String,Object>;
  - accessKey — ключ доступ. IAccessKeyWrapper;
  - mode — тип поиска: "active" (не архивные), "removed" (архивные), "all" (все). String;
  - username — логин пользователя. String.

  Возвращает ссылку на вкладку с результатами расширенного поиска в интерфейсе оператора.

  Если в параметре values указан хотя бы один атрибут, для которого не настроен ни быстрый, ни расширенный поиск, то метод возвращает ошибку: "Для атрибута %код атрибута%" не настроен поиск. Обратитесь к администратору системы.

---

© NAUMEN. Все права защищены.
<!-- source: https://itsm365.com/smp/Content/script/api_web_openSearch.htm -->
<!-- last-modified: Fri, 18 Sep 2026 13:25:42 GMT -->
