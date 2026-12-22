# Unified Agent Environment Framework Specification

**Framework version:** 2 (`uae@v2`)

## Purpose and scope

Unified Agent Environment defines portable contracts for combining a private project configuration, reusable Marketplace sources, and a code repository into an agent workspace. The framework describes the information and relationships shared by these sources. Implementations choose how users create, validate, resolve, and apply them.

The framework is tool-neutral. It does not prescribe a command-line interface, a workspace manager, a particular agent vendor, or a method for enforcing operating-system access. Native agent features remain subject to the capabilities and trust model of each agent.

## Configuration model

One project configuration binds one code checkout. In Single Repository they share a root. Dual Repository uses separate roots and supports a specification location in either root. The layout determines repository topology, and the specification location determines where Arc42, ADR, Project documentation, and the selected specification framework reside. The project manifest lives at `.agentenv/project.yaml`. Project-scoped agent homes and their runtime data live under `.agentenv/.homedirs/<agent>/` in the configuration directory. AgentEnv ownership records live under `.agentenv/.states/` and in the target agent's `.agentenv/` directory. Git excludes the two configuration-directory runtime paths through its local `info/exclude`. Native `.agents/skills/` and Marketplace metadata retain their locations. Implementations may keep machine-local checkout registrations and shared caches outside both repositories.

Upgrades inspect registered workspaces and request consent before migrating
storage or reapplying configuration. The [runtime data contract](PROJECT-CONFIGURATION.md#agent-runtime-data)
defines how to preserve local data and retry interrupted migrations.

The project manifest selects agents, source repositories, Marketplaces, plugins, skills, environment variables, specification locations, and optional project paths. The project configuration supplies shared instructions and may supply native settings for each selected agent. Marketplace profiles may supply shared instructions and agent-specific settings. A code repository supplies the project content on which the configured agents work.

The [Project configuration contract](PROJECT-CONFIGURATION.md) defines the manifest and private repository layout. The [Marketplace and profile contract](MARKETPLACES.md) defines Marketplace catalogs and profile files.

## Scope and inheritance

The repository root is the global project scope. A project may define additional paths relative to the repository root. Environment variables and skills declared at the root apply throughout the repository. Declarations on a path apply to that path and its descendants, with the closest applicable value taking precedence where values can override one another.

Profile selections may be global or path-scoped. A global selection is inherited by project paths. Required profiles apply whenever their Marketplace is declared; optional profiles require a project selection. A selection can enable a profile's conventions. Optional Marketplace hooks can only be activated in the global `/` context and apply project-wide; path-scoped hook activation is unsupported.

## Marketplace model

A Marketplace is an explicitly declared source. Its catalog can describe profiles with agent-specific files; the same source may also be used for native plugins. Declaring a Marketplace does not by itself establish the authority or correctness of its contents. Teams choose trusted sources through their project configuration and repository policies.

Profile instructions and descriptions express conventions for the agents using the selected scope. Hook commands can run checks at supported agent or version-control events. Command rules declared in the project or in profiles ask each agent to allow, confirm, or block shell commands; the framework resolves them by the most restrictive decision and leaves matching to the agent. None of instructions, hooks, or command rules alone guarantee that a project is compliant or create a security boundary. Implementations and teams remain responsible for native trust prompts, process isolation, repository protections, and operating-system permissions.

Project-enabled hooks SHALL be configured for each applicable harness using its native format and trust mechanism. The framework aims for equivalent behavior and, where supported, identical hook configuration across harnesses. Implementations SHALL report native limitations that prevent an enabled hook from running.

## Portability and implementation boundaries

Project manifests use relative paths for repository subdirectories and source references for external content. Machine-specific checkout paths, credentials, and transient execution state are not part of the portable manifest. Implementations may maintain private selection or reconciliation state, but SHALL keep it distinct from the project manifest and public code repository.

Managed Markdown, JSON and TOML templates may use
`<AGENTENV_CONFIG_PATH>` and `<AGENTENV_CODE_PATH>` to refer to the local
configuration and code repositories. Apply resolves them to canonical absolute
paths, which coincide in Single Repository. The
[repository path placeholder contract](PROJECT-CONFIGURATION.md#repository-path-placeholders)
defines escaping and source preservation.

The contracts in this framework describe data shape and intended meaning. Implementations may add user interfaces and lifecycle behavior while preserving these portable contracts. An implementation-specific specification may define how those contracts are validated and applied. Implementation release numbers can advance independently of the `uae@v2` schema identifier.
