# Development and CI

[Русская версия](RU-Development-and-CI)

For the supported FlakyDetector 0.2.3 development workflow, use Linux, Python 3.12 or 3.13, Node.js 22.12 or later in the 22 series, and uv. GitHub Actions uses uv 0.12.18. Run commands from the repository root unless the command changes to the frontend directory.

## Local checks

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

`pytest-rerunfailures` enables the retry integration scenarios. Use the release matrix to verify both supported pytest versions with the required plugins installed. The matrix treats missing plugins as errors. [CI workflow](https://github.com/Artem7898/flakydetector/blob/main/.github/workflows/flaky_detection.yml)

## Release verification

| Job | What it checks |
| --- | --- |
| **Package source** | Builds a ZIP from the allowed tracked files and checks its contents, required files, version, and SHA-256 manifest. |
| **Verify artifact** | Extracts the same ZIP under Python 3.12 and Python 3.13. Checks the locked installation, Ruff, Pyright, pytest, Sphinx, the SARIF schema, Python packaging, the installed wheel, the frontend, Docker, and source integrity. |
| **Runtime** | Tests Python 3.12 and 3.13 with pytest 9.0.3 and 9.1.0 in separate environments with xdist, rerunfailures, and asyncio. |
| **CI gate** | Requires packaging, both artifact checks, and the whole runtime matrix to pass. |

Reproduce the release verification locally with Docker available.

```bash
python scripts/build_release.py --output artifacts/flakydetector-source.zip
python scripts/check_release.py artifacts/flakydetector-source.zip
python scripts/verify_release.py artifacts/flakydetector-source.zip \
  --output artifacts/verification-3.12 --python 3.12
```

Run the same archive with `--python 3.13` and a separate output directory for the second Python version. A run with `--without-docker` reports `partial` when the remaining checks pass. Use the archive and manifest hashes in `verification.json` to associate a report with its exact ZIP. When rebuilding from an extracted source release, the existing release manifest supplies the file inventory.

## Diagnosing a failed artifact check

1. Open the affected **Verify artifact** job and find **Verify final ZIP, installed wheel and real container**. The end of the step lists the failed checks. Find the first check block with a nonzero exit code.
2. Open `verification.json` in the `evidence-3.12` or `evidence-3.13` artifact. Its `checks` array gives the check names and statuses. The corresponding `*.txt` files contain command output.
3. For a `sarif-schema` failure, check the response from the pinned OASIS schema source and the SHA-256 result. For an offline run, pass `--schema /path/to/reviewed-schema.json` to `scripts/validate_sarif.py`.
4. For an `installed-wheel` failure, install the built wheel in a separate environment and run the wheel checks there. For a `container` failure, inspect `container.json` and the build and smoke-test output.
5. Repeat the verification against the same ZIP and Python version. Write the new report to a separate directory for comparison.

## Using the Action in another repository

Use a `pull_request` workflow with the composite action pinned to a reviewed FlakyDetector commit. To compare with a baseline, pass the exact `github.event.pull_request.base.sha` and make that commit available in the checkout. Review the policy result, artifact creation, and Code Scanning ingestion independently. The default artifact can include a diagnostic SARIF file from an incomplete scan. Code Scanning uploads require a completed scan with exit code 0 or 1.

Grant `security-events: write` according to the repository policy when uploading to Code Scanning. Set `upload-sarif: 'false'` for artifact-only reporting. [Workflow example and requirements](https://github.com/Artem7898/flakydetector/blob/main/docs/SARIF_ACTION.md)

## Dependency audits

Audit the Python lock through a vulnerability advisory source that covers the optional extras as well as the default installation. In `dashboard_frontend`, run `npm audit --package-lock-only` to check the complete npm lock. Keep the affected versions, advisory IDs, and validation results with the update. [Security audit](Security-Audit) · [Repository audit notes](https://github.com/Artem7898/flakydetector/blob/main/docs/security_audit.md)
