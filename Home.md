# FlakyDetector

[[Русский|RU-Home]]

FlakyDetector helps developers investigate flaky Python tests. Its static analyzer identifies code patterns worth reviewing, and its optional pytest recorder captures what happened during test runs. Use the CLI, web dashboard, or GitHub Action to run static analysis. Enable the recorder in your own pytest runs to collect execution evidence.

## Find your starting point

- Install the project, start the dashboard, or check the API. [[Quick start|Quick-Start]]
- Follow how the application processes source code and execution events. [[Architecture|Architecture]]
- Scan with the CLI, compare findings against a baseline, and record test executions. [[CLI and runtime evidence|CLI-and-Runtime]]
- Integrate with the analysis and event endpoints. [[API reference|API]]
- Deploy, diagnose, and upgrade the service. [[Operations|Operations]]
- Configure credentials, control access to source, and manage stored data. [[Security and data|Security-and-Data]]
- Run development checks and investigate a CI failure. [[Development and CI|Development-and-CI]]
- Review the security fixes and their verification. [[Security audit|Security-Audit]]

## Interpret the results

| Result | What it tells you | Where to find it |
| --- | --- | --- |
| Static finding | The analyzer matched a pattern at a source location. Examples include fixed delays and mutable state shared through a fixture. | Dashboard analysis, CLI output, and SARIF |
| Execution event | The recorder observed a pytest phase or attempt in the recorded environment. | Dashboard runtime history and `flakydetector-evidence` |
| Cause hypothesis | A possible explanation to investigate by reviewing the code, dependencies, and comparable runs. | Test investigation and optional advisory tooling |

The `no_known_risk` verdict means the analyzer found no supported risk pattern in the inputs it processed. Rule and model scores are uncalibrated. A test that passes on retry provides evidence of a change in outcome. To establish the cause, check its dependencies and repeat the test under controlled conditions.

## Versions and upgrades

This wiki covers **FlakyDetector 0.2.3**. The HTTP analysis response and feature semantics use schema **3.0.0**. Update the dashboard and API together. Runtime events, database components, and SARIF have separate version numbers. Back up the database and configuration before upgrading.

[Repository](https://github.com/Artem7898/flakydetector) · [Changelog](https://github.com/Artem7898/flakydetector/blob/main/CHANGELOG.md) · [Capability matrix](https://github.com/Artem7898/flakydetector/blob/main/docs/CAPABILITY_MATRIX.md) · [Migration from earlier versions](https://github.com/Artem7898/flakydetector/blob/main/docs/MIGRATION_0.2.2.md)
