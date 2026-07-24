---
name: /gpd:tangent
description: Choose how to handle a possible side investigation without silently widening scope
argument-hint: "[optional description]"
context_mode: project-required
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Bash
  - Task
  - AskUserQuestion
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
- Glob
- Grep
- Bash
- Task
- AskUserQuestion
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: project-required
    project_reentry_mode: disallowed
```

<objective>
Decide what to do with an unexpected but non-blocking tangent, side investigation, or alternative path.

Use this when GPD or the researcher notices something interesting that may deserve follow-up, but it is not yet clear whether that follow-up should happen now, be deferred, or become a git-backed hypothesis branch.

The tangent chooser is proposal-first. It should not silently widen scope.

Available outcomes:

- Stay on the main path
- Run a bounded quick check now
- Capture and defer as a todo
- Open an explicit hypothesis branch
</objective>

<execution_context>
@GPD/STATE.md
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/tangent.md
</execution_context>

<inline_guidance>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.

## Tangent Taxonomy

- `/gpd:tangent` is the chooser
- `/gpd:quick` is the bounded side-investigation path
- `/gpd:add-todo` is the defer-and-continue path
- `/gpd:branch-hypothesis` is the explicit git-backed alternative path

Use `branch-hypothesis` only after you have explicitly decided the tangent deserves isolated branch state.

</inline_guidance>

<process>
Follow the included tangent workflow end-to-end.
Preserve the proposal-first rule: do not silently widen scope, auto-branch, or invent a persistent tangent state machine.
Until the user chooses exactly one tangent outcome, do not present `/gpd:quick`, `/gpd:add-todo`, `/gpd:branch-hypothesis`, `/gpd:execute-phase`, or autonomous continuation as the selected next command; keep the next step at the explicit `/gpd:tangent` chooser/user decision.
</process>
