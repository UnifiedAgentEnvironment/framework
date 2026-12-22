# Marketplace and profile contract v2

## Marketplace contents

A Marketplace is a reusable source declared by one or more project manifests. It may contain native plugin material and an optional `.agentenv/` extension with profile catalogs and related files. Shared instructions and native settings belong to individual profiles. The extension's catalog entry point is `.agentenv/marketplace.yaml`.

```text
marketplace/
├── .agentenv/
│   ├── marketplace.yaml
│   └── profiles/
│       ├── baseline/profile.yaml
│       └── frontend/
│           ├── profile.yaml
│           ├── instructions.md
│           └── agents/
│               ├── codex/config.toml
│               └── claude-code/settings.json
├── plugins/                   # optional native plugin contents
└── skills/                    # optional skill contents
```

The catalog declares the Marketplace's stable ID and display name, plus profiles by stable ID and file path. The Marketplace ID and name are descriptive catalog metadata; project selections continue to identify a Marketplace using the source configured in the project manifest. Profile paths are relative to the `.agentenv/` directory, so `profiles/baseline/profile.yaml` resolves to `.agentenv/profiles/baseline/profile.yaml`. A catalog or profile path MUST resolve inside the Marketplace source.

## Catalog file: `.agentenv/marketplace.yaml`

Rename an existing `.agentenv/config.yaml` catalog to `.agentenv/marketplace.yaml`. The former filename is no longer part of the contract.

The catalog is YAML. `apiVersion` identifies the schema. `id` is the Marketplace's stable identifier, and optional `name` is its display name and defaults to `id`. `profiles` is an ordered list. A declaration may be an ID alone, which resolves to `profiles/<id>/profile.yaml`, or an object with `id` and an explicit `path`.

```yaml
apiVersion: uae@v2
id: team-marketplace
name: Team Marketplace
profiles:
  - id: baseline
    path: profiles/baseline/profile.yaml
  - frontend
```

The profile declaration ID MUST match the `id` in the referenced profile file. Implementations MUST reject duplicate declarations and relative paths containing parent traversal. A resolved catalog entry or asset MUST remain inside the Marketplace source.

A Marketplace can provide only native plugin material. Without `.agentenv/marketplace.yaml`, there are no AgentEnv profiles to load. Implementations SHOULD skip catalog discovery and report the omission in diagnostics when profile loading is requested. Native plugin integration remains available for that source.

Workspace migration leaves the Marketplace source unchanged. The consuming
project stores native runtime data and ownership records in its configuration
directory and applies selected settings and plugin registrations to its code
checkout. See the [runtime data contract](PROJECT-CONFIGURATION.md#agent-runtime-data).

## Profile file: `profile.yaml`

Each profile file is YAML with `apiVersion: uae@v2`, a stable `id`, a human-readable `name`, and an activation policy. Optional `description` describes its purpose. Optional `tags` accepts a string or a list of strings for classification. `activation` is `optional` or `forced`:

- `forced` activates the profile at root when the configured Marketplace has both `agentenv: true` and `trusted: true`. An untrusted source's forced profile requires explicit selection.
- `optional` requires project selection globally or for a configured project path.

Both Marketplace flags default to false and are independent of native plugin registration. Trust applies to the configured source and revision. Changing its source, ref, or sparse selection in the editor clears trust and source-bound selections.

```yaml
apiVersion: uae@v2
id: frontend
name: Frontend conventions
description: Shared guidance for frontend work.
tags: frontend
activation: optional
assets:
  - scripts/check-generated.sh
aiHooks:
  - id: frontend-session-start
    event: SessionStart
    command: ./scripts/session-start.sh
    commandWindows: .\scripts\session-start.ps1
  - id: frontend-before-edit
    event: PreToolUse
    agents: [codex, claude-code]
    matcher: '.*'
    command: ./scripts/check-edit.sh
gitHooks:
  - id: frontend-pre-commit
    event: pre-commit
    command: ./scripts/pre-commit.sh
commandRules:
  - command: git add *
    decision: allow
  - command: git push *
    decision: deny
```

`assets` lists additional files made available to profile commands. Asset paths are relative to the profile directory and MUST remain inside the Marketplace source.

`aiHooks` and `gitHooks` are optional lists. Each hook has a stable `id`, an event name, a `command`, and an optional `commandWindows` alternative. Only AI hooks accept a `matcher` for supported events and an `agents` filter. An omitted or empty hook filter covers all applicable agents. Hook IDs are unique within each type. AI event and Git event names follow the corresponding host interfaces. Implementations may support a documented subset. Hook commands execute with the permissions of the implementing process.

Project selections approve hooks by ID for each globally selected profile. Config defaults eligible hooks to selected for trusted sources and unselected for untrusted sources. Apply uses saved choices. Removing trust invalidates trust-generated selections, while explicit choices remain eligible for explicitly active profiles. Implementations MUST resolve the same effective hook set for each configured agent, subject to agent filters and native event support, and generate the corresponding native configuration. See [Agent hook configuration](PROJECT-CONFIGURATION.md#agent-hook-configuration) for approval, reconciliation and cross-harness consistency.

`commandRules` is an optional list that lets a profile pre-approve, confirm, or block shell commands for the project's agents. Each entry has a `command` prefix, a `decision` of `allow`, `ask`, or `deny`, and optionally `agents` and `justification`. Syntax, resolution, and rendering follow the [command rules contract](PROJECT-CONFIGURATION.md#command-rules). Every decision and scope requires a saved matching selection. Config initially selects eligible rules for trusted sources and leaves untrusted sources unselected. Rules selected for a path are registered at project root and apply project-wide. Like hook commands, rules from a Marketplace are not a security boundary.

## Shared instructions and profile files by agent

A profile MAY provide `instructions.md` beside `profile.yaml`. Its text
contributes once to the shared AGENTS.md at the selected scope and is visible
to all agents using that scope. Agent filters continue to govern native
settings and other agent-specific features. Review any previously
agent-filtered instruction text before migrating it.

Native settings remain in `agents/codex/config.toml` and
`agents/claude-code/settings.json`. A profile's settings apply only when the
profile is active at the project root, since native settings are project-wide
across paths. Implementations SHOULD report settings skipped for path-only
selections.

Apply root profile settings in Marketplace declaration order and profile
catalog order, then merge project settings with highest precedence. JSON
objects and TOML tables merge recursively. Arrays and scalars replace
matching values. Profile `instructions.md`, native settings and managed
Markdown, JSON and TOML assets may use `<AGENTENV_CONFIG_PATH>` for the
configuration repository and `<AGENTENV_CODE_PATH>` for the code repository.
Apply resolves these to the current machine's canonical absolute paths.
See the [repository path placeholder contract](PROJECT-CONFIGURATION.md#repository-path-placeholders)
for examples and escaping rules, and [project files by agent](PROJECT-CONFIGURATION.md#shared-instructions-and-project-files-by-agent)
for project overrides.

Move legacy `agents/codex/AGENTS.md` and `agents/claude-code/CLAUDE.md` to
the shared `instructions.md` after reviewing differences. Remove obsolete
import-only files after review. Marketplace-wide agent defaults remain
unsupported.

## Project selections

Project manifests refer to a profile by `profile-id@marketplace-name`. The Marketplace name for this reference is derived from the configured source. For example, `frontend@team-marketplace` selects `frontend` from `example/team-marketplace`. The catalog's display name is independent of this reference. A project may select a profile at the repository root or under a configured path. Root selections are inherited by child paths.

A private selection file records hook IDs and full command-rule snapshots by source, profile, and scope. Implementations define the file's schema and lifecycle. Config records explicit choices and deselections separately from trust-generated defaults. Apply uses saved choices and current trust without prompting. A changed rule requires a matching snapshot. New items take effect after Config saves them. Existing recorded choices without origin metadata remain explicit.

Marketplace AI and Git hooks are supported only when selected in the global `/ (global)` context at the repository root. Path-scoped hook activation is unsupported. Global selections apply across the project and are inherited by paths. Profiles may still provide instructions and other supported items at a path. Older AgentEnv versions may register path-selected hooks at root, so do not rely on them for path isolation. Native plugin registration and native settings may independently enable hooks or permissions and require their own review.
The [Marketplace example](https://github.com/UnifiedAgentEnvironment/dummy-marketplace) contains a catalog, several profiles, native defaults, and plugin material.
