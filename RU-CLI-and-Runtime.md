# CLI и данные выполнения

[English](CLI-and-Runtime) · Русский

Команда `flakydetector` читает Python-файл, каталог или ZIP и формирует статический отчёт. Команда `flakydetector-evidence` работает с событиями, которые плагин записал во время реальных запусков pytest. Выполняйте команды из корня проекта или передавайте абсолютные пути.

## Статический анализ

```bash
uv run --frozen flakydetector tests --project-root . --isolated \
  --format sarif --output artifacts/flakydetector.sarif --fail-on high
```

| Параметр | Назначение |
| --- | --- |
| `--project-root DIR` | Корень относительных путей в отчёте. Цель анализа должна находиться внутри него. |
| `--isolated` | Запускает анализ в отдельном завершаемом процессе на Linux. |
| `--format text\|json\|sarif` | Задаёт формат. По умолчанию выводится текст. SARIF не содержит исходный код. |
| `--output FILE` | Записывает отчёт в файл. Без параметра используется стандартный вывод. |
| `--fail-on none\|low\|medium\|high\|critical` | Задаёт порог политики. Значение по умолчанию `high`. |
| `--use-ml`, `--model FILE` | Запрашивают оценку совместимой модели и позволяют указать её путь. Статические правила доступны без модели. |
| `--include-source --confirm-source` | Явно разрешают включение редактированного исходника там, где это поддерживает формат. |
| `--summary FILE`, `--github-annotations` | Формируют Markdown-сводку и аннотации для CI. |

Код выхода `0` означает, что анализ завершён и политика пройдена. Код `1` означает нарушение порога. Код `2` означает ошибку анализа, неполный результат или некорректную настройку. При `--fail-on none` неполный анализ по-прежнему возвращает `2`. При разборе находки сверяйте `rule_id`, точное место, уверенность правила и связанные тесты. [Каталог правил](https://github.com/Artem7898/flakydetector/blob/main/docs/RULES.md)

## Сравнение с baseline

Создайте baseline из проверенного базового коммита и сохраните его в месте, которое автор PR не может изменить. Сохраняйте тот же корень проекта и область сканирования на обеих сторонах сравнения.

```bash
# В проверенном базовом checkout
BASE_SHA=$(git rev-parse HEAD)
uv run --frozen flakydetector tests --project-root . \
  --write-baseline /tmp/flaky-baseline.json --revision "$BASE_SHA" \
  --accepted-by reliability-team --fail-on none

# В checkout проверяемого изменения. BASE_SHA должен указывать на базовый коммит.
uv run --frozen flakydetector tests --project-root . \
  --baseline /tmp/flaky-baseline.json --baseline-revision "$BASE_SHA" \
  --new-only --format sarif --output artifacts/flakydetector.sarif
```

`--new-only` ограничивает политику новыми и ухудшившимися находками. SARIF сохраняет полный отчёт. Несовпадение версии, базового коммита или области анализа считается ошибкой. Исчезновение находки считается подтверждённым только при полном сопоставимом анализе. [Описание baseline и SARIF](https://github.com/Artem7898/flakydetector/blob/main/docs/SARIF_ACTION.md)

## Запись событий pytest

Подключайте recorder только к наборам тестов, запуск которых разрешён. Плагин включается флагом `--flaky-trail`. Для сопоставления запусков задайте репозиторий, workspace, идентификатор конфигурации сервисов, образа и набора seed.

```bash
uv run --frozen pytest tests --flaky-trail \
  --flaky-trail-db /tmp/flaky-events.db \
  --flaky-trail-repo owner/project --flaky-trail-workspace local \
  --flaky-trail-env controlled-services-v1 \
  --flaky-trail-image runner-image-v1 --flaky-trail-seed-id fixed-seeds-v1

uv run --frozen flakydetector-evidence --db /tmp/flaky-events.db \
  --workspace local --repo owner/project report --output /tmp/flaky-runtime.json
```

Идентификаторы описывают условия, которые вы обеспечили. Они не устанавливают seed, не сбрасывают состояние базы и не фиксируют часы. Мониторы учитывают совместимость provenance и полноту событий. Сравнивайте первый и окончательный исходы, номер попытки, версии исходников и условия запуска. [Контракты мониторов](https://github.com/Artem7898/flakydetector/blob/main/docs/MONITORS.md)

| Подкоманда `flakydetector-evidence` | Назначение |
| --- | --- |
| `run --env-id ID --image ID --seed-id ID -- <pytest args>` | Запускает доверенные тесты, записывает уникальный запуск и рассчитывает решение по исходам. |
| `report [--output FILE] [--policy FILE]` | Строит отчёт с наблюдениями, попытками и метриками. При наличии политики показывает решение по порогам. |
| `export --output FILE` | Постранично экспортирует JSONL без traceback. |
| `ingest FILE` | Загружает JSONL в локальную SQLite, учитывая дубликаты. |
| `upload --url URL` | Передаёт события в API. Для удалённого сервера требуются HTTPS, `--allow-remote` и токен в `FLAKY_API_TOKEN`. |
| `quarantine` | Создаёт запись для точного node ID и хеша исходника с владельцем, обоснованием, утверждением и сроком действия. |
| `prune --retention-days DAYS` | Удаляет старые execution events текущего workspace. Укажите срок хранения перед запуском. |

Общие параметры `--db`, `--repo` и `--workspace` указывайте **до** подкоманды. В панели выберите тот же workspace и репозиторий. Одно событие ограничено 256 КиБ. Для воспроизведения истории действуют пределы 10 000 событий и 4 МБ сохранённого JSON. При превышении используйте постраничный экспорт. До передачи событий проверьте, что node ID и имена параметров не раскрывают чувствительные данные. [Безопасность и данные](RU-Security-and-Data) · [Контракт карантина](https://github.com/Artem7898/flakydetector/blob/main/docs/QUARANTINE.md)
