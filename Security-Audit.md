# Security audit and dependency refresh

[Русская версия](RU-Security-Audit)

FlakyDetector **0.2.3** includes the security maintenance and runtime-tooling changes reviewed on **9 December 2026**. The review covered HTTP authorization and request handling, source and evidence privacy, outbound integrations, package locks, Git history, GitHub Actions, release packaging and the Docker runtime. The scanner data below records the results at the time of that review. [Security changes](https://github.com/Artem7898/flakydetector/pull/13) · [Runtime tooling](https://github.com/Artem7898/flakydetector/pull/14) · [Release history](https://github.com/Artem7898/flakydetector/releases)

## Security changes in 0.2.3

| Area | Change | Operator impact |
| --- | --- | --- |
| Credentials and source grants | A source grant binds the exact bearer credential, subject, workspace, response and expiration. Startup rejects reuse of a token as both the operator and a scoped credential. | Analyze and export with the same credential. Reanalyze after rotation or a server restart. |
| HTTP requests | Each process admits up to four requests with bodies, imposes a 30-second deadline for receiving each body and applies the configured byte limit. Valid CORS preflight completes before the actual request's authentication. | Configure explicit browser origins and retain time, rate, size and concurrency limits at ingress. |
| Source handling | Analysis output uses a bounded anonymous pipe. Workers omit full snapshots when source views are disabled. Redaction handles escaped quotes and incomplete private-key blocks. | Keep source-bearing reports private and restrict each shared deployment's mounts and egress. |
| Evidence and review integrity | New execution events have a 256 KiB limit. Event pages are limited to 4 MB of stored JSON. New SQLite files are owner-only. A lifecycle writer cannot mark a review as independently verified through HTTP. | Follow pagination to completion. Check permissions on existing ledgers and use independently verified offline reviews for precision metrics. |
| LLM providers | Remote requests require HTTPS and explicit opt-in. The client rejects embedded URL credentials and redirects. Loopback providers bypass environment proxies. | Update any remote HTTP provider URL to HTTPS before retrying. |
| Release files and Code Scanning | Source ZIPs use a Git or prior-release inventory. Incomplete SARIF stays available as a diagnostic artifact. Only completed analyses are sent to Code Scanning. | Add intended release inputs to Git and consult the diagnostic artifact when analysis is incomplete. |
| Build and container | GitHub Actions use full commit SHAs and container bases use OCI digests. The runtime applies signed Debian updates over HTTPS and removes the unused system pip installation. | Refresh pins periodically and perform a clean image rebuild to fetch current Debian updates. |

## Advisory findings from 9 December 2026

| Scan | Before maintenance | After maintenance |
| --- | --- | --- |
| npm registry audit of the frontend lockfile | 11 affected packages, including eight high-severity results | Zero reported vulnerabilities |
| PyPI per-version advisories, including optional dependencies and environment markers | 15 affected packages across 148 locked name/version pairs | One affected package across 151 locked name/version pairs |
| Trivy 0.77.0, Linux/amd64 Debian runtime | 245 package/advisory matches, including 54 high and zero critical | 187 matches, including 47 high and zero critical. All 58 matches with a published fixed Debian version were resolved, including seven high. The scan had no published fixes for the remaining matches. |
| Trivy 0.77.0, Python packages installed in the runtime image | Six findings in the unused system pip installation | Zero findings across 19 detected Python packages after pip removal |

These results are scoped to the dependencies, images and advisory databases used in the December review. Trivy counts each package/advisory association. One CVE may be counted more than once when it affects multiple packages from the same Debian source. Use the CI report for the exact release ZIP and scan each image you plan to deploy.

Key package versions in the refresh include Axios **1.22.0**, Vite **7.3.8**, esbuild **0.28.2**, FastAPI **0.166.0**, Starlette **1.10.0** and protobuf **7.36.2**. With Vite 7, use **Node.js 22.12 or later on the supported Node 22 line**. The recorder extra requires **pytest 9.0.3 or later**. The dedicated CI matrix exercises pytest **9.0.3** and **9.1.0** on Python **3.12** and **3.13**. [pytest advisory](https://github.com/advisories/GHSA-6w46-j5rx-g56g)

The affected optional dependency at audit time was **ChromaDB 1.5.9**. The four published advisories concern Chroma network server interfaces. The offline FlakyDetector RAG adapter uses a local persistent client. The shared RAG HTTP endpoint is disabled. Omit the optional `rag` extra if your workflow does not use it, and keep Chroma server endpoints out of shared deployments until a fixed version is available. [CVE-2026-45829](https://github.com/advisories/GHSA-f4j7-r4q5-qw2c) · [CVE-2026-45830](https://github.com/advisories/GHSA-2wm9-hf6c-p5cr) · [CVE-2026-45831](https://github.com/advisories/GHSA-xph7-9rjv-w5fr) · [CVE-2026-45833](https://github.com/advisories/GHSA-36p7-vc44-83pf)

## Upgrade checklist

1. Back up the SQLite databases and review file and backup ownership and permissions.
2. Assign distinct bearer tokens to the operator and each scoped credential. Reanalyze saved source views before exporting them after token rotation or a restart.
3. Reinstall using the release lockfiles and rebuild Docker from the same source revision. Run `docker compose build --no-cache` when fetching current signed Debian updates.
4. Follow `next_cursor` until it is empty. Use bounded offline processing when a replay exceeds the supported row or byte budget.
5. Configure browser origins and apply ingress rate, concurrency, size and timeout limits. Use a separately restricted deployment for each trust domain.
6. Rescan after updating dependencies or base image digests. Report suspected vulnerabilities privately through the security policy.

[Audit record](https://github.com/Artem7898/flakydetector/blob/main/docs/security_audit.md) · [Security reporting policy](https://github.com/Artem7898/flakydetector/blob/main/SECURITY.md) · [December maintenance CI](https://github.com/Artem7898/flakydetector/pull/14/checks)
