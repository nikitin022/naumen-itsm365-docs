# api.logging Настройка логирования

Настройка минутной ротации логов

Методы используются, если в файле [log4j2.properties](../admin_instal/config_faile_log4j2.md) настроена периодическая минутная ротация логов.

- **api.logging.getMinutelyAppenderParams()**

  Просмотр текущих настроек.
- **api.logging.setMinutelyAppenderParam(param)**

  Установка параметров ротации.

  Параметры метода:

  - param – период ротации в минутах >0 и <=60, по умолчанию 15, например, ('MinutelyPeriod', 10);
  - param – максимальное количество файлов логов, по умолчанию 2, например, ('MaxBackupIndex', 5);
  - param – ротация по размеру файла,

    например:

    - ('MaxFileSize', '10KB') – размер файла в КБ, МБ, ГБ, целое значение от 0 до 2^63;
    - ('MaxFileSize', '1024') – размер файла в байтах;
    - ('MaxFileSize', '-1') – отключение ротации по размеру.

---

© NAUMEN. Все права защищены.
<!-- source: https://itsm365.com/smp/Content/script/api_log.htm -->
<!-- last-modified: Fri, 18 Sep 2026 13:25:42 GMT -->
