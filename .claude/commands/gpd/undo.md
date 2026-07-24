---
name: /gpd:undo
description: Rollback last GPD operation with safety checkpoint
context_mode: project-required
allowed-tools:
  - Read
  - Bash
  - Grep
  - Glob
---
## Command Requirements

Command YAML rules. Use this YAML. Closed schema; no extra keys. Strict booleans only; omit empty optional fields. `command_policy` is the typed additive command-policy wrapper (frontmatter `command-policy`) with integer `schema_version: 1`. Its list fields are string lists, suffix lists use dotted suffixes, and context modes use `global` or `projectless` or `project-aware` or `project-required`. When present, typed command policy controls intake, supporting-context routing, and managed outputs. `allowed_tools` is a tool-name list. `requires` supports only `files`, as a string or string list. `agent` must match a built-in canonical agent label exactly. `project_reentry_capable` is boolean and may be true only with `context_mode: project-required`. Any user-visible completion, checkpoint, blocked return, failed return, retry gate, or stop that expects later action must end with `## > Next Up`; include concrete GPD commands and `gpd:suggest-next` for project-backed recovery.

```yaml
context_mode: project-required
project_reentry_capable: false
allowed_tools:
- Read
- Bash
- Grep
- Glob
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: project-required
    project_reentry_mode: disallowed
```

<objective>
Safely rollback the last GPD-related git commit. Creates a safety checkpoint tag before reverting so the operation itself is reversible.

Use this when a plan, execution, or verification produced incorrect results and you want to undo cleanly.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/undo.md
</execution_context>

<context>
@GPD/STATE.md
</context>

<process>
This wrapper runs the undo workflow directly. Any stopping points come from the workflow's own safety gates and confirmation steps.

Execute the included undo workflow end-to-end.
Preserve all safety gates and confirmation steps.
The workflow owns commit selection, impact preview, confirmation, checkpointing, revert behavior, state repair, and merge-commit rejection.

After the workflow completes its revert, preserve its record-backtrack offer: Enter = Y invokes the runtime-installed `/gpd:record-backtrack` command with structured runtime arguments for `reverted_commit`, `trigger`, and inferable `phase`. The child workflow still collects remaining required row fields before append. `n` skips; `e` opens the form in-place for freeform edits.
Preserve the `[Y/n/e]` prompt shape.

**SAFETY:** Never undo merge commits. Never force-push. Always create checkpoint first.
</process>

<success_criteria>

- [ ] Undo workflow executed as the authority for rollback mechanics
- [ ] Workflow-owned safety gates and confirmation steps preserved
- [ ] Record-backtrack child command described with structured runtime arguments
</success_criteria>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
