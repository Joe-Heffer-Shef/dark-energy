---
name: /gpd:progress
description: Check research progress, show context, and route to next action (execute or plan)
argument-hint: "[--brief | --full | --reconcile]"
context_mode: project-required
project_reentry_capable: true
requires:
  files: ["GPD/PROJECT.md"]
allowed-tools:
  - AskUserQuestion
  - Read
  - Bash
  - Grep
  - Glob
---
## Command Requirements

Command YAML rules. Use this YAML. Closed schema; no extra keys. Strict booleans only; omit empty optional fields. `command_policy` is the typed additive command-policy wrapper (frontmatter `command-policy`) with integer `schema_version: 1`. Its list fields are string lists, suffix lists use dotted suffixes, and context modes use `global` or `projectless` or `project-aware` or `project-required`. When present, typed command policy controls intake, supporting-context routing, and managed outputs. `allowed_tools` is a tool-name list. `requires` supports only `files`, as a string or string list. `agent` must match a built-in canonical agent label exactly. `project_reentry_capable` is boolean and may be true only with `context_mode: project-required`. Any user-visible completion, checkpoint, blocked return, failed return, retry gate, or stop that expects later action must end with `## > Next Up`; include concrete GPD commands and `gpd:suggest-next` for project-backed recovery.

```yaml
context_mode: project-required
project_reentry_capable: true
allowed_tools:
- AskUserQuestion
- Read
- Bash
- Grep
- Glob
requires:
  files:
  - GPD/PROJECT.md
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: project-required
    project_reentry_mode: allowed
    required_file_patterns:
    - GPD/PROJECT.md
```

<objective>
Check physics research progress and route to the next action.

Runtime note: `--brief`, `--full`, and `--reconcile` are runtime-surface
options for `/gpd:progress`. The local CLI `gpd progress` is a separate
read-only renderer that takes `json|bar|table` and does not accept these flags.
The local CLI also supports `--watch` / `-w` (with `--interval` and `--exit-on-idle`) for a polling heartbeat.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/progress.md
</execution_context>

<process>
Follow the included workflow exactly. Do not duplicate the workflow logic here.
</process>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
