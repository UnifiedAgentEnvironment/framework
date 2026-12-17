# Unified Agent Environment Framework

**Framework version:** 2 (`uae@v2`)

## Purpose

Teams need to manage an AI agent's configuration and project knowledge separately from the application it helps build. This framework connects the application repository with a separate project-configuration repository and provisions each developer's local workspace with the same agent environment. Specifications, architecture decisions, and agent instructions stay with the configuration repository, keeping agent-specific knowledge out of the application codebase while giving the team a consistent setup.

Unified agent environment defines portable, tool-neutral contracts for connecting a private project configuration, reusable marketplace sources, and a code repository to agent harnesses. It describes the shared data model; implementations provide their own user experience and workspace lifecycle.

![Framework Big Picture](assets/framework-big-picture.png)

## The three configuration sources

| Source | Contribution |
| --- | --- |
| Project configuration | `.agentenv/project.yaml`, private instructions, selected profiles and skills, environment variables, and specification locations. |
| Marketplace | Reusable profile catalogs, policy hooks, optional native plugins, skills, and agent defaults. |
| Project repository | Application code, tests, and project-owned files. |

The project configuration remains separate from the code repository. Root declarations apply throughout the repository, while declarations on configured paths extend or override them for those paths and descendants. Forced profiles apply when their marketplace is declared; optional profiles are selected by the project.

## Framework contracts

- [Project configuration](docs/PROJECT-CONFIGURATION.md) describes `.agentenv/project.yaml`, its fields, source forms, and the private configuration and agent runtime layout.
- [Marketplaces and profiles](docs/MARKETPLACES.md) describes `.agentenv/config.yaml`, `profile.yaml`, hook declarations, and agent defaults.
- [Framework specification](docs/SPECIFICATION.md) describes the shared architecture, scope inheritance, portability, and implementation boundaries.

## Examples

- [Marketplace example](https://github.com/UnifiedAgentEnvironment/dummy-marketplace)
- [Project configuration example](https://github.com/UnifiedAgentEnvironment/dummy-project-config)
- [Project code example](https://github.com/UnifiedAgentEnvironment/dummy-project-repo)

## License

Copyright © 2026 Stefan Bechtold.

Licensed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0).

SPDX-License-Identifier: Apache-2.0
