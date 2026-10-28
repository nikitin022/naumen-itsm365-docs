# Методы JS API

*Раздел предназначен для разработчиков встроенных приложений*.

Методы JS API используется клиентскими [встроенными приложениями](applications.md) для взаимодействия с платформой SMP.

Часть методов доступна для использования в мобильном приложении. В описании таких методов указана соответствующая отметка "Доступен в мобильном приложении".

- Основные методы
- jsApi.commands — команды
- jsApi.requests — запросы
- jsApi.urls — получение URL
- jsApi.configuration — конфигурирование встроенного приложения
- jsApi.ws — работа с WebSocket-каналом
- jsApi.events — подписка на различные события
- jsApi.forms — взаимодействие с формой
- jsApi.eventActions — работа с действиями по событию
- jsApi.contents — работа с контентом "Встроенное приложение"
- jsApi.modals — работа с модальными окнами
- jsApi.page — получение данных о страницах браузера
- Методы определения контекста запуска встроенного приложения
- Устаревшие методы

##### Основные методы

Содержание раздела

- jsApi.findContentCode
- jsApi.findApplicationCode
- jsApi.extractSubjectUuid
- jsApi.registerAttributeToModification
- jsApi.isAddForm
- jsApi.isEditForm
- jsApi.isOnObjectCard
- jsApi.getCurrentUser
- jsApi.getCurrentLocale
- jsApi.getAppBaseUrl
- jsApi.getAppRestBaseUrl
- jsApi.getViewMode
- jsApi.restCall
- jsApi.restCallAsJson
- jsApi.restCallModule

jsApi.findContentCode

| Описание: Метод позволяет найти код контента, в котором выведено текущее приложение. Поиск осуществляется в DOM дереве. Доступен в мобильном приложении |
| --- |
| Сигнатура метода: function findContentCode() : string |
| Исключения: - Error — приложение открыто не внутри iframe;<br>- Error — приложение открыто внутри iframe, но код контента не был найден |
| Мобильное приложение: Особенность работы метода при вызове встроенного приложения из навигационного меню: возвращает значение параметра "Код контента со встроенным приложением" |
| Пример использования: Copy `const contentCode = jsApi.findContentCode();` |

jsApi.findApplicationCode

| Описание: Метод позволяет найти код текущего встроенного приложения |
| --- |
| Сигнатура метода: function findApplicationCode() : string |
| Исключения: - Error — приложение открыто не внутри iframe |
| Пример использования: Copy `const applicationCode = jsApi.findApplicationCode();` |

jsApi.extractSubjectUuid

| Описание: Метод возвращает UUID объекта, карточка которого открыта в данный момент. Если приложение выведено на форме (там, где текущего объекта нет), то возвращается null. Доступен в мобильном приложении |
| --- |
| Сигнатура метода: function extractSubjectUuid() : string \| null |
| Мобильное приложение: Особенность работы метода при вызове встроенного приложения из навигационного меню: возвращает true |
| Пример использования: Copy `const subjectUuid = jsApi.extractSubjectUuid();` |

jsApi.registerAttributeToModification

| Описание: Метод уведомляет SMP о том, что атрибут редактируется встроенным приложением. Если приложение выведено на формах добавления /редактирования, то значение данного атрибута будет установлено в результат функции resultCallback |
| --- |
| Сигнатура метода: function registerAttributeToModification(attributeCode : string, resultCallback : Function) : Void |
| Описание аргументов: - attributeCode — код атрибута, значение которого редактируется встроенным приложением;<br>- resultCallback — функция, которая вызывается во время сохранения формы. Результат выполнения функции принимается за значение атрибута |
| Исключения: - TypeError — attributeCode не является строкой;<br>- TypeError — resultCallback не является функцией |
| Пример использования: Copy `const getTheme = () => document.getElementById('theme-input').value; const getUserMeta = () => JSON.stringify({role: 'user', email: 'user@example.ru'}); if (jsApi.isAddForm() \|\| jsApi.isEditForm()) { jsApi.registerAttributeToModification('shortDescr', getTheme); jsApi.registerAttributeToModification('eaUMeta', getUserMeta); }` |

jsApi.isAddForm

| Описание: Метод определяет, находится ли встроенное приложение на форме добавления(полноэкранной форме добавления и форме быстрого добавления) |
| --- |
| Сигнатура метода: function isAddForm() : Boolean |
| Пример использования: Copy `const isAddForm = jsApi.isAddForm();` |

jsApi.isEditForm

| Описание: Метод определяет, находится ли встроенное приложение на полноэкранной форме редактирования, форме быстрого редактирования, форме смены типа, форме смены статуса, форме смены ответственного, форме смены привязки, форме добавления и редактирования комментария/ файла |
| --- |
| Сигнатура метода: function isEditForm() : Boolean |
| Пример использования: Copy `const isEditForm = jsApi.isEditForm();` |

jsApi.isOnObjectCard

| Описание: Метод определяет, находится ли встроенное приложение на карточке объекта. Доступен в мобильном приложении |
| --- |
| Сигнатура метода: function isOnObjectCard() : Boolean |
| Мобильное приложение: Особенность работы метода при вызове встроенного приложения из навигационного меню: возвращает true |
| Пример использования: Copy `const isOnObjectCard = jsApi.isOnObjectCard();` |

jsApi.getCurrentUser

| Описание: Метод для получения объекта, соответствующего текущему пользователю. Доступен в мобильном приложении |
| --- |
| Сигнатура метода: function getCurrentUser() |
| Структура возвращаемого значения: { uuid: string // UUID пользователя } |
| Пример использования: Copy `const currentUser = jsApi.getCurrentUser();` |

jsApi.getCurrentLocale

| Описание: Метод для получения текущей локали. Доступен в мобильном приложении |
| --- |
| Сигнатура метода: function getCurrentLocale() |
| Метод возвращает: Код текущей локали, используемой в интерфейсе (строку). Если у пользователя выбрана клиентская локаль, то возвращается код локали, указанной в параметре "Язык интерфейса" на странице "Интерфейс и навигация" |
| Пример использования: Copy `const currentLocale = jsApi.getCurrentLocale();` |

jsApi.getAppBaseUrl

| Описание: Метод возвращает значение, заданное в параметре baseurl в [dbaccess.properties](../admin_instal/config_faile_dbaccess_properties.md) |
| --- |
| Сигнатура метода: function getAppBaseUrl() : string |
| Пример использования: Copy `const appBaseUrl = jsApi.getAppBaseUrl();` |

jsApi.getAppRestBaseUrl

| Описание: Метод возвращает URL до REST-сервисов |
| --- |
| Сигнатура метода: function getAppRestBaseUrl() : string |
| Пример использования: Copy `const restUrl = jsApi.getAppRestBaseUrl();` |

jsApi.getViewMode

| Описание: Метод возвращает режим отображения встроенного приложения: развернуто на весь экран (fullScreen) или нормальный режим (normal) |
| --- |
| Сигнатура метода: function getViewMode() : string |
| Пример использования: Copy `const viewMode = jsApi.getViewMode();` |

jsApi.restCall

| Описание: Метод выполняет REST-запрос на сервер SMP. Доступен в мобильном приложении |
| --- |
| Сигнатура метода: function restCall(restOfTheUrl : string, options : Object) : Promise<string, Object> |
| Описание аргументов: - restOfTheUrl — весь URL, начиная с имени REST-метода. Пример: 'exec/?func=modules.moduleName.functionName&params='<br>- options — опции для конфигурации запроса{ method: string, headers: {[key: string]: string}, body: string \| {[key: string]: string} responseType: string } где:<br> - method — метод для обращения к URL;<br> - headers — имена свойств == имена заголовков, значения свойств == значения заголовков;<br> - body — строка, которая будет записана в тело запроса или объект, который будет превращен в строку в виде property1=value1&property2=value2;<br> - responseType — тип ответа сервера:<br> - "text" — результат в виде текста;<br> - "json" — результат в виде JSON;<br> - "blob" — результат в виде Blob;<br> - "arraybuffer" — результат в виде буфера данных (ArrayBuffer) |
| Структура возвращаемого значения: Если запрос завершен успешно и код ответа находится в диапазоне [200;300), то Promise содержит ответ сервера в виде строки. Если произошла ошибка, то Promise отклоняется и в ответе приходит объект в формате: { status: Number, // код ответа statusText: string, // расшифровка кода ответа responseText: string // ответ сервера } |
| Пример GET-запроса: Copy `const subjectUuid = jsApi.extractSubjectUuid(); const contentCode = jsApi.findContentCode(); const url = `exec/?func=modules.testModule.testMethod&params='${subjectUuid}', '${contentCode}'`; jsApi.restCall(url, {}) .then(stringifiedResponse => { const response = JSON.parse(stringifiedResponse); console.log(response); return void 0; }).catch(error => { console.error(error); });` |
| Пример POST-запроса: Copy `const subjectUuid = jsApi.extractSubjectUuid(); const contentCode = jsApi.findContentCode(); const url = `exec-post/?func=modules.testModule.testMethod&params=requestContent`; const options = { body: JSON.stringify({ contentCode, subjectUuid }), method: 'POST' }; jsApi.restCall(url, options) .then(stringifiedResponse => { const response = JSON.parse(stringifiedResponse); console.log(response); return void 0; }).catch(error => { console.error(error); });` |

jsApi.restCallAsJson

| Описание: Метод выполняет REST-запрос на сервер SMP. Доступен в мобильном приложении |
| --- |
| Сигнатура метода: function restCallAsJson(restOfTheUrl : string, options : Object) : Promise<Object, Object> |
| Описание аргументов: - restOfTheUrl — весь URL, начиная с имени REST-метода Пример: 'exec/?func=modules.moduleName.functionName&params='<br>- options — опции для конфигурации запроса{ method: string, headers: {[key: string]: string}, body: string \| {[key: string]: string} responseType: string } где:<br> - method — метод для обращения к URL;<br> - headers — имена свойств == имена заголовков, значения свойств == значения заголовков;<br> - body — строка, которая будет записана в тело запроса или объект, который будет превращен в строку в виде property1=value1&property2=value2;<br> - responseType — тип ответа сервера:<br> - "text" — результат в виде текста;<br> - "json" — результат в виде JSON;<br> - "blob" — результат в виде Blob;<br> - "arraybuffer" — результат в виде буфера данных (ArrayBuffer) |
| Структура возвращаемого значения: Если запрос завершен успешно и код ответа находится в диапазоне [200;300), то Promise содержит ответ сервера, разобранный методом JSON.parse. Если произошла ошибка, то Promise отклоняется и в ответе приходит объект в формате: { status: Number, // код ответа statusText: string, // расшифровка кода ответа responseText: string // ответ сервера } |
| Пример GET-запроса: Copy `const subjectUuid = jsApi.extractSubjectUuid(); const contentCode = jsApi.findContentCode(); const url = `exec/?func=modules.testModule.testMethod&params='${subjectUuid}', '${contentCode}'`; jsApi.restCallAsJson(url, {}) .then(response => { console.log(response); return void 0; }).catch(error => { console.error(error); });` |
| Пример POST-запроса: Copy `const subjectUuid = jsApi.extractSubjectUuid(); const contentCode = jsApi.findContentCode(); const url = `exec-post/?func=modules.testModule.testMethod&params=requestContent`; const options = { body: JSON.stringify({ contentCode, subjectUuid }), method: 'POST' }; jsApi.restCallAsJson(url, options) .then(response => { console.log(response); return void 0; }).catch(error => { console.error(error); });` |

jsApi.restCallModule

| Описание: Метод вызывает произвольный метод любого скриптового модуля При использовании в контексте встроенного приложения, обращение происходит по следующему правилу: - Если есть модуль с кодом "<код встроенного приложения>_<moduleCode>", то метод вызывается в нем.<br>- Если такого модуля нет, то вызываем метод модуля с кодом "<moduleCode>" Доступен в мобильном приложении |
| --- |
| Сигнатура метода: function restCallModule(moduleCode : string, functionName : string, args: ...Object) : Promise<Object, Object> |
| Описание аргументов: - moduleCode — код скриптового модуля;<br>- functionName — имя метода в скриптовом модуле;<br>- args — аргументы, которые необходимо передать в функцию. Разрешенные типы аргументов: number, string, boolean, object |
| Структура возвращаемого значения: Если запрос завершен успешно и код ответа находится в диапазоне [200;300), то Promise содержит ответ сервера, разобранный методом JSON.parse. Если произошла ошибка, то Promise отклоняется и в ответе приходит объект в формате: { status: Number, // код ответа statusText: string, // расшифровка кода ответа responseText: string // ответ сервера } |
| Пример использования: Copy `const moduleCode = 'testModule'; const functionName = 'testMethod'; const subjectUuid = jsApi.extractSubjectUuid(); const contentCode = jsApi.findContentCode(); const attrs = { author: 'Новое имя', shortDescr: 'Новое описание' } jsApi.restCallModule(moduleCode, functionName, subjectUuid, contentCode, attrs) .then(response => { console.log(response); return void 0; }).catch(error => { console.error(error); });` |

##### jsApi.commands — команды

Содержание раздела

- jsApi.commands.selectObjectDialog
- jsApi.commands.changeState
- jsApi.commands.editObject
- jsApi.commands.quickAddObject
- jsApi.commands.quickEditObject

jsApi.commands.selectObjectDialog

| Описание: Команда для открытия формы добавления связи и выбора объекта |
| --- |
| Сигнатура метода: function selectObjectDialog(classFqn : string, presentAttributesGroupCode : string) : Promise<string \| null> |
| Описание аргументов: - classFqn — FQN класса объектов, которые будут доступны на форме;<br>- presentAttributesGroupCode — код группы атрибутов, которая будет отображаться на форме |
| Структура возвращаемого значения: Возвращается Promise<string \| null>, который вернет UUID выбранного объекта или null, если объект не был выбран |
| Пример использования: Copy `const objectUuid = await jsApi.commands.selectObjectDialog('serviceCall', 'testAttrGroupCode')` |

jsApi.commands.changeState

| Описание: Команда для смены статуса объекта. Если статусов больше одного или при входе в статус есть обязательные для заполнения атрибуты, открывается форма смены статуса |
| --- |
| Сигнатура метода: function changeState(uuid : string, states : string[]) : Void |
| Описание аргументов: - uuid — UUID объекта, чей статус нужно поменять;<br>- states — коды целевых статусов |
| Пример использования: Copy `const subjectUuid = jsApi.extractSubjectUuid(); const states = [ 'registered', 'resolved' ]; jsApi.commands.changeState(subjectUuid, states);` |

jsApi.commands.editObject

| Описание: Команда для перехода на форму редактирования объекта |
| --- |
| Сигнатура метода: function editObject(uuid : string) : Void |
| Описание аргументов: - uuid — UUID объекта, на чью форму редактирования будет совершен переход |
| Пример использования: Copy `jsApi.commands.editObject('serviceCall$2333202');` |

jsApi.commands.quickAddObject

| Описание: Команда для вызова формы быстрого добавления объекта |
| --- |
| Сигнатура метода: function quickAddObject(classFqn : string, formCode : string, properties : Map<string, Object>, callback : Function) : Void |
| Описание аргументов: - classFqn — FQN класса или типа, в котором настроена форма быстрого добавления;<br>- formCode — код формы быстрого добавления;<br>- properties — значения атрибутов, которые необходимо предварительно заполнить на форме. Ключом является код атрибута. Значение зависит от типа атрибута. Допустимые значения описаны в разделе [Формат передачи данных](JSAPI_f.md). Недопустимые значения не предзаполняются. Атрибуты, отсутствующие на форме, не предзаполняются;<br>- callback — функция, которая вызывается по результату работы формы. Сигнатура функции: function callback(uuid : string, exception : Error) Параметры функции:<br> - uuid — идентификатор созданного объекта или null (если пользователь отказался от создания);<br> - exception — исключение, если возникла ошибка |
| Пример использования: Copy `const fqn = 'serviceCall$request'; const formCode = 'quickFormForServiceCall'; const properties = { clientEmail: 'example@example.ru' }; jsApi.commands.quickAddObject(fqn, formCode, properties, (uuid, exception) => { if (exception) { console.error('exception', exception); } else { console.log('uuid нового запроса на обслуживание:', uuid); } });` |

jsApi.commands.quickEditObject

| Описание: Команда для вызова формы быстрого редактирования объекта |
| --- |
| Сигнатура метода: function quickEditObject(uuid : string, formCode : string, properties : Map<string, Object>, callback : Function) : Void |
| Описание аргументов: - uuid — UUID редактируемого объекта<br>- formCode — код формы быстрого редактирования<br>- properties — значения атрибутов, которые необходимо предварительно заполнить на форме. Допустимые значения описаны в разделе [Формат передачи данных](JSAPI_f.md).<br>- callback — функция, которая вызывается по результату работы формы. Сигнатура функции: function callback(uuid : string, exception : Error) Параметры функции:<br> - uuid — uuid отредактированного объекта или null (если пользователь отказался от редактирования);<br> - exception — исключение, если возникла ошибка |
| Пример использования: Copy `const uuid = 'employee$1488605'; const formCode = 'quickFormForEmployee'; const properties = {}; jsApi.commands.quickEditObject(uuid, formCode, properties, (uuid, exception) => { if (exception) { console.error('exception', exception); } else { console.log('uuid отредактированного сотрудника:', uuid); } });` |

##### jsApi.requests — запросы

Содержание раздела

- jsApi.requests.make
- jsApi.requests.json

jsApi.requests.make

| Описание: Метод делает запрос на указанный URL. Является оберткой над XmlHttpRequest. Доступен в мобильном приложении |
| --- |
| Сигнатура метода: function make(options : Object) : Promise<string, Object> |
| Описание аргументов: - options — опции для конфигурации запроса{ url: string, method: string, headers: {[key: string]: string}, body: string \| {[key: string]: string}responseType: string } где:<br> - url — URL, на который будет отправлен запрос;<br> - method — метод для обращения к URL;<br> - headers — имена свойств == имена заголовков, значения свойств == значения заголовков;<br> - body — строка, которая будет записана в тело запроса или объект, который будет превращен в строку в виде property1=value1&property2=value2;<br> - responseType — тип ответа сервера:<br> - "text" — результат в виде текста;<br> - "json" — результат в виде JSON;<br> - "blob" — результат в виде Blob;<br> - "arraybuffer" — результат в виде буфера данных (ArrayBuffer) |
| Структура возвращаемого значения Если запрос завершен успешно и код ответа находится в диапазоне [200;300), то Promise содержит ответ сервера в виде строки. Если произошла ошибка, то Promise отклоняется и в ответе приходит объект в формате: { status: Number, // код ответа statusText: string, // расшифровка кода ответа responseText: string // ответ сервера } |
| Пример GET-запроса: Copy `const appRestBaseUrl = jsApi.getAppRestBaseUrl(); const subjectUuid = jsApi.extractSubjectUuid(); const url = `${appRestBaseUrl}/get/${subjectUuid}?attrs=title,UUID`; jsApi.requests.make({url}) .then(stringifiedResponse => { const response = JSON.parse(stringifiedResponse); console.log(response); return void 0; }).catch(error => { console.error(error); });` |
| Пример POST-запроса: Copy `const appRestBaseUrl = jsApi.getAppRestBaseUrl(); const subjectUuid = jsApi.extractSubjectUuid(); const url = `${appRestBaseUrl}/edit/${subjectUuid}`; const options = { body: JSON.stringify({ title: 'new title' }), method: 'POST', url }; jsApi.requests.make(options) .then(response => { console.log(response); return void 0; }).catch(error => { console.error(error); });` |

jsApi.requests.json

| Описание: Метод делает запрос на указанный URL. Является оберткой над XmlHttpRequest. Доступен в мобильном приложении |
| --- |
| Сигнатура метода: function json(options : Object) : Promise<Object, Object> |
| Структура возвращаемого значения: Если запрос завершен успешно и код ответа находится в диапазоне [200;300), то Promise содержит ответ сервера, разобранный методом JSON.parse. Если произошла ошибка, то Promise отклоняется и в ответе приходит объект в формате: { status: Number, // код ответа statusText: string, // расшифровка кода ответа responseText: string // ответ сервера } |
| Пример GET-запроса: Copy `const appRestBaseUrl = jsApi.getAppRestBaseUrl(); const subjectUuid = jsApi.extractSubjectUuid(); const url = `${appRestBaseUrl}/get/${subjectUuid}?attrs=title,UUID`; jsApi.requests.json({url}) .then(response => { console.log(response); return void 0; }).catch(error => { console.error(error); });` |
| Пример POST-запроса: Copy `const appRestBaseUrl = jsApi.getAppRestBaseUrl(); const url = `${appRestBaseUrl}/find/serviceCall$request?attrs=title,UUID&limit=5`; const options = { method: 'POST', url }; jsApi.requests.json(options) .then(response => { console.log(response); return void 0; }).catch(error => { console.error(error); });` |

##### jsApi.urls — получение URL

Содержание раздела

- jsApi.urls.base
- jsApi.urls.objectCard
- jsApi.urls.objectAddForm
- jsApi.urls.objectEditForm
- jsApi.urls.goTo

jsApi.urls.base

| Описание: Метод возвращает URL интерфейса оператора |
| --- |
| Сигнатура команды: function base() : string |
| Пример использования: Copy `const baseUrl = jsApi.urls.base();` |

jsApi.urls.objectCard

| Описание: Метод возвращает URL на карточку объекта |
| --- |
| Сигнатура команды: function objectCard(uuid : string) : string |
| Описание аргумента: - uuid — UUID объекта, на карточку которого нужно сгенерировать ссылку |
| Пример использования: Copy `const objectCardUrl = jsApi.urls.objectCard(uuid);` |

jsApi.urls.objectAddForm

| Описание: Метод возвращает URL на форму добавления объекта |
| --- |
| Сигнатура команды: function objectAddForm(fqn : string) : string |
| Описание аргумента: - fqn — FQN класса, на форму добавления которого нужно сгенерировать ссылку |
| Пример использования: Copy `const addFormUrl = jsApi.urls.objectAddForm(fqn);` |

jsApi.urls.objectEditForm

| Описание: Метод возвращает URL на форму редактирования |
| --- |
| Сигнатура команды: function objectEditForm(uuid : string) : string |
| Описание аргумента: - uuid — UUID объекта, на форму редактирования которого нужно сгенерировать ссылку |
| Пример использования: Copy `const editFormUrl = jsApi.urls.objectEditForm(uuid);` |

jsApi.urls.goTo

| Описание: Метод вызывает переход по переданному URL. В мобильном клиенте вызывает обработку URL |
| --- |
| Сигнатура команды: function goTo(link : String) |
| Описание аргумента: - link — cсылка для перехода |

##### jsApi.configuration — конфигурирование встроенного приложения

Содержание раздела

- jsApi.configuration.byContentCode
- jsApi.configuration.byDefault

jsApi.configuration.byContentCode

| Описание: Метод предназначен для конфигурирования встроенного приложения через скриптовый модуль в SMP. Вызывает функцию в скриптовом модуле, имя которой равняется коду контента, в котором выведено встроенное приложение. Доступен в мобильном приложении |
| --- |
| Сигнатура метода: function byContentCode(moduleCode : string, args: ...Object) : Promise<Object, Object> |
| Описание аргументов: - moduleCode — код модуля, функция которого будут вызываться;<br>- args — аргументы, которые необходимо передать в функцию. Разрешенные типы аргументов: number, string, boolean, object |
| Структура возвращаемого значения: Если запрос завершен успешно и код ответа находится в диапазоне [200;300), то Promise содержит ответ сервера, разобранный методом JSON.parse. Если произошла ошибка, то Promise отклоняется и в ответе приходит объект в формате: { status: Number, // код ответа statusText: string, // расшифровка кода ответа responseText: string // ответ сервера } |
| Мобильное приложение: Особенность работы метода при вызове встроенного приложения из навигационного меню: в модуле производится поиск метода конфигурации с названием равным значению параметра "Код контента со встроенным приложением" |

jsApi.configuration.byDefault

| Описание Служит для конфигурирования встроенного приложения через скриптовый модуль в SMP. Вызывает функцию в скриптовом модуле, имя которой равняется getConfiguration. При использовании в контексте встроенного приложения, обращение происходит по следующему правилу: - Если есть модуль с кодом "<код встроенного приложения>_<moduleCode>", то метод вызывается в нем.<br>- Если такого модуля нет, то вызываем метод модуля с кодом "<moduleCode>". |
| --- |
| Сигнатура метода: function byDefault(moduleCode : string, args: ...Object) : Promise<Object, Object> |

##### jsApi.ws — работа с WebSocket-каналом

Содержание раздела

- jsApi.ws.subscribe
- jsApi.ws.unsubscribe
- jsApi.ws.connect
- jsApi.ws.disconnect
- jsApi.ws.send

WebSocket — протокол связи поверх TCP-соединения, предназначенный для обмена сообщениями между клиентом (браузером) и веб-сервером в режиме реального времени.

WebSocket-канал — соединение между клиентом и сервером по протоколу WebSocket.

jsApi.ws.subscribe

| Описание: Метод предназначен для выполнения подписки на сообщения, передаваемые через WebSocket-канал. Автоматически подключается к брокеру сообщений перед подпиской, если еще не подключен |
| --- |
| Сигнатура метода: function subscribe(destination : string, callback : Function) : Void |
| Описание аргументов: - destination — адрес в WebSocket-канале, на который подписываемся, может представлять из себя произвольную строку;<br>- callback — функция, вызвана при приходе сообщения через WebSocket-канал, на адрес destination. Сигнатура функции: function callback(message : Frame) где message — полученный фрейм с данными, само сообщение можно получить так: message.body |
| Пример использования: jsApi.ws.subscribe('dest', function(message) {console.log(message.body)}); |

jsApi.ws.unsubscribe

| Описание: Метод предназначен для прекращения подписки на рассылку сообщений, передаваемых через WebSocket-канал |
| --- |
| Сигнатура метода: function unsubscribe(destination : string) : Void |
| Описание аргумента: - destination — адрес в WebSocket-канале, от рассылки на который отписываемся, может представлять из себя произвольную строку |
| Пример использования: jsApi.ws.unsubscribe('dest'); |

jsApi.ws.connect

| Описание: Метод предназначен для подключения к брокеру сообщений, передаваемых через WebSocket-канал |
| --- |
| Сигнатура метода: function connect(callback : Function) : Void |
| Описание аргумента: - callback — функция, вызвана после подключения к брокеру сообщений Сигнатура функции: function callback() : Void |
| Пример использования: jsApi.ws.connect(function(message) {console.log('Connected!')}); |

jsApi.ws.disconnect

| Описание: Метод предназначен для отключения от брокера сообщений, передаваемых через WebSocket-канал |
| --- |
| Сигнатура метода: function disconnect() : Void |
| Пример использования: jsApi.ws.disconnect(); |

jsApi.ws.send

| Описание: Метод предназначен для отправки сообщения в определенный адрес через WebSocket-канал. Автоматически подключается к брокеру сообщений перед отправкой, если еще не подключены |
| --- |
| Сигнатура метода: function send(destination : string, message : string) : Void |
| Описание аргументов: - destination — адрес в WebSocket-канале, в который отправляем сообщение, может представлять из себя произвольную строку;<br>- message — отправляемое сообщение, может представлять из себя произвольную строку |
| Пример использования: jsApi.ws.send('dest', 'Hello!'); |

Для работы WebSocket JSAPI в браузере Edge во встроенном приложении необходимо подключить скрипты:

<script src="https://cdn.jsdelivr.net/npm/text-encoding@0.6.4/lib/encoding.min.js"></script>

##### jsApi.events — подписка на различные события

Содержание раздела

- jsApi.events.addFieldChangeListener
- jsApi.events.onFullscreenDisabled
- jsApi.events.onFullscreenEnabled
- jsApi.events.onContentHide
- jsApi.events.onContentShow

jsApi.events.addFieldChangeListener

| Описание: Подписка на изменение значения атрибута на форме добавления /редактирования объекта |
| --- |
| Сигнатура метода: function addFieldChangeListener(attrCode : string, callback : Function) |
| Описание аргументов: - attrCode — код атрибута, на изменения которого производится подписка;<br>- callback — функция, которая будет вызвана при изменении атрибута. Сигнатура функции: function callback(result: Object) где result — объект со следующими полями: attribute — код атрибута, изменение которого было произведено, newValue — новое значение атрибута |
| Структура поля newValue: В зависимости от типа значения атрибута на форме, newValue будет иметь разные типы значений (формат приведен в разделе "[Формат передачи данных](JSAPI_f.md)"): - ссылочный (например ссылка на БО);<br>- перечислимый (например список типов);<br>- временной интервал;<br>- null, например, если для ссылочного типа будет выбрано значение [не указано] в поле выбора;<br>- строковой;<br>- вложенные в списки атрибуты |
| Пример использования: Copy `const callback = (result) => { console.log('result', result); }; jsApi.events.addFieldChangeListener('clientName', callback);` |

jsApi.events.onFullscreenDisabled

| Описание: Подписка на событие выхода из полноэкранного режима приложения |
| --- |
| Сигнатура метода: function onFullscreenDisabled(callback : Function) |
| Описание аргумента: - callback — функция, которая будет вызвана при выходе из полноэкранного режима. Сигнатура функции: function callback() |
| Пример использования: Copy `const resizeHandler = () => { // Например, логика изменения высоты ВП }; jsApi.events.onFullscreenDisabled(resizeHandler);` |

jsApi.events.onFullscreenEnabled

| Описание: Подписка на событие разворачивания приложения на весь экран |
| --- |
| Сигнатура метода: function onFullscreenEnabled(callback : Function) |
| Описание аргумента: - callback — функция, которая будет вызвана при разворачивании приложения на весь экран. Сигнатура функции: function callback() |
| Пример использования: Copy `const resizeHandler = () => { // Например, логика изменения высоты ВП }; jsApi.events.onFullscreenDisabled(resizeHandler);` |

jsApi.events.onContentHide

| Описание: Подписка на событие скрытия контента на карточке /форме по условиям отображения |
| --- |
| Сигнатура метода: function onContentHide(callback : Function) |
| Описание аргумента: - callback — функция, которая будет вызвана при скрытии контента по условиям отображения. Сигнатура функции: function callback() |
| Пример использования: Copy `const callback = () => { console.log('onContentHide'); }; jsApi.events.onContentHide(callback);` |

jsApi.events.onContentShow

| Описание: Подписка на событие показа контента на карточке /форме по условиям отображения |
| --- |
| Сигнатура метода: function onContentShow(callback : Function) |
| Описание аргумента: - callback — функция, которая будет вызвана при показе контента по условиям отображения. Сигнатура функции: function callback() |
| Пример использования: Copy `const callback = () => { console.log('onContentShow'); }; jsApi.events.onContentShow(callback);` |

##### jsApi.forms — взаимодействие с формой

Содержание раздела

- jsApi.forms.getValues
- jsApi.forms.changeState
- jsApi.forms.changeResponsible
- jsApi.forms.isModal
- jsApi.forms.getType

jsApi.forms.getValues

| Описание: Команда для получения объекта из текущего GWT контекста. Для страниц добавления/редактирования — это текущий добавляемый и редактируемый объект, для карточки объекта — текущий объект. Доступен в мобильном приложении |
| --- |
| Сигнатура метода: function getValues() : Promise<Object.<string, Object>> |
| Структура возвращаемого значения: Promise содержит объект, чьи ключи являются кодами атрибутов, а значения - значениями соответствующего атрибута объекта из текущего контекста |
| Мобильное приложение: Особенность работы метода при вызове встроенного приложения из навигационного меню: возвращает атрибуты объекта, установленного как объект работы приложения: title, removed, parent, state, UUID, metaclass |

jsApi.forms.changeState

| Описание: Команда для вызова формы смены статуса объекта. Если requiredConfirm = false и передан один статус, при входе в статус нет обязательных для заполнения атрибуты, будет выполнен перевод объекта в новый статус без открытия формы смены статуса. Иначе - форма будет открыта. |
| --- |
| Сигнатура метода: function changeState(uuid : String, states : String[], requiredConfirm ?: boolean) : Promise<Object<String, Object>> |
| Структура возвращаемого значения: Методом возвращается объект Promise. Если форма была сохранена, будет выполнен его resolve со значением - объект, в котором по ключу state находится текущий статус. Если на форме было вызвано действие Отмена, то выполнится resolve со значением null/undefined. Если форма не была открыта из-за ошибки, например, в классе объекта не активен функционал назначения ответственного, выполняется reject с ошибкой |
| Сообщения об ошибке: Если у пользователя нет прав на смену статуса объекта: "Объект "{0}" не может быть изменен по следующим причинам: у Вас нет прав на смену статуса объекта класса/типа "{1}".". ("{0}" cannot be changed for the following reasons. You have no permissions to change a state of the object of the class/type "{1}".) Если у метод применяется к объекту, класс которого не имеет жизненного цикла: "Объект "{0}" не может быть изменен по следующим причинам: у объектов класса {1} отсутствует жизненный цикл.". ("{0}" cannot be changed for the following reasons. The objects of class "{1}" have no workflow settings.) |

jsApi.forms.changeResponsible

| Описание: Команда вызова формы смены ответственного |
| --- |
| Сигнатура метода: function changeResponsible(uuid : string) : Promise<Object<string, Object>> |
| Описание аргумента: - uuid — идентификатор объекта, для которого необходимо вызвать форму |
| Структура возвращаемого значения: Если форма смены ответственного была сохранена, то Promise содержит объект, в котором по ключу responsible находится текущий ответственный в формате агрегирующего атрибута (см. [Формат передачи данных](JSAPI_f.md)). Если на форме смены ответственного было вызвано действие Отмена, то выполнится resolve со значением null/undefined. Если форма не была открыта из-за ошибки (например, в классе объекта не активен функционал назначения ответственного), то выполняется reject с ошибкой |

|  |
| --- |
|  |
|  |

jsApi.forms.isModal

| Описание: Метод определяет, размещено ли встроенное приложение на форме |
| --- |
| Сигнатура метода: function isModal() : boolean |
| Структура возвращаемого значения: Методом возвращается boolean |
| Пример использования. Получить тип текущей формы: jsApi.forms.isModal() |

jsApi.forms.getType

| Описание: Метод определяет тип формы, на которой размещено встроенное приложение |
| --- |
| Сигнатура метода: function getType() : string |
| Структура возвращаемого значения (метод возвращает string): - addForm — форма добавления;<br>- editForm — форма редактирования;<br>- objectCard — карточка объекта;<br>- changeStateForm — форма смены статуса;<br>- changeResponsibleForm — форма изменения ответственного;<br>- changeCaseForm — форма смены типа;<br>- changeAssociationForm — форма смены привязки;<br>- quickAddForm — быстрая форма добавления;<br>- quickEditForm — быстрая форма редактирования<br>- addCommentForm — форма добавления комментария;<br>- editCommentForm — форма редактирования комментария;<br>- addFileForm — форма добавления файла;<br>- editFileForm — форма редактирования файла;<br>- userEventActionForm — форма пользовательского действия по событию |
| Пример использования. Получить тип текущей формы: jsApi.forms.getType() |

##### jsApi.eventActions — работа с действиями по событию

Содержание раздела

- jsApi.eventActions.getEventActionExecutor

jsApi.eventActions.getEventActionExecutor

| Описание: Команда для вызова пользовательского действия по событию из встроенного приложения |
| --- |
| Сигнатура метода: function getEventActionExecutor(eventUuid: string): EventActionExecutor |
| Описание аргумента: - eventUuid — идентификатор пользовательского действия по событию для выполнения |

Настройка исполнителя

Чтобы задать объект или объекты, являющиеся контекстом выполнения действия по событию, вызовите один из методов:

| Сигнатура метода: function setSubject(uuid: string): EventActionExecutor |
| --- |
| Описание: Метод задает один объект (контекстная переменная subject) для выполнения пользовательского действия по событию |
| Описание аргумента: - uuid — идентификатор объекта |

Или

| Сигнатура метода: function setSubjects(uuids: string[]): EventActionExecutor |
| --- |
| Описание: Метод задает несколько объектов (контекстная переменная subjects) для выполнения пользовательского действия по событию |
| Описание аргумента: - uuids — идентификатор нескольких объектов |

Чтобы получить результат, вызовите метод выполнения действия:

| Описание: Метод выполнения пользовательского действия по событию |
| --- |
| Сигнатура метода: function execute() : Promise<ResolveResult \| RejectResult> |
| Структура возвращаемого значения: Общее описание формата возвращаемого значения приведено в разделе [Формат возвращаемого значения](JSAPI_def.md). При успешном запуске пользовательского действия по событию, SuccessResult (результат успешного выполнения действия) имеет следующий вид: { eventActionType: 'async' \| 'sync' } где eventActionType — тип выполняемого действия: - async — выполняемое действие является асинхронным;<br>- sync — выполняемое действие является синхронным |

Определение типа

Copy

```java
/** @enum {string} */ enum EventActionType {      /** Выполняемое действие является асинхронным */     Async =  'async' ,      /** Выполняемое действие является синхронным */     Sync =  'sync' , } type SuccessResult = {     eventActionType: EventActionType } type ResolveResult =      // в случае успешного запуска пользовательского действия по событию     SuccessResult      // в случае отмены выполнения действия пользователем (закрытие формы параметризованного пользовательского действия по событию)     |  null  |  undefined // в случае ошибки type RejectResult =  Error interface EventActionExecutor {      /**      * Позволяет задать текущий объект (контекстная переменная subject) для выполнения пользовательского действия по событию      */     setSubject(uuid: string): EventActionExecutor;      /**      * Позволяет задать несколько объектов (контекстная переменная subjects) для выполнения пользовательского действия по событию      */     setSubjects(uuid: string[]): EventActionExecutor;      /**      * Выполняет пользовательское действие по событию и возвращает информацию о результате его выполнения      *      * @param {any[]} args аргументы метода      * @return {Promise<ResolveResult, RejectResult>} результат работы метода      */     execute():  Promise <ResolveResult | RejectResult>; }
```

Исключения:

- Error — действие является выключенным или не существует в системе;
- Error — действие не применимо к объектам указанного типа;
- Error — права на выполнение действия ограничены.

Если в контекст выполнения действия передано несколько объектов и права ограничены только на некоторые из них, то действие выполнится для объектов, права на которые не ограничены. Для объектов, на которые нет прав, действие не выполнится и в логе приложения отобразится предупреждение.

Примеры:

1. Выполнение пользовательского действия по событию для одного объекта контекста (subject):

   Copy

   ```text
   jsApi.eventActions.getEventActionExecutor('userEvent$testA')     .setSubject('serviceCall$49201')     .execute()
   ```
2. Выполнение пользовательского действия по событию для нескольких объектов контекста (subjects):

   Copy

   ```text
   jsApi.eventActions.getEventActionExecutor('userEvent$testA')     .setSubjects(['serviceCall$49201', 'serviceCall$49202'])     .execute()
   ```

##### jsApi.contents — работа с контентом "Встроенное приложение"

Содержание раздела

- jsApi.contents.getParameters
- jsApi.contents.getInitialHeight
- jsApi.contents.getHeight
- jsApi.contents.setHeight
- jsApi.contents.getIframeLayoutInfo

jsApi.contents.getParameters

| Описание: Команда для получения параметров, сохраненных в метаинформации контента, в котором находится встроенное приложение. Доступен в мобильном приложении |
| --- |
| Сигнатура метода: function getParameters() : Promise<Object.<string, Object>> |
| Структура возвращаемого значения: Promise содержит объект, чьи ключи являются кодами параметров, а значения - значениями соответствующего параметра из метаинформации контента. Тип значения зависит от типа параметра. Возвращаемые значения параметров, описаны в разделе [Формат передачи данных](JSAPI_f.md) |
| Мобильное приложение: Особенность работы метода при вызове встроенного приложения из навигационного меню: возвращает пустой ответ |

jsApi.contents.getInitialHeight

| Описание: Команда для получения исходной высоты встроенного приложения в px |
| --- |
| Сигнатура метода: function getInitialHeight() : Integer |
| Исключения: - Error — приложение открыто не внутри iframe |

jsApi.contents.getHeight

| Описание: Команда для получения текущей высоты встроенного приложения в px |
| --- |
| Сигнатура метода: function getHeight() : Integer |
| Исключения: - Error — приложение открыто не внутри iframe |

jsApi.contents.setHeight

| Описание: Команда для установки высоты встроенного приложения в px |
| --- |
| Сигнатура метода: function setHeight(height: Integer) : Promise<{}> |
| Описание аргумента: - height — требуемая высота встроенного приложения в px |
| Структура возвращаемого значения: Возвращается Promise<Object>, который вернет пустой объект, когда высота будет изменена |

jsApi.contents.getIframeLayoutInfo

| Описание: Метод для получения текущих размеров элемента iframe |
| --- |
| Сигнатура метода: function getIframeLayoutInfo() : Promise<{x: number, y: number, width: number, height: number, top: number, right: number, bottom: number, left: number}> |
| Структура возвращаемого значения: Возвращается Promise<x: number, y: number, width: number, height: number, top: number, right: number, bottom: number, left: number>, который содержит информацию о текущих размерах элемента iframe со встроенным приложением, доступ к которым может быть получен через ключи: "left", "top", "right", "bottom", "x", "y", "width", and "height" |

##### jsApi.modals — работа с модальными окнами

Модальное окно — это окно, открывающееся поверх основного интерфейса системы.

Модальная форма — это модальное окно с формой для заполнения. Может содержать форму смены ответственного, форму смены статуса, форму с параметрами действия по событию и др.

Модальное диалоговое окно (диалоговое окно) — это модальное окно, содержащее информацию, вопрос или сообщение об ошибке.

Содержание раздела

- jsApi.modals.getDialogBuilder
- jsApi.modals.getBodyLayoutInfo

jsApi.modals.getDialogBuilder

| Описание: Метод позволяет открыть модальное диалоговое окно. По умолчанию окно содержит кнопку **ОК** |
| --- |
| Сигнатура метода: function getDialogBuilder(content: string) : DialogBuilder |
| Описание аргумента: - content — содержание диалогового окна |

Настройка диалогового окна. Заголовок

| Сигнатура метода: function setTitle(title : String) : DialogBuilder |
| --- |
| Описание: Метод для настройки заголовка диалогового окна |
| Описание аргумента: - title — заголовок диалогового окна |

Настройка диалогового окна. Добавление кнопок

| Сигнатуры методов: function addYesButton(title : string \| undefined) : DialogBuilder function addNoButton(title : string \| undefined) : DialogBuilder function addCancelButton(title : string \| undefined) : DialogBuilder |
| --- |
| Описание: Методы для настройки кнопок на диалоговом окне, отличных от **ОК** |
| Описание аргумента: - title — название кнопки. По умолчанию "Да", "Нет", **Отмена** в зависимости от типа кнопки |

Настройка диалогового окна. Результат настройки

| Описание: Метод отображения диалогового окна с настроенными заголовком и кнопками |
| --- |
| Сигнатура метода: function show() : Promise<{pressedButton: string} \| null, Error> |
| Структура возвращаемого значения: Общее описание формата возвращаемого значения приведено в разделе [Формат возвращаемого значения](JSAPI_def.md). Если на диалоговое окно выведена кнопка **Отмена**, то ее нажатие является результатом работы, а не отменой действия. При успешном закрытии диалогового окна возвращаемое значение имеет следующий вид: { pressedButton: 'ok' \| 'yes' \| 'no' \| 'cancel' } где: - ok — нажата кнопка **ОК**;<br>- yes — нажата кнопка **Да**;<br>- no — нажата кнопка **Нет**;<br>- cancel — нажата кнопка **Отмена**. Значение null поддерживается, но не используется. При возникновении проблем метод возвращает ошибку |

Определение типа

Copy

```java
/** @enum {string} */ enum Button {      /** ОК */     OK =  "ok" ,      /** Да */     YES =  "yes" ,      /** Нет */     NO =  "no" ,      /** Отмена */     CANCEL =  "cancel" } // в случае нажатия кнопки type SuccessResult = {     pressedButton: Button } // в случае успеха (когда модальное окно было закрыто) type ResolveResult = SuccessResult |  null // в случае ошибки (в случае непредвиденных проблем) type RejectResult =  Error interface DialogBuilder {      /**      * Устанавливает название диалогового окна      *      * @param {string} title название      */     setTitle (title: string): DialogBuilder;      /**      * Добавляет кнопку <b>Да</b> на диалоговое окно.      *      * @param {string | undefined} title название кнопки <b>Да</b>, если необходимо название отличное от названия по умолчанию.      */     addYesButton (title: string |  undefined ): DialogBuilder;      /**      * Добавляет кнопку "Нет" на диалоговое окно.      *      * @param {string | undefined} title название кнопки "Нет", если необходимо название отличное от названия по умолчанию.      */     addNoButton (title: string |  undefined ): DialogBuilder;      /**      * Добавляет кнопку <b>Отмена</b> на диалоговое окно.      *      * @param {string | undefined} title название кнопки <b>Отмена</b>, если необходимо название отличное от названия по умолчанию.      */     addCancelButton (title: string |  undefined ): DialogBuilder;      /**      * Отображает диалоговое окно и возвращает результат нажатия кнопки      *        * @return {Promise<ResolveResult, RejectResult>} результат работы метода      */     show ():  Promise <ResolveResult | RejectResult>; }
```

Примеры:

1. Открыть диалоговое окно с описанием, без заголовка и с кнопкой **ОК** (по умолчанию):

   Copy

   ```javascript
   var result = await jsApi.modals.getDialogBuilder('Описание').show()result.pressedButton // ok
   ```
2. Открыть диалоговое окно с заголовком, описанием и кнопкой **Да**:

   Copy

   ```javascript
   var result = await jsApi.modals.getDialogBuilder('Описание')    .setTitle('Заголовок')    .addYesButton()    .show()result.pressedButton // yes
   ```
3. Открыть диалоговое окно с заголовком, описанием и кнопками **Да**, **Нет** и **Закрыть**:

   Copy

   ```javascript
   var result = await jsApi.modals.getDialogBuilder('Описание')    .setTitle('Заголовок')    .addYesButton()    .addNoButton()    .addCancelButton('Закрыть')    .show()result.pressedButton // yes, no, cancel
   ```

jsApi.modals.getBodyLayoutInfo

| Описание: Метод для получения информации о текущей модальной форме |
| --- |
| Сигнатура метода: function getBodyLayoutInfo() : Promise<{top: number}> |
| Структура возвращаемого значения: Promise<{top: number}> — если встроенное приложение размещено на модальной форме и хранит информацию о текущей модальной форме. По ключу "top" можно получить расстояние от верхней границы окна браузера до тела модальной формы. Promise<null> — если встроенное приложение размещено не на модальной форме |

##### jsApi.page — получение данных о страницах браузера

Содержание раздела

- jsApi.page.getHeaderLayoutInfo
- jsApi.page.getWindowLayoutInfo

jsApi.page.getHeaderLayoutInfo

| Описание: Метод для получения информации о текущих размерах "шапки" страницы |
| --- |
| Сигнатура метода: function getHeaderLayoutInfo() : Promise<{height: number}> |
| Структура возвращаемого значения: Возвращается Promise<{height: number}>, который хранит информацию о текущей высоте "шапки" страницы |

jsApi.page.getWindowLayoutInfo

| Описание: Метод для получения информации о размерах страницы браузера |
| --- |
| Сигнатура метода: function getWindowLayoutInfo() : Promise<{innerWidth: number, innerHeight: number}> |
| Структура возвращаемого значения: Возвращается Promise<{innerWidth: number, innerHeight: number}>, который хранит информацию о текущих размерах страницы, где innerWidth — ширина, innerHeight — высота |

##### Методы определения контекста запуска встроенного приложения

Содержание раздела

- jsApi.getBrowserType
- jsApi.getWebViewType

jsApi.getBrowserType

| Описание: Команда для получения типа браузера, в котором запущено встроенное приложение. Доступен в мобильном приложении |
| --- |
| Сигнатура метода: function getBrowserType() :string |
| Структура возвращаемого значения. Метод возвращает строку, которая принимает значение: - webView — встроенное приложение запущено в мобильном приложении;<br>- browser — встроенное приложение запущено в браузере |

jsApi.getWebViewType

| Описание: Команда для получения WebView, в котором запущено встроенное приложение. Доступен в мобильном приложении |
| --- |
| Сигнатура метода: function getWebViewType() : string |
| Структура возвращаемого значения: Метод возвращает строку, которая принимает значение: - Android — WebView запущено на устройстве под управлением OC Android;<br>- iOS — WebView запущено на устройстве под управлением OC iOS;<br>- null — для запуска встроенного приложения используется браузер |

##### Устаревшие методы

addFieldChangeListener

Данное api не используется, так как использует устаревший формат передачи данных. Рекомендуется использовать jsApi.events.addFieldChangeListener

Описание метода:

| Метод: | addFieldChangeListener |
| --- | --- |
| Описание: | Метод выполняет подписку на изменения значения атрибута на форме добавления /редактирования объекта |
| Сигнатура метода: | function addFieldChangeListener(attrCode : string, callback : Function) |
| Описание аргументов: | - attrCode — код атрибута, на изменения которого производится подписка<br>- callback — функция, которая будет вызвана при изменении атрибута. Сигнатура функции: function callback(result: Object) где result — объект со следующими полями: attribute — код атрибута, изменение которого было произведено, newValue — новое значение атрибута |
| Структура поля newValue | В зависимости от типа значения атрибута на форме, newValue будет иметь разные типы значений: - Ссылочный атрибут, например, Ссылка на бизнес-объект вид result: {"attribute":"код_атрибута", "newValue":{"title":"название_объекта", "UUID":"UUID_Объекта"}}<br>- Значение newValue может быть null, например, если для ссылочного типа будет выбрано значение [не указано] вид result: {"attribute":"код_атрибута", "newValue":null}<br>- Перечислимый атрибут, например, Список типов вид result: {"attribute":"код_атрибута", "newValue":["type1", "type2", ..., "typeN"]}<br>- Временной интервал (значением будет строковое представление числа миллисекунд в интервале) вид result: {"attribute":"код_атрибута", "newValue":"123456"}<br>- Для остальных типов атрибутов выбрано их строковое представление вид result: {"attribute":"код_атрибута", "newValue":"строковое_представление_значения"}<br>- Для вложенных в списки атрибутов действуют те же правила, пример для атрибута типа "Набор ссылок на БО" вид result: {"attribute":"код_атрибута", "newValue":[{"title":"название_объекта1", "UUID":"UUID_объекта1"}, {"title":"название_объекта2", "UUID":"UUID_объекта2"}]} |

getCurrentContentParameters

Данное api не используется, так как использует устаревший формат передачи данных. Использовать jsApi.contents.getParameters

Описание метода

| Метод: | getCurrentContentParameters |
| --- | --- |
| Описание: | Команда для получения параметров, сохраненных в метаинформации контента, в котором находится встроенное приложение. |
| Сигнатура команды: | function getCurrentContentParameters() : Promise<Object.<string, Object>> |
| Структура возвращаемого значения | Promise содержит ассоциативный список, где ключ — код параметра, значение — значение соответствующего параметра из метаинформации контента. Тип значения зависит от типа параметра. Возвращаемые значения параметров, описаны в таблице |

Допустимые значения в properties

| Тип параметра | Тип значения | Описание |
| --- | --- | --- |
| Текст | string | Строка в ее исходном виде |
| Текст в формате RTF | string | Строка, содержащая HTML-код предполагаемого содержимого параметра |
| Дата | Number | Метка времени (количество миллисекунд от 01.01.1970 00:00:00 +0000) |
| Дата/время | Number | Метка времени (количество миллисекунд от 01.01.1970 00:00:00 +0000) |
| Текст с подсветкой синтаксиса | Map<string, string> | Объект со свойствами text (отображаемый текст) и lang (язык для подсветки, заполнять не обязательно). Оба свойства — строки |
| Агрегирующий | Array<Object> | Массив из одного (отдел или команда) либо нескольких объектов (сотрудник и команда либо сотрудник и отдел). Атрибуты объекта можно получить, обратившись к его свойству, имя которого совпадает с кодом атрибута(например: title) |
| Ссылка на БО, Элемент справочника | Object | Объект. Атрибуты объекта можно получить, обратившись к его свойству, имя которого совпадает с кодом атрибута(например: title) |
| Набор ссылок на БО, Набор элементов справочника | Array<Object> | Набор (массив) объектов. Атрибуты объекта можно получить, обратившись к его свойству, имя которого совпадает с кодом атрибута(например: title) |
| Целое число | Number | Целое число |
| Вещественное число | Number | Вещественное число |
| Логический | Boolean | Логическое значение |
| Гиперссылка | Map<string, string> | Объект со свойствами text (отображаемый текст) и url (адрес ссылки). Оба свойства — строки |
| Временной интервал | Map<string, Object> | Объект со свойствами length (длина интервала, целое число) и interval (единица изменения, строка — HOUR, MINUTE, SECOND, DAY или WEEK) |
| Набор типов класса | Array<string> | Массив строк, содержащих FQN типов |
| Элемент произвольно справочника и Набор элементов произвольного справочника | Array<string> | Массив строк, содержащих пары ключ-значение, разделенные символом 'двоеточие' (key:value) |
| Файл | Array<Object> | Набор (массив) объектов. Атрибуты объекта можно получить, обратившись к его свойству, имя которого совпадает с кодом атрибута(например: title) |

getCurrentContextObject

Данное api не используется, так как использует устаревший формат передачи данных. Рекомендуется использовать jsApi.forms.getValues

Описание метода:

| Описание: Команда для получения объекта из текущего GWT контекста. Для форм добавления /редактирования — это текущий добавляемый и редактируемый объект. Для карточки объекта — это текущий объект |
| --- |
| Сигнатура команды: function getCurrentContextObject() : Promise<Object.<string, Object>> |
| Структура возвращаемого значения: Promise содержит объект, чьи ключи являются кодами атрибутов, а значения - значениями соответствующего атрибута объекта из текущего контекста. Значение будет сериализовано в том же виде, что и в jsApi.addFieldChangeListener |

---

© NAUMEN. Все права защищены.
<!-- source: https://itsm365.com/smp/Content/applications/JSAPI_metods.htm -->
<!-- last-modified: Fri, 18 Sep 2026 13:25:36 GMT -->
