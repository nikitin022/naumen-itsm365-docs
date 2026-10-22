# Методы API. SMP

В дистрибутиве SMP содержатся внешние open source библиотеки. На стороне SMP нет поддержки методов из этих библиотек. Для корректной работы скриптов необходимо использовать методы API.

В описании методов может указываться отметка "устаревший", использовать данный метод не рекомендуется, а следует использовать аналогичный метод с отметкой "рекомендуемый".

- [Введение в использование скриптов](api_scripts.md) [Бизнес-объекты в скриптах](api_subject.md) [Работа со значениями атрибутов](api_attr.md) [Настройка оповещений и уведомлений](api_not.md) [Принудительное сжатие больших изображений в тексте RTF](api_rtf.md) [Вывод пользовательских сообщений об ошибке](api_error.md) [Скрипты на пользовательские события (кнопка-скрипт)](api_scr_user.md) [Аннотация @InjectApi](api_InjectApi.md)

- [api.actionContext Получение контекста выполняемого действия](api_action.md)
- [api.advimport Работа с импортом](api_import.md)
- [api.apps Работа с контентом типа "Встроенное приложение"](api_apps.md)
- [api.attrs Работа с атрибутами](api_attrs.md)
- [api.auth Работа с ключами авторизации](api_auth.md)
- [api.barcode Формирование штрих-кодов](api_barcode.md)
- [api.cache Работа с кешем](api_cache.md)
- [api.calendarEvent Работа с событиями календаря в формате ICS](api_calendarEvent.md)
- [api.collections Работа с коллекциями](api_collections.md)
- [api.commentSettings Управление настройками комментариев](api_commentSettings.md)
- [api.date Работа с датами](api_date.md)
- [api.db Запросы к базе данных](api_db.md) [api.db.query. HQL-запросы](api_db_query.md) [api.db Определение режима работы базы данных](api_db_isReadOnly.md)
- [api.employee](api_employee.md)
- [api.encryption Шифрование и дешифрование](api_encryption.md)
- [api.fileStorage Работа с файловыми хранилищами](api_fileStorage.md)
- [api.filters Работа со скриптами фильтрации](api_filters.md)
- [api.fts Полнотекстовый поиск](api_search.md)
- [api.http Формирование запросов к JSON сервисам](api_http.md)
- [api.keyValue Работа с хранилищем пар "ключ-значение"](api_key.md)
- [api.keystore Работа с сертификатами](api_keystore.md)
- [api.ldap Работа с LDAP](api_ldap.md)
- [api.libraries Работа с библиотеками](api_libraries.md)
- [api.locale Работа с текущей локализацией](api_locale.md)
- [api.location Запрос геопозиции](api_location.md)
- [api.logging Настройка логирования](api_log.md)
- [api.mail. Почта](api_mail_toc.md) [api.mail Обработка почты](api_mail.md) [api.mail Отправка сообщений](api_mailsender.md)
- [api.metainfo Работа с метаинформацией](api_meta.md)
- [api.mq Отправка сообщения в пользовательскую очередь](api_mq.md)
- [api.naming Правила нумерации объектов](api_naming.md)
- [api.navigation Работа с навигационным меню](api_navigation.md)
- [api.notification Отправка уведомления](api_notification.md)
- [api.ou Работа с оргструктурой](api_org.md)
- [api.rest Формирование ссылок для выполнения действий без перехода в интерфейс системы](api_rest.md)
- [api.scheduler Работа с планировщиком](api_scheduler.md)
- [api.search Переиндексация](api_searchS.md)
- [api.security Работа с правами](api_security.md)
- [api.serviceTime Работа с классами обслуживания](api_serviceTime.md)
- [api.silentMode Работа с Silent Mode](api_silentMode.md)
- [api.sms Отправка SMS](api_sms.md)
- [api.soap Формирование запросов к SOAP-сервисам](api_SOAP.md)
- [api.string Утилитарные методы для работы со строками](api_string.md)
- [api.structure. Работа со структурами](api_structure.md)
- [api.systemUtils. Быстрое редактирование объектов](api_systemUtils.md)
- [api.timing Работа с временными характеристиками и счетчиками времени](api_timing.md)
- [api.tx Работа с транзакциями](api_tx.md)
- [api.utils](api_utiis.md) [api.utils Поиск объектов](api_searchU.md) [api.utils Работа с объектами](api_obj.md) [api.utils Работа с родительскими и дочерними объектами](api_Child_Parent.md) [api.utils Работа с атрибутами объекта](api_obj_attr.md) [api.utils Работа с комментариями](api_comments.md) https://itsm365.com/smp/Content/script/api_files.htm[api.utils Работа с файлами](api_files.md) [api.utils Работа с шаблонами Groovy](api_Groovy.md) [api.utils Редактирование таблицы соответствий](api_tableS.md) [api.utils Форматирование данных](api_formatters.md) [api.utils Прочее](api_ip_current_user.md)
- [api.web Формирование ссылок, ведущих в заданное место в интерфейсе](api_web.md) [api.web Ссылка на карточку или вкладку карточки в веб-интерфейсе](api_web_card.md) [api.web Ссылка на форму в веб-интерфейсе](api_web_form.md) [api.web Ссылка на список на карточке объекта в веб-интерфейсе](api_web_list.md) [api.web Ссылка на иерархическое дерево в веб-интерфейсе](api_web_hierarchy.md) [api.web Ссылка на вкладку с результатами расширенного поиска в веб-интерфейсе](api_web_openSearch.md) [api.web Формирование ссылок, ведущих в мобильное приложение](api_web_mk.md)
- [api.websocket Работа с Websocket-каналом](api_websocket.md)
- [api.wf Получение статуса и списка переходов](api_wf.md)
- [api.reports | api.parameters. Работа с отчетами и печатными формами](api_reports.md)
- [api.cti Интеграция с IP-телефонией](api_cti.md)

---

© NAUMEN. Все права защищены.
<!-- source: https://itsm365.com/smp/Content/script/api1.htm -->
<!-- last-modified: Fri, 18 Sep 2026 13:25:41 GMT -->
