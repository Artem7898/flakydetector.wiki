# Быстрый старт

[English](Quick-Start) · Русский

Для локальной разработки используйте Linux, Python 3.12 или 3.13 и `uv`. Для сборки веб-панели из исходников нужен Node.js 22.12 или новее в ветке 22 с npm. Статические правила работают без обученной модели, внешнего API или накопленной истории тестов.

## Анализ одного файла

Клонируйте исходники в новый каталог. Если среда уже предоставила рабочую копию, откройте её.

```bash
git clone https://github.com/Artem7898/flakydetector.git
cd flakydetector
uv sync --locked
```

Из корня проекта создайте временный пример и запустите статический анализ.

```bash
demo_dir="$(mktemp -d)"
cat > "$demo_dir/test_delay.py" <<'PY'
import time

def test_delay():
    time.sleep(1)
PY

uv run --frozen flakydetector "$demo_dir/test_delay.py" \
  --isolated --fail-on none
```

Ожидается статус `ok` и находка `FD-TIME-001` о фиксированной задержке. Анализ прочитает исходник, построит AST и вернёт находку по правилу. Чтобы использовать результаты в CI, сохраните отчёт в формате `sarif` и задайте порог через `--fail-on`. Незавершённый анализ возвращает код 2 даже с `--fail-on none`. [[Параметры CLI и коды выхода|RU-CLI-and-Runtime]]

## Запуск API и панели из исходников

В первом терминале из корня проекта установите зависимости API и запустите сервер. Путь базы задаёт хранилище событий выполнения. Статический анализ работает и без базы.

```bash
uv sync --locked --extra api
uv run --frozen flakydetector-serve --host 127.0.0.1 --port 8001 \
  --evidence-db "$HOME/.local/share/flakydetector/evidence-v4.db"
```

Во втором терминале из корня проекта запустите Vite.

```bash
cd dashboard_frontend
npm ci --ignore-scripts
npm run dev
```

Откройте панель на `http://127.0.0.1:3000`. Vite направляет запросы `/api` на порт 8001. При изменении порта API приведите в соответствие адрес прокси Vite. Swagger UI доступен на `http://127.0.0.1:8001/api/docs`.

Проверьте версию API и проведите анализ через прокси панели.

```bash
curl --fail --silent --show-error http://127.0.0.1:8001/health
curl --fail --silent --show-error http://127.0.0.1:3000/api/v1/analyze \
  -H 'Content-Type: application/json' \
  --data-binary @- <<'JSON'
{"file_path":"test_delay.py","file_content":"import time\n\ndef test_delay():\n    time.sleep(1)\n"}
JSON
```

В первом ответе ожидаются `status: alive` и `version: 0.2.3`. Во втором — `status: ok` и `rule_id: FD-TIME-001`. При запуске в управляемой облачной среде используйте порты из инструкций этой среды. [[Справочник API|RU-API]]

## Загрузка в панели

- **Paste code** принимает Python-код. Вставьте пример выше, запустите анализ и откройте карточку найденного правила.
- **File / ZIP** принимает один файл `.py` до 1 000 000 байт или один `.zip` до 10 000 000 байт. Для анализа нескольких файлов соберите ZIP с нужными тестами и `conftest.py`, сохранив относительные пути. Панель проверяет файл после выбора или перетаскивания.
- **Import execution history** принимает `.jsonl`, полученный из recorder. Для просмотра истории укажите точное имя репозитория и рабочую область, использованные при записи. [[Запись данных выполнения|RU-CLI-and-Runtime]]

## Запуск через Docker Compose

Для запуска собранной панели и API на одном порту установите Docker с Compose v2. Из корня проекта сгенерируйте локальный токен и соберите образ.

```bash
export FLAKY_API_TOKEN="$(python3 -c 'import secrets; print(secrets.token_urlsafe(32))')"
docker compose up --build -d
curl --fail --silent --show-error http://127.0.0.1:8001/ready
```

Остановите локальный сервер перед этим запуском, если он уже использует порт 8001. Откройте `http://127.0.0.1:8001` и введите сгенерированный токен в панели. Compose публикует порт на loopback, запускает сервис в профиле `shared` и сохраняет базу в именованном томе `detector-data`. Храните токен вне Git и журналов. Для остановки сервиса с сохранением тома выполните `docker compose down`.

[[Эксплуатация и диагностика|RU-Operations]] · [[Безопасность и данные|RU-Security-and-Data]] · [Исходный README](https://github.com/Artem7898/flakydetector/blob/main/README.md)
