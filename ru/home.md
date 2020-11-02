[okerr](https://okerr.com/) - легкий и простой мониторинг (ПО/сервис) для малых и средних проектов.

Это документация на русском языке. [English version is here](en/home)

# Okerr - руководство пользователя

- [Функционал](ru/Features)
- [Введение: схема и определения](ru/Introduction)
- [Индикаторы](ru/Indicators) и [Методы проверки](ru/Check methods)
- [Политики](ru/Policies) 
- [Устранение ложных срабатываний](ru/Eliminating false positives) 

## Руководство продвинутого пользователя
- [Failover](ru/Failover)

# Руководство системного администратора сервера Okerr

- [Файлы конфигурации](ru/Configuration files)
- Управление [кластером серверов](ru/Okerr vendor cluster) (внутренняя документация)
- [Бонус-коды](ru/Bonus codes)

### Установка
- [Установка](ru/Install)
- [Включение SMTP сервера okerr](ru/Enable okerr SMTP server)

### Управление из командной строки 
Управление из CLI (command line interface) работает от пользователя okerr в virtualenv (от root: `sudo su - okerr`)
- [Пользователи](ru/Users)
- [Группы](ru/Groups) (тарифные планы)

### Управление кластером
Следующией страницы важны только если вы управляете двумя или более серверами okerr объединенными в один кластер
- [[Cluster configuration]]
- [Manage cluster from CLI](Manage cluster from CLI)

### Коды ошибок и решение проблем
- [[Error codes]]

# Руководство разработчиков
- [[RabbmitMQ queues]]
- [[Update indicators over HTTPs]]
- [[Syntax rules]]
- [Okerr API](https://gitlab.com/yaroslaff/okerrclient/-/wikis/API)

# Разное
[[Third-party software cheatsheet]]
