# Файл конфигурации импорта. Тег <script-parameter>

Описание

Содержимое тега

Внутри тега <script-parameter> содержится groovy-скрипт, определяющий значение параметра. Скрипт выполняется во время проведения импорта.

Вложен в [<config>](config_file_config.md).

Пример

Параметры, вычисляемые скриптом во время выполнения импорта, определяются в теге <script-parameter>.

Пример 1. Дата, с которой необходимо выгружать трудозатраты

```groovy
<script-parameter name="dateFrom">
  def cal = Calendar.instance;
  cal.add(Calendar.DAY_OF_YEAR, -30);
return cal.time.format( 'yyyy-MM-dd' );
</script-parameter>
```

Пример 2. Дата, до которой необходимо выгружать трудозатраты

```groovy
<script-parameter name="dateTo">
  return new Date().format( 'yyyy-MM-dd' );
</script-parameter>
```

---

© NAUMEN. Все права защищены.
<!-- source: https://itsm365.com/smp/Content/import/config_file_parameterS.htm -->
<!-- last-modified: Fri, 18 Sep 2026 13:25:39 GMT -->
