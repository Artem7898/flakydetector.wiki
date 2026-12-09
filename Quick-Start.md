# Quick start

[[Русский|RU-Quick-Start]]

Use Linux with Python 3.12 or 3.13 and `uv`. For the dashboard, install npm and Node.js **22.12 or later in the 22.x line**. The static analyzer runs locally using built-in rules. It works with source files alone.

## Analyze one file

Use the project checkout provided by your environment, or clone the repository.

```bash
git clone https://github.com/Artem7898/flakydetector.git
cd flakydetector
uv sync --locked
```

From the project root, create a temporary test and analyze it.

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

Expect status `ok` and finding `FD-TIME-001` for the fixed delay. The analyzer parses the test as source and reports the matched rule. For CI, save the report with `--format sarif` and set the severity threshold with `--fail-on`. An incomplete scan exits with code 2 even when `--fail-on none` is set. [[CLI options and exit codes|CLI-and-Runtime]]

## Run the API and dashboard from source

In the first terminal, from the project root, install the API dependencies and start the server. The database option enables execution history. Static analysis also works without a database.

```bash
uv sync --locked --extra api
uv run --frozen flakydetector-serve --host 127.0.0.1 --port 8001 \
  --evidence-db "$HOME/.local/share/flakydetector/evidence-v4.db"
```

In a second terminal, from the project root, install the locked frontend dependencies and start Vite.

```bash
cd dashboard_frontend
npm ci --ignore-scripts
npm run dev -- --host 127.0.0.1 --strictPort
```

Open `http://127.0.0.1:3000`. Vite forwards `/api` to port 8001. If your environment assigns a different API port, update the Vite proxy target to match. Swagger UI is available on the API port at `/api/docs`.

Check the API version and submit the example through the dashboard proxy.

```bash
curl --fail --silent --show-error http://127.0.0.1:8001/health
curl --fail --silent --show-error http://127.0.0.1:3000/api/v1/analyze \
  -H 'Content-Type: application/json' \
  --data-binary @- <<'JSON'
{"file_path":"test_delay.py","file_content":"import time\n\ndef test_delay():\n    time.sleep(1)\n"}
JSON
```

On version 0.2.3, the health response includes `"status":"alive"` and `"version":"0.2.3"`. The analysis response includes status `ok` and finding `FD-TIME-001`. In a managed cloud workspace, substitute the API and dashboard ports listed in the environment's startup instructions. [[API reference|API]]

## Analyze files and import history

- **Paste code** accepts Python source. Paste the example above, run the analysis, and open the finding.
- **File / ZIP** accepts one `.py` file up to 1,000,000 bytes or one `.zip` archive up to 10,000,000 bytes. To analyze several files, create a ZIP containing the relevant tests and `conftest.py` files with their relative paths intact. The dashboard validates the file after selection or drag-and-drop.
- **Import execution history** accepts recorder `.jsonl` files. To view the imported events, select the same workspace and repository identity used by the recorder. [[Record and import execution evidence|CLI-and-Runtime]]

## Run with Docker Compose

Install Docker with Compose v2 to serve the built frontend and API on one port. From the project root, generate a bearer token and start the service.

```bash
export FLAKY_API_TOKEN="$(python3 -c 'import secrets; print(secrets.token_urlsafe(32))')"
docker compose up --build -d
curl --fail --silent --show-error http://127.0.0.1:8001/ready
```

If another local instance is using port 8001, stop that instance first. Open `http://127.0.0.1:8001` and enter the generated token in the dashboard. Compose binds the published port to loopback, runs in the authenticated `shared` profile, and stores evidence in the `detector-data` named volume. Keep the token out of source control and logs. Run `docker compose down` to stop the service and retain the volume.

[[Operations and troubleshooting|Operations]] · [[Security and data|Security-and-Data]] · [Repository README](https://github.com/Artem7898/flakydetector/blob/main/README.md)
