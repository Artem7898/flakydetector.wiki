# HTTP API

[English](API) · Русский

Справочник для FlakyDetector 0.2.3. Интерактивная схема Swagger доступна на `/api/docs`, OpenAPI JSON — на `/api/openapi.json`. Версия приложения видна в `/health` и `info.version` OpenAPI. Префикс маршрутов `/api/v1`, схема ответа анализа `3.0.0` и схема событий `1` версионируются независимо. Обновляйте панель и сервер вместе.

## Доступ и область запроса

Все маршруты ниже используют префикс `/api/v1` и параметр `workspace` со значением `local` по умолчанию. При включённой аутентификации передавайте заголовок `Authorization: Bearer <token>`. Сервер проверяет разрешения для выбранного workspace. У каждого события в запросе импорта должен быть тот же workspace. Локальный сервер без настроенных токенов выдаёт оператору loopback-доступ. [Профили и токены](RU-Security-and-Data)

Для проверки процесса вызовите `GET /health`, для проверки готовности ядра — `GET /ready`. Эти маршруты находятся вне `/api/v1` и доступны без токена. `/ready` сообщает состояние настройки ML, например `configured-not-prevalidated`. Доступ к SQLite проверяется через маршрут истории. [Эксплуатация](RU-Operations)

## Статический анализ

| Метод и путь | Тело и параметры | Разрешения |
| --- | --- | --- |
| `POST /analyze` | JSON с `file_content`, относительным `file_path` (по умолчанию `test_sample.py`), необязательными `log_content` и `use_ml_classifier`. | `analyze`, `findings:read` |
| `POST /analyze/file` | Multipart с одним полем `file` и именем файла с расширением `.py`. Параметр `use_ml` по умолчанию `false`. | `analyze`, `findings:read` |
| `POST /analyze/directory` | Multipart с одним полем `file` и ZIP-архивом. Чтобы разрешить связи фикстур, включите файлы тестов и соответствующие `conftest.py` с исходной структурой каталогов. Параметр `use_ml` по умолчанию `false`. | `analyze`, `findings:read` |

Пример для запущенного локального API. При работе с токеном добавьте заголовок авторизации. Если в облачной среде API запущен на `8765`, замените порт в `base`.

```bash
base=http://127.0.0.1:8001
curl --fail-with-body -sS "$base/api/v1/analyze" \
  -H 'Content-Type: application/json' \
  --data-binary @- > analysis.json <<'JSON'
{
  "file_path": "tests/test_sample.py",
  "file_content": "import time\n\ndef test_sample():\n    time.sleep(1)\n"
}
JSON
```

Ожидается `status: "ok"` и правило `FD-TIME-001` в массиве `findings`. Для загрузки файла используйте `curl --fail-with-body -sS -F 'file=@tests/test_sample.py' "$base/api/v1/analyze/file"`.

### Чтение результата

- `analysis_id` идентифицирует результат анализа, `request_fingerprint` — проанализированный запрос. `source_digests` содержит хеши исходных файлов.
- `status` принимает значения `ok`, `partial` или `error`. `partial` может приходить с HTTP 200. Сопоставляйте его с `diagnostics` и счётчиками `files_selected`, `files_parsed`, `files_rejected`.
- `findings` содержит канонические статические находки. Для каждой указаны идентификатор, правило и версия, серьёзность, позиция, связанные `test_nodeids`, факты, ограничения и предлагаемые эксперименты. `unique_risk_locations`, `tests_with_risk` и `evidence_links` измеряют разные сущности.
- `test_candidates` получен статическим поиском. `collected_tests: null` означает, что pytest collection не выполнялся.
- `risk_detected` описывает статический сигнал. Наблюдаемая нестабильность выводится из отдельно записанных исполнений. `model_score`, если доступен, содержит оценку модели. Значение `calibrated_probability` может быть `null`.
- `include_source=true` применим к трём маршрутам анализа. Сервер заполняет `source_snapshots` при включённом режиме `redacted` и разрешении `source:read`. Состояние пользовательского доступа видно в `source_access`.

[Архитектура и модель анализа](RU-Architecture)

### Выгрузка результатов

`POST /export` принимает полный `AnalysisResponse` в поле `analysis` и формат `json` или `sarif`. Параметр `workspace` должен совпадать с `analysis.workspace`. Для JSON ответ содержит `classification` и `analysis`. Для SARIF ответ содержит объект SARIF 2.1.0.

```bash
python -c 'import json; print(json.dumps({"format": "sarif", "analysis": json.load(open("analysis.json"))}))' \
  | curl --fail-with-body -sS "$base/api/v1/export" \
      -H 'Content-Type: application/json' --data-binary @- > analysis.sarif
```

В JSON по умолчанию отсутствуют исходники. Чтобы выгрузить отредактированный сервером текст, вызывающему нужны `export` и `source:read`, действующий `source_grant` из полного неизменённого ответа, поля `include_source: true` и `confirm_source: true`. Для анализа и экспорта используйте один и тот же токен. Выполните анализ повторно после истечения срока, ротации токена или перезапуска приложения. SARIF выводится без исходников. [Обработка данных](RU-Security-and-Data)

## События, мониторы и метрики

Маршруты истории требуют `--evidence-db` или `FLAKY_EVIDENCE_DB`. Поля события описаны схемами `ExecutionEvent` и `Provenance` в OpenAPI. Временные метки включают часовой пояс. Обычный HTTP-импорт принимает события коллектора `pytest` без внешнего `corroboration_id`.

| Метод и путь | Запрос и ответ | Разрешение |
| --- | --- | --- |
| `POST /events` | `{"events":[...]}`, до 2 000 событий в запросе, до 256 КиБ сохранённого JSON на событие. Возвращает `added` и `duplicates`. Повтор того же события идемпотентен. Изменённое событие с прежним ID в том же workspace вызывает 409. | `events:write` |
| `GET /events` | Обязательный `repo`. `cursor` по умолчанию 0, `limit` по умолчанию 1 000 и до 10 000. Размер страницы ограничен 4 МБ сохранённого JSON. Передавайте `next_cursor` из ответа для следующей страницы. `null` означает конец выдачи. | `events:read` |
| `GET /monitors` | Обязательный `repo`. Возвращает `observations` и восстановленные `attempts`. Статус `insufficient_evidence` указывает на нехватку сопоставимых данных. | `events:read` |
| `GET /stats/{repo}` | Возвращает `metrics` с явно определёнными выборками и `change_points` для исследования. Путь поддерживает репозиторий вида `owner/project`. | `events:read` |

```bash
curl --fail-with-body -sS --get "$base/api/v1/events" \
  --data-urlencode 'repo=owner/project' --data-urlencode 'limit=50'
```

Для `/monitors` и `/stats/{repo}` предел воспроизведения составляет 10 000 событий и 4 МБ сохранённого JSON. При 413 выгрузите историю страницами и анализируйте нужное окно локально. JSONL из рекордера можно загрузить через панель или CLI. [Запись и воспроизведение](RU-CLI-and-Runtime)

## Карантин и жизненный цикл находок

| Метод и путь | Тело и ответ | Разрешение |
| --- | --- | --- |
| `POST /quarantine` | `repo`, `nodeid`, `source_hash`, `owner`, `issue`, `reason` и `ttl_days` от 1 до 30 (по умолчанию 7). Сервер назначает утверждающего и сроки. | `quarantine:write` |
| `GET /quarantine` | Обязательный `repo`. Возвращает `entries`. | `events:read` |
| `POST /quarantine/{entry_id}/renew` | `expected_version`, `reason` и `ttl_days`. Возвращает обновлённую запись. | `quarantine:write` |
| `POST /quarantine/{entry_id}/revoke` | `expected_version` и `reason`. Возвращает запись об отзыве. | `quarantine:write` |
| `GET /quarantine/{entry_id}/audit` | Возвращает историю с версией, инициатором, временем и состоянием записи. | `events:read` |
| `POST /lifecycle` | Принимает событие изменения статуса находки. Сервер устанавливает `actor` и `workspace`. Возвращает `added`. Подтверждение независимого обзора выполняется отдельно через проверенный локальный процесс. | `lifecycle:write` |

При 409 на продлении или отзыве перечитайте версию и проверьте актуальность решения. Обоснование продления или отзыва должно занимать от 10 до 2 000 символов. [Контракт карантина](https://github.com/Artem7898/flakydetector/blob/main/docs/QUARANTINE.md) · [Модель жизненного цикла](https://github.com/Artem7898/flakydetector/blob/main/src/flakydetector/governance/lifecycle.py)

## Обработка ошибок

| HTTP | Что проверить |
| --- | --- |
| 400 | В профиле `local` используйте loopback-значение заголовка Host. |
| 401 | Передан ли действующий Bearer-токен. |
| 403 | Разрешения, workspace, Origin, действительность подписанного разрешения на просмотр исходника. |
| 408 | Истёк 30-секундный срок приёма тела запроса. |
| 409 | Конфликт ID события или версии записи карантина. При повторе импорта передавайте идентичное событие. |
| 410 | Истёк срок просмотра исходника. Выполните анализ повторно. |
| 413 | Превышен лимит запроса, файла или воспроизведения истории. |
| 422 | Проверьте схему запроса и тип входных данных. Для ошибки анализа `detail` может содержать структурированный результат. Ошибки валидации не выводят значения полей. |
| 503 | Не настроена база истории, заняты рабочие процессы или функция отключена. `GET /features/importance` и `GET /search_similar` временно возвращают 503 после проверки `findings:read`. |
| 504 | Анализ остановлен по жёсткому таймауту. Уменьшите объём входных данных и проверьте лимиты рабочего процесса. |

[Быстрый старт](RU-Quick-Start) · [Эксплуатация](RU-Operations) · [Разработка и CI](RU-Development-and-CI)
