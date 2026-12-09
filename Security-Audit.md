# Security audit and dependency refresh

**Audit date:** 9 December 2026

This page summarizes the FlakyDetector security refresh. It covers the application, package locks, release pipeline, Git history and container base. [Application and dependency changes](https://github.com/Artem7898/flakydetector/pull/13) · [Runtime tooling follow-up](https://github.com/Artem7898/flakydetector/pull/14)

## What changed

- **Access control.** Source export grants now bind to the exact credential that issued them, as well as the subject, workspace, response and expiry. Startup rejects a token reused for both the operator and a scoped grant.
- **Requests and source handling.** Each process admits four requests with bodies and allows 30 seconds for body reception. Cross-origin browser requests can complete a valid preflight before authenticating the request itself. Workers use a bounded anonymous pipe for replies. Full source snapshots are omitted when source views are disabled.
- **Evidence.** New events are limited to 256 KiB each. Pages are limited to 4 MB of stored JSON. Use `next_cursor` to continue. New SQLite files are owner-only, while existing files retain their current permissions. Independent review attestations require an offline verified workflow.
- **Outbound providers.** A remote LLM provider must use HTTPS and requires explicit opt-in. The client blocks redirects. Loopback endpoints are reached directly.
- **Build and release.** Release archives use a Git or prior-release inventory. Incomplete SARIF remains a diagnostic artifact. Code Scanning receives only completed analyses. Actions and base images use immutable references, and the runtime image applies signed Debian updates over HTTPS and removes unused system pip.

## Dependencies and open advisories

| Check | Before | After |
| --- | --- | --- |
| npm registry advisories | 11 affected packages | 0 reported vulnerabilities |
| PyPI per-version advisories | 15 affected packages | 1 affected package across 151 locked package/version pairs |
| Trivy, Linux/amd64 runtime base | 245 package/advisory matches | 187 matches. All 58 with a published Debian fix were removed, including seven high-severity matches. The updated base had 47 high and zero critical matches. |

The frontend uses Axios **1.22.0**, Vite **7.3.8** and esbuild **0.28.2**. Upgrade to **Node.js 22.12 or later on the Node 22 line** before installing the frontend lock. The Python lock includes FastAPI **0.166.0**, Starlette **1.10.0** and protobuf **7.36.2**. Reinstall from the lockfiles, and use the regenerated hashed requirements for Read the Docs.

The dedicated CI matrix uses pytest **9.0.3** and **9.1.0**. The Python package requires pytest 9.0.3 or later when using the recorder extra. Trivy reported zero findings in the 19 Python packages it detected in the final runtime image. [pytest advisory](https://github.com/advisories/GHSA-6w46-j5rx-g56g)

Four advisories remain in optional **ChromaDB 1.5.9**. They concern the Chroma network server. FlakyDetector's offline RAG adapter uses the local persistent client, and the shared RAG endpoint is disabled. Keep Chroma server endpoints outside shared deployments until a patched release is available. [CVE-2026-45829](https://github.com/advisories/GHSA-f4j7-r4q5-qw2c) · [CVE-2026-45830](https://github.com/advisories/GHSA-2wm9-hf6c-p5cr) · [CVE-2026-45831](https://github.com/advisories/GHSA-xph7-9rjv-w5fr) · [CVE-2026-45833](https://github.com/advisories/GHSA-36p7-vc44-83pf)

## Upgrade checklist

1. Back up the SQLite databases and review ownership and permissions on existing files and backups.
2. Assign distinct bearer tokens to the operator and each scoped credential. Reanalyze before exporting a saved source view after a restart or token rotation.
3. Update dependencies from the lockfiles. Rebuild the container with `docker compose build --no-cache` to fetch the current signed Debian packages.
4. Follow the evidence cursor until it is empty. Use bounded offline processing if a replay exceeds a row or byte limit.
5. Configure explicit browser origins and enforce ingress rate, concurrency, size and timeout limits for shared deployments.

Read the [full audit record](https://github.com/Artem7898/flakydetector/blob/9ac8895e582ae197be66bfcd0e200a845e0ad4f0/docs/security_audit.md), [security reporting policy](https://github.com/Artem7898/flakydetector/blob/main/SECURITY.md) and [checks for the update](https://github.com/Artem7898/flakydetector/pull/14/checks).
