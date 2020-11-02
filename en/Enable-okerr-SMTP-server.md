# Enabe okerr SMTP server

## make sure okerr-smtpd service is enabled and running:
~~~
systemctl enable okerr-smtpd
systemctl start okerr-smtpd
systemctl status okerr-smtpd
~~~

## Configure postfix



/etc/postfix/transport: 
~~~
.okerr.com    smtp:localhost:10025
~~~
then run: `postmap /etc/postfix/transport`

in /etc/postfix/main.cf:
```
relay_domains = $mydestination, update.okerr.com, dev.okerr.com, localhost.okerr.com
transport_maps = hash:/etc/postfix/transport
smtp_host_lookup = dns, native 
# disable ipv6
inet_protocols = ipv4
```

Hostname (e.g. alpha.okerr.com or dev.okerr.com) should not be mentioned in: myhostname and mydestination
but should be in relay_domains (mail to these hosts should be relayed, not local).


### format of text email ###

```
%%% MyIndicator.status = OK
%%% MyIndicator.details = %HOST% SMTP test
%%% MyIndicator.secret = mySECRET
```

### how to send test email ###
~~~
cat msg | msmtp -f aaa@bbb.com --host=localhost --port=10025 admin@okerr.com
~~~
