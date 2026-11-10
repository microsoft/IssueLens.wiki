# Tool execution and recovery

## Execution contract

IssueLens-owned GitHub MCP tools and host configuration, email, and Teams tools return an execution envelope with `success`, `outcome`, `result`, and `error`. Domain payloads are under `result`, not at the envelope's top level. External tools retain their own contracts.

| Outcome | Meaning |
| --- | --- |
| `completed` | Successful operation, including empty reads and no-change results. `success` is true and `error` is null. |
| `not_applied` | The requested effect was not applied. `success` is false and `result` is null. |
| `unknown` | A write may already have occurred; failure is not proof that nothing changed. `success` is false and `result` is null. |

Failures include `error.type`, an agent-facing `error.message`, a static `error.telemetry_message`, and `error.http_status` (null if unknown). Use `message` for agent recovery; it is not a telemetry field. MCP text and structured content carry the same envelope; native MCP error flags and Copilot success/failure status agree with it. Unexpected exceptions become safe `internal_error` responses rather than exposing arbitrary exception text. MCP response byte limits include the envelope.

Consumers must check execution success before reading the domain payload. For example, paired wiki preconditions come from the successful snapshot response's `result`: its `wiki_repository` and full `sha`. Some domain payloads themselves contain a `result` field for list/text results; this is distinct from the execution envelope.

## One operation; recovery belongs to the agent

A tool performs one logical operation. Validation, authorization, scoped authentication, bounded prerequisite reads, and verification remain internal implementation steps. Tools do not retry failed business operations or rebase edits internally. Failed installation-token minting returns to the caller; authentication failures with HTTP 401, 403, or 404 invalidate the installation-cache entry for a separate later call. Public read-only access selection remains supported, never as a write fallback.

The owning agent decides whether to correct inputs, inspect state, reconcile, make a separately authorized call, or ask for human direction. Recovery does not expand repository scope, write authorization, privacy access, or resource budgets. Unknown write outcomes require inspection rather than blind repetition. The merged change does not introduce an additional recovery skill or a new default agent retry cap.

## Confidentiality profiles and GitHub access

Default hosted invocations and ordinary Responses chat use a public-only profile. Repository, policy, pinned/indexed search, wiki, and issue-image paths require canonical GitHub metadata showing the requested repository is public before access and recheck visibility before releasing results; visibility is not cached. Public asset downloads omit App credentials. Public reads can still use repository-scoped App authentication for rate limits and bounded anonymous fallback where supported. Separately authorized team-memory publication remains available only for public source and wiki destinations and does not let prompt or policy text change the profile.

Private-inclusive duplicate analysis is a separate, explicitly selected `internal-analysis` Responses profile. Each turn requires `issuelens_access=internal-analysis` metadata in a different conversation and a nonempty platform identity supplied by trusted Foundry ingress. The mode adds no App installation access: each non-public repository still needs scoped App read permission. It exposes repository reads and read-only configuration only—no issue, PR, or wiki writes; reactions; notifications; delegation; toolbox; shell; local files; persistent memory; or publication/handoff to a public session.

Sessions are isolated by platform user, confidentiality profile, and conversation. A live conversation cannot switch profiles; previous-response references and imported assistant, system, or tool history are rejected. User prose, attachments, repository policy, and payload metadata outside the explicit host selection cannot expand the tool or agent catalog.

These checks are not an atomic lock on GitHub visibility changes and do not classify caller-supplied text, attachments, or data acquired while it was public. The merged source also does not establish trusted ingress, hosted routing, deployment, or production remediation.

Source: [microsoft/IssueLens#61](https://github.com/microsoft/IssueLens/pull/61), merged to `main` at [`fa7d901f659477afc76875f73107b9df4b273dd2`](https://github.com/microsoft/IssueLens/commit/fa7d901f659477afc76875f73107b9df4b273dd2), also the verified push-after/source-tip revision. The complete 16-path PR manifest matched GitHub's changed-file count; merged host, prompt, MCP boundary, documentation, and focused regression evidence were inspected. Tests were inspected, not executed during maintenance.

## MCP permission-name matching

The host accepts both bare and SDK server-qualified MCP names within the owning server's confidentiality-profile allowlist: for example, `server_name="github"` with either `get_repository` or `github-get_repository`. The separate `wiki-writer` server likewise accepts bare or qualified writer names; it remains attached only to the maintenance agent. Already-qualified names are not prefixed a second time. This corrects legitimate permission denials without expanding the catalog or changing public-visibility enforcement.

Unknown servers/tools, cross-server names, double-prefixed names, and execution permissions remain denied; `internal-analysis` still cannot write. A `readOnly` annotation does not grant catalog access. Even an otherwise allowlisted request is denied when `managed_approval_required` or the invocation's `managed_settings_enabled` is true, returning `user-not-available` rather than invoking the SDK approval helper. Denial logs distinguish static out-of-catalog and managed-approval reasons without including request content.

Evidence: [microsoft/IssueLens#62](https://github.com/microsoft/IssueLens/pull/62), merged to `main` at [`c3b38cd03c1e26efa1e1e6dc1fc6e8f7b4b0c73a`](https://github.com/microsoft/IssueLens/commit/c3b38cd03c1e26efa1e1e6dc1fc6e8f7b4b0c73a), also the supplied push-after/source-tip revision. All three manifest paths and patches were inspected, with stable PR base/head/merge SHAs and file count after pagination. The [host implementation](https://github.com/microsoft/IssueLens/blob/c3b38cd03c1e26efa1e1e6dc1fc6e8f7b4b0c73a/main.py) was read at that immutable revision. The [guide contract](https://github.com/microsoft/IssueLens/blob/c3b38cd03c1e26efa1e1e6dc1fc6e8f7b4b0c73a/docs/guide.md) and [permission-shape, cross-server denial, and log-safety regressions](https://github.com/microsoft/IssueLens/blob/c3b38cd03c1e26efa1e1e6dc1fc6e8f7b4b0c73a/tests/test_host_telemetry.py) were verified through their complete changed patches and matching merged-tree blob identities; full-file reads exceeded tool limits. Tests were inspected, not executed during maintenance. This records merged code, not deployment, a production workflow rerun, or live SDK/GitHub validation.

## Pinned repository search scope and limits

`search_repository_content` accepts an optional `path` only with a pinned `ref`. The path selects one exact file or directory subtree, not a glob or textual prefix; it must be a canonical repository-relative POSIX path with no trailing slash, at most 240 characters and 16 components. Scoped searches resolve each component through bounded nonrecursive trees at the immutable commit, do not follow symlinks or submodules, and report missing paths explicitly.

The selected scope retains the 64-regular-file, 256-KiB eligible-content, 64-KiB-per-file, and 60-second scan limits. Internal search-tree responses have a separate 1-MiB transport budget, while model-facing result envelopes remain capped at 100,000 bytes and other HTTP responses retain their existing limits. Results return `path` (`null` for the repository root), and counts, skipped-content details, and completeness apply only to that scope. After an inventory or scan-limit error, narrow `path`; reducing `per_page` changes only the returned match page. Reuse the resolved full commit, path, and page size across pagination.

Public-visibility checks still occur before access and before releasing scoped tree or match data. Truncated/malformed trees and exhausted budgets fail closed without partial or indexed-search fallback. Source: [microsoft/IssueLens#63](https://github.com/microsoft/IssueLens/pull/63), merged to `main` at [`b9de05261acd5a96ede869a8ee049b0b529a04ff`](https://github.com/microsoft/IssueLens/commit/b9de05261acd5a96ede869a8ee049b0b529a04ff), also the verified push-after/source-tip revision. The complete seven-path manifest matched the stable PR changed-file count; all changed patches and merged blob identities were inspected, with pinned merged interface, documentation, guidance, and focused security regressions read where bounded. Tests were inspected, not executed during maintenance. This records merged behavior, not deployment or live GitHub validation.

## Wiki publication and concurrency

The writer attempts at most one atomic publication against the supplied `expected_base`. The new commit has that base as its sole parent, and publication uses an exact-old-ref compare-and-swap rather than a force update. `expected_wiki_repository` remains a paired destination precondition, not a destination override.

- A stale base with differing requested content is a `conflict`; no internal reconciliation occurs. Advertisement/ref races also return to the caller.
- A confirmed receive-pack rejection is `not_applied`, classified as `conflict` when recognized or `publish_rejected` otherwise.
- Lost responses, missing acknowledgements, or failed post-publication verification yield `unknown`. A local commit alone is not proof of publication.
- An entirely matching batch can return no-change on a verified descendant of the supplied base. Partial matches do not bypass the base check; requested-page mode changes and rewritten history remain conflicts.

After a conflict, maintenance reads a fresh snapshot and affected pages, then regenerates minimal edits while preserving concurrent human changes. Merely replacing the SHA and replaying stale pages is unsafe. A destination change requires re-establishing destination, authorization, and evidence rather than carrying edits to another wiki. After a lost response, compare current content before considering another write; matching content needs no repeat write and does not establish who wrote it. Conflicting human intent requires human direction.

Existing safeguards remain: explicit maintenance authorization, validated mapping, destination App access and privacy checks, paired full-SHA snapshot preconditions, and create/update-only Markdown batches of at most 20 pages, 64 KiB per page, and 256 KiB total. This is not an exactly-once delivery mechanism or a workflow serialization change.

## Notification and configuration behavior

Email and Teams tools submit once. A successful 2xx response reports `status: accepted` and the HTTP status: endpoint acceptance, not recipient delivery. Timeouts and transport failures have unknown submission outcomes; HTTP 5xx and 408 responses are also treated as unknown. Other rejected HTTP responses are not-applied failures. Remote response bodies and endpoint credentials are not included in error messages.

Notification text fields must be nonempty strings. Email recipients must be a nonempty list of nonempty strings; configured defaults apply only when `recipients` is omitted, not when an explicit invalid value is supplied. Optional `timeFrame` and `workflowRunUrl` fields must be valid nonempty text when present. Invalid inputs fail before submission.

Configuration and wiki prerequisite failures retain known upstream classifications and HTTP statuses. YAML parse failures can report line/column locations without exposing raw YAML source or parser exception text.

## Safe observability

Structured failures retain allowlisted classifications, `tool_outcome`, and known HTTP statuses instead of reducing every failure to `tool_error`. Tool spans record `issuelens.tool.outcome`, failure `error.type`, and known `http.response.status_code`; `issuelens.run.error` facts include bounded outcome/status fields. Unrecognized classifications and invalid status values are not exported. A transport-success indication does not override an execution failure, and a successful wrapped wiki publication remains countable as a confirmed write.

IssueLens-owned tool failures can additionally export `error_message` in error facts and `issuelens.error.message` on tool spans. The producer selects `error.telemetry_message` from a fixed classification-to-message map, optionally adding an integer HTTP status from 100 through 599. The extractor accepts it only when it exactly matches the expected static message for the allowlisted classification and validated status. This is content-free diagnostic metadata, not sanitization or export of arbitrary error text. Agent-facing `error.message`, raw exceptions, tool arguments/results, credentials, and unstructured SDK/transport error strings remain excluded. Message export is limited to recognized IssueLens read/write tools and host configuration/notification tools; `task` and unrecognized external tools are excluded.

The extractor supports structured MCP envelopes and JSON carried as result strings, content strings, or a single text-content item; the recorder also checks SDK error strings and error objects' message strings for an encoded envelope. Plain or malformed error content preserves a failure indication without exporting its prose. Missing or mismatched `telemetry_message` does not fall back to the agent-facing message. Thus an absent `error_message` is not evidence that no tool failed or that the SDK retained full diagnostics.

For per-run troubleshooting, query `customEvents` with `name == "issuelens.run.error"`, filter `customDimensions.stage` to `tool` and `customDimensions.run_id` to the selected run, and project `tool`, `error_type`, `error_message`, `tool_outcome`, and `http_status` alongside timestamp. A copyable query is in the [observability guide](https://github.com/microsoft/IssueLens/blob/8256a9640a634d0b8f9281972ef99a851b3bf9c0/docs/observability.md). Error reporting counts affected runs per category, not distinct attempts; identifiers belong in logs/spans, not metric labels, and still require appropriate audience access and retention.

## Evidence and limits

### Static telemetry diagnostics

Source: [microsoft/IssueLens#49](https://github.com/microsoft/IssueLens/pull/49), merged to `main` at [`8256a9640a634d0b8f9281972ef99a851b3bf9c0`](https://github.com/microsoft/IssueLens/commit/8256a9640a634d0b8f9281972ef99a851b3bf9c0), also the inspected supplied push-after/source-tip revision. Its parent is `cdc30c04aa325859cc50cccc530d791c5477eb05`. All 10 PR file patches were inspected in five-file pages, the terminating page was empty, and PR base/head/merge SHAs and file count remained stable after paging. All 10 changed-file blob identities matched the immutable merged tree. The current wiki was compared before editing; the final implementation uses static diagnostics, not arbitrary credential-scrubbed error messages described in the PR summary.

Pinned implementation: [outcome producer](https://github.com/microsoft/IssueLens/blob/8256a9640a634d0b8f9281972ef99a851b3bf9c0/github_app_mcp/src/issuelens_github_mcp/outcomes.py), [metadata extraction](https://github.com/microsoft/IssueLens/blob/8256a9640a634d0b8f9281972ef99a851b3bf9c0/telemetry_targets.py), and [telemetry recording](https://github.com/microsoft/IssueLens/blob/8256a9640a634d0b8f9281972ef99a851b3bf9c0/telemetry.py). Producer and extractor were also read in full at that revision. Regression patches cover [SDK shapes, static-message validation, and exclusion of free-form errors](https://github.com/microsoft/IssueLens/blob/8256a9640a634d0b8f9281972ef99a851b3bf9c0/tests/test_telemetry.py), [MCP envelope generation](https://github.com/microsoft/IssueLens/blob/8256a9640a634d0b8f9281972ef99a851b3bf9c0/github_app_mcp/tests/test_server.py), and [configuration-detail exclusion](https://github.com/microsoft/IssueLens/blob/8256a9640a634d0b8f9281972ef99a851b3bf9c0/tests/test_issuelens_config.py). Tests were inspected, not executed during maintenance. This documents merged behavior, not live deployment or complete SDK diagnostic retention.

### Original execution and recovery contract

Source: [microsoft/IssueLens#47](https://github.com/microsoft/IssueLens/pull/47), merged to `main` at [`29e70155a3c50a32bdeb2745dea9af7fc1e530d0`](https://github.com/microsoft/IssueLens/commit/29e70155a3c50a32bdeb2745dea9af7fc1e530d0). This was also the supplied push-after/source-tip revision and the observed `main` revision during that maintenance. Its parent is `b61ece62ffb5555ae979855a3a694ea96d513bc0`.

All 31 PR file patches were inspected in small pages; PR base/head/merge SHAs and changed-file count remained stable after paging. All changed-file blob identities matched the merged source tree. The outcome definitions and telemetry metadata extractor were also read at the immutable merged revision. Larger files were verified through their changed patches and matching merged blob identities, not unrestricted full-file reads. The documented state is the final merged implementation, not the superseded internal-retry proposal.

Implementation references at that revision:

- [Outcome types](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/github_app_mcp/src/issuelens_github_mcp/outcomes.py), [MCP adapter](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/github_app_mcp/src/issuelens_github_mcp/server.py), and [host adapter](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/tool_results.py).
- [Wiki publication](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/github_app_mcp/src/issuelens_github_mcp/wiki.py), [GitHub boundary](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/github_app_mcp/src/issuelens_github_mcp/github.py), [authentication](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/github_app_mcp/src/issuelens_github_mcp/auth.py), and [configuration loading](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/github_app_mcp/src/issuelens_github_mcp/policy.py).
- [Notifications](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/main.py), [telemetry extraction](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/telemetry_targets.py), and [telemetry recording](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/telemetry.py).

Regression coverage inspected includes [MCP envelopes/native flags](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/github_app_mcp/tests/test_server.py), [wiki reconciliation and uncertain publication](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/github_app_mcp/tests/test_wiki.py), [wire-level races](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/github_app_mcp/tests/test_wiki_transport.py), [notification validation](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/tests/test_host_telemetry.py), [safe configuration failures](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/tests/test_issuelens_config.py), and [telemetry allowlists](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/tests/test_telemetry.py). Tests were inspected, not executed during maintenance. This page does not establish deployment, live model recovery behavior, recipient delivery, or the cause of any earlier production writer failure.
