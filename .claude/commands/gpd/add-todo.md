---
name: /gpd:add-todo
description: Capture idea or task as todo from current research conversation context
argument-hint: "[optional description]"
context_mode: projectless
allowed-tools:
  - Read
  - Write
  - Bash
  - AskUserQuestion
---
## Command Requirements

Command YAML rules. Use this YAML. Closed schema; no extra keys. Strict booleans only; omit empty optional fields. `command_policy` is the typed additive command-policy wrapper (frontmatter `command-policy`) with integer `schema_version: 1`. Its list fields are string lists, suffix lists use dotted suffixes, and context modes use `global` or `projectless` or `project-aware` or `project-required`. When present, typed command policy controls intake, supporting-context routing, and managed outputs. `allowed_tools` is a tool-name list. `requires` supports only `files`, as a string or string list. `agent` must match a built-in canonical agent label exactly. `project_reentry_capable` is boolean and may be true only with `context_mode: project-required`. Any user-visible completion, checkpoint, blocked return, failed return, retry gate, or stop that expects later action must end with `## > Next Up`; include concrete GPD commands and `gpd:suggest-next` for project-backed recovery.

```yaml
context_mode: projectless
project_reentry_capable: false
allowed_tools:
- Read
- Write
- Bash
- AskUserQuestion
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: projectless
    project_reentry_mode: disallowed
```

<objective>
Capture an idea, task, or issue that surfaces during a GPD session as a structured todo for later work.

Typical physics research todos include:

- "Check limiting case where coupling constant vanishes"
- "Derive equation of motion from the effective Lagrangian"
- "Run simulation with doubled grid resolution for convergence check"
- "Compare with reference [N] Table III values"
- "Verify dimensional consistency of Eq. (17)"
- "Write section on methodology and approximation scheme"
- "Plot dispersion relation for three parameter regimes"
- "Compute error bars using jackknife resampling"
- "Check that result reduces to known expression in non-relativistic limit"
- "Add physical interpretation of the imaginary part of the self-energy"
  </objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/add-todo.md
</execution_context>

<process>
Follow the included add-todo workflow exactly. Let the workflow discover and inspect project state only when the current workspace has one.
   </process>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
