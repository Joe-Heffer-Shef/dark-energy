---
name: /gpd:revise-phase
description: Supersede a completed phase and create a replacement for iterative revision
argument-hint: '<phase-number> <reason for revision>'
context_mode: project-required
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Grep
  - Glob
  - Task
---
## Command Requirements

Command YAML rules. Use this YAML. Closed schema; no extra keys. Strict booleans only; omit empty optional fields. `command_policy` is the typed additive command-policy wrapper (frontmatter `command-policy`) with integer `schema_version: 1`. Its list fields are string lists, suffix lists use dotted suffixes, and context modes use `global` or `projectless` or `project-aware` or `project-required`. When present, typed command policy controls intake, supporting-context routing, and managed outputs. `allowed_tools` is a tool-name list. `requires` supports only `files`, as a string or string list. `agent` must match a built-in canonical agent label exactly. `project_reentry_capable` is boolean and may be true only with `context_mode: project-required`. Any user-visible completion, checkpoint, blocked return, failed return, retry gate, or stop that expects later action must end with `## > Next Up`; include concrete GPD commands and `gpd:suggest-next` for project-backed recovery.

```yaml
context_mode: project-required
project_reentry_capable: false
allowed_tools:
- Read
- Write
- Edit
- Bash
- Grep
- Glob
- Task
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: project-required
    project_reentry_mode: disallowed
```

<objective>
Supersede a completed research phase and create a replacement phase for iterative revision. Preserves the original phase as historical record while creating a new phase that inherits valid decisions and addresses what needs to change.

Purpose: Support non-linear research where earlier results must be revisited after new insights. Common reasons include:

- A later calculation revealed a flawed assumption in an earlier phase
- Referee feedback requires reworking a derivation with a different method
- New experimental data invalidates a key result
- A sign error or approximation breakdown was discovered downstream
- A better approach became apparent after completing subsequent phases

Output: Original phase marked as superseded, replacement phase created with inherited context, downstream dependencies updated, git commit as historical record.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/revise-phase.md
</execution_context>

<context>
Arguments: $ARGUMENTS (format: <phase-number> "<reason for revision>")

@GPD/ROADMAP.md
@GPD/STATE.md
</context>

<process>
Parse arguments: the phase number is the first token, everything after the first space is the reason for revision.

Execute the included revise-phase workflow end-to-end.
Preserve all validation gates (completed phase check, scope analysis, supersession marking, dependency updates) and commit.
</process>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
