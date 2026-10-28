# api.websocket Работа с Websocket-каналом

- **api.websocket.sendMessage('destination', 'message')**

  Применяется совместно с [JS API](../applications/JSAPI.md) для обмена сообщениями между сервером и встроенным приложением.

  На клиенте создается WebSocket-соединение и клиенты на него подписываются.

  Со стороны сервера могут отправляться сообщения, всем подписанным на определенный адрес (destination) клиентам.

  Для корректной работы метода необходима настройка обратного прокси.

  Параметры метода:

  - destination — адрес назначения сообщения;
  - message — текст отправляемого сообщения.

---

© NAUMEN. Все права защищены.
<!-- source: https://itsm365.com/smp/Content/script/api_websocket.htm -->
<!-- last-modified: Fri, 18 Sep 2026 13:25:42 GMT -->
