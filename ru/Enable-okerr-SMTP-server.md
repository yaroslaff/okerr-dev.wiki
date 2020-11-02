# Включение SMTP сервера

## убедимся, что сервим okerr-smtpd включен и запущен:
~~~
systemctl enable okerr-smtpd
systemctl start okerr-smtpd
systemctl status okerr-smtpd
~~~

## Настройка postfix

/etc/postfix/transport: 
~~~
.okerr.com    smtp:localhost:10025
~~~
Затем запустите: `postmap /etc/postfix/transport`

в файле /etc/postfix/main.cf:
```
relay_domains = $mydestination, update.okerr.com, dev.okerr.com, localhost.okerr.com
transport_maps = hash:/etc/postfix/transport
smtp_host_lookup = dns, native 
# disable ipv6
inet_protocols = ipv4
```


Имена хостов okerr (такие как alpha.okerr.com или dev.okerr.com) не должны упоминаться в `myhostname` и `mydestination` но должны быть в `relay_domains` (почта на эти хосты релеится постфиксом, а не доставляется локально).


### Формат текстового обновления ###

```
%%% MyIndicator.status = OK
%%% MyIndicator.details = %HOST% SMTP test
%%% MyIndicator.secret = mySECRET
```

### как послать тестовое сообщение ###
Вместо update.okerr.com - имя вашего хоста, вместо MyTextID - текстовый ID вашего проекта
~~~
cat msg | msmtp -f aaa@bbb.com --host=localhost --port=10025 MyTextID@update.okerr.com
~~~
