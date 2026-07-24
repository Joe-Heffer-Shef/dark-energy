---
name: /gpd:map-research
description: Map existing research project — theoretical framework, computations, conventions, and open questions
argument-hint: "[optional: specific area to map, e.g., 'hamiltonian' or 'numerics' or 'perturbation-theory']"
context_mode: projectless
allowed-tools:
  - Read
  - AskUserQuestion
  - Bash
  - Glob
  - Grep
  - Write
  - Task
---
## Command Requirements

Command YAML rules. Use this YAML. Closed schema; no extra keys. Strict booleans only; omit empty optional fields. `command_policy` is the typed additive command-policy wrapper (frontmatter `command-policy`) with integer `schema_version: 1`. Its list fields are string lists, suffix lists use dotted suffixes, and context modes use `global` or `projectless` or `project-aware` or `project-required`. When present, typed command policy controls intake, supporting-context routing, and managed outputs. `allowed_tools` is a tool-name list. `requires` supports only `files`, as a string or string list. `agent` must match a built-in canonical agent label exactly. `project_reentry_capable` is boolean and may be true only with `context_mode: project-required`. Any user-visible completion, checkpoint, blocked return, failed return, retry gate, or stop that expects later action must end with `## > Next Up`; include concrete GPD commands and `gpd:suggest-next` for project-backed recovery.

```yaml
context_mode: projectless
project_reentry_capable: false
allowed_tools:
- Read
- AskUserQuestion
- Bash
- Glob
- Grep
- Write
- Task
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: projectless
    project_reentry_mode: disallowed
```

<objective>
Map an existing physics research project using parallel gpd-research-mapper agents.

Orchestrator role: validate the focus area, then hand off to the workflow-owned staged init, mapper fanout, and artifact gating. The workflow init stays bound to the current workspace: if the user is inside a nested verified GPD project, it walks up to that nearest project root; it does not auto-reenter a different recent project.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/map-research.md
</execution_context>

<context>
Focus area: $ARGUMENTS (optional - if provided, tells the workflow which subsystem, theory sector, or computational domain to emphasize)

Project state is loaded by the workflow from the current workspace or its nearest verified ancestor project root if one exists; this wrapper does not duplicate discovery logic or recent-project recovery.
</context>

<process>
Follow the included map-research workflow.
Do not duplicate staged init, mapper fanout, or return routing here.
</process>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
