# Критерии фильтрации в механизме генерации ссылки на список

Список атрибутов

- Агрегирующий атрибут
- Атрибут связанного объекта
- Вещественное число
- Временной интервал
- Гиперссылка
- Дата
- Дата/время
- Лицензия
- Логический
- Набор ссылок на БО, Обратная ссылка
- Набор типов класса
- Набор элементов справочника
- Ссылка на бизнес-объект
- Строка, Текст, Текст с подсветкой синтаксиса
- Текст в формате RTF
- Статус
- Счетчик времени
- Счетчик времени (обратный)
- Тип объектов
- Файл
- Целое число
- Элемент справочника

###### Агрегирующий атрибут

| Критерий | Код критерия | Формат значения фильтрации | Пример использования в механизме генерации ссылки на список |
| --- | --- | --- | --- |
| **Не пусто** | notNull | – | filter.OR('aggregationAttr', 'notNull', null) |
| **Содержит** | contains | DtObject или String | def filterValue = api.types.newTreeDtObject('ou$12', 'employee$67')) filter.OR('aggrAttr', 'contains', filterValue) Устаревший: import ru.naumen.core.shared.dto.SimpleTreeDtObject def filterValue = new SimpleTreeDtObject('ou$12', 'employee$67') filter.OR('aggrAttr', 'contains', filterValue') |
| **Не содержит** | notContains | DtObject или String | def filterValue = api.types.newTreeDtObject('ou$12', 'employee$67')) filter.OR('aggrAttr', 'notContains', filterValue) Устаревший: import ru.naumen.core.shared.dto.SimpleTreeDtObject def filterValue = new SimpleTreeDtObject('ou$12', 'employee$67') filter.OR('aggrAttr', 'notContains', filterValue') |
| **Содержит любое из значений** | containsInSet | List<DtObject>, List<String> | def empl1 = api.types.newTreeDtObject('ou$1', 'employee$1') def empl2 = api.types.newTreeDtObject('ou$2', 'employee$2') filter.OR('aggrAttr', 'containsInSet', [empl1, empl2]) Устаревший: import ru.naumen.core.shared.dto.SimpleTreeDtObject def empl1 = new SimpleTreeDtObject('ou$1', 'employee$1') def empl2 = new SimpleTreeDtObject('ou$2', 'employee$2') filter.OR('aggrAttr', 'contains', [empl1, empl2]) |
| **Не содержит любое из значений** | notContainsInSet | List<DtObject>, List<String> | def empl1 = api.types.newTreeDtObject('ou$1', 'employee$1') def empl2 = api.types.newTreeDtObject('ou$2', 'employee$2') filter.OR('aggrAttr', 'notContainsInSet', [empl1, empl2]) Устаревший: import ru.naumen.core.shared.dto.SimpleTreeDtObject def empl1 = new SimpleTreeDtObject('ou$1', 'employee$1') def empl2 = new SimpleTreeDtObject('ou$2', 'employee$2') filter.OR('aggrAttr', 'notContains', [empl1, empl2]) |
| **Название содержит** | titleContains | String | filter.OR('aggrAttr', 'titleContains', 'ответственный') |
| **Название не содержит** | titleNotContains | String | filter.OR('aggrAttr', 'titleNotContains', 'ответственный') |
| **Равно текущему пользователю** | containsUser | – | filter.OR('aggrAttr', 'containsUser', null) |
| **Не равно текущему пользователю** | notContainsUser | – | filter.OR('aggrAttr', 'notContainsUser', null) |
| **Равно текущему объекту** | containsSubject | – | filter.OR('aggrAttr', 'containsSubject', null) |
| **Не равно текущему объекту** | notContainsSubject | – | filter.OR('aggrAttr', 'notContainsSubject', null) |
| **Равно атрибуту текущего пользователя** | containsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('userClass') def attr = metaclass.getAttribute('someAttribute').getAttributeFqn() filter.OR('title', 'containsUserAttribute', attr) |
| **Не равно атрибуту текущего пользователя** | notContainsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('userClass') def attr = metaclass.getAttribute('someAttribute').getAttributeFqn() filter.OR('title', 'notContainsUserAttribute', attr) |
| **Равно атрибуту текущего объекта** | containsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('userClass') def attr = metaclass.getAttribute('someAttribute').getAttributeFqn() filter.OR('title', 'containsSubjectAttribute', attr) |
| **Не равно атрибуту текущего объекта** | notContainsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('userClass') def attr = metaclass.getAttribute('someAttribute').getAttributeFqn() filter.OR('title', 'notContainsSubjectAttribute', attr) |

###### Атрибут связанного объекта

При настройке атрибута типа "Атрибут связанного объекта" указывается атрибут связи, указывающий на класс связанного объекта, и сам атрибут связанного класса, который отображается в значении атрибута.

Критерии фильтрации определяются типом атрибута связанного класса. Если в качестве атрибута связи используется атрибут типа "Набор ссылок на БО", то критерии фильтрации подчиняются правилу "хотя бы в одном из связанных".

###### Вещественное число

Состав критериев фильтрации аналогичен фильтрации по атрибуту типа "Целое число".

При вводе вещественного числа можно указывать как "." (точку), так и "," (запятую). Это не повлияет на сравнение и будут найдены числа с любым способом указания.

При использовании фильтрации в механизме генерации ссылки на список вместо целого числа необходимо указывать вещественное число, где разделителем является точка, с указанием "d" на конце без пробела (d — это обозначение "decimal").

###### Временной интервал

| Критерий | Код критерия | Формат значения фильтрации | Пример использования в механизме генерации ссылки на список |
| --- | --- | --- | --- |
| **Не пусто** | notNull | – | filter.OR('timeInterval', 'notNull', null) |
| **Равен** | contains | IDateTimeInterval | def timeInterval = api.types.newDateTimeInterval(7, 'DAY') filter.OR('timeInterval', 'contains', timeInterval) |
| **Не равен** | notContains | IDateTimeInterval | def timeInterval = api.types.newDateTimeInterval(7, 'DAY') filter.OR('timeInterval', 'notContains', timeInterval) |
| **Больше** | greater | IDateTimeInterval | def timeInterval = api.types.newDateTimeInterval(7, 'DAY') filter.OR('timeInterval', 'greater', timeInterval) |
| **Меньше** | less | IDateTimeInterval | def timeInterval = api.types.newDateTimeInterval(7, 'DAY') filter.OR('timeInterval', 'less', timeInterval) |
| **Равно атрибуту текущего пользователя** | containsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsUserAttribute', 'employee@attrCode') |
| **Не равно атрибуту текущего пользователя** | notContainsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsUserAttribute', 'employee@attrCode') |
| **Равно атрибуту текущего объекта** | containsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsSubjectAttribute', 'employee@attrCode') |
| **Не равно атрибуту текущего объекта** | notContainsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsSubjectAttribute', 'employee@attrCode') |

###### Гиперссылка

| Критерий | Код критерия | Формат значения фильтрации | Пример использования в механизме генерации ссылки на список |
| --- | --- | --- | --- |
| **Не пусто** | notNull | – | filter.OR('extLink', 'notNull', null) |
| **Содержит** | contains | IHyperlink | def link = api.types.newHyperlink('google', 'google.com') filter.OR('extLink', 'contains', link) |
| **Не содержит** | notContains | IHyperlink | def link = api.types.newHyperlink('google', 'google.com') filter.OR('extLink', 'notContains', link) |
| **Равно атрибуту текущего пользователя** | containsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsUserAttribute', 'employee@attrCode') |
| **Не равно атрибуту текущего пользователя** | notContainsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsUserAttribute', 'employee@attrCode') |
| **Равно атрибуту текущего объекта** | containsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsSubjectAttribute', 'employee@attrCode') |
| **Не равно атрибуту текущего объекта** | notContainsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsSubjectAttribute', 'employee@attrCode') |

###### Дата

| Критерий | Код критерия | Формат значения фильтрации | Пример использования в механизме генерации ссылки на список |
| --- | --- | --- | --- |
| **За последние "n" дней** | lastN | Целое число с указанием L на конце без пробела L — это обозначение Long | filter.OR('creationDate', 'lastN', 5L) |
| **В ближайшие "n" дней** | nextN | Целое число с указанием L на конце без пробела L — это обозначение Long | filter.OR('creationDate', 'nextN', 5L) |
| **Начиная с** | startingWith | IDateTimeInterval | def timeInterval = api.types.newDateTimeInterval(5, 'DAY') filter.OR('creationDate', 'startingWith', timeInterval) |
| **Заканчивая до** | finishingUpTo | IDateTimeInterval | def timeInterval = api.types.newDateTimeInterval(5, 'DAY') filter.OR('creationDate', 'finishingUpTo', timeInterval) |
| **Пусто** | null | – | filter.OR('removalDate', 'null', null) |
| **Не пусто** | notNull | – | filter.OR('removalDate', 'notNull', null) |
| **Сегодня** | today | – | filter.OR('creationDate', 'today', null) |
| **Равно атрибуту текущего пользователя** | containsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsUserAttribute', 'employee@attrCode') |
| **Не равно атрибуту текущего пользователя** | notContainsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsUserAttribute', 'employee@attrCode') |
| **Раньше атрибута текущего пользователя** | beforeUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'beforeUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'beforeUserAttribute', 'employee@attrCode') |
| **Позже атрибута текущего пользователя** | afterUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'afterUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'afterUserAttribute', 'employee@attrCode') |
| **Равно атрибуту текущего объекта** | containsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsSubjectAttribute', 'employee@attrCode') |
| **Не равно атрибуту текущего объекта** | notContainsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsSubjectAttribute', 'employee@attrCode') |
| **Раньше атрибута текущего объекта** | beforeSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'beforeSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'beforeSubjectAttribute', 'employee@attrCode') |
| **Позже атрибута текущего объекта** | afterSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'afterSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'afterSubjectAttribute', 'employee@attrCode') |

###### Дата/время

| Критерий | Код критерия | Формат значения фильтрации | Пример использования в механизме генерации ссылки на список |
| --- | --- | --- | --- |
| **За последние "n" дней** | lastN | Целое число с указанием L на конце без пробела L — это обозначение Long | filter.OR('creationDate', 'lastN', 3L) |
| **В ближайшие "n" дней** | nextN | Целое число с указанием L на конце без пробела L — это обозначение Long | filter.OR('creationDate', 'nextN', 3L) |
| **За последние "n" часов** | lastNHours | действительное число | filter.OR('creationDate', 'lastNHours', 6) |
| **В ближайшие "n" часов** | nextNHours | действительное число | filter.OR('creationDate', 'nextNHours', 6) |
| **Начиная с** | startingWith | IDateTimeInterval | def timeInterval = api.types.newDateTimeInterval(5, 'DAY') filter.OR('creationDate', 'startingWith', timeInterval) |
| **Заканчивая до** | finishingUpTo | IDateTimeInterval | def timeInterval = api.types.newDateTimeInterval(5, 'DAY') filter.OR('creationDate', 'finishingUpTo', timeInterval) |
| **Пусто** | null | – | filter.OR('removalDate', 'null', null) |
| **Не пусто** | notNull | – | filter.OR('removalDate', 'notNull', null) |
| **Равно атрибуту текущего пользователя** | containsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsUserAttribute', 'employee@attrCode') |
| **Не равно атрибуту текущего пользователя** | notContainsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsUserAttribute', 'employee@attrCode') |
| **Раньше атрибута текущего пользователя** | beforeUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'beforeUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'beforeUserAttribute', 'employee@attrCode') |
| **Позже атрибута текущего пользователя** | afterUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'afterUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'afterUserAttribute', 'employee@attrCode') |
| **Равно атрибуту текущего объекта** | containsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsSubjectAttribute', 'employee@attrCode') |
| **Не равно атрибуту текущего объекта** | notContainsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsSubjectAttribute', 'employee@attrCode') |
| **Раньше атрибута текущего объекта** | beforeSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'beforeSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'beforeSubjectAttribute', 'employee@attrCode') |
| **Позже атрибута текущего объекта** | afterSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'afterSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'afterSubjectAttribute', 'employee@attrCode') |

###### Лицензия

Для атрибутов типа "Лицензия" не доступна быстрая фильтрация. В списках объектов для этих атрибутов применяется только сложная фильтрация.

| Критерий | Код критерия | Формат значения фильтрации | Пример использования в механизме генерации ссылки на список |
| --- | --- | --- | --- |
| **Не содержит** | notContains | String | filter.OR('license', 'notContains', 'concurrent') |
| **Содержит любое из значений** | containsInSet | List<String> | filter.OR('license', 'containsInSet', ['concurrent', 'notLicensed']) |
| **Не содержит любое из значений** | notContainsInSet | List<String> | filter.OR('license', 'notContainsInSet', ['concurrent', 'notLicensed']) |
| **Равно атрибуту текущего пользователя** | containsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsUserAttribute', 'employee@attrCode') |
| **Не равно атрибуту текущего пользователя** | notContainsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsUserAttribute', 'employee@attrCode') |
| **Равно атрибуту текущего объекта** | containsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsSubjectAttribute', 'employee@attrCode') |
| **Не равно атрибуту текущего объекта** | notContainsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsSubjectAttribute', 'employee@attrCode') |

###### Логический

| Критерий | Код критерия | Формат значения фильтрации | Пример использования в механизме генерации ссылки на список |
| --- | --- | --- | --- |
| **Равно атрибуту текущего пользователя** | containsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsUserAttribute', 'employee@attrCode') |
| **Не равно атрибуту текущего пользователя** | notContainsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsUserAttribute', 'employee@attrCode') |
| **Равно атрибуту текущего объекта** | containsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsSubjectAttribute', 'employee@attrCode') |
| **Не равно атрибуту текущего объекта** | notContainsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsSubjectAttribute', 'employee@attrCode') |

###### Набор ссылок на БО, Обратная ссылка

| Критерий | Код критерия | Формат значения фильтрации | Пример использования в механизме генерации ссылки на список |
| --- | --- | --- | --- |
| **Не пусто** | notNull | – | filter.OR('linksToSc', 'notNull', null) |
| **Содержит** | contains | List<String> или List<DtObject> | filter.OR('linksToSc', 'contains', ['serviceCall$11', 'serviceCall$12']) filter.OR('linksToSc', 'contains', [utils.get(serviceCall$11), utils.get(serviceCall$12)]) |
| **Содержит (включая вложенные)** (только для атрибутов, ссылающихся на классы, [вложенные сами в себя)](../Attr/link_vl.md) | containsWithNested | List<String> или List<DtObject> | filter.OR('linksToSc', 'containsWithNested', ['serviceCall$11', 'serviceCall$12']) filter.OR('linksToSc', 'containsWithNested', [utils.get(serviceCall$11), utils.get(serviceCall$12)]) |
| **Не содержит** | notContains | List<String> или List<DtObject> | filter.OR('linksToSc', 'notContains', ['serviceCall$11', 'serviceCall$12']) filter.OR('linksToSc', 'notContains', [utils.get(serviceCall$11), utils.get(serviceCall$12)]) |
| **Содержит (включая архивные)** | containsWithRemoved | List<String> или List<DtObject> | filter.OR('linksToSc', 'containsWithRemoved', ['serviceCall$11', 'serviceCall$12']) filter.OR('linksToSc', 'containsWithRemoved', [utils.get(serviceCall$11), utils.get(serviceCall$12)]) |
| **Не содержит (включая архивные)** | notContainsWithRemoved | List<String> или List<DtObject> | filter.OR('linksToSc', 'notContainsWithRemoved', ['serviceCall$11', 'serviceCall$12']) filter.OR('linksToSc', 'notContainsWithRemoved', [utils.get(serviceCall$11), utils.get(serviceCall$12)]) |
| **Название содержит** | titleContains | String | filter.OR('linksToSc', 'titleContains', 'название') |
| **Название не содержит** | titleNotContains | String | filter.OR('linksToSc', 'titleNotContains', 'название') |
| **Содержит атрибут текущего пользователя** | containsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsUserAttribute', 'employee@attrCode') |
| **Не содержит атрибут текущего пользователя** | notContainsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsUserAttribute', 'employee@attrCode') |
| **Содержит атрибут текущего объекта** | containsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsSubjectAttribute', 'employee@attrCode') |
| **Не содержит атрибут текущего объекта** | NotcontainsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'NotcontainsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'NotcontainsSubjectAttribute', 'employee@attrCode') |
| **Содержит текущего пользователя** | containsUser | – | filter.OR('subscribers', 'containsUser', null) |
| **Не содержит текущего пользователя** | notContainsUser | – | filter.OR('subscribers', 'notContainsUser', null) |
| **Содержит текущий объект** | containsSubject | – | filter.OR('subscribers', 'containsSubject', null) |
| **Не содержит текущий объект** | notContainsSubject | – | filter.OR('subscribers', 'notContainsSubject ', null) |

###### Набор типов класса

| Критерий | Код критерия | Формат значения фильтрации | Пример использования в механизме генерации ссылки на список |
| --- | --- | --- | --- |
| **Не пусто** | notNull | – | filter.OR('metaClasses', 'notNull', null) |
| **Содержит** | contains | List<String> или List<ClassFqn> | filter.OR('metaClasses', 'contains', ['userClass$UserType1', 'userClass$UserType2']) filter.OR('setOfCases', 'contains', [api.metainfo.getMetaClass('userclass$UserType').getFqn()]) |
| **Содержит (включая вложенные)** | containsWithNested | List<String> или List<ClassFqn> | filter.OR('metaClasses', 'containsWithNested', ['userClass$UserType1', 'userClass$UserType2']) filter.OR('setOfCases', 'containsWithNested', [api.metainfo.getMetaClass('userclass$UserType').getFqn()]) |
| **Не содержит** | notContains | List<String> или List<ClassFqn> | filter.OR('metaClasses', 'notContains', ['userClass$UserType1', 'userClass$UserType2']) filter.OR('setOfCases', 'notContains', [api.metainfo.getMetaClass('userclass$UserType').getFqn()]) |
| **Название содержит** | titleContains | String | filter.OR('metaClasses', 'titleContains', 'userType') |
| **Название не содержит** | titleNotContains | String | filter.OR('metaClasses', 'titleNotContains', 'userType') |
| **Содержит атрибут текущего пользователя** | containsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsUserAttribute', 'employee@attrCode') |
| **Не содержит атрибут текущего пользователя** | notContainsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsUserAttribute', 'employee@attrCode') |
| **Содержит атрибут текущего объекта** | containsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsSubjectAttribute', 'employee@attrCode') |
| **Не содержит атрибут текущего объекта** | notcontainsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notcontainsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notcontainsSubjectAttribute', 'employee@attrCode') |

###### Набор элементов справочника

Состав критериев фильтрации и логика их работы частично совпадает с фильтрацией по атрибуту типа "Ссылка на бизнес-объект".

###### Ссылка на бизнес-объект

| Критерий | Код критерия | Формат значения фильтрации | Пример использования в механизме генерации ссылки на список |
| --- | --- | --- | --- |
| **Не пусто** | notNull | – | filter.OR('linkAttr', 'notNull', null) |
| **Содержит** | contains | String или DtObject | filter.OR('linkAttr', 'contains', 'serviceCall$42') filter.OR('linkAttr', 'contains', utils.get('serviceCall$42')) |
| **Не содержит** | notContains | String или DtObject | filter.OR('linkAttr', 'notContains', 'serviceCall$42') filter.OR('linkAttr', 'notContains', utils.get('serviceCall$42')) |
| **Содержит (включая вложенные)** (только для атрибутов, ссылающихся на классы, [вложенные сами в себя)](../Attr/link_vl.md) | containsWithNested | String или DtObject | filter.OR('linkAttr', 'containsWithNested', 'serviceCall$42') filter.OR('linkAttr', 'containsWithNested', utils.get('serviceCall$42')) |
| **Содержит любое из значений** | containsInSet | List<String> или List<DtObject> | filter.OR('responsible', 'containsInSet', ['empl$2021','empl$2021']) filter.OR('responsible', 'containsInSet', [utils.get('empl$2023'), utils.get('empl$2024')]) |
| **Не содержит любое из значений** | notContainsInSet | List<String> или List<DtObject> | filter.OR('responsible', 'notContainsInSet', ['empl$2021','empl$2021']) filter.OR('responsible', 'notContainsInSet', [utils.get('empl$2023'), utils.get('empl$2024')]) |
| **Название содержит** | titleContains | String | filter.OR('linkAttr', 'titleContains', 'первый') |
| **Название не содержит** | titleNotContains | String | filter.OR('linkAttr', 'titleNotContains', 'первый') |
| **Содержит (включая архивные)** | containsWithRemoved | String или DtObject | filter.OR('linkAttr', 'containsWithRemoved', 'serviceCall$42') filter.OR('linkAttr', 'containsWithRemoved', utils.get('serviceCall$42')) |
| **Не содержит (включая архивные)** | notContainsWithRemoved | String или DtObject | filter.OR('linkAttr', 'notContainsWithRemoved', 'serviceCall$42') filter.OR('linkAttr', 'notContainsWithRemoved', utils.get('serviceCall$42')) |
| **Равно атрибуту текущего пользователя** | containsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsUserAttribute', 'employee@attrCode') |
| **Не равно атрибуту текущего пользователя** | notContainsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsUserAttribute', 'employee@attrCode') |
| **Равно атрибуту текущего объекта** | containsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsSubjectAttribute', 'employee@attrCode') |
| **Не равно атрибуту текущего объекта** | notContainsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsSubjectAttribute', 'employee@attrCode') |
| **Равно текущему пользователю** | containsUser | – | filter.OR('linkAttr', 'containsUser', null) |
| **Не равно текущему пользователю** | notContainsUser | – | filter.OR('linkAttr', 'notContainsUser', null) |
| **Равно текущему объекту** | containsSubject | – | filter.OR('linkAttr', 'containsSubject', null) |
| **Не равно текущему объекту** | notContainsSubject | – | filter.OR('linkAttr', 'notContainsSubject', null) |

###### Строка, Текст, Текст с подсветкой синтаксиса

| Критерий | Код критерия | Формат значения фильтрации | Пример использования в механизме генерации ссылки на список |
| --- | --- | --- | --- |
| **Не пусто** | notNull | – | filter.OR('surname', 'notNull', null) |
| **Содержит** | contains | String | filter.OR('surname', 'contains', 'подстрока') |
| **Не содержит (включая пустые)** | notContainsIncludeEmpty | String | filter.OR('surname', 'notContainsIncludeEmpty', 'подстрока') |
| **Не содержит (и не пусто)** | notContains | String | filter.OR('surname', 'notContains', 'подстрока') |
| **Содержит атрибут текущего пользователя** | containsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsUserAttribute', 'employee@attrCode') |
| **Не содержит атрибут текущего пользователя** | notContainsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsUserAttribute', 'employee@attrCode') |
| **Содержит атрибут текущего объекта** | containsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsSubjectAttribute', 'employee@attrCode') |
| **Не содержит атрибут текущего объекта** | NotcontainsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'NotcontainsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'NotcontainsSubjectAttribute', 'employee@attrCode') |

###### Текст в формате RTF

| Критерий | Код критерия | Формат значения фильтрации | Пример использования в механизме генерации ссылки на список |
| --- | --- | --- | --- |
| **Не пусто** | notNull | – | filter.OR('comment', 'notNull', null) |
| **Содержит** | contains | String | filter.OR('comment', 'contains', '<b>комментарий</b>') |
| **Не содержит (включая пустые)** | notContainsIncludeEmpty | String | filter.OR('comment', 'notContainsIncludeEmpty', '<b>комментарий</b>') |
| **Не содержит (и не пусто)** | notContains | String | filter.OR('comment', 'notContains', '<b>комментарий</b>') |
| **Содержит атрибут текущего пользователя** | containsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsUserAttribute', 'employee@attrCode') |
| **Не содержит атрибут текущего пользователя** | notContainsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsUserAttribute', 'employee@attrCode') |
| **Содержит атрибут текущего объекта** | containsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsSubjectAttribute', 'employee@attrCode') |
| **Не содержит атрибут текущего объекта** | NotcontainsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'NotcontainsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'NotcontainsSubjectAttribute', 'employee@attrCode') |

###### Статус

| Критерий | Код критерия | Формат значения фильтрации | Пример использования в механизме генерации ссылки на список |
| --- | --- | --- | --- |
| **Не содержит** | notContains | String или DtObject | new ru.naumen.core.shared.dto.SimpleDtObject('<FQN метакласса, по статусу которого будет производиться фильтрация>:<Код статуса>', '') |
| **Содержит любое из значений** | containsInSet | List<String> или List<DtObject> | [new ru.naumen.core.shared.dto.SimpleDtObject('<FQN метакласса, по статусу которого будет производиться фильтрация>:<Код статуса 1>', ''), new ru.naumen.core.shared.dto.SimpleDtObject('<FQN метакласса, по статусу которого будет производиться фильтрация>:<Код статуса 2>', '')] |
| **Не содержит любое из значений** | notContainsInSet | List<String> или List<DtObject> | [new ru.naumen.core.shared.dto.SimpleDtObject('<FQN метакласса, по статусу которого будет производиться фильтрация>:<Код статуса 1>', ''), new ru.naumen.core.shared.dto.SimpleDtObject('<FQN метакласса, по статусу которого будет производиться фильтрация>:<Код статуса 2>', '')] |
| **Название содержит** | titleContains | String | filter.OR('state', 'titleContains', 'Закрыт') |
| **Название не содержит** | titleNotContains | String | filter.OR('state', 'titleNotContains ', 'Закрыт') |
| **Равно атрибуту текущего пользователя** | containsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsUserAttribute', 'employee@attrCode') |
| **Не равно атрибуту текущего пользователя** | notContainsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsUserAttribute', 'employee@attrCode') |
| **Равно атрибуту текущего объекта** | containsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsSubjectAttribute', 'employee@attrCode') |
| **Не равно атрибуту текущего объекта** | notContainsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsSubjectAttribute', 'employee@attrCode') |

###### Счетчик времени

Для атрибутов типа "Счетчик времени" не доступна быстрая фильтрация. Для этих типов атрибутов в списках объектов применяется только сложная фильтрация.

| Критерий | Код критерия | Формат значения фильтрации | Пример использования в механизме генерации ссылки на список |
| --- | --- | --- | --- |
| **Статус не содержит** | timerStatusNotContains | filter.OR('timeAllowanceTimer', 'timerStatusNotContains', ['e', 'a']) |

###### Счетчик времени (обратный)

Для атрибутов типа "Счетчик времени (обратный)" не доступна быстрая фильтрация. Для этих типов атрибутов в списках объектов применяется только сложная фильтрация.

| Критерий | Код критерия | Формат значения фильтрации | Пример использования в механизме генерации ссылки на список |
| --- | --- | --- | --- |
| **Статус не содержит** | timerStatusNotContains | filter.OR('timeAllowanceTimer', 'timerStatusNotContains', ['e', 'a']) |
| **Просроченность содержит** | backTimerDeadLineContains | Элемент справочника: exceed (просрочен) или noExceed (не просрочен) | filter.OR('timeAllowanceTimer', 'backTimerDeadLineContains', 'exceed') |
| **Время окончания с…по** | не используется |  |  |

###### Тип объектов

| Критерий | Код критерия | Формат значения фильтрации | Пример использования в механизме генерации ссылки на список |
| --- | --- | --- | --- |
| **Содержит (включая вложенные)** | containsWithNested | String или ClassFqn, или DtObject | filter.OR('metaClass', 'containsWithNested', 'userclass$UserType2') def metaclass = api.metainfo.getMetaClass('userClass$UserType1') filter.OR('metaClass', 'containsWithNested', metaclass.getFqn()) filter.OR('metaClass, 'containsWithNested, utils.get('userType1$220')) |
| **Не содержит** | notContains | String или ClassFqn, или DtObject | filter.OR('metaClass', 'notContains', 'userclass$UserType2') def metaclass = api.metainfo.getMetaClass('userClass$UserType1') filter.OR('metaClass', 'notContains', metaclass.getFqn()) filter.OR('metaClass, 'notContains, utils.get('userType1$220')) |
| **Содержит любое из значений** | containsInSet | List<String> или List<ClassFqn>, или List<DtObject> | filter.OR('metaClass', 'containsInSet', ['userClass$UserType1', 'userClass$UserType2'] filter.OR('metaClass', 'containsInSet', [api.metainfo.getMetaClass('<FQN метакласса 1>').getFqn(), api.metainfo.getMetaClass('<FQN метакласса 2>').getFqn()]) filter.OR('metaClass', 'containsInSet', [utils.get('userType1$220'), utils.get('userType2$110')]) |
| **Не содержит любое из значений** | notContainsInSet | List<String> или List<ClassFqn>, или List<DtObject> | filter.OR('metaClass', 'notContainsInSet', ['userClass$UserType1', 'userClass$UserType2'] filter.OR('metaClass', 'notContainsInSet', [api.metainfo.getMetaClass('<FQN метакласса 1>').getFqn(), api.metainfo.getMetaClass('<FQN метакласса 2>').getFqn()]) filter.OR('metaClass', 'notContainsInSet', [utils.get('userType1$220'), utils.get('userType2$110')]) |
| **Название содержит** | titleContains | String | filter.OR('metaClass', 'titleContains', 'userType') |
| **Название не содержит** | titleNotContains | String | filter.OR('metaClass', 'titleNotContains', 'userType') |
| **Равно атрибуту текущего пользователя** | containsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsUserAttribute', 'employee@attrCode') |
| **Не равно атрибуту текущего пользователя** | notContainsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsUserAttribute', 'employee@attrCode') |
| **Равно атрибуту текущего объекта** | containsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsSubjectAttribute', 'employee@attrCode') |
| **Не равно атрибуту текущего объекта** | notContainsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsSubjectAttribute', 'employee@attrCode') |

###### Файл

| Критерий | Код критерия | Формат значения фильтрации | Пример использования в механизме генерации ссылки на список |
| --- | --- | --- | --- |

###### Целое число

| Критерий | Код критерия | Формат значения фильтрации | Пример использования в механизме генерации ссылки на список |
| --- | --- | --- | --- |
| **Не пусто** | notNull | – | filter.OR('number', 'notNull', null) |
| **Равно** | contains | Целое число Передавать как Long, указывая L в конце | filter.OR('number', 'contains', 451L) |
| **Не равно (и не пусто)** | notContains | Целое число Передавать как Long, указывая L в конце | filter.OR('number', 'notContains', 451L) |
| **Не равно (включая пустые)** | notContainsIncludeEmpty | Целое число Передавать как Long, указывая L в конце | filter.OR('number', 'notContainsIncludeEmpty', 451L) |
| **Больше** | greater | Целое число Передавать как Long, указывая L в конце | filter.OR('number', 'greater', 451L) |
| **Меньше** | less | Целое число Передавать как Long, указывая L в конце | filter.OR('number', 'less', 451L) |
| **Равно атрибуту текущего пользователя** | containsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsUserAttribute', 'employee@attrCode') |
| **Не равно атрибуту текущего пользователя** | notContainsUserAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsUserAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsUserAttribute', 'employee@attrCode') |
| **Равно атрибуту текущего объекта** | containsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'containsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'containsSubjectAttribute', 'employee@attrCode') |
| **Не равно атрибуту текущего объекта** | notContainsSubjectAttribute | AttributeFqn | def metaclass = api.metainfo.getMetaClass('employee') def attr = metaclass.getAttribute('code').getAttributeFqn() filter.OR('title', 'notContainsSubjectAttribute', attr) Другой вариант с использованием @: filter.OR('title', 'notContainsSubjectAttribute', 'employee@attrCode') |

###### Элемент справочника

Состав критериев фильтрации и логика их работы частично совпадает с фильтрацией по атрибуту типа "Ссылка на бизнес-объект".

---

© NAUMEN. Все права защищены.
<!-- source: https://itsm365.com/smp/Content/listing/filtering_restriction_03_script.htm -->
<!-- last-modified: Fri, 18 Sep 2026 13:25:40 GMT -->
