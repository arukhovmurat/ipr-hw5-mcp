# ДЗ 5. Аудитории клубов

[Отчёт](report.md) · [Код](starter/) · [Условие](https://github.com/Nikfilk2030/missing_semester_hse_cs/tree/main/2026/amcs/year_1/hw_5)

У сервера два инструмента. `ping` отвечает `pong`, а `lookup_club_room` ищет аудиторию по точному ID клуба. Например, для `orbit` он вернёт `Б-204`, для `ORBIT` — `Клуб не найден`.

## Запуск в Docker

```bash
cd starter
docker build -t club-mcp .
docker run -d --name ipr5 -p 127.0.0.1:8000:8000 club-mcp
```

Сервер принимает запросы на `http://127.0.0.1:8000/mcp`. Команды `curl` есть в [отчёте](report.md). После проверки контейнер можно остановить командой `docker stop ipr5`.
