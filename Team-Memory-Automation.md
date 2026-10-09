# Team-memory automation

## Scope and flow

The opt-in IssueLens pilot separates push dispatch from maintenance. Both workflows require `ISSUELENS_TEAM_MEMORY_ENABLED == 'true'`, repository `microsoft/IssueLens`, and the default-branch ref. This describes source merged in [PR #50](https://github.com/microsoft/IssueLens/pull/50) at [`4175ea71e170938826fb847e6bd5108f0f5597cf`](https://github.com/microsoft/IssueLens/commit/4175ea71e170938826fb847e6bd5108f0f5597cf), not proof of enablement, deployment, or live service behavior.

1. **Push dispatcher:** `.github/workflows/team-memory-post-merge.yml` now runs only on pushes to `main`. It has a 10-minute timeout and calls `.github/actions/queue-team-memory`; it neither logs into Azure nor invokes the agent. Its former manual trigger and per-push concurrency group are removed.
2. **Identity artifact and dispatch:** the composite action validates the trusted source, uploads `source-event.json` as `issuelens-team-memory-source-${github.run_attempt}` with seven-day retention, then makes one coordinator dispatch carrying source run ID, attempt, and artifact ID. The bounded artifact contains source identities and push commit IDs, not code, commit messages, issue/PR bodies, credentials, or agent responses.
3. **Coordinator:** `.github/workflows/team-memory-coordinator.yml` accepts either all three automatic source identifiers or a positive manual `pull_request_number`, never a mixture. It validates provenance before downloading the automatic artifact, then the invocation action independently revalidates it before discovery and Azure login. Manual PR requests do not require a source artifact.
4. **Discovery and maintenance:** complete fast-forward push discovery uses the original push range, not the coordinator's potentially newer revision. A push produces one batch of eligible merged PRs; no eligible PRs means a skip before Azure login, while incomplete discovery is not submitted. Source-tip and current wiki comparison remain necessary because queue order is not merge order.

The existing batch contract from [PR #36](https://github.com/microsoft/IssueLens/pull/36), merge [`2b5317815e15179899014a02c41678620ce2d390`](https://github.com/microsoft/IssueLens/commit/2b5317815e15179899014a02c41678620ce2d390), remains: one atomic publication may include an independent, fully verified subset, but the result accounts for every submitted PR. Partial/incomplete results fail the workflow while retaining any confirmed wiki receipt.

## Queue boundary

Automatic batches and manual PR requests share workflow-level concurrency group `issuelens-team-memory-wiki-microsoft-IssueLens`, with `queue: max` and `cancel-in-progress: false`. The documented limit is one active coordinator and at most 100 pending runs; overflow cancellations require monitoring. The 30-minute coordinator job holds the slot across source discovery, Azure authentication, agent invocation, and receipt validation.

The queue lives in the coordinator workflow, not the composite action. External direct-action consumers remain supported but are not serialized by this pilot; chat and issue-loop requests are also outside it. Cross-repository/Java rollout is not enabled. Such a rollout would need an explicit source allowlist, authenticated dispatch and source-artifact reads, and a separate wiki-specific queue.

This is neither a distributed hosted-runtime lock nor an exactly-once job ledger. Cancellation or timeout does not prove a hosted invocation stopped. Existing [exact-base wiki publication and recovery](Tool-Execution-and-Recovery) protections remain necessary.

## Trust and credentials

- Dispatcher permissions are `contents: read` and `actions: write`. The queue action separates `source-token` for source reads from `dispatch-token` for the coordinator POST. Both default to `github.token` for this same-repository pilot; an explicitly empty dispatch token fails without fallback. The action creates no credentials, and changing a source token's permissions cannot grant access to another repository.
- The composite action resolves its Python helper from the sibling `issuelens` directory within the pinned action bundle, not the caller checkout. A remote full-SHA action reference therefore needs no caller checkout, but does not expand the trusted-source scope.
- Coordinator permissions are `contents: read`, `pull-requests: read`, `actions: read`, and `id-token: write`. Only the coordinator performs Azure OIDC login and agent submission. Existing Azure client/tenant/subscription and agent URL/scope secrets remain required there; the dispatcher needs no new secret in this pilot. Before enabling, verify federation for the coordinator's actual default-branch `workflow_dispatch` identity, including any workflow-specific conditions.
- Source validation checks repository identity, trusted dispatcher path, push event, default branch, run attempt, full head SHA, and actors. Artifact checks cover run/repository provenance, exact attempt-specific name, expiry, size, and digest. Artifact metadata and identity content are bounded to 64 KiB; download uses `digest-mismatch: error`, followed by independent invocation preflight revalidation.
- Both local workflows load their action code from `github.workflow_sha` using sparse checkout with persisted credentials disabled, rather than executing PR-head code.
- The coordinator requires the validated wiki destination to match `microsoft/IssueLens`; request metadata does not override policy, and receipt validation rejects another destination. The workflows/actions do not directly access the wiki. Hosted GitHub App destination access and exact destination/base preconditions remain separate from workflow token permissions.

## Recovery and diagnostics

Manual reconciliation has moved to **Coordinate IssueLens team memory (opt-in)** on the default branch, using `pull_request_number` with the automatic source inputs left empty.

An uploaded `source-artifact-id` is diagnostic only: the artifact can exist even if dispatch failed, and it proves neither dispatch acceptance nor maintenance completion. Dispatch and hosted submission are not automatically retried after ambiguous transport outcomes. Inspect coordinator runs, retained receipts, and current wiki content/history before manual recovery. Account for seven-day artifact expiry and queue overflow. On replay, matching wiki content avoids a repeat write but does not establish who published it; uncertain publication remains incomplete until reconciled. Never treat workflow cancellation as evidence that an invocation or write could not have completed.

## Evidence and validation

All 16 PR file patches were reviewed in small pages, with stable PR base/head/merge identities and merged-tree blob matches. The authoritative merge was also the supplied push-after/source-tip revision; current `main` resolved to that revision during maintenance. These checks establish merged-source behavior only. Tests were inspected, not executed; live OIDC, queue service behavior, and hosted invocation termination were not independently tested.

Pinned sources at `4175ea71e170938826fb847e6bd5108f0f5597cf`:

- [Push workflow](https://github.com/microsoft/IssueLens/blob/4175ea71e170938826fb847e6bd5108f0f5597cf/.github/workflows/team-memory-post-merge.yml), [coordinator workflow](https://github.com/microsoft/IssueLens/blob/4175ea71e170938826fb847e6bd5108f0f5597cf/.github/workflows/team-memory-coordinator.yml), and [queue action contract](https://github.com/microsoft/IssueLens/blob/4175ea71e170938826fb847e6bd5108f0f5597cf/.github/actions/queue-team-memory/README.md).
- [Invocation/provenance helper](https://github.com/microsoft/IssueLens/blob/4175ea71e170938826fb847e6bd5108f0f5597cf/.github/actions/issuelens/issuelens_action.py) and [setup/recovery guide](https://github.com/microsoft/IssueLens/blob/4175ea71e170938826fb847e6bd5108f0f5597cf/docs/guide.md).
- [Coordinator tests](https://github.com/microsoft/IssueLens/blob/4175ea71e170938826fb847e6bd5108f0f5597cf/tests/test_team_memory_coordinator.py) cover provenance rejection, artifact bounds, independent tokens, original-push preservation, manual selection, destination receipts, and no-retry behavior; [workflow tests](https://github.com/microsoft/IssueLens/blob/4175ea71e170938826fb847e6bd5108f0f5597cf/tests/test_team_memory_workflow.py) cover the queue, permissions, ordering, and downloaded-bundle helper execution.
- [Actionlint configuration](https://github.com/microsoft/IssueLens/blob/4175ea71e170938826fb847e6bd5108f0f5597cf/.github/actionlint.yaml) adds only the exact coordinator-file exception for the unsupported concurrency `queue` diagnostic; [CI tests](https://github.com/microsoft/IssueLens/blob/4175ea71e170938826fb847e6bd5108f0f5597cf/tests/test_ci_workflow.py) enforce exception scope. The existing billing-permission exception remains.
