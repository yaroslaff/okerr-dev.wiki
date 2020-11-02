# Типы индикаторов в okerr

Индикаторы делятся на две группы (по типу проверок): активные и пассивные. Активные индикаторы обрабатываются серверной частью okerr.
Пассивные - обрабатываются клиентской частью, и клиент шлет обновления индикатора на сервер. Сервер может изменять 
значения пассивных индикаторов в некоторых случаях (например, если не было обновления долгое время, сервер выставляет 
ERR)

## Общие свойства проверок
- [Общие свойства проверок](ru/cm/common)


## Активные типы проверок

- [Antispam DNS blocklist](ru/cm/dnsbl)
- [DNS Resolving](ru/cm/dns)
- [HTTP grep](ru/cm/httpgrep)
- [HTTP SHA1 hash static](ru/cm/sha1static)
- [HTTP SHA1 hash dynamic](ru/cm/sha1dynamic)
- [HTTP status code](ru/cm/httpstatus)
- [Logical expression](ru/cm/logic)
- [Ping](ru/cm/ping)
- [SSL Certificate check](ru/cm/sslcert)
- [TCP Port](ru/cm/tcpport)
- [WHOIS](ru/cm/whois)

## Passive indicators
- [Heartbeat](ru/cm/heartbeat)
- [String](ru/cm/string)
- [Numerical](ru/cm/numerical)
