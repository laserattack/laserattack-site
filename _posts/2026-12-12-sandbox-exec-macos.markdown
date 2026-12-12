---
layout: post
title: sandbox-exec в macOS / запуск процесса с ограничениями
categories: [it, macos]
---

В macOS есть утилита `sandbox-exec`, которая запускает команду с
ограничениями. Например, можно запретить программе доступ к сети:

```sh
sandbox-exec -p '(version 1)(allow default)(deny network*)' \
  /usr/bin/curl --noproxy '*' --connect-timeout 5 https://example.com
```

Запрос завершится ошибкой: `curl` не сможет подключиться к сайту.

Что здесь происходит:

- `-p` передаёт профиль ограничений прямо в командной строке;
- `(version 1)` задаёт версию формата профиля;
- `(allow default)` разрешает операции по умолчанию;
- `(deny network*)` запрещает сетевые операции.
