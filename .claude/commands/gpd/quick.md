---
name: /gpd:quick
description: Execute a quick research task with GPD guarantees (atomic commits, state tracking) but skip optional agents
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
Execute small, ad-hoc research tasks in an initialized GPD project with GPD guarantees (atomic commits and durable state tracking) while skipping optional agents (research, plan-checker, verifier). The workflow owns the staged quick planner handoff, executor routing, and completion record.

Quick mode keeps the same guarantees with a shorter path:

- Spawns gpd-planner (quick mode) + gpd-executor(s)
- Skips gpd-phase-researcher, gpd-plan-checker, gpd-verifier
- Quick tasks live in `GPD/quick/` separate from planned phases
- Records completion through structured `gpd state` commands and the quick-task summary files, not a custom STATE.md table.

Use when: You know exactly what to do and the task is small enough to not need research or verification.

Typical quick tasks in physics research:

- Quick calculation (evaluate an integral, check an order-of-magnitude estimate)
- Quick dimensional analysis check (verify units of a new expression)
- Quick literature lookup (find a specific constant, formula, or reference)
- Quick plot generation (visualize a function, overlay data sets)
- Quick sanity check (verify a sign, confirm a symmetry argument, test a special case)
- Quick unit conversion (switch between natural units and SI)
- Quick error propagation (estimate uncertainty in a derived quantity)
- Quick numerical spot-check (evaluate a formula at known parameter values)
  </objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/quick.md
</execution_context>

<context>
@GPD/STATE.md
</context>

<inline_guidance>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.

## When to Use Quick vs Full Workflow

**Use `/gpd:quick` for:**

- Single calculation (evaluate an integral, compute a coefficient, check an identity)
- Formula or factor verification (is the prefactor 1/2 or 1/4?)
- Dimensional analysis of a specific expression
- Order-of-magnitude estimate or scaling argument
- Quick numerical spot-check at known parameter values
- Small self-contained tasks with a clear one-step answer

**Use full workflow (`/gpd:plan-phase` + `/gpd:execute-phase`) for:**

- Multi-step derivations where intermediate results feed into later steps
- Numerical pipelines requiring convergence testing and parameter sweeps
- Work that must be traceable to requirements (REQ-IDs)
- Anything that might produce results cited in a paper

## Rigor Expectations in Quick Mode

Quick mode skips research and verification agents, but the physics must still be correct:

- State assumptions and approximations even for quick tasks
- Include dimensional analysis for any new expression produced
- If a quick task reveals unexpected complexity, stop and promote it to a full phase with `/gpd:add-phase` or `/gpd:insert-phase`

</inline_guidance>

<process>
Execute the included quick workflow end-to-end.
Preserve all workflow gates (validation, task description, staged planner loading, planning, execution, preflight, state updates, commits).
</process>
