# Отчёт по ДЗ 5. Аудитории клубов

Работа на **8 баллов**. [Код](starter/) · [Сеанс Docker](docker-session.txt)

## 4. Готовый инструмент на localhost

Исходный сервер запущен на Mac с Python 3.14. Запросы уходят на `/mcp`, а параметр `-i` в `curl` показывает заголовки ответа. Для удобства чтения в JSON добавлены отступы.

### Инициализация

```bash
curl -sS -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"ipr-curl","version":"1.0"}}}'
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 07:37:55 GMT
server: uvicorn
content-type: application/json
content-length: 275

{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "capabilities": {
      "prompts": {
        "listChanged": false
      },
      "resources": {
        "listChanged": false,
        "subscribe": false
      },
      "tools": {
        "listChanged": false
      }
    },
    "protocolVersion": "2025-11-25",
    "serverInfo": {
      "name": "Клубное расписание",
      "version": "0.1.0"
    }
  }
}
```

Сервер подтвердил версию `2025-11-25`. Дальше она передаётся в заголовке `MCP-Protocol-Version`.

### Уведомление о готовности

```bash
curl -sS -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

```http
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 07:37:55 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

У уведомления нет `id`. Сервер подтвердил приём статусом `202 Accepted`. Тело пустое, что видно по `content-length: 0`.

### Список инструментов до изменений

```bash
curl -sS -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

<details>
<summary>Ответ сервера на tools/list</summary>

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 07:37:55 GMT
server: uvicorn
content-type: application/json
content-length: 334

{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      }
    ]
  }
}
```

</details>

На этом этапе в списке только `ping`. У него в `inputSchema` пустой объект `properties` и нет обязательных полей `required`. Поэтому для вызова достаточно `"arguments": {}`.

### Вызов ping

```bash
curl -sS -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 07:37:55 GMT
server: uvicorn
content-type: application/json
content-length: 131

{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "text": "pong",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "pong"
    }
  }
}
```

## 6. Поиск аудитории на localhost

В [tools.py](starter/tools.py) функция `lookup_club_room` проходит по расписанию и сравнивает `club_id` с переданной строкой. При совпадении она возвращает `room`. Если цикл закончился без совпадений, результатом будет строка `Клуб не найден`.

В [server.py](starter/server.py) поиск зарегистрирован рядом с `ping` с помощью `mcp.tool()(lookup_club_room)`.

### Тесты

Команда из каталога `starter` в виртуальном окружении Python 3.14.

```bash
python -m unittest discover -s tests -v
```

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

### Список инструментов после изменений

После перезапуска сервера повторены `initialize` и `notifications/initialized`. Ниже у ответов оставлены HTTP-статус и тело.

```bash
curl -sS -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

<details>
<summary>Ответ сервера на tools/list</summary>

```http
HTTP/1.1 200 OK

{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      },
      {
        "description": "Найти аудиторию клуба по точному идентификатору",
        "inputSchema": {
          "properties": {
            "club_id": {
              "title": "Club Id",
              "type": "string"
            }
          },
          "required": [
            "club_id"
          ],
          "type": "object",
          "title": "lookup_club_roomArguments"
        },
        "name": "lookup_club_room",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "lookup_club_roomOutput"
        }
      }
    ]
  }
}
```

</details>

В списке теперь два инструмента, `ping` и `lookup_club_room`. Для поиска нужен один обязательный аргумент `club_id` типа `string`.

### Вызов с `orbit`

```bash
curl -sS -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

```http
HTTP/1.1 200 OK

{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [
      {
        "text": "Б-204",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Б-204"
    }
  }
}
```

### Вызов с `ORBIT`

```bash
curl -sS -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

```http
HTTP/1.1 200 OK

{
  "jsonrpc": "2.0",
  "id": 5,
  "result": {
    "content": [
      {
        "text": "Клуб не найден",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Клуб не найден"
    }
  }
}
```

В [расписании](starter/schedule.json) есть только `orbit` в нижнем регистре. Поэтому первый запрос вернул `Б-204`, а второй — `Клуб не найден`. В обоих ответах `isError` равен `false`.

## 8. Контейнер на ВМ

Для проверки использована локальная ВМ с Alpine Linux 3.24.4 в QEMU на Mac. В [Dockerfile](starter/Dockerfile) сервер слушает `0.0.0.0:8000` внутри контейнера. На самой ВМ порт доступен только на `127.0.0.1:8000`.

### Сборка и запуск

ВМ работала без интернета. Образ `python:3.14-slim` загружен заранее. Во время сборки `pip` брал пакеты из локальной копии на порту 8081. Обе команды выполнялись из папки `starter`.

```bash
docker build --network=host --build-arg PIP_INDEX_URL=http://127.0.0.1:8081/simple -t club-mcp .
docker run -d --name ipr5 -p 127.0.0.1:8000:8000 club-mcp
```

При наличии интернета для сборки достаточно `docker build -t club-mcp .`. По умолчанию пакеты берутся из PyPI.

### Проверка в одном сеансе

```text
$ uname -srmo
Linux 6.18.68-0-virt aarch64 Linux
$ docker --version
Docker version 29.9.3, build 5457199aa57c45e990c59c89cab5f02b817238d7
$ docker run -d --name ipr5 -p 127.0.0.1:8000:8000 club-mcp
9b803948b0aed5e9f87509d431b67974c5602f5198a0d66d9671bc9d54f67020
$ docker ps
CONTAINER ID   IMAGE      COMMAND                  CREATED          STATUS          PORTS                      NAMES
9b803948b0ae   club-mcp   "python server.py --…"   12 seconds ago   Up 11 seconds   127.0.0.1:8000->8000/tcp   ipr5
```

После `initialize` и `notifications/initialized` сервер в контейнере показал оба инструмента.

```text
$ curl -sS -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 07:45:17 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

Поиск вернул ту же аудиторию, что и при запуске на Mac.

```text
$ curl -sS -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 07:45:17 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

Для `ORBIT` снова получено `Клуб не найден` с `isError: false`. Все запросы вместе с выводом сборки и остановкой контейнера сохранены в [журнале сеанса](docker-session.txt).

```text
$ docker stop ipr5
ipr5
```
