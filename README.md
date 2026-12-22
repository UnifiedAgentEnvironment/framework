# Unified Agent Environment Framework

**Framework version:** 2 (`uae@v2`)

## Purpose

Teams need to manage an AI agent's configuration and project knowledge alongside application code. This framework connects the configuration to a shared or separate code checkout and provisions each developer's local workspace with the same agent environment. Shared agent instructions live with the configuration. In a separate-repository setup, teams choose which checkout owns the specifications and architecture decisions.

Unified agent environment defines portable, tool-neutral contracts for connecting a private project configuration, reusable marketplace sources, and a code repository to agent harnesses. It describes the shared data model; implementations provide their own user experience and workspace lifecycle.

![Framework Big Picture](assets/framework-big-picture.png)

## The three configuration sources

| Source | Contribution |
| --- | --- |
| Project configuration | `.agentenv/project.yaml`, private instructions, selected profiles and skills, environment variables, and specification locations. |
| Marketplace | Reusable profile catalogs, policy hooks, optional native plugins, skills, and profile-specific agent files. |
| Project repository | Application code, tests, and project-owned files. |

The project configuration and code can share one repository or use separate repositories. In the latter case the project chooses the specification root. Root declarations apply throughout the repository, while declarations on configured paths extend or override them for those paths and descendants. Trusted, AgentEnv-enabled Marketplaces can activate forced profiles at root. Other profiles and their items require project selection.

Agent settings are applied to the code checkout's native project directories.
The configuration checkout holds portable templates and separate local runtime
homes and ownership records. Upgrades review registered workspaces and require
consent before migrating and reapplying them. See the
[runtime storage and migration contract](docs/PROJECT-CONFIGURATION.md#agent-runtime-data).

## Framework contracts

- [Project configuration](docs/PROJECT-CONFIGURATION.md) describes `.agentenv/project.yaml`, its fields, source forms, and the private configuration and agent runtime layout.
- [Marketplaces and profiles](docs/MARKETPLACES.md) describes `.agentenv/marketplace.yaml`, `profile.yaml`, hook declarations, and profile-specific agent files.
- [Framework specification](docs/SPECIFICATION.md) describes the shared architecture, scope inheritance, portability, and implementation boundaries.

Shared instructions and native settings can reference local checkouts with
[`<AGENTENV_CONFIG_PATH>` and `<AGENTENV_CODE_PATH>`](docs/PROJECT-CONFIGURATION.md#repository-path-placeholders).
Apply resolves them on each machine, so templates can be shared across
Single and Dual Repository layouts.

## Examples

- [Marketplace example](https://github.com/UnifiedAgentEnvironment/dummy-marketplace)
- [Project configuration example](https://github.com/UnifiedAgentEnvironment/dummy-project-config)
- [Project code example](https://github.com/UnifiedAgentEnvironment/dummy-project-repo)

## License

Copyright © 2026 Stefan Bechtold.

Licensed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0).

SPDX-License-Identifier: Apache-2.0
