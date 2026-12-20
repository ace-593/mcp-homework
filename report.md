# Отчёт по ДЗ 5. Аудитории клубов

Выполнены задания на **10 баллов**. [Условие](https://github.com/Nikfilk2030/missing_semester_hse_cs/tree/6919910685699f2812b9a650e5eff74b4c3c852b/2026/amcs/year_1/hw_5) · [Код и инструкция по запуску](starter/) · [Диалог с ассистентом](dialogue.txt)

## 4. Готовый инструмент на localhost

Для первой проверки использовал [исходный сервер](https://github.com/Nikfilk2030/missing_semester_hse_cs/tree/6919910685699f2812b9a650e5eff74b4c3c852b/2026/amcs/year_1/hw_5/starter) с одним инструментом `ping`. Запустил его на `127.0.0.1:8000` в окружении Python 3.14.11. Ниже приведены команды из второго терминала. В JSON-ответах добавлены отступы для удобства чтения.

### 1. Согласование версии

```bash
curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"clubs-curl","version":"1.0"}}}'
```

```json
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

Сервер подтвердил версию `2025-11-25`. Во всех следующих запросах передаю её в заголовке `MCP-Protocol-Version`.

### 2. Уведомление о готовности

```bash
curl -sS -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

```http
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 13:01:30 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

У уведомления нет `id`. Сервер подтвердил приём статусом `202 Accepted`, а `content-length: 0` показывает, что тело ответа пустое.

### 3. Список инструментов

```bash
curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
```

```json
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

У `ping` в `inputSchema` указан тип `object`, список свойств `properties` пуст и поля `required` нет. Поэтому в `arguments` передаю пустой объект `{}`.

### 4. Вызов ping

```bash
curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
```

```json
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

В [tools.py](starter/tools.py) функция сравнивает переданный идентификатор с полем `club_id` каждой записи [расписания](starter/schedule.json). При точном совпадении она возвращает `room`. Если цикл закончился без совпадений, функция возвращает строку «Клуб не найден». В [server.py](starter/server.py) поиск зарегистрирован рядом с `ping`.

### Тесты

Из каталога `starter` выполнил команду

```bash
.venv/bin/python -m unittest discover -s tests -v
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

### Регистрация инструмента

После перезапуска сервера повторил инициализацию и уведомление из первого раздела. В ответе на `tools/list` появились два инструмента. У поиска обязательный аргумент `club_id` имеет тип `string`.

```bash
curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
```

```json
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

### Два вызова с разным регистром

| Аргумент `club_id` | Результат | `isError` |
|---|---|---|
| `orbit` | Б-204 | `false` |
| `ORBIT` | Клуб не найден | `false` |

```bash
curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

```json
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

```bash
curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

```json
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

Оба запроса корректны. В расписании есть только строчное `orbit`, поэтому второй вызов завершился штатно и сообщил, что клуб не найден.

## 8. Запуск в Docker

Использовал локальный Mac с Docker Desktop. Контейнер работает в Linux-ВМ Docker Desktop. Внутри контейнера [Dockerfile](starter/Dockerfile) запускает сервер на `0.0.0.0:8000`. На компьютере порт доступен только через `127.0.0.1`.

### Сборка и запуск из starter

```bash
docker build -t club-rooms:hw5 .
docker run -d --rm --name hse-club-rooms -p 127.0.0.1:8000:8000 club-rooms:hw5
```

### Проверка работающего контейнера

[Запись одного сеанса целиком](docker-session.txt) содержит `docker ps`, инициализацию, уведомление, `tools/list` и `tools/call` со всеми командами и ответами.

```bash
docker ps --filter name=hse-club-rooms --format 'table {{.ID}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}\t{{.Names}}'
```

```text
CONTAINER ID   IMAGE            STATUS         PORTS                      NAMES
bff0d4d2025e   club-rooms:hw5   Up 8 seconds   127.0.0.1:8000->8000/tcp   hse-club-rooms
```

В ответе на `tools/list` контейнер вернул `ping` и `lookup_club_room`. Затем вызвал поиск для `orbit`.

```bash
curl -sS http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  --data '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

```json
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

## 10. Вопрос ассистенту

Подключил **Codex CLI** по Streamable HTTP к `http://127.0.0.1:8000/mcp`. Клиент и Docker Desktop работают на одном компьютере, поэтому SSH-туннель не понадобился. Запустил клиент в пустом каталоге. Из инструментов сервера для этого сеанса включил только поиск аудитории.

**Вопрос**

> Где встречается клуб с идентификатором orbit?

**Вызов и результат из журнала клиента**

```json
{
  "type": "item.completed",
  "item": {
    "id": "item_2",
    "type": "mcp_tool_call",
    "server": "clubs",
    "tool": "lookup_club_room",
    "arguments": {
      "club_id": "orbit"
    },
    "result": {
      "content": [
        {
          "type": "text",
          "text": "Б-204"
        }
      ],
      "structured_content": {
        "result": "Б-204"
      }
    },
    "error": null,
    "status": "completed"
  }
}
```

**Ответ ассистента**

> Клуб `orbit` встречается в аудитории **Б-204**.

[Запись диалога](dialogue.txt) содержит команду с вопросом и события клиента от начала хода до финального ответа. Первым действием клиент проверил пустой каталог, затем получил номер аудитории от сервера. Для публикации опущены идентификатор сессии и статистика токенов.

После проверки остановил контейнер командой `docker stop hse-club-rooms`.
