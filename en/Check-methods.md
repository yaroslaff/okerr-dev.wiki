# Okerr indicator types

Indicators can be of two large groups: active and passive. 
Active indicators are processed on server-side. 
Passive are processed on client side and client updates indicator data on server. 
Server changes passive indicator status from OK to ERR if it's not updated from client for long time.

## Common check properties
- [Common check properties](en/cm/common)

## Active indicators

- [Antispam DNS blocklist](en/cm/dnsbl)
- [DNS Resolving](en/cm/dns)
- [HTTP grep](en/cm/httpgrep)
- [HTTP SHA1 hash static](en/cm/sha1static)
- [HTTP SHA1 hash dynamic](en/cm/sha1dynamic)
- [HTTP status code](en/cm/httpstatus)
- [Logical expression](en/cm/logic)
- [Ping](en/cm/ping)
- [SSL Certificate check](en/cm/sslcert)
- [TCP Port](en/cm/tcpport)
- [WHOIS](en/cm/whois)

## Passive indicators
- [Heartbeat](en/cm/heartbeat)
- [String](en/cm/string)
- [Numerical](en/cm/numerical)
