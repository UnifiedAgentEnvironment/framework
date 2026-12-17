# Command rules for `project.yaml` and `profile.yaml` — design

Status: approved 2026-12-17, spec text written in the three framework documents · Open questions below remain · Framework version: `uae@v2`

## Intent

Teams want to pre-approve or block everyday shell commands (`git add`, `npm run`, `git push`) for every developer, once, in the shared configuration. Today this is only possible by hand-editing each agent's native settings (`settings.json` for Claude Code, `.rules` files for Codex), whose permission models differ. This design adds one tool-neutral list of **command rules** that can be declared in `project.yaml` and in marketplace `profile.yaml` files, and that an implementation renders into each configured agent's native format during apply.

`NOTES.md` already records the wish: "Permissions/Rules per Agent applied — im Projekt, aber auch pro Profile".

## Goals

- Declare command rules once; apply them to Claude Code and Codex without the author knowing either native syntax.
- Allow rules in the project manifest and in profiles, so a marketplace can ship team-wide defaults (for example a `baseline` profile that allows `git add` and denies `git push`).
- Combine rules from all active sources without override semantics or ordering surprises.
- Keep the existing native settings path (`.agentenv/agents/<agent-id>/settings.json|config.toml`) working unchanged for everything that is not a command rule.

## Non-goals

- Unifying other permission topics: file access (`Read`/`Edit` vs. filesystem profiles), network, MCP tool approval, permission modes, sandbox and approval policy. These stay native.
- Mid-command wildcards, exact-match rules, or alternatives inside one rule. Claude supports the first two and Codex supports only literal prefixes and unions, so the shared model keeps the common subset.
- Path-scoped command rules (see Scope).
- Defining a command-line interface or the approval user interface. The framework describes data and meaning only.
- Replacing the sandbox. Command rules are not a security boundary (see Security).

## Anti-goals

- A rule that means something different per agent. If a rule cannot be rendered with the same meaning for an agent, the implementation must say so instead of silently approximating it.
- A marketplace silently widening what agents may run.
- Losing a `deny` rule because a consumer did not understand the field.

## Constraints found in the specification and in `agentenv`

1. **Settings live in the managed agent homes, not in the code repository.** `agentenv` starts Claude with `CLAUDE_CONFIG_DIR=<config>/.agents/claude` and `--setting-sources user`, and Codex with `CODEX_HOME=<config>/.agents/codex`. A `.claude/settings.json` or `.codex/` in the code checkout is not the target. As a consequence, project-allow trust gating in the agents does not apply to rules written into the home.
2. **Arrays are replaced when native settings merge.** A project `permissions.allow` array replaces a Marketplace one. Command rules therefore cannot ride on the native merge.
3. **All paths share one agent home.** A path-scoped declaration cannot be isolated per directory in the settings file.
4. **Apply persists existing home content.** Entries written earlier remain unless the implementation removes them.
5. **Codex rules are experimental** ("may change") and are separate files; they are not part of `config.toml`.
6. **Both agents resolve conflicts by the most restrictive decision** (Claude: deny, then ask, then allow; Codex: forbidden, then prompt, then allow). Specificity does not matter in either.

## Approaches considered

| | Approach | Trade-off |
|---|---|---|
| **A (chosen)** | Abstract `commandRules` in `project.yaml` and `profile.yaml`, unioned, then rendered per agent after the native merge. | One small new contract. Covers only command rules. |
| B | Profiles contribute native settings fragments only. | Closest to today's spec, but array replacement makes profile permissions overwrite each other, and nothing is shared between agents. |
| C | A plus native profile fragments with union merge for permission arrays. | Most flexible, much larger. Can follow A later. |

## Design

### Data model

```yaml
# project.yaml
project:
  commandRules:
    - command: npm run *
      decision: allow
    - command: git push *
      decision: deny
      justification: Pushes go through the review workflow.
```

```yaml
# profile.yaml
apiVersion: uae@v2
id: baseline
name: Baseline
activation: forced
commandRules:
  - command: git add *
    decision: allow
  - command: git commit *
    decision: allow
    agents: [claude-code]       # optional: limit to listed agent IDs
```

| Field | Meaning |
|---|---|
| `command` | Required. Command prefix, see Syntax. |
| `decision` | Required. `allow`, `ask`, or `deny`. |
| `agents` | Optional list of manifest agent IDs. Default: all configured agents. |
| `justification` | Optional text. Rendered where the agent supports it (Codex), ignored otherwise. |

### Syntax

`command` is a sequence of literal tokens separated by whitespace. It matches commands that **begin with** those tokens. A single trailing `*` token is allowed and has no effect on meaning (`git add` and `git add *` are the same rule), so authors may use the familiar Claude form. Validators reject:

- a `*` anywhere except as the last token, or inside a token
- quotes, shell operators (`&&`, `||`, `;`, `|`, `&`), redirections, substitutions and environment assignments in a token
- an empty command

There is no exact-match form. Claude's exact match (rule without `*`) has no Codex equivalent, so offering it would make the same rule mean different things.

### Decisions

| Framework | Claude Code | Codex |
|---|---|---|
| `allow` | `permissions.allow` | `decision="allow"` |
| `ask` | `permissions.ask` | `decision="prompt"` |
| `deny` | `permissions.deny` | `decision="forbidden"` |

### Scope

Command rules are valid at the project root and in profiles. Because all paths share one agent home, `project.paths[].commandRules` is **reserved**: validators reject it in this version rather than applying it globally. Rules of an optional profile that is selected only for a project path are not applied; the implementation reports that. Rules of a forced profile or a root-selected optional profile apply globally.

### Collection and resolution

Active sources are: the project's `commandRules`; the profiles that apply under the existing activation rules (forced, or optional and root-selected). All rules are collected, duplicates (same tokens and agent) are merged, and when the same tokens appear with different decisions the most restrictive wins (`deny` over `ask` over `allow`). Source order does not matter. No source can lift a restriction set by another.

### Approval of `allow` rules from optional profiles

A Marketplace profile that is selected but not reviewed rule by rule could widen what agents run. For `allow` rules that come from an optional profile, an implementation MUST require a recorded approval, stored with the other hook approvals in `selections.yaml` (the schema stays implementation-defined, as for hooks). Without approval the rule is skipped and reported. `deny` and `ask` rules always apply, because they only restrict. `allow` rules from `project.yaml` and from forced profiles apply directly, since the project declared the project manifest and the Marketplace itself.

### Rendering

Rendering happens on each apply, on the machine that applies, after Marketplace defaults and project settings have been merged.

**Claude Code** — `<config>/.agents/claude/settings.json`:
- Each rule becomes `<Tool>(<tokens> *)` in `permissions.allow|ask|deny`, for example `Bash(git add *)`.
- `<Tool>` is `Bash` on macOS and Linux and `PowerShell` on Windows. Native programs such as `git` and `npm` keep the same rule text.
- Rendered entries are added to the existing arrays by union; they do not replace entries from native settings.
- The implementation records the entries it rendered in local runtime state under `.agents/` (Git-excluded). On the next apply it removes the previously rendered entries before adding the current ones, so deleted rules disappear and hand-added ones stay.

**Codex** — `$CODEX_HOME/rules/agentenv-managed.rules` (that is `<config>/.agents/codex/rules/`):
- The file is generated completely on every apply and starts with a "generated, do not edit" header.
- Each rule becomes `prefix_rule(pattern=["git","add"], decision="allow", justification="...")`.
- `default.rules` is never touched; Codex writes "always allow" choices there.

If an agent is not configured in the manifest, nothing is rendered for it.

### Security

- Command rules are conventions enforced by the agent's own matching, not a security boundary. Claude documents that `Bash(git push *)` does not stop `git -C . push`, and a Codex prefix rule has the same gap. Real protection needs sandboxing or managed settings.
- Matching details differ per agent: Claude strips wrappers such as `timeout` and leading `VAR=x`, splits more compound-command forms, and evaluates substitutions for `deny`; Codex splits only simple linear chains and otherwise treats a script as one command. The framework does not equalise these.
- Rules are written into user-scope homes, so they apply without the agents' workspace-trust prompts. Approval of third-party `allow` rules is therefore handled by the framework (above), not by the agent.

### Compatibility

The field is additive and optional in `uae@v2`. See open question 1 for the risk with older consumers.

## Changes to the framework documents

- `PROJECT-CONFIGURATION.md`: new "Command rules" section (model, syntax, resolution, rendering, approval); `commandRules` row and example in the `project:` description; note that `paths[].commandRules` is reserved.
- `MARKETPLACES.md`: `commandRules` in the profile file with example; approval note next to hooks.
- `SPECIFICATION.md`: one paragraph under "Marketplace model" stating that rules, like instructions and hooks, are conventions and not a security boundary.
- `agentenv` implements this in a separate OpenSpec change (`project-manifest`, `marketplace-profiles`, `workspace-apply`); out of scope here.

## Open questions for the owner

1. **Version.** Keep `uae@v2` (additive), or mark the field as requiring a newer minor version? An older implementation that ignores unknown fields would silently drop `deny` rules. A safe option is to require implementations to reject unknown fields in `commandRules` and in the profile file.
2. **Approval record.** Per rule, per profile, or per profile version? This design leaves the schema to the implementation, as for hooks.

## Calls I made (please check)

- Syntax as a token prefix with an optional trailing `*`, no exact match, no alternatives.
- Root and profile scope only; `paths[].commandRules` reserved.
- Approval only for `allow` from optional profiles.
- `PowerShell` chosen by host operating system.
- Codex file name `agentenv-managed.rules`; state file location under `.agents/`.
- `justification` included, `match`/`not_match` examples left for later.

## To verify before implementing

- Codex loads `rules/` from `$CODEX_HOME` (`codex execpolicy check --rules <file> -- <command>` can confirm the matching).
- Whether a Codex `forbidden` rule applies to commands that run inside the sandbox; the documentation describes rules as governing commands outside it.
- Exact Claude PowerShell rule matching for your target commands on a Windows machine.

## Left to the builder

Diagnostic wording, state-file format, approval user interface, ordering of rendered entries, and how Windows hosts with both shells choose the tool.
