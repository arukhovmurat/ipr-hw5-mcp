# Локальный запуск

Из этой папки в Python 3.14

```bash
python3.14 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m unittest discover -s tests -v
.venv/bin/python server.py --host 127.0.0.1 --port 8000
```

Во втором терминале можно проверить готовность сервера командой `curl http://127.0.0.1:8000/healthz`. Примеры запросов к MCP есть в [отчёте](../report.md). Для остановки нажмите Ctrl+C.

[Исходное задание](https://github.com/Nikfilk2030/missing_semester_hse_cs/tree/main/2026/amcs/year_1/hw_5/starter)
