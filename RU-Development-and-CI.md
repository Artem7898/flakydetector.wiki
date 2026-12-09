# Разработка и CI

[English](Development-and-CI) · Русский

Для типового цикла разработки используйте Linux, Python 3.12 или 3.13, Node.js 22.12 или новее в ветке 22 и uv. GitHub Actions закрепляет uv на `0.12.18`. Выполняйте команды из корня репозитория, кроме явно обозначенных команд фронтенда.

## Локальные проверки

```bash
uv sync --locked --extra api --extra dev --extra ml --extra github --extra docs
uv run --frozen ruff check .
uv run --frozen ruff format --check .
uv run --frozen pyright
uv run --frozen --with pytest-rerunfailures==16.7 pytest -q --cov=flakydetector
uv run --frozen python -m sphinx -n -W --keep-going -b html docs docs/_build/html
uv run --frozen python scripts/validate_sarif.py

(
  cd dashboard_frontend
  npm ci --ignore-scripts
  REQUIRE_RENDER_TESTS=1 npm test
  npm run build
)
```

Плагин `pytest-rerunfailures` подключается для проверки интеграционных сценариев повторного запуска. Успех тестов с пропусками не подтверждает работу этих сценариев. Для выпуска используйте отдельную матрицу версий pytest, где отсутствие обязательных плагинов приводит к ошибке. [Workflow проекта](https://github.com/Artem7898/flakydetector/blob/main/.github/workflows/flaky_detection.yml)

## Как проверяется релиз

| Задание | Что проверяет |
| --- | --- |
| **Package source** | Создаёт ZIP из отслеживаемых Git файлов или по манифесту распакованного релиза и проверяет содержимое, обязательные файлы, версию и манифест SHA‑256. |
| **Verify artifact** | Распаковывает тот же ZIP на Python 3.12 и 3.13. Проверяет фиксированные зависимости, Ruff, Pyright, pytest, Sphinx, схему SARIF, сборку Python, установленный wheel, фронтенд, Docker и целостность исходных файлов. |
| **Runtime** | Проверяет Python 3.12 и 3.13 с pytest 9.0.3 и 9.1.0, xdist и rerunfailures в отдельных окружениях. |
| **CI gate** | Требует успеха упаковки, обеих проверок артефакта и всей runtime-матрицы. |

Локальное воспроизведение с реальным Docker:

```bash
python scripts/build_release.py --output artifacts/flakydetector-source.zip
python scripts/check_release.py artifacts/flakydetector-source.zip
python scripts/verify_release.py artifacts/flakydetector-source.zip \
  --output artifacts/verification-3.12 --python 3.12
```

Для второй версии Python передайте `--python 3.13` и новый каталог результата. `--without-docker` даёт частичную проверку с результатом `partial` при успехе остальных шагов. Хеши ZIP и манифеста сохраняются в `verification.json`. Сопоставляйте их с конкретным архивом.

## Диагностика Verify artifact

1. Откройте задание упавшей версии Python, затем шаг **Verify final ZIP, installed wheel and real container**. Найдите первый блок с ненулевым `exit`.
2. В артефакте `evidence-3.12` или `evidence-3.13` откройте `verification.json`. Поле `checks` содержит имена и статусы. Одноимённые файлы `*.txt` содержат вывод проверок.
3. Если упал `sarif-schema`, проверьте HTTP-ответ при загрузке официальной схемы и сообщение о SHA‑256. Для проверки без сети передайте `--schema /path/to/reviewed-schema.json`.
4. Если упал `installed-wheel`, воспроизведите установку из собранного wheel в отдельном окружении. Если упал `container`, прочитайте `container.json` и вывод его шагов сборки и smoke-теста.
5. Повторите исходную команду на том же ZIP и версии Python. Сохраните отчёт нового запуска отдельно, чтобы сравнить результаты.

## Подключение к другому репозиторию

В рабочем процессе `pull_request` используйте составной Action с закреплённым проверенным SHA FlakyDetector. Для сравнения с baseline передайте точный `github.event.pull_request.base.sha` и обеспечьте наличие базового коммита в checkout. Пропуск новых находок, доступность SARIF-файла и его приём Code Scanning проверяются по отдельным результатам.

Для выгрузки SARIF в Code Scanning настройте `security-events: write` согласно правилам репозитория. Для локального артефакта используйте `upload-sarif: 'false'`. [Пример workflow и требования](https://github.com/Artem7898/flakydetector/blob/main/docs/SARIF_ACTION.md)
