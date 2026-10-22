# Трансляция удаленных адресов клиентов

При работе сервера приложения за proxy-сервером для корректного получения действительных удаленных адресов клиентских подключений необходимо в файл **server.xml** настроек tomcat, внутрь тега <Host> добавить следующие строки:

<Valve className="org.apache.catalina.valves.RemoteIpValve" internalProxies="127\.0\.0\.1" />

Параметр internalProxies содержит регулярное выражение, которому должны соответствовать IP-адреса одного или нескольких внутренних proxy-серверов.

---

© NAUMEN. Все права защищены.
<!-- source: https://itsm365.com/smp/Content/admin_instal/remote_client_address.htm -->
<!-- last-modified: Fri, 18 Sep 2026 13:25:35 GMT -->
