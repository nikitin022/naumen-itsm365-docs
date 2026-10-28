# Добавление атрибута класса и типа объектов

Описание настройки

В любом классе и типе объектов предоставляется возможность добавить новый атрибут.

Атрибут, добавленный в классе/типе объектов, наследуется и отображается в списке атрибутов всех вложенных типов.

Нежелательно создавать атрибуты разных типов с одинаковым кодом для разных типов объектов, так как поведение таких атрибутов на форме смены типа может быть непредсказуемым.

Добавление атрибута в классе или типе объектов приводит к повышенной нагрузке системы и занимает продолжительное время. Добавление атрибута рекомендуется выполнять во время минимальной нагрузки на систему или во время [технологических блокировок](../admin_sd/Entry_blocking_technicalwork.md).

На стороне SMP нет ограничения на максимальное количество атрибутов в классе или типе объектов. Данное ограничение обусловлено используемой СУБД.

В служебных классах "Запись журнала действия технолога", "Запись журнала обработки почты", "История изменения ответственного и статуса", "Письмо", "Событие", "Технолог", "Уведомление в интерфейсе", "Уведомление в мобильном приложении" создание пользовательских атрибутов не поддерживаются и их корректная работа не гарантируется. По этой причине добавлять пользовательские атрибуты в служебных классах не рекомендуется.

Место настройки в интерфейсе

Раздел меню "Класс объектов" → настройка класса/типа объектов → вкладка "Атрибуты".

- [Список атрибутов класса или типа объектов](Attr_list.md)

Выполнение настройки

На вкладке "Атрибуты" нажмите **Добавить**, заполните поля на форме добавления атрибута и нажмите **Сохранить**.

https://itsm365.com/smp/Content/Resources/Images/attr/atr_class_add_416.pnghttps://itsm365.com/smp/Content/Resources/Images/attr/atr_class_add__1_416.png

При пролистывании списка строка с заголовками фиксируется вверху списка, **Добавить** отображается в правом нижнем углу окна со списком.

Набор полей на форме добавления атрибута зависит от типа атрибута. Описание параметров для отдельных типов атрибутов смотри в разделе [Типы атрибутов и их параметры](Attr_tip_param.md).

Особенности:

- **Код**

  Нежелательно создавать атрибуты разных типов с одинаковым кодом для разных типов объектов, так как поведение таких атрибутов на форме смены типа может быть непредсказуемым.

  Недопустимые значения параметра "Код": user, parent, state, responsible, responsibleTeam, responsibleEmployee, stateStartTime, massProblem.
- **Описание**

  Для ввода описания используется поле ввода "Текст в формате RTF". Подробное описание возможностей смотри в разделе [Поле ввода текста в формате RTF](../interface/input_field_RTF.md).

  В описании атрибута в режиме HTML-разметки нельзя указывать CSS-стили вне тегов.

  Пример корректного html кода элемента <font size="2"><span style="color: rgb(184, 49, 47); font-family: Roboto, Arial, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; float: none; display: inline !important;"><strong style="font-weight: 700;" fr-original-style="font-weight: 700;"><strong style="font-weight: 700; color: rgb(226, 80, 65); font-family: Arial; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;" fr-original-style="font-weight: 700; color: rgb(226, 80, 65); font-family: Arial; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Описание название"</strong></strong></span></font>

Результат настройки

Новый атрибут отобразится на вкладке "Атрибуты" → блок "Атрибута класса" / "Атрибуты типа".

Последующие настройки

- [Группы атрибутов](attribute_group_setting.md)

  Добавление атрибута в группу атрибутов. Для отображения атрибута на карточке объекта или форме, его необходимо добавить в группу атрибутов.
- [Настройка атрибутов класса и типа объектов](Attr_setting.md)

  Редактирование параметров атрибута, восстановление наследования настроек атрибутов и удаление пользовательского атрибута.

---

© NAUMEN. Все права защищены.
<!-- source: https://itsm365.com/smp/Content/Attr/Attr_add.htm -->
<!-- last-modified: Fri, 18 Sep 2026 13:25:33 GMT -->
