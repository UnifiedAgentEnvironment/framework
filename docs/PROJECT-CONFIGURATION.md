# Project configuration contract v2

## Configuration repository

The configuration directory stores portable project settings and agent guidance. It can be the code checkout or a separate configuration directory. The example below shows a Dual Repository project with specifications in Config.

```text
project-config/
├── .agentenv/
│   ├── project.yaml
│   ├── selections.yaml       # optional profile and hook choices
│   └── agents/               # optional project files by manifest agent ID
│       ├── codex/
│       │   ├── AGENTS.md
│       │   ├── config.toml
│       │   └── paths/
│       │       └── frontend/AGENTS.md
│       └── claude-code/
│           ├── CLAUDE.md
│           ├── settings.json
│           └── paths/
│               └── frontend/CLAUDE.md
├── .agents/                  # local agent runtime data, excluded from Git
│   ├── codex/
│   └── claude/
├── skills/
│   └── local-skill/
│       └── SKILL.md
└── openspec/                 # or another specification directory
```

`.agentenv/project.yaml` is the project manifest. Private instruction templates live under `.agentenv/agents/`. A local skill source may live in the configuration repository or elsewhere. The specification directory contains the project's architecture, decisions, or requirements. The optional `.agentenv/selections.yaml` stores choices made from Marketplace catalogs separately from the manifest.

The portable configuration SHOULD be version-controlled and shared with project contributors. Credentials and machine-specific checkout paths MUST stay out of version control. In Dual Repository the code checkout may be at a different location on each machine.

## Project layout and specification location

| `projectLayout` | `specificationLocation` | Code target | Specification root |
| --- | --- | --- | --- |
| `single` | Omitted | Config directory | Config directory |
| `dual` | `config` | Separate code checkout | Config directory |
| `dual` | `code` | Separate code checkout | Code checkout |

The defaults are `projectLayout: dual` and, for Dual Repository, `specificationLocation: config`. For Single Repository the config and target refer to the same canonical checkout. Omit `project.repository` and `specificationLocation` in that layout. Dual Repository requires `project.repository`. All OpenSpec or Spec Kit, Arc42, and ADR paths are relative to the specification root shown above.

Layout is a one-time project choice. A team changing between Single and Dual handles repository consolidation and Git history itself. Within Dual Repository, changing the specification location relocates the configured specification and documentation trees. Implementations that provide relocation SHOULD preview the move, check both checkouts, and preserve claims on existing files and Git exclusions. The location controls file placement.

## Project files by agent

The project may provide files under `.agentenv/agents/<agent-id>/`. The directory name matches the ID in the manifest, and each agent defines its own native filenames.

| Agent ID | Base instructions in the target checkout root | Settings in the managed agent home |
| --- | --- | --- |
| `codex` | `AGENTS.md` | `config.toml` |
| `claude-code` | `CLAUDE.md` | `settings.json` |

A present base instruction file MUST lead the corresponding generated root file when that agent is configured. The root file also incorporates applicable profile guidance and generated instructions. A Claude template can include `@AGENTS.md` to import the generated root instructions explicitly. For a configured project path, the same native instruction filenames may be supplied in `.agentenv/agents/<agent-id>/paths/<project-path>/`. The template starts the corresponding generated file in that checkout directory. For example, `.agentenv/agents/codex/paths/frontend/AGENTS.md` provides the base for `frontend/AGENTS.md` in the checkout.

Each apply MUST merge present project settings files into the corresponding managed homes, after Marketplace defaults. Project values override matching settings. JSON objects and TOML tables merge recursively, so unrelated keys remain wherever they were defined. A supplied array or scalar replaces the value at its key. A missing settings file leaves that project layer unapplied.

## Agent runtime data

Implementations MUST store project-scoped agent homes under `<config-dir>/.agents/<agent>/`, keyed by the native launch name, such as `codex` or `claude`. Starts from the code root and its configured paths share the same home for an agent. The project configuration directory is the namespace for this data, so its runtime data can be archived with the directory.

The `.agents/` tree is local to the checkout. For a Git configuration repository, implementations MUST exclude it through Git's local `info/exclude`. A directory archive that includes hidden files can capture the runtime data along with the portable configuration.

## `.agentenv/project.yaml`

The manifest is YAML. Its top-level `apiVersion` identifies the framework contract. `kind` is `project`; `id` is a stable project identifier; `name` is a human-readable name; and `version` identifies the project's manifest release. `agents` lists the agent harnesses intended for the project.

```yaml
kind: project
apiVersion: uae@v2
id: sample-project
name: Sample Project
version: 1.0.0
projectLayout: dual
specificationLocation: config

agents:
  - id: codex
  - id: claude-code

environmentVariables:
  - key: APP_MODE
    value: development

specification:
  - arc42: true
    path: docs/arc42
  - adr: true
    path: docs/adr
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
| `projectLayout` | `single` or `dual`. Defaults to `dual`. |
| `specificationLocation` | `config` or `code` in Dual Repository. Defaults to `config`. |
| `agents` | Agent harnesses enabled for this project. Each entry has an `id`. |
| `environmentVariables` | Root environment variables, as `key` and scalar `value` entries. |
| `specification` | Enabled architecture, decision, and requirements documentation locations. |
| `marketplaces` | Catalog sources and capabilities used by the project. Each entry has `type` and `source`; it may also declare `ref`, `sparse`, `agents`, `plugins`, `agentenv`, and `artefacts`. |
| `plugins` | Native plugin selectors in `plugin@marketplace` form, optionally limited to agents. |
| `project` | Repository binding and root/path-scoped project declarations. |

In Dual Repository, `project.repository` identifies the code repository with `type` and `source`. It may include a `ref` for a Git source. `project.profiles` and `project.skills` define root selections. `project.paths` contains repository subdirectories; each path may add environment variables, profiles, and skills. The root is implicit and is not listed as a path. Plugins are project-wide and are declared at the top level.

Environment variables may be declared at the root and on paths. A path's values override root values with the same key. Path strings are relative to the code repository root and identify subdirectories.

### Sources and optional fields

Source declarations use one of three types:

| Type | Source form |
| --- | --- |
| `github` | `owner/repository` |
| `remote` | Git URL |
| `local` | Filesystem path |

Git sources may select a branch, tag, or commit using `ref` or a revision suffix in the source, but not both. Local sources do not use `ref`. Relative local repository, Marketplace, and skill sources in the manifest resolve from the configuration repository root. Specification and documentation paths resolve from their specification root. Optional fields without a value SHOULD be omitted rather than written as YAML `null`.

A standalone skill declaration has `type`, `source`, and `name`, where `name` matches the skill's `SKILL.md` frontmatter. A plugin declaration has an `id` of `plugin@marketplace`; optional agent lists restrict its applicability.

The `agentenv: true` Marketplace field opts that source into the `.agentenv` catalog extension described in the [Marketplace contract](MARKETPLACES.md). `plugins` controls native plugin registration. `artefacts` is a list of catalog kinds such as `agents`, `plugins`, `mcp`, and `skills`; implementations may use these classifications to filter or display Marketplace contents. An optional `agents` list limits a Marketplace or plugin declaration to the named agent IDs.

## Example

The [complete project configuration example](https://github.com/UnifiedAgentEnvironment/dummy-project-config/blob/main/.agentenv/project.yaml) shows a project with a separate code repository, a Marketplace, root selections, and two scoped paths.
