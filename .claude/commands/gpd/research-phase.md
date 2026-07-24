---
name: /gpd:research-phase
description: Research how to tackle a phase (standalone - usually use /gpd:plan-phase instead)
argument-hint: "<phase-number>"
context_mode: project-required
command-policy:
  schema_version: 1
  subject_policy:
    subject_kind: phase
    resolution_mode: phase_number
    explicit_input_kinds:
      - phase-number
    allow_interactive_without_subject: false
allowed-tools:
  - AskUserQuestion
  - Read
  - Bash
  - Task
---
## Command Requirements

Command YAML rules. Use this YAML. Closed schema; no extra keys. Strict booleans only; omit empty optional fields. `command_policy` is the typed additive command-policy wrapper (frontmatter `command-policy`) with integer `schema_version: 1`. Its list fields are string lists, suffix lists use dotted suffixes, and context modes use `global` or `projectless` or `project-aware` or `project-required`. When present, typed command policy controls intake, supporting-context routing, and managed outputs. `allowed_tools` is a tool-name list. `requires` supports only `files`, as a string or string list. `agent` must match a built-in canonical agent label exactly. `project_reentry_capable` is boolean and may be true only with `context_mode: project-required`. Any user-visible completion, checkpoint, blocked return, failed return, retry gate, or stop that expects later action must end with `## > Next Up`; include concrete GPD commands and `gpd:suggest-next` for project-backed recovery.

```yaml
context_mode: project-required
project_reentry_capable: false
allowed_tools:
- AskUserQuestion
- Read
- Bash
- Task
command_policy:
  schema_version: 1
  subject_policy:
    subject_kind: phase
    resolution_mode: phase_number
    explicit_input_kinds:
    - phase-number
    allow_interactive_without_subject: false
  supporting_context_policy:
    project_context_mode: project-required
    project_reentry_mode: disallowed
```

<objective>
Research how to tackle a phase. Use this command when you want phase-specific investigation before planning or when you need to re-research after planning is complete.

Orchestrator role: validate the phase input, then hand off to the workflow-owned staged init, typed-return routing, and artifact gating.

**Why subagent:** Fresh context keeps the phase survey scoped instead of carrying stale planning detail.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/research-phase.md
</execution_context>

<context>
Phase number: $ARGUMENTS (required)

Normalize phase input before any directory lookups.
</context>

<process>
Follow the included research-phase workflow.
Do not duplicate init, spawn, or return routing here.
Research depth follows the workflow-owned `research_mode`.
</process>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
