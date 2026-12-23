# Project configuration contract v2

## Configuration repository

The configuration directory stores portable project settings and agent guidance. It can be the code checkout or a separate configuration directory. The example below shows a Dual Repository project with specifications in Config.

```text
project-config/
├── .agentenv/
│   ├── .homedirs/             # local native runtime data, excluded from Git
│   ├── .states/               # local AgentEnv ownership records, excluded from Git
│   ├── project.yaml
│   ├── selections.yaml       # profile, hook and command-rule choices
│   └── agents/
│       ├── AGENTS.md            # shared instructions
│       ├── paths/
│       │   └── frontend/AGENTS.md
│       ├── codex/config.toml
│       └── claude-code/settings.json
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

The defaults are `projectLayout: dual` and, for Dual Repository, `specificationLocation: config`. For Single Repository the config and target refer to the same canonical directory. Omit `project.repository` and `specificationLocation` in that layout. Dual Repository requires `project.repository`. All OpenSpec or Spec Kit, Arc42, ADR, and Project paths are relative to the specification root shown above.

Single Repository and Dual Repository with a local source can use directories without Git. Implementations SHOULD apply the supported configuration and report Git-only operations they skip, including local exclusions and Git hook installation.

Layout is a one-time project choice. A team changing between Single and Dual handles repository consolidation and Git history itself. Within Dual Repository, changing the specification location relocates the configured specification and documentation trees. Implementations that provide relocation SHOULD preview the move, check both checkouts, and preserve claims on existing files and Git exclusions. The location controls file placement.

## Shared instructions and project files by agent

The optional `.agentenv/agents/AGENTS.md` is the shared project instruction
template. Scoped templates live under
`.agentenv/agents/paths/<project-path>/AGENTS.md`. Apply generates one
`AGENTS.md` per scope from the shared template, selected profile guidance,
documentation references and skill rules, including when only Claude Code
is enabled. The root file lists configured paths and links to their generated
`AGENTS.md` files when they contain instructions. Empty results, including
whitespace-only files, are omitted. Apply removes unchanged managed copies
that become empty and preserves project-owned files. In Config,
edit the templates under Path Configuration, directly after Relative Path.
Claude Code must support reading AGENTS.md directly. Its
built-in reader requires version 2.1.277 or later, or 2.1.281 or later in
some environments. Existing CLAUDE.md or CLAUDE.local.md files and native
settings can affect discovery. AgentEnv does not generate CLAUDE.md.

Native settings remain under `.agentenv/agents/<agent-id>/`.
Codex uses `config.toml` and Claude Code uses `settings.json`. Move old
agent-specific instruction files to the shared template after reviewing
differences. An import-only Claude file contains no independent guidance.
Preserve project-owned files when migrating.

Documentation entries `arc42`, `adr` and `project` have an enablement
value and a path relative to the specification root. Project defaults to
enabled at `docs/project`, including for existing manifests without an
entry. It follows the same directory and link rules as Arc42 and ADR.
Set `project: false` to disable it.
The former `custom` entry is accepted on read and is saved as `project`.

Each apply MUST merge present project settings files into the target's `.codex/config.toml` and `.claude/settings.json`, after the [active Marketplace profiles' agent settings](MARKETPLACES.md#profile-files-by-agent). Project values override matching settings. JSON objects and TOML tables merge recursively, so unrelated keys remain wherever they were defined. A supplied array or scalar replaces the value at its key. Claude hook groups are merged without duplicating matching entries, in accordance with the native hook behavior. A missing settings file leaves that project layer unapplied. [Command rules](#command-rules) are applied after this merge and add to permission arrays instead of replacing them.

## Repository path placeholders

Use the following literal placeholders in managed Markdown (`.md`), JSON
(`.json`) and TOML (`.toml`) templates, including shared instructions and
native agent settings.

| Placeholder | Value at Apply |
| --- | --- |
| `<AGENTENV_CONFIG_PATH>` | Canonical absolute path to the configuration repository. |
| `<AGENTENV_CODE_PATH>` | Canonical absolute path to the code repository. |

In Single Repository both placeholders resolve to the same directory. In Dual
Repository each resolves to its own checkout on the current machine. This lets
teams share templates without committing machine-specific paths.

Apply replaces every occurrence in the managed output, including JSON and TOML
keys and string values. Paths are escaped for the output format on Windows,
macOS and Linux. Source templates remain unchanged. A dry run compares the
same rendered content without writing it. These literal placeholders do not
expand other placeholders or environment variables such as `$HOME`.

For example, a shared `AGENTS.md` template can say
`Read the project context in <AGENTENV_CONFIG_PATH> and work in <AGENTENV_CODE_PATH>.`
Native settings can use the same placeholders as values or keys.

```json
{
  "permissions": {
    "additionalDirectories": ["<AGENTENV_CONFIG_PATH>"]
  }
}
```

```toml
[projects."<AGENTENV_CODE_PATH>"]
trust_level = "trusted"
```

The examples are template content. The generated settings contain the resolved
paths. Project settings and active root-profile settings use the same expansion.

## Agent hook configuration

The project's recorded selections determine which Marketplace hooks are enabled. The editor defaults eligible items to selected for trusted sources and unselected for untrusted sources. Implementations MUST save explicit selections and deselections separately from trust-generated defaults. Apply MUST use saved choices and current trust. Removing trust invalidates automatic choices and leaves explicit choices eligible for explicitly active profiles. Implementations MUST resolve applicable hooks for each configured agent, respecting the hook's agent filter and project scope. A project selection authorizes configuration of the hook for applicable agents.

Marketplace AI and Git hooks are supported only when selected in the global `/ (global)` context, which corresponds to the repository root. Activating hooks under a project path is unsupported. Global hooks apply project-wide, including all paths. A profile may still be selected for a path for its instructions and other supported items. Do not rely on path-selected hooks for isolation. Older AgentEnv versions may still register them at root. Native settings and plugins can independently configure hooks and permissions and require separate review.

Implementations MUST aim for the same hook behavior across all configured harnesses. Use the same event, matcher, command, scope and ordering wherever the native interfaces support them. The native files and approval mechanisms may differ. Report unsupported events, matchers or trust requirements and any setting that prevents an enabled hook from running. Implementations MUST NOT silently treat an unavailable hook as active.

For example, Codex uses native hook definitions and matching hook trust state. Claude Code uses the `hooks` section of `settings.json` and has no documented per-hook trust hash. Claude's workspace trust and managed policy still apply. An interactive workspace trust dialog may be required, and headless sessions have different trust behavior. Implementations MUST NOT fabricate native trust fields or mark a workspace trusted on the user's behalf. If the native host cannot run an enabled hook, report the reason before presenting the environment as ready.

| Harness | Native hook configuration | Managed start |
| --- | --- | --- |
| Codex | `.codex/hooks.json` and matching `hooks.state` entries in `.codex/config.toml` | Supply matching state through a supported user or session layer when the Codex version ignores project-layer trust. |
| Claude Code | `hooks` in `.claude/settings.json` | Include the same enabled hooks in the managed Claude home's `settings.json` when the launch loads only user settings. |

These are equivalent project selections expressed in each harness's native format. A native trust requirement can still apply to the workspace itself. Implementations SHOULD identify the supported harness versions and verify the effective configuration for those versions.

Reconcile only generated hook entries and preserve unrelated native settings and hooks. Remove entries no longer enabled, detect conflicting edits, and make repeated application idempotent. Runtime state and machine-specific native keys stay local.

## Command rules

Command rules let the project and Marketplace profiles pre-approve, confirm, or block shell commands once for every configured agent. They are declared as `commandRules` in `project.yaml` (under `project`) and in a Marketplace [`profile.yaml`](MARKETPLACES.md#profile-file-profileyaml). Everything else about permissions, such as file access, network, MCP tools, permission modes, and sandbox or approval policy, stays in the native settings files.

```yaml
project:
  commandRules:
    - command: npm run *
      decision: allow
    - command: git push *
      decision: deny
      justification: Pushes go through the review workflow.
```

| Field | Meaning |
| --- | --- |
| `command` | Required. A command prefix. |
| `decision` | Required. `allow`, `ask`, or `deny`. |
| `agents` | Optional list of manifest agent IDs. Without it the rule applies to every configured agent. |
| `justification` | Optional text. Implementations render it where the agent supports it and otherwise ignore it. |

### Command syntax

A `command` is a sequence of literal tokens separated by whitespace and matches every command that begins with those tokens. One trailing `*` token is allowed and has no effect on the meaning: `git add` and `git add *` are the same rule. There is no exact-match form, because agents do not share one. Implementations MUST reject a `*` anywhere else, quotes, shell operators (`&&`, `||`, `;`, `|`, `&`), redirections, substitutions, environment assignments, and an empty command.

Implementations that support this field MUST reject invalid or unknown rule fields. The field is additive in `uae@v2`. Older consumers may reject it or silently ignore it, so teams must upgrade their consumers before relying on rules.

### Decisions

| Framework | Claude Code | Codex |
| --- | --- | --- |
| `allow` | `permissions.allow` | `decision="allow"` |
| `ask` | `permissions.ask` | `decision="prompt"` |
| `deny` | `permissions.deny` | `decision="forbidden"` |

### Scope and resolution

Command rules are declared at the project root and in profiles. `project.paths[].commandRules` is reserved and MUST be rejected in this version. Rules selected from a path profile are registered at project root and apply project-wide. Implementations SHOULD report this scope when resolving the rules.

Implementations collect project rules and eligible saved profile rules, merge duplicates, and resolve conflicts for the same prefix by the most restrictive decision, `deny` over `ask` over `allow`. Source order has no effect. Every profile rule decision requires a saved snapshot matching the source, profile, scope, normalized tokens, decision, agents, and justification. A changed or missing snapshot does not select the rule. Project rules apply directly. An unselected profile rule does not suppress a matching project rule.

### Rendering

Implementations render the resolved rules on every apply, after Marketplace defaults and project settings have been merged, and write them into the target checkout.

- **Claude Code**: each rule becomes `<Tool>(<tokens> *)` in `permissions.allow`, `permissions.ask`, or `permissions.deny` of the target's `.claude/settings.json`, for example `Bash(git add *)`. `<Tool>` is `Bash` on macOS and Linux and `PowerShell` on Windows. Implementations add the entries to the existing arrays and record them in local ownership state under `.claude/.agentenv/`. On the next apply they MUST remove the entries recorded earlier before adding the current ones, so removed rules disappear and entries added by hand remain.
- **Codex**: implementations generate `.codex/rules/agentenv-managed.rules` in the target checkout and rewrite it completely on every apply. The file MUST begin with a generated, do-not-edit notice. Each rule becomes `prefix_rule(pattern=["git", "add"], decision="allow")`, with `justification` when present. They MUST NOT write to `default.rules`, which Codex maintains itself. Codex rules are experimental and govern requests to run outside the sandbox.

An agent that is not configured in the manifest receives nothing. If a rule cannot be rendered for an agent with the same meaning, implementations MUST report that instead of approximating it.

Command rules are not a security boundary. Each agent matches rules against the command text it sees: wrappers, alternative spellings such as `git -C . push`, and compound commands are handled differently by Claude Code and Codex, and the framework does not equalise them. Codex can split simple shell chains, while more complex scripts may be treated as a single invocation. Use agent sandboxing and managed settings where a command must reliably be blocked.

## Agent runtime data

Implementations MUST store native runtime homes under `<config-dir>/.agentenv/.homedirs/<agent>/`, keyed by the native launch name. Starts from the code root and its configured paths share the same home for an agent. AgentEnv MUST write configured native settings and plugin registrations into the target's `.codex/` and `.claude/` directories. AgentEnv ownership records live under `<config-dir>/.agentenv/.states/` and the target agent's `.agentenv/` directory.

For a Git configuration repository, implementations MUST exclude `.agentenv/.homedirs/` and `.agentenv/.states/` through Git's local `info/exclude`. Implementations SHALL migrate the previous `.agenthome/` and `.agentenv-state/` directories without overwriting existing destinations and update stored native cache paths. The legacy spelling `.agentenv-states/` is also supported. During an upgrade, implementations SHALL inspect registered workspaces and obtain user consent before moving storage, migrating native settings, and reapplying configuration. Declining SHALL leave those workspaces unchanged. Newly generated target settings and ownership files SHOULD be excluded locally when they can contain machine-specific paths. Existing tracked project settings MUST be preserved and merged. An archive that includes hidden files can capture runtime data along with portable configuration.

Codex loads project settings only when the project is trusted. Options restricted to user or session scope SHALL be supplied from configured project values as session overrides. Avoid placing secrets in those values. Legacy managed-home settings SHALL be moved into the target with a backup. Implementations do not migrate previous homes under `.agents/<agent>/`. Native `.agents/skills/` and Marketplace metadata remain untouched. Preserve Git exclusions without recorded ownership and detect tracked runtime data and unsafe paths before writing.

### Workspace migration during upgrades

Before changing a registered workspace, implementations SHALL inspect its
configuration directory and target, including the new runtime and state paths.
They SHALL report conflicts and ask the user to approve migration. Declining
leaves the workspace and its registration unchanged. Noninteractive upgrades
SHALL leave migration for an explicit later action.

After approval, implementations SHALL move legacy storage, update stored cache
paths, migrate managed native settings into the target with backups, and
reapply and verify the project configuration. Preserve credentials, session
history, and unrelated native data. Existing conflicting destinations require
review. An interrupted migration SHALL remain identifiable and be retryable.
AgentEnv exposes `agentenv workspace migrate --dry-run` for inspection and
`agentenv workspace migrate [CONFIG_DIR]` for later approval. The `--yes`
option explicitly approves migration for scripts. When upgrading from a
version with an older bundled installer, run the migration command once
after installing the new version.

Apply reconciles project-wide plugins per agent using native installation
and removal commands. Reordering declarations has no effect. Removing a
declaration or disabling an agent removes only owned installations. A
compatible constraint change updates the record; an incompatible version
requires a verified native update or reinstall. Preserve unrelated plugins
and user data. Marketplace replacements retire owned plugins first and
register the new source before reinstalling them. Report ambiguous ownership
and interrupted operations for review. Preview and diagnostics remain
read-only.

## `.agentenv/project.yaml`

The manifest is YAML. Its top-level `apiVersion` identifies the framework contract. `id` is a stable project identifier; `name` is a human-readable name; and `version` identifies the project's manifest release. `agents` lists the agent harnesses intended for the project.

```yaml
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
  - project: true
    path: docs/project
  - spec-driven: true
    framework: openspec

marketplaces:
  - type: github
    source: example-org/team-marketplace
    agentenv: true
    trusted: true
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
  commandRules:
    - command: npm run *
      decision: allow
    - command: git push *
      decision: deny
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
| `apiVersion` | Versioned schema identifier, `uae@v2`. |
| `id`, `name`, `version` | Stable project identity, display name, and manifest version. |
| `projectLayout` | `single` or `dual`. Defaults to `dual`. |
| `specificationLocation` | `config` or `code` in Dual Repository. Defaults to `config`. |
| `agents` | Agent harnesses enabled for this project. Each entry has an `id`. |
| `environmentVariables` | Root environment variables, as `key` and scalar `value` entries. |
| `specification` | Enabled architecture, decision, and requirements documentation locations. |
| `marketplaces` | Catalog sources and capabilities used by the project. Each entry has `type` and `source`; it may also declare `ref`, `sparse`, `agents`, `plugins`, `agentenv`, and `artefacts`. |
| `plugins` | Native plugin selectors in `plugin@marketplace` form, optionally limited to agents. |
| `project` | Repository binding and root/path-scoped project declarations. |

In Dual Repository, `project.repository` identifies the code repository with `type` and `source`. It may include a `ref` for a Git source. `project.profiles` and `project.skills` define root selections. `project.commandRules` declares root [command rules](#command-rules). `project.paths` contains repository subdirectories; each path may add environment variables, profiles, and skills. The root is implicit and is not listed as a path. Plugins are project-wide and are declared at the top level.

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

Git-backed standalone skills may set `sparse` to the repository-relative directory containing their `SKILL.md`, for example `skills/git-commit`. The file must have the declared name and a nonempty description. Absolute paths, parent traversal and unsafe components are rejected. Local and Marketplace skill declarations cannot set `sparse`. Without it, AgentEnv searches the source recursively. Sparse checkouts include the selected skill's regular assets and request Git blob filtering when supported. A server may transfer all objects while the working tree remains sparse.

Marketplace `agentenv` and `trusted` are independent booleans, both defaulting to false. `agentenv: true` opts the source into the catalog extension described in the [Marketplace contract](MARKETPLACES.md). `trusted: true` permits automatic activation of forced profiles at root and supplies selected item defaults in Config. Trust has no effect while AgentEnv is disabled. Untrusted forced profiles require explicit project selection. Optional profiles always require selection.

`plugins` controls native plugin registration independently and defaults to true. `artefacts` is a list of catalog kinds such as `agents`, `plugins`, `mcp`, and `skills`. An optional `agents` list limits a Marketplace or plugin declaration to the named agent IDs.

Teams migrating from implicit forced profiles should review each source, explicitly enable AgentEnv, and set trust only for approved sources. Review and save hook and rule choices in Config. Native settings and plugins have independent effects and should be reviewed separately.

## Example

The [complete project configuration example](https://github.com/UnifiedAgentEnvironment/dummy-project-config/blob/main/.agentenv/project.yaml) shows a project with a separate code repository, a Marketplace, root selections, and two scoped paths.
