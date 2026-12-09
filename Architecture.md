# Architecture

[[Русский|RU-Architecture]]

FlakyDetector combines a Python static analyzer with a system for collecting and evaluating pytest execution events. The web dashboard uses the HTTP API for both. The analysis CLI and execution-evidence CLI can run independently of the web server.

```mermaid
flowchart LR
    UI["React / Vite dashboard"] --> API["FastAPI"]
    API --> Worker["ProcessSupervisor and Linux worker"]
    Scan["flakydetector CLI"] --> Rules["AnalyzeService"]
    Scan -->|"--isolated"| Worker
    Worker --> Rules
    Rules --> Findings["Findings and diagnostics"]
    Findings --> Reports["JSON / SARIF / text"]
    API --> Store["SQLite event store"]
    Pytest["pytest + flaky-trail"] --> Ledger["Local recorder database"]
    Ledger --> Evidence["flakydetector-evidence"]
    Evidence -->|"HTTP upload"| API
    Evidence -->|"JSONL export"| UI
    Store --> Runtime["Monitors, statistics, and quarantine"]
    Runtime --> API
```

Python component paths below are relative to `src/flakydetector/`. The frontend lives in `dashboard_frontend/` at the repository root.

## Static analysis

| Component | Responsibility |
| --- | --- |
| `input.py` | Reads supported inputs, normalizes paths, bounds ZIP size and contents, and reports input problems. |
| `analyzer/` | Parses the abstract syntax tree (AST), finds test candidates and patterns, and resolves supported fixture dependencies. Selected checks reason about calls and mocks. |
| `application.py` | Combines AST patterns, fixtures, and available log evidence into an `AnalysisResponse` containing per-test results, shared findings, and unattributed signals. |
| `models/domain.py` | Defines typed contracts for results, diagnostic messages, locations, and findings. |
| `reporting/` | Defines the rule catalog and finding identities, compares results against a trusted baseline, and emits SARIF. |
| `security/` | Applies access and source-disclosure policies to analysis responses. |
| `classifier/` | Defines the feature vector and loads optional compatible CatBoost models. Rules are the default analysis backend. |

The analyzer approximates pytest's view of the tests by reading source files. It builds an AST without importing test modules or invoking pytest collection. Preserve relative paths so it can locate ancestor `conftest.py` files. A finding in a shared fixture may apply to several tests. The unique finding count measures distinct issues, while the candidate count measures test definitions identified from source.

Text logs are attributed by full pytest node ID, including the path and qualified name. Ambiguous names remain unattributed. Matching a parametrized execution to its source definition helps with code review. Runtime evidence retains the separate execution ID.

Diagnostics identify gaps in coverage, such as a syntax error or an unresolved fixture dependency. If analysis requests an incompatible or unavailable model, it can fall back to rules and report the reason. Dynamic imports, pytest plugins, arbitrary call chains, and custom collection can exceed what the analyzer resolves from source. [Rule catalog](https://github.com/Artem7898/flakydetector/blob/main/docs/RULES.md) · [Capability matrix](https://github.com/Artem7898/flakydetector/blob/main/docs/CAPABILITY_MATRIX.md)

## HTTP request handling

1. `dashboard/main.py` configures FastAPI and enforces profile, authentication, and origin checks before admitted uploads are buffered. Body buffering has separate concurrency, size, and time limits. Endpoints in `dashboard/routes.py` check the required scope and workspace grant.
2. `workers/supervisor.py` accepts up to two concurrent analyses per server process. Each runs in a separate Linux process with a restricted environment and a temporary working directory. `workers/child.py` applies CPU and address-space limits. The supervisor bounds output and terminates the process group when the deadline is exceeded.
3. The worker returns a structured result, and the API applies the source-disclosure policy before responding. In the default mode the worker omits source snapshots. In `redacted` mode the API requires an explicit request and the corresponding permissions before disclosing redacted source.

Process limits bound analysis resource use. Restrict filesystem and network access separately through the deployment. A `shared` instance serves one workspace. [[API reference|API]] · [[Security and data|Security-and-Data]]

## Execution evidence

| Component | Responsibility |
| --- | --- |
| `pytest_flaky_trail/` | Opt-in pytest plugin that records execution phases and attempts in a local database. |
| `runtime/models.py`, `runtime/store.py` | Define versioned events, store them idempotently, detect conflicting duplicates, and read events by workspace and repository. |
| `runtime/cli.py`, `runtime/upload.py` | Produce reports, export JSONL, upload events, and maintain the database. |
| `runtime/monitors.py` | Replays observations from recorded events and takes the comparability of test conditions into account. |
| `governance/`, `intelligence/` | Implement quarantine policy and lifecycle history, and compute metrics with defined denominators. |
| `dashboard_frontend/` | Presents the analysis and import forms, findings, execution history, and evidence limitations. |

Runtime events have their own schema independently of the legacy ledger. Submitting the same event and content again leaves the stored event unchanged. The same identifier with different content is a conflict. Use the same workspace and repository identity in the recorder, API, and dashboard.

Monitors compare recorded attempts using available provenance. Image, seed, and external-service labels describe conditions that the test infrastructure controls. Collection order and worker scheduling describe different stages of a run. Quarantine changes how an outcome is treated by the post-execution gate. The source record of that outcome remains available.

[Monitors and comparability](https://github.com/Artem7898/flakydetector/blob/main/docs/MONITORS.md) · [Quarantine lifecycle](https://github.com/Artem7898/flakydetector/blob/main/docs/QUARANTINE.md) · [[CLI and runtime evidence|CLI-and-Runtime]]
