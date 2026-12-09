# CLI and runtime evidence

[Русская версия](RU-CLI-and-Runtime)

Use `flakydetector` to analyze a Python file, a directory, or a ZIP archive. Use `flakydetector-evidence` to work with events captured during pytest runs. Run the commands from the project root or pass absolute paths. This page covers FlakyDetector 0.2.3.

## Static analysis

```bash
uv run --frozen flakydetector tests --project-root . --isolated \
  --format sarif --output artifacts/flakydetector.sarif --fail-on high
```

| Option | Purpose |
| --- | --- |
| `--project-root DIR` | Sets the root for paths in the report. The scan target must be inside it. |
| `--isolated` | Runs the analysis in a separate Linux process with time and resource limits. |
| `--format text\|json\|sarif` | Selects the output format. Text is the default. SARIF contains findings and location metadata, with source content omitted. |
| `--output FILE` | Writes the report to a file. The default output is stdout. |
| `--fail-on none\|low\|medium\|high\|critical` | Sets the policy threshold. The default is `high`. |
| `--use-ml`, `--model FILE` | Requests scoring with a compatible model and optionally selects the model file. Static rules also work without a model. |
| `--include-source --confirm-source` | Explicitly requests redacted source in formats that support it. |
| `--summary FILE`, `--github-annotations` | Writes a Markdown summary and emits annotations for CI, respectively. |

Exit code `0` means the scan completed and passed the policy. Code `1` means a finding met or exceeded the blocking threshold. Code `2` indicates an incomplete scan, invalid configuration, or an execution error. `--fail-on none` disables the severity threshold while preserving errors for incomplete analysis. When reviewing a finding, inspect its `rule_id`, location, confidence, and associated tests. [Rule catalog](https://github.com/Artem7898/flakydetector/blob/main/docs/RULES.md)

## Comparing against a baseline

Create a baseline from a reviewed base commit and store it where the pull request author cannot modify it. Use the same project root and scan scope on both sides of the comparison.

```bash
# In the reviewed base checkout
BASE_SHA=$(git rev-parse HEAD)
uv run --frozen flakydetector tests --project-root . \
  --write-baseline /tmp/flaky-baseline.json --revision "$BASE_SHA" \
  --accepted-by reliability-team --fail-on none

# In the checkout under review, keep BASE_SHA set to the reviewed base commit.
uv run --frozen flakydetector tests --project-root . \
  --baseline /tmp/flaky-baseline.json --baseline-revision "$BASE_SHA" \
  --new-only --format sarif --output artifacts/flakydetector.sarif
```

`--new-only` applies the threshold to new and worsened findings and retains the full report in SARIF. A baseline with a mismatched version, base revision, or scope fails validation. A finding can be marked resolved only after a complete, comparable scan. [Baseline and SARIF guide](https://github.com/Artem7898/flakydetector/blob/main/docs/SARIF_ACTION.md)

## Recording pytest events

Enable the recorder with `--flaky-trail` for test suites you are authorized to run. Specify the same repository and workspace across runs, and record identifiers for the service configuration, runner image, and seed set to support comparisons.

```bash
uv run --frozen pytest tests --flaky-trail \
  --flaky-trail-db /tmp/flaky-events.db \
  --flaky-trail-repo owner/project --flaky-trail-workspace local \
  --flaky-trail-env controlled-services-v1 \
  --flaky-trail-image runner-image-v1 --flaky-trail-seed-id fixed-seeds-v1

uv run --frozen flakydetector-evidence --db /tmp/flaky-events.db \
  --workspace local --repo owner/project report --output /tmp/flaky-runtime.json
```

These identifiers describe conditions that you control separately. Configure seeds, database state, and clock behavior before starting the run. Monitors use the recorded provenance and require complete events for comparisons. When comparing attempts, check the first and final outcomes, attempt number, source revisions, and run conditions. [Monitor contracts](https://github.com/Artem7898/flakydetector/blob/main/docs/MONITORS.md)

| `flakydetector-evidence` subcommand | Purpose |
| --- | --- |
| `run --env-id ID --image ID --seed-id ID -- <pytest args>` | Runs trusted tests, records a unique run, and evaluates the observed outcomes against the quarantine policy. |
| `report [--output FILE] [--policy FILE]` | Reports observations, attempts, and metrics. A policy file adds a threshold decision. |
| `export --output FILE` | Exports JSONL page by page with tracebacks omitted. |
| `ingest FILE` | Imports JSONL into local SQLite and deduplicates events by ID and content. |
| `upload --url URL` | Sends events to the API. A remote upload requires HTTPS, `--allow-remote`, and a token in `FLAKY_API_TOKEN` or the environment variable named by `--token-env`. |
| `quarantine` | Registers a precise node ID and source hash with an owner, reason, approval, and expiry. |
| `prune --retention-days DAYS` | Deletes older execution events for the selected workspace. Choose the retention window before running it. |

Pass the shared options `--db`, `--repo`, and `--workspace` **before** the subcommand. In the dashboard, select the same repository and workspace. Keep tokens and sensitive identifiers out of test names and parametrization labels before sharing reports. [Security and data](Security-and-Data) · [Quarantine policy](https://github.com/Artem7898/flakydetector/blob/main/docs/QUARANTINE.md)

## Event size and replay limits

The store accepts up to 256 KiB of canonical JSON per new event. A page can contain up to 10,000 events and 4 MB of stored JSON. Use the response's `next_cursor` to advance until it is null. Reporting that requires the entire history stops if either limit is exceeded. Use paged export and select a bounded offline window in that case. A legacy row above the page limit returns an error and remains intact for offline database inspection. [API reference](API)
