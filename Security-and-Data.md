# Security and data lifecycle

[Читать по-русски](RU-Security-and-Data)

FlakyDetector supports trusted local use and one workspace per hardened shared deployment. Allocate a separate instance, service account, database, and network policy to each trust domain. The analysis worker enforces resource limits and retains the filesystem and network permissions of the service user. [Operations](Operations) · [Repository security policy](https://github.com/Artem7898/flakydetector/blob/main/SECURITY.md)

## Access profiles

| Profile | Behavior |
| --- | --- |
| `local` | The launcher binds to `127.0.0.1` by default. The API checks the actual peer address and loopback Host. Without configured credentials, a loopback operator has full access to `local`. If credentials are configured, every actual protected request requires a token. |
| `shared` | Requires explicit opt-in and credentials. Each token grants specific permissions in its workspace. All configured credentials in one shared instance must belong to the same workspace. Use a TLS ingress with request limits for off-host access. |

`FLAKY_API_TOKEN` grants full operator access in the `local` workspace. Assign a separate `events:write` token for CI. Use different token values for the operator and each scoped grant. Startup rejects reuse of the operator token in the credential file. To serve a workspace other than `local`, use a credential file for that workspace and leave the operator environment variable unset.

The local Host and peer policy applies to API preflight. Shared browser access uses explicit allowed origins. A preflight response authorizes browser request metadata. The actual API call must authenticate with a token and carry the required workspace permission. [API authentication](API)

### Credential file

`FLAKY_CREDENTIALS_FILE` or `--credentials-file` points to a JSON array of grants. Replace the placeholders below with distinct 64-character lowercase hexadecimal SHA-256 digests of random tokens. Generate high-entropy tokens with a cryptographic generator such as `secrets.token_urlsafe(32)` and store the raw tokens separately from the digests.

```json
[
  {
    "subject": "ci-recorder",
    "sha256": "<recorder token digest>",
    "workspaces": ["local"],
    "scopes": ["events:write"]
  },
  {
    "subject": "reviewer",
    "sha256": "<reviewer token digest>",
    "workspaces": ["local"],
    "scopes": ["analyze", "findings:read", "events:read", "export"]
  }
]
```

| Permission | Action |
| --- | --- |
| `analyze`, `findings:read` | Both are required to request static analysis and receive its findings. |
| `source:read` | Grants source access with the server source policy enabled and the relevant analysis or export permissions. |
| `export` | Export an analysis result. |
| `events:write` | Ingest recorder events. |
| `events:read` | Read history, monitors, metrics, and quarantine entries and audit. |
| `quarantine:write` | Create, renew, or revoke a quarantine exception. |
| `lifecycle:write` | Append finding lifecycle events. An independent review attestation requires a verified offline workflow. |

Restrict the credential file to the service account. Restart after rotating credentials so the server reads the updated grants. The dashboard keeps its bearer token in the memory of the current page. Token issuance, identity management, and OIDC are handled outside the application. [Route permissions](API)

## Source and analysis data

1. HTTP analysis parses uploaded Python and ZIP files as data. It does not run the uploaded code or pytest collection.
2. Normal responses include findings and metadata. Source snapshots, snippet content, and raw log lines are disabled by default. Treat paths, `nodeid` values, hashes, and identifiers as potentially sensitive.
3. To return redacted text, enable `FLAKY_SOURCE_MODE=redacted` or `--source-mode redacted` and send `include_source=true` with `source:read`. The `source_access` field reports the outcome.
4. The source view grant is signed with HMAC and expires after 300 seconds by default. It binds the issuing credential, subject, workspace, response content, and expiration. Reanalyze after expiration, credential rotation, or a server restart.
5. Source-bearing JSON export requires the same credential, `export` and `source:read`, an unchanged analysis response with its grant, and explicit confirmation. Ordinary JSON and SARIF exports omit source. Expiry controls future server exports. Previously downloaded files and clipboard contents remain with the client.

Redaction masks recognizable assignment secrets, tokens, URL passwords, and PEM private keys. It uses known patterns and supports additional rules via `Settings.redactors`. A hook failure withholds the response. A snapshot hash identifies the original file, so the returned redacted text can have a different hash.

Analysis workers return results over a bounded anonymous pipe. They omit full snapshots when source views are disabled. The service has no shared source repository. API responses use `Cache-Control: no-store`, and request validation errors omit submitted field values. Configure ingress, monitoring, and error reporting to keep request and response bodies out of infrastructure logs. [Response and export contracts](API)

## Input and worker limits

| Resource | Default limit |
| --- | --- |
| Python file | 1,000,000 bytes |
| Compressed ZIP | 10,000,000 bytes |
| Declared total expanded ZIP size | 20,000,000 bytes |
| ZIP members | 500 non-directory members and 1,000 entries total |
| ZIP compression ratio | At most 100 |
| Repository path | Depth of 24 and length of 512 |
| AST | Up to 50,000 nodes per file |
| Body-bearing requests | Four concurrent requests per API process, with 30 seconds to receive each body |
| Analysis workers | Two per API process. Each worker has 20 seconds of CPU time, 30 seconds of wall-clock time, and 1,024 MiB of address space. |
| Stored execution history | 256 KiB per new serialized event and 4 MB of stored JSON per page |

The archive reader normalizes paths to Unicode NFC and rejects absolute paths, traversal, symbolic links, and duplicates after normalization. It reads selected ZIP members in memory inside the analysis worker and does not recursively scan nested archives. Linux workers use private temporary directories and a minimal environment. The supervisor terminates the process group on cancellation or when the deadline expires.

Configure rate, concurrency, byte, and slow-upload limits at ingress. Restrict the worker's filesystem and network with the runtime's deployment controls and verify load behavior on your workload. [Deployment](Operations)

## Execution data retention

| Data | Storage and access |
| --- | --- |
| Execution events | SQLite with `workspace + event_id` as the idempotency key. HTTP imports omit new tracebacks. The local recorder may retain redacted traces. New database files are created with owner-only permissions. Existing files keep their permissions. |
| Event exports | CLI export and upload both omit tracebacks. HTTP history withholds previously stored tracebacks unless the caller has `source:read`. Handle identifiers and extra metadata according to your data policy. |
| Legacy phase trails | Stored separately from the current event component. Apply separate backup and retention policies. |
| Quarantine and lifecycle | Governance records and audit entries remain in their respective tables when old execution events are pruned. |
| Backups and exports | Infrastructure owns storage, access, retention, and verified deletion. |

Schedule retention through your platform. `flakydetector-evidence … prune --retention-days 30` removes old execution events and their idempotency records across the specified workspace. The required CLI `--repo` argument does not limit pruning to that repository. Test retention on a backup and maintain separate policies for legacy trails, audit records, backups, and exported copies. [Backup and recovery](Operations) · [CLI and runtime](CLI-and-Runtime)

Report suspected vulnerabilities privately through the repository's security policy. Keep tokens, customer logs, and uploaded code out of public issues. [Security reporting policy](https://github.com/Artem7898/flakydetector/blob/main/SECURITY.md) · [Security audit](Security-Audit) · [Home](Home)
