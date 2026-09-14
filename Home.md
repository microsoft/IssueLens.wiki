Welcome to the IssueLens wiki!

## Architecture

- The deployed IssueLens orchestrator runtime prompt is maintained at [`agents/issuelens.md`](https://github.com/microsoft/IssueLens/blob/651faa37a518abaf805d83cb6e903f2052ba50e0/agents/issuelens.md). It is intentionally separate from repository-maintenance instructions.
- [`.github/copilot-instructions.md`](https://github.com/microsoft/IssueLens/blob/651faa37a518abaf805d83cb6e903f2052ba50e0/.github/copilot-instructions.md) provides guidance for GitHub Copilot coding assistants maintaining this repository; it is not the deployed orchestrator runtime prompt.

## Engineering and operations

- The repository CI workflow runs for pull requests and for pushes to `main`. It uses read-only repository permissions, disables persisted checkout credentials, cancels superseded runs for the same workflow/ref or pull request, and applies per-job timeouts.
- CI runs the application unittest suite on Python 3.13. MCP tests and the MCP package build/install smoke test run on Python 3.12 and 3.13; the package check builds both distribution formats, installs the wheel into a clean virtual environment, verifies dependencies, and imports the `issuelens-github-mcp` console-script entry point.
- A separate workflow-validation job installs an immutable actionlint revision and validates the repository workflow files. The actionlint configuration contains a scoped compatibility exception for the existing Copilot billing-probe permission until that tool recognizes the permission scope.
- These checks describe repository CI coverage, not a release or deployment guarantee. Source: PR [#30](https://github.com/microsoft/IssueLens/pull/30), merge commit [`49df3d97547069f891a68248be6ed722c2aeca2f`](https://github.com/microsoft/IssueLens/commit/49df3d97547069f891a68248be6ed722c2aeca2f).

## Decisions

- PR [#31](https://github.com/microsoft/IssueLens/pull/31) separated the runtime-prompt and contributor-instruction scopes to prevent instruction-discovery collisions. Source: merge commit [`651faa37a518abaf805d83cb6e903f2052ba50e0`](https://github.com/microsoft/IssueLens/commit/651faa37a518abaf805d83cb6e903f2052ba50e0).
