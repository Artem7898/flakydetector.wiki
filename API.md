# HTTP API

[Русская версия](RU-API)

FlakyDetector 0.2.3 serves interactive Swagger documentation at `/api/docs` and the OpenAPI document at `/api/openapi.json`. Check the installed product version in `GET /health` or OpenAPI's `info.version`. The route prefix `/api/v1`, analysis response schema `3.0.0`, and execution event schema `1` evolve independently. Upgrade the dashboard and API together.

## Authentication and workspace

All routes in the tables use the `/api/v1` prefix and accept the `workspace` query parameter, which defaults to `local`. When authentication is configured, send `Authorization: Bearer <token>`. The server checks the token's permissions in the selected workspace. Events in an import must use that same workspace. A local server with no configured credentials grants operator access to loopback clients. Configured browser origins can complete a valid CORS preflight without a token. The actual API request still requires its token and permissions. [Security profiles and credentials](Security-and-Data)

Use `GET /health` for process health and `GET /ready` for core readiness. Both routes are outside `/api/v1` and accept requests without a token, subject to the local Host policy. A model status of `configured-not-prevalidated` means the server will validate the model when a worker loads it. Use a history route to verify SQLite access. [Operations](Operations)

## Static analysis

| Method and path | Body and parameters | Permissions |
| --- | --- | --- |
| `POST /analyze` | JSON with `file_content`, a relative `file_path` (default `test_sample.py`), and optional `log_content` and `use_ml_classifier`. | `analyze`, `findings:read` |
| `POST /analyze/file` | Multipart request with one `file` field and a `.py` filename. The `use_ml` query parameter defaults to `false`. | `analyze`, `findings:read` |
| `POST /analyze/directory` | Multipart request with one `file` field containing a ZIP archive. Include test files and their relevant `conftest.py` files with the original relative paths to resolve fixture relationships. The `use_ml` query parameter defaults to `false`. | `analyze`, `findings:read` |

Run this example against the local API. Set `base` to the actual listen address and port. Add an authorization header when the server requires a token.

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

Expect `status: "ok"` and rule `FD-TIME-001` in `findings`. To upload an existing file, run `curl --fail-with-body -sS -F 'file=@tests/test_sample.py' "$base/api/v1/analyze/file"`.

### Interpret the response

- `analysis_id` identifies the result and `request_fingerprint` identifies the analyzed input. `source_digests` contains original file hashes.
- `status` can be `ok`, `partial`, or `error`. HTTP 200 can carry a partial result. Read `diagnostics` alongside `files_selected`, `files_parsed`, and `files_rejected`.
- `findings` contains the canonical static findings. Each has an identity, rule ID and version, severity, location, related `test_nodeids`, facts, limitations, and suggested experiments. `unique_risk_locations` counts code locations, `tests_with_risk` counts candidate tests, and `evidence_links` counts associations with findings or log anomalies.
- `test_candidates` comes from static discovery. `collected_tests: null` means the server did not run pytest collection.
- `risk_detected` means analysis found a static risk. Recorded attempts and monitors provide observed execution evidence. `model_score`, when present, is the model's raw score. A `null` `calibrated_probability` indicates no calibrated probability is available.
- All three analysis routes accept `include_source=true`. The server returns `source_snapshots` when source mode is `redacted` and the token has `source:read`. Check `source_access` for the outcome.

[Architecture and analysis model](Architecture)

### Export a result

`POST /export` accepts the complete `AnalysisResponse` as `analysis` and a `format` of `json` or `sarif`. The query parameter `workspace` must match `analysis.workspace`. The JSON response contains `classification` and `analysis`. SARIF returns a SARIF 2.1.0 object without source.

```bash
python -c 'import json; print(json.dumps({"format": "sarif", "analysis": json.load(open("analysis.json"))}))' \
  | curl --fail-with-body -sS "$base/api/v1/export" \
      -H 'Content-Type: application/json' --data-binary @- > analysis.sarif
```

The default JSON export excludes source. Exporting redacted source requires `export`, `source:read`, the same credential that obtained the view, the complete unchanged response with a valid `source_grant`, and the request fields `include_source: true` and `confirm_source: true`. Reanalyze after expiry, credential rotation, or a server restart. [Source handling](Security-and-Data)

## Execution history, monitors, and metrics

Configure `--evidence-db` or `FLAKY_EVIDENCE_DB` for the history routes. The `ExecutionEvent` and `Provenance` schemas describe payload fields. Event timestamps must carry a time zone. Ordinary HTTP ingestion accepts `pytest` collector events with no external `corroboration_id`.

| Method and path | Request and response | Permission |
| --- | --- | --- |
| `POST /events` | `{"events":[...]}`, up to 2,000 events per request and 256 KiB of serialized JSON per event. Returns `added` and `duplicates`. Resubmitting the same event is idempotent. Changing the payload for an existing ID in the same workspace returns 409. | `events:write` |
| `GET /events` | Requires `repo`. `cursor` defaults to 0. `limit` defaults to 1,000 and accepts up to 10,000. The stored JSON page budget is 4 MB. Continue with `next_cursor` even if a page contains fewer items than requested. `null` means the last page. | `events:read` |
| `GET /monitors` | Requires `repo`. Returns `observations` and reconstructed `attempts`. `insufficient_evidence` indicates too little comparable evidence. | `events:read` |
| `GET /stats/{repo}` | Returns `metrics` with defined populations and exploratory `change_points`. The path accepts repositories such as `owner/project`. | `events:read` |

```bash
curl --fail-with-body -sS --get "$base/api/v1/events" \
  --data-urlencode 'repo=owner/project' --data-urlencode 'limit=50'
```

Monitor and stats replay accepts up to 10,000 events and 4 MB of stored JSON. On 413, export pages and process a bounded window offline. A legacy row over 4 MB requires offline database inspection. Recorder JSONL can be loaded through the dashboard or CLI. [Recording and replay](CLI-and-Runtime)

## Quarantine and finding lifecycle

| Method and path | Body and response | Permission |
| --- | --- | --- |
| `POST /quarantine` | `repo`, `nodeid`, `source_hash`, `owner`, `issue`, `reason`, and `ttl_days` from 1 to 30 (default 7). The server sets the approver and dates. | `quarantine:write` |
| `GET /quarantine` | Requires `repo`. Returns `entries`. | `events:read` |
| `POST /quarantine/{entry_id}/renew` | `expected_version`, `reason`, and `ttl_days`. Returns the updated entry. | `quarantine:write` |
| `POST /quarantine/{entry_id}/revoke` | `expected_version` and `reason`. Returns the revocation. | `quarantine:write` |
| `GET /quarantine/{entry_id}/audit` | Returns an ordered history with version, actor, time, and entry. | `events:read` |
| `POST /lifecycle` | Appends a finding lifecycle event. The server sets `actor` and `workspace` and returns `added`. Independent review attestations require a verified offline workflow. | `lifecycle:write` |

If renewal or revocation returns 409, fetch the current version and confirm the decision still applies. Supply a reason between 10 and 2,000 characters. [Quarantine contract](https://github.com/Artem7898/flakydetector/blob/main/docs/QUARANTINE.md) · [Lifecycle model](https://github.com/Artem7898/flakydetector/blob/main/src/flakydetector/governance/lifecycle.py)

## Errors

| HTTP | What to check |
| --- | --- |
| 400 | Use a loopback Host in the local profile. For CORS preflight, check the configured origin, requested method, and headers. |
| 401 | Supply a valid bearer token. |
| 403 | Check the permission, workspace, Origin, or source grant. Verified offline attestation is required for independent reviews. |
| 408 | The request body exceeded the 30-second receive deadline. |
| 409 | The event ID or quarantine version conflicts with stored data. Retry an event with its original payload. |
| 410 | The source view expired. Reanalyze to obtain a new view. |
| 413 | A request, file, event, page, or replay exceeded its configured limit. |
| 422 | Check the request schema and input type. An analysis error can carry a structured result in `detail`. Validation errors omit submitted values. |
| 503 | Check whether the body or analysis worker limit was reached, SQLite history is configured, or the feature is available. `GET /features/importance` and `GET /search_similar` return 503 after checking `findings:read`. |
| 504 | The analysis worker reached its hard deadline. Reduce input size and review worker settings. |

[Quick start](Quick-Start) · [Operations](Operations) · [Development and CI](Development-and-CI)
