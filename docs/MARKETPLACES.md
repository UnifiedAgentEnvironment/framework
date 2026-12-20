# Marketplace and profile contract v2

## Marketplace contents

A Marketplace is a reusable source declared by one or more project manifests. It may contain native plugin material and an optional `.agentenv/` extension with profile catalogs and related files. Agent instructions and settings belong to individual profiles. The extension's catalog entry point is `.agentenv/marketplace.yaml`.

```text
marketplace/
├── .agentenv/
│   ├── marketplace.yaml
│   └── profiles/
│       ├── baseline/profile.yaml
│       └── frontend/
│           ├── profile.yaml
│           └── agents/
│               ├── codex/
│               │   ├── AGENTS.md
│               │   └── config.toml
│               └── claude-code/
│                   ├── CLAUDE.md
│                   └── settings.json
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

## Profile file: `profile.yaml`

Each profile file is YAML with `apiVersion: uae@v2`, a stable `id`, a human-readable `name`, and an activation policy. Optional `description` describes its purpose. Optional `tags` accepts a string or a list of strings for classification. `activation` is `optional` or `forced`:

- `forced` means the profile applies whenever a project declares the Marketplace.
- `optional` means the project selects it globally or for a configured project path.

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

Project selections approve optional hooks by ID and scope. Hooks of forced profiles apply with the profile. Implementations MUST resolve the same effective hook set for each configured agent, subject to agent filters and native event support, and generate the corresponding native configuration. See [Agent hook configuration](PROJECT-CONFIGURATION.md#agent-hook-configuration) for approval, reconciliation and cross-harness consistency.

`commandRules` is an optional list that lets a profile pre-approve, confirm, or block shell commands for the project's agents. Each entry has a `command` prefix, a `decision` of `allow`, `ask`, or `deny`, and optionally `agents` and `justification`. Syntax, resolution, and rendering follow the [command rules contract](PROJECT-CONFIGURATION.md#command-rules). Rules of a profile apply when the profile applies: always for a `forced` profile, and for an `optional` profile when the project selects it at the repository root. An `allow` rule from an optional profile additionally needs the project's recorded approval, as hooks do; `deny` and `ask` rules apply without it. Like hook commands, rules from a Marketplace are not a security boundary.

## Profile files by agent

Each profile MAY provide agent-specific files under `agents/<agent-id>/` beside `profile.yaml`. Codex uses `AGENTS.md` and `config.toml`; Claude Code uses `CLAUDE.md` and `settings.json`. Instruction files contribute to the matching agent's generated instructions at the selected scope. A profile's settings apply only when the profile is forced or selected at the project root, since the managed agent home is shared across paths. Implementations SHOULD report settings skipped for path-only selections.

Apply root profile settings in Marketplace declaration order and profile catalog order, then merge project settings with highest precedence. JSON objects and TOML tables merge recursively. Arrays and scalars replace matching values. Expand the same project-directory placeholders used by project agent settings. See the [project files by agent](PROJECT-CONFIGURATION.md#project-files-by-agent).

Move former Marketplace-wide `.agentenv/agents/<agent-id>/` files into the profiles that should provide them. A former `AGENTS.md` beside `profile.yaml` becomes `agents/codex/AGENTS.md` or `agents/claude-code/CLAUDE.md` as appropriate. Marketplace-wide agent defaults and shared profile snippets are no longer part of this contract.

## Project selections

Project manifests refer to a profile by `profile-id@marketplace-name`. The Marketplace name for this reference is derived from the configured source. For example, `frontend@team-marketplace` selects `frontend` from `example/team-marketplace`. The catalog's display name is independent of this reference. A project may select an optional profile at the repository root or under a configured path. Root selections are inherited by child paths. A separate private selection file records approved hook IDs and approvals for `allow` command rules from optional profiles. Implementations define the file's schema and lifecycle. Path-only selections do not apply command rules.

The [Marketplace example](https://github.com/UnifiedAgentEnvironment/dummy-marketplace) contains a catalog, several profiles, native defaults, and plugin material.
