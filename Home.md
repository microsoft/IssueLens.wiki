Welcome to the IssueLens wiki!

## Architecture

- The deployed IssueLens orchestrator runtime prompt is maintained at [`agents/issuelens.md`](https://github.com/microsoft/IssueLens/blob/651faa37a518abaf805d83cb6e903f2052ba50e0/agents/issuelens.md). It is intentionally separate from repository-maintenance instructions.
- [`.github/copilot-instructions.md`](https://github.com/microsoft/IssueLens/blob/651faa37a518abaf805d83cb6e903f2052ba50e0/.github/copilot-instructions.md) provides guidance for GitHub Copilot coding assistants maintaining this repository; it is not the deployed orchestrator runtime prompt.

## Decisions

- PR [#31](https://github.com/microsoft/IssueLens/pull/31) separated the runtime-prompt and contributor-instruction scopes to prevent instruction-discovery collisions. Source: merge commit [`651faa37a518abaf805d83cb6e903f2052ba50e0`](https://github.com/microsoft/IssueLens/commit/651faa37a518abaf805d83cb6e903f2052ba50e0).
