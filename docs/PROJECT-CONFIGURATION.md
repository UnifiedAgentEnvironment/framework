# Project configuration contract

## Configuration repository

The project configuration repository stores portable project intent and private guidance separately from the code repository. A typical layout is:

```text
project-config/
├── project.yaml
├── instructions/
│   ├── AGENTS.md
│   ├── CLAUDE.md
│   └── frontend/
│       └── AGENTS.md
├── skills/
│   └── local-skill/
│       └── SKILL.md
├── openspec/                 # or another specification directory
└── .agentenv/
    └── selections.yaml       # optional profile and hook choices
```

`project.yaml` is the public manifest. Files under `instructions/` are private instruction templates. A local skill source may live in the configuration repository or elsewhere. The specification directory contains the project's architecture, decisions, or requirements. The optional `.agentenv/selections.yaml` stores choices made from Marketplace catalogs; it is implementation state and is not part of the public manifest. Implementations may create other machine-local state outside these repositories.

The configuration repository SHOULD be version-controlled and shared with project contributors. It MUST NOT contain credentials or machine-specific checkout paths. The code repository remains separately owned and may be checked out at a different location on each machine.

## `project.yaml`

The manifest is YAML. Its top-level `apiVersion` identifies the framework contract. `kind` is `project`; `id` is a stable project identifier; `name` is a human-readable name; and `version` identifies the project's manifest release. `agents` lists the agent harnesses intended for the project.

```yaml
kind: project
apiVersion: uae@v1
id: sample-project
name: Sample Project
version: 1.0.0

agents:
  - id: codex
  - id: claude-code

environmentVariables:
  - key: APP_MODE
    value: development

specification:
  - arc42: true
    path: docs/architecture
  - adrs: true
    path: docs/decisions
  - spec-driven: true
    framework: openspec

marketplaces:
  - type: github
    source: example-org/team-marketplace
    agentenv: true
    plugins: true
    artefacts: [agents, plugins, mcp, skills]

plugins:
  - id: review-tools@team-marketplace

project:
  repository:
    type: github
    source: example-org/sample-project
  profiles:
    - id: baseline@team-marketplace
  skills:
    - type: local
      source: ./skills/local-skill
      name: local-skill
  paths:
    - path: frontend
      environmentVariables:
        - key: APP_MODE
          value: frontend
      profiles:
        - id: browser-tests@team-marketplace
      skills: []
```

### Top-level fields

| Field | Meaning |
| --- | --- |
| `kind`, `apiVersion` | Manifest kind and versioned schema identifier. |
| `id`, `name`, `version` | Stable project identity, display name, and manifest version. |
| `agents` | Agent harnesses enabled for this project. Each entry has an `id`. |
| `environmentVariables` | Root environment variables, as `key` and scalar `value` entries. |
| `specification` | Enabled architecture, decision, and requirements documentation locations. |
| `marketplaces` | Catalog sources and capabilities used by the project. Each entry has `type` and `source`; it may also declare `ref`, `sparse`, `agents`, `plugins`, `agentenv`, and `artefacts`. |
| `plugins` | Native plugin selectors in `plugin@marketplace` form, optionally limited to agents. |
| `project` | Repository binding and root/path-scoped project declarations. |

`project.repository` identifies the code repository with `type` and `source`. It may include a `ref` for a Git source. `project.profiles` and `project.skills` define root selections. `project.paths` contains repository subdirectories; each path may add environment variables, profiles, and skills. The root is implicit and is not listed as a path. Plugins are project-wide and are declared at the top level.

Environment variables may be declared at the root and on paths. A path's values override root values with the same key. Path strings are relative to the code repository root and identify subdirectories.

### Sources and optional fields

Source declarations use one of three types:

| Type | Source form |
| --- | --- |
| `github` | `owner/repository` |
| `remote` | Git URL |
| `local` | Filesystem path |

Git sources may select a branch, tag, or commit using `ref` or a revision suffix in the source, but not both. Local sources do not use `ref`. Relative local paths are resolved from the file that declares them. Optional fields without a value SHOULD be omitted rather than written as YAML `null`.

A standalone skill declaration has `type`, `source`, and `name`, where `name` matches the skill's `SKILL.md` frontmatter. A plugin declaration has an `id` of `plugin@marketplace`; optional agent lists restrict its applicability.

The `agentenv: true` Marketplace field opts that source into the `.agentenv` catalog extension described in the [Marketplace contract](MARKETPLACES.md). `plugins` controls native plugin registration. `artefacts` is a list of catalog kinds such as `agents`, `plugins`, `mcp`, and `skills`; implementations may use these classifications to filter or display Marketplace contents. An optional `agents` list limits a Marketplace or plugin declaration to the named agent IDs.

## Example

The [complete project configuration example](https://github.com/UnifiedAgentEnvironment/dummy-project-config/blob/main/project.yaml) shows a project with a separate code repository, a Marketplace, root selections, and two scoped paths.
