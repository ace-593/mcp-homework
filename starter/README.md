# Запуск сервера

[Отчёт и примеры запросов](../report.md) · [Исходное задание](https://github.com/Nikfilk2030/missing_semester_hse_cs/tree/6919910685699f2812b9a650e5eff74b4c3c852b/2026/amcs/year_1/hw_5)

Все команды выполняются из папки `starter`. Перед запуском освободите порт 8000. Для проверки выберите один из двух способов.

## Python 3.14

```bash
python3.14 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m unittest discover -s tests -v
.venv/bin/python server.py --host 127.0.0.1 --port 8000
```

Сервер читает [расписание](schedule.json) при старте. После изменения расписания перезапустите процесс.

## Docker

```bash
docker build -t club-rooms:hw5 .
docker run -d --rm --name hse-club-rooms -p 127.0.0.1:8000:8000 club-rooms:hw5
```

В образ входит копия расписания. Если файл изменился, пересоберите образ. Чтобы остановить контейнер, выполните `docker stop hse-club-rooms`.

## Проверка

Из другого терминала выполните `curl -fsS http://127.0.0.1:8000/healthz`. Готовый сервер вернёт `{"status":"ok"}`.

Для MCP-клиента выберите Streamable HTTP и укажите `http://127.0.0.1:8000/mcp`. У `ping` нет параметров. Для `lookup_club_room` передайте строку `club_id`, например `{"club_id":"rook"}`. Ответ для этого клуба — `А-112`.
