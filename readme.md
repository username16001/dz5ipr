Отчет по ДЗ 5

Я нарешал на **6**

4 балла готовый инструмент на localhost

initialize

```powershell
'{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"client","version":"1"}}}' |
>> curl.exe http://127.0.0.1:8000/mcp `
>> -H "Content-Type: application/json" `
>> -H "Accept: application/json, text/event-stream" `
>> -d "@-"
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

Сервер верифнул протокол 2025-11-25.

notifications/initialized

```powershell
'{"jsonrpc":"2.0","method":"notifications/initialized"}' |
>> curl.exe -i http://127.0.0.1:8000/mcp `
>> -H "Content-Type: application/json" `
>> -H "Accept: application/json, text/event-stream" `
>> -H "MCP-Protocol-Version: 2025-11-25" `
>> -d "@-"
```

```http
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 14:35:43 GMT
server: uvicorn
content-type: application/json
content-length: 0
```


tools/list

```powershell
'{"jsonrpc":"2.0","id":2,"method":"tools/list"}' |
>> curl.exe http://127.0.0.1:8000/mcp `
>> -H "Content-Type: application/json" `
>> -H "Accept: application/json, text/event-stream" `
>> -H "MCP-Protocol-Version: 2025-11-25" `
>> -d "@-"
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

В inputSchema у ping properties пустое и у required нету поэтому я написал пустые {} в arguments
команды составлены по доку прикрепленному mcp в описании дз

tools/call для ping

```powershell
'{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}' |
>> curl.exe http://127.0.0.1:8000/mcp `
>> -H "Content-Type: application/json" `
>> -H "Accept: application/json, text/event-stream" `
>> -H "MCP-Protocol-Version: 2025-11-25" `
>> -d "@-"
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

6 баллов поиск аудитории на localhost

В tools я добавил поиск по club_id в schedule, в server импортировал функцию и зарегистрировал ее.

Вывод тестов

```text
py -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK
```

Список инструментов

```powershell
'{"jsonrpc":"2.0","id":2,"method":"tools/list"}' |
>> curl.exe http://127.0.0.1:8000/mcp `
>> -H "Content-Type: application/json" `
>> -H "Accept: application/json, text/event-stream" `
>> -H "MCP-Protocol-Version: 2025-11-25" `
>> -d "@-"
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

поиск orbit

```powershell
'{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' |
>> curl.exe http://127.0.0.1:8000/mcp `
>> -H "Content-Type: application/json" `
>> -H "Accept: application/json, text/event-stream" `
>> -H "MCP-Protocol-Version: 2025-11-25" `
>> -d "@-"
```

```json
{
  "jsonrpc": "2.0",
  "id": 3,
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

поиск ORBIT

```powershell
'{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}' |
>> curl.exe http://127.0.0.1:8000/mcp `
>> -H "Content-Type: application/json" `
>> -H "Accept: application/json, text/event-stream" `
>> -H "MCP-Protocol-Version: 2025-11-25" `
>> -d "@-"
```

```json
{
  "jsonrpc": "2.0",
  "id": 4,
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

Для orbit сервер вернул Б-204, а для ORBIT клуб не найден, в обоих ответах isError false.
Учитывается регистр.
