# Файл конфигурации импорта

В конфигурации импорта определяются параметры загрузки в систему данных из внешних источников (внешней системы или файла).

Конфигурация импорта:

- представляет собой xml-файл;
- имеет установленную структуру;
- все тэги в конфигурации должны идти в определенном порядке.

Порядок тегов и их вложенность:

- [<config>](config_file_config.md) * — объявление конфигурации;

  - [<mode>](config_file_mode.md) * — режим импорта;
  - [<gui-parameter>](config_file_gui-parameter.md) — дополнительные параметры;
  - [<parameter>](config_file_parameter.md) — дополнительные параметры;
  - [<script-parameter>](config_file_parameterS.md) — параметр, вычисляющийся скриптом;
  - [<class>](config_file_class.md) * — объявление импорта из источника;

    - [<mode>](config_file_mode.md) — переопределение режима импорта из источника;
    - [<parameter>](config_file_parameter.md) — дополнительные параметры;
    - [<...-data-source>](config_file_data-source.md) * — описание источника данных;
    - [<...-filter>](config_file_filter.md) — сортировка и фильтрация объектов из источника;
    - [<...-resolver>](config_file_resolver.md) * — определение класса создаваемых объектов (обязательный для режима импорта CREATE);
    - [<...-searcher>](config_file_searcher.md) * — поиск существующих объектов (обязательный для режима импорта UPDATE);
    - [<attr>](config_file_attr.md) * — создание объектов /обновление значений атрибутов объектов;

      - [<...-converter>](config_file_converter.md) — преобразование значений из источника;
    - [<metaclass_attrs>](config_file_metaclass_attrs.md) — импорт пользовательских атрибутов;
    - [<...-customizer>](config_file_customizer.md) — кастомайзеры значений атрибутов.

Обязательные теги отмечены звездочкой *.

В конфигурации импорта возможно использование [скриптовых методов](../script/api.md).

---

© NAUMEN. Все права защищены.
<!-- source: https://itsm365.com/smp/Content/import/config_file.htm -->
<!-- last-modified: Fri, 18 Sep 2026 13:25:39 GMT -->
