# ДЗ 5. Аудитории клубов

MCP-сервер ищет аудиторию по идентификатору клуба в [расписании](starter/schedule.json). Регистр важен. Для `orbit` сервер возвращает **Б-204**, для `ORBIT` — «Клуб не найден».

**[Отчёт с командами, ответами сервера и диалогом](report.md)** · [Условие](https://github.com/Nikfilk2030/missing_semester_hse_cs/tree/6919910685699f2812b9a650e5eff74b4c3c852b/2026/amcs/year_1/hw_5)

## Как проверить

1. [Запустить сервер](starter/README.md) через Docker или Python 3.14.
2. Подключить MCP-клиент к `http://127.0.0.1:8000/mcp` по Streamable HTTP.
3. Спросить «Где встречается клуб с идентификатором orbit?» и раскрыть вызов инструмента в чате.

В [tools.py](starter/tools.py) реализован поиск, в [server.py](starter/server.py) зарегистрированы оба инструмента. В репозитории также есть [тесты](starter/tests) и [Dockerfile](starter/Dockerfile).
