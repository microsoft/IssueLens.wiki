# Tool execution and recovery

## Execution contract

IssueLens-owned GitHub MCP tools and host configuration, email, and Teams tools return an execution envelope with `success`, `outcome`, `result`, and `error`. Domain payloads are under `result`, not at the envelope's top level. External tools retain their own contracts.

| Outcome | Meaning |
| --- | --- |
| `completed` | Successful operation, including empty reads and no-change results. `success` is true and `error` is null. |
| `not_applied` | The requested effect was not applied. `success` is false and `result` is null. |
| `unknown` | A write may already have occurred; failure is not proof that nothing changed. `success` is false and `result` is null. |

Failures include `error.type`, a safe `error.message`, and `error.http_status` (null if unknown). MCP text and structured content carry the same envelope; native MCP error flags and Copilot success/failure status agree with it. Unexpected exceptions become safe `internal_error` responses rather than exposing arbitrary exception text. MCP response byte limits include the envelope.

Consumers must check execution success before reading the domain payload. For example, paired wiki preconditions come from the successful snapshot response's `result`: its `wiki_repository` and full `sha`. Some domain payloads themselves contain a `result` field for list/text results; this is distinct from the execution envelope.

## One operation; recovery belongs to the agent

A tool performs one logical operation. Validation, authorization, scoped authentication, bounded prerequisite reads, and verification remain internal implementation steps. Tools do not retry failed business operations or rebase edits internally. Failed installation-token minting returns to the caller; authentication failures with HTTP 401, 403, or 404 invalidate the installation-cache entry for a separate later call. Public read-only access selection remains supported, never as a write fallback.

The owning agent decides whether to correct inputs, inspect state, reconcile, make a separately authorized call, or ask for human direction. Recovery does not expand repository scope, write authorization, privacy access, or resource budgets. Unknown write outcomes require inspection rather than blind repetition. The merged change does not introduce an additional recovery skill or a new default agent retry cap.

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

Structured failures retain allowlisted classifications, `tool_outcome`, and known HTTP statuses instead of reducing every failure to `tool_error`. Tool spans record `issuelens.tool.outcome`, failure `error.type`, and known `http.response.status_code`; `issuelens.run.error` facts include bounded outcome/status fields. Unrecognized classifications and invalid status values are not exported. Raw error messages, tool payloads, and credentials are not telemetry fields. A transport-success indication does not override an execution failure, and a successful wrapped wiki publication remains countable as a confirmed write.

## Evidence and limits

Source: [microsoft/IssueLens#47](https://github.com/microsoft/IssueLens/pull/47), merged to `main` at [`29e70155a3c50a32bdeb2745dea9af7fc1e530d0`](https://github.com/microsoft/IssueLens/commit/29e70155a3c50a32bdeb2745dea9af7fc1e530d0). This is also the supplied push-after/source-tip revision and the observed `main` revision during maintenance. Its parent is `b61ece62ffb5555ae979855a3a694ea96d513bc0`.

All 31 PR file patches were inspected in small pages; PR base/head/merge SHAs and changed-file count remained stable after paging. All changed-file blob identities matched the merged source tree. The outcome definitions and telemetry metadata extractor were also read at the immutable merged revision. Larger files were verified through their changed patches and matching merged blob identities, not unrestricted full-file reads. The documented state is the final merged implementation, not the superseded internal-retry proposal.

Implementation references at that revision:

- [Outcome types](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/github_app_mcp/src/issuelens_github_mcp/outcomes.py), [MCP adapter](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/github_app_mcp/src/issuelens_github_mcp/server.py), and [host adapter](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/tool_results.py).
- [Wiki publication](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/github_app_mcp/src/issuelens_github_mcp/wiki.py), [GitHub boundary](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/github_app_mcp/src/issuelens_github_mcp/github.py), [authentication](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/github_app_mcp/src/issuelens_github_mcp/auth.py), and [configuration loading](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/github_app_mcp/src/issuelens_github_mcp/policy.py).
- [Notifications](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/main.py), [telemetry extraction](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/telemetry_targets.py), and [telemetry recording](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/telemetry.py).

Regression coverage inspected includes [MCP envelopes/native flags](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/github_app_mcp/tests/test_server.py), [wiki reconciliation and uncertain publication](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/github_app_mcp/tests/test_wiki.py), [wire-level races](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/github_app_mcp/tests/test_wiki_transport.py), [notification validation](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/tests/test_host_telemetry.py), [safe configuration failures](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/tests/test_issuelens_config.py), and [telemetry allowlists](https://github.com/microsoft/IssueLens/blob/29e70155a3c50a32bdeb2745dea9af7fc1e530d0/tests/test_telemetry.py). Tests were inspected, not executed during maintenance. This page does not establish deployment, live model recovery behavior, recipient delivery, or the cause of any earlier production writer failure.
