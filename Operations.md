# Deployment and operations

[Читать по-русски](RU-Operations)

Use Linux, Python 3.12 or 3.13, and Node.js 22.12 or later on the Node 22 line for development. The repository provides a multi-stage Docker build and a Compose configuration that serve the compiled dashboard and API together. [Development setup](Quick-Start) · [Architecture](Architecture)

## Run with Docker Compose

Install Docker Compose v2 and run these Bash commands at the repository root. For a persistent deployment, supply the token from your secret manager and keep it available to the service across restarts.

```bash
export FLAKY_API_TOKEN="$(python3 -c 'import secrets; print(secrets.token_urlsafe(32))')"
docker compose up --build -d
docker compose ps
curl --fail-with-body -sS http://127.0.0.1:8001/health
curl --fail-with-body -sS http://127.0.0.1:8001/ready
```

Open `http://127.0.0.1:8001` and enter the token under **API access token**. The dashboard and API share an origin. The container listens on port `8000` and Compose publishes it to host loopback on `8001`. If that host port is in use, choose a free loopback port in your Compose configuration and keep the container port at `8000`. For a separate development dashboard, point the Vite `/api` proxy at the API's actual address.

Compose uses the `detector-data` volume for `/app/data/evidence.db`. The service runs as an unprivileged user with a read-only root filesystem, a `tmpfs` for `/tmp`, memory and PID limits, and all Linux capabilities dropped. `docker compose stop` stops the service and preserves the volume. Reserve `docker compose down -v` for deliberate removal of the volume and its data.

Check the complete path by analyzing a small test and requesting history for a `repo` with an authorized token. `/health` reports the product version and `/ready` reports core service readiness. Check database access, full analysis, and an optional model separately. [API smoke checks](API) · [Dockerfile](https://github.com/Artem7898/flakydetector/blob/main/Dockerfile)

## Profiles and settings

| Variable | Purpose | Default |
| --- | --- | --- |
| `FLAKY_PROFILE` | `local` trusts loopback operators when no credentials are configured. `shared` requires explicit remote opt-in and authentication. | `local` |
| `FLAKY_ALLOW_REMOTE` | Set to `1` to allow shared mode. To bind the supported launcher to an external address, also pass `--allow-remote`. | `0` |
| `FLAKY_API_TOKEN` | Operator token with full permissions for the `local` workspace. Shared mode requires at least 32 characters. | Unset |
| `FLAKY_CREDENTIALS_FILE` | Path to a JSON file containing SHA-256 token digests and grants. The launcher accepts `--credentials-file`. | Unset |
| `FLAKY_EVIDENCE_DB` | Path to SQLite. The service needs access to write both the file and its directory. `--evidence-db` overrides the variable. | Unset |
| `FLAKY_SOURCE_MODE` | `disabled` or `redacted`. The launcher accepts `--source-mode`. | `disabled` |
| `FLAKY_SOURCE_TTL_SECONDS` | Validity period for a source-view grant. | 300 s |
| `FLAKY_TIMEOUT_SECONDS` | Hard wall-clock limit for analysis. | 30 s |
| `FLAKY_WORKER_CPU_SECONDS` | CPU time limit for the analysis process. | 20 s |
| `FLAKY_WORKER_MEMORY_MB` | Address-space limit for the analysis process. | 1,024 MiB |
| `FLAKY_MODEL_PATH` | Path to a reviewed, compatible model artifact. Static rules also work without a model. | Unset |
| `FLAKY_RAG_PATH` | Path for an optional index. Shared HTTP retrieval is disabled. | Unset |

Use one workspace per shared instance, distinct scoped tokens for clients, and TLS at the ingress. Configure ingress limits for request rate, concurrency, body size, and upload time. Each API process admits four body-bearing requests at once and allows 30 seconds for each body to arrive. Analysis workers have separate limits.

For a dashboard on another origin, set the exact allowed origins through `Settings.cors_origins` in your ASGI integration and test with the actual browser and TLS terminator. The defaults list local Vite origins. The application also accepts POST Origins that match the request's base URL as the application sees it. The supported launcher disables trust in forwarded headers. CORS preflight validates the browser request policy and the subsequent API call authenticates separately. [Security profiles and data handling](Security-and-Data)

## Back up and upgrade

SQLite uses WAL. Use SQLite's backup API to get a consistent copy of a live database. Run this example where the database is accessible and create the restricted backup directory beforehand.

```bash
umask 077
python3 - /path/to/evidence.db /path/to/backups/evidence-before-upgrade.db <<'PY'
from contextlib import closing
from pathlib import Path
import sqlite3
import sys

source, destination = map(Path, sys.argv[1:])
with destination.open("xb"):
    pass
with closing(sqlite3.connect(source.resolve().as_uri() + "?mode=ro", uri=True)) as src:
    with closing(sqlite3.connect(destination)) as dst:
        src.backup(dst)
        if dst.execute("PRAGMA integrity_check").fetchone() != ("ok",):
            raise SystemExit("Backup integrity check failed")
PY
```

For Compose, make the volume accessible to the backup process with appropriate permissions. For a cold backup, stop the service and other writers and preserve the consistent SQLite file set. Test recovery on a separate instance. Keep routing and access configuration with the recovery procedure and store secret values in the secret manager.

Test an upgrade on a separate installation using a copy of the database. Verify dashboard and API compatibility, allowed and denied access, history, import, export, and source views. Reinstall from the lockfiles and use `docker compose build --no-cache` to fetch signed Debian updates during a clean rebuild. Review file permissions on existing databases and backups and assign distinct bearer tokens before restarting. When rolling back, restore compatible versions of the dashboard, server, model, and database together. Preserve newer events and audit records separately. [Migration to 0.2.3](https://github.com/Artem7898/flakydetector/blob/main/docs/MIGRATION_0.2.3.md) · [Security audit upgrade checklist](Security-Audit)

If upgrading from a release before 0.2.2, legacy records stay in their original schema. Collect new test runs for provenance version 4. If model feature semantics changed, regenerate the reviewed dataset and train and evaluate a compatible model before enabling it. [Migration to 0.2.2](https://github.com/Artem7898/flakydetector/blob/main/docs/MIGRATION_0.2.2.md)

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Service does not start | Inspect `docker compose ps` and `docker compose logs --tail 100 backend`. Verify token length, distinct values for operator and scoped grants, credential-file readability, and host port availability. |
| Dashboard loads but API requests fail | Match the Vite proxy target to the API port. Check `/health` directly and `/api/docs` through the dashboard origin. After an upgrade, rebuild the image or restart Vite and reload the page. |
| 401 or 403 | Check the token, workspace, scopes, and Origin. After token rotation, restart the service and enter the new token in the dashboard. Obtain a fresh source view before exporting with the new token. |
| 408 while uploading | The body did not arrive within 30 seconds. Check upload rate and ingress timeouts, or send smaller inputs. |
| History returns 503 | Set `--evidence-db` or `FLAKY_EVIDENCE_DB`. An accessible empty database returns an empty event array from `GET /api/v1/events?repo=example`. |
| Database is unavailable or locked | Check the path, directory permissions, volume, disk space, and concurrent SQLite writers. Create a backup before recovery work. |
| Analysis returns 503 | Read the response to identify body admission or analysis capacity exhaustion. Reduce concurrency and retry with backoff. Each API process allows up to two analysis workers. |
| Analysis returns 504 or a partial result | Reduce the input set and keep the relevant `conftest.py` files. Check diagnostics and worker limits. Size any changes for the host and container budgets. |
| `Optional model unavailable` | Check that the ML dependencies are installed, the model and manifest are compatible, the files are readable, and worker limits fit the model. Static rule analysis remains available. |
| Monitors or metrics return 413 | Replay exceeded 10,000 events or 4 MB of stored JSON. Follow the evidence cursor, export pages, and use a bounded offline window. Inspect legacy rows offline if a single row exceeds a page. |

[CLI and runtime](CLI-and-Runtime) · [Development and CI](Development-and-CI) · [Home](Home)
