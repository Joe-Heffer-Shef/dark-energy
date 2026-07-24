---
name: /gpd:branch-hypothesis
description: Create a hypothesis branch for parallel investigation of an alternative approach
argument-hint: "<description>"
context_mode: project-required
requires:
  files: ["GPD/ROADMAP.md", "GPD/STATE.md"]
allowed-tools:
  - Read
  - Write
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
- Write
- Bash
- Grep
- Glob
requires:
  files:
  - GPD/ROADMAP.md
  - GPD/STATE.md
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: project-required
    project_reentry_mode: disallowed
    required_file_patterns:
    - GPD/ROADMAP.md
    - GPD/STATE.md
```

<objective>
Create a git branch for investigating an alternative hypothesis or approach in parallel with the main line of research.

Hypothesis branches allow a researcher to explore "what if?" questions without polluting the main research state. Each branch gets its own STATE.md fork and hypothesis documentation, enabling side-by-side comparison later via /gpd:compare-branches.

Common triggers:

- Two valid approximation schemes and you want to compare both
- A reviewer suggests an alternative derivation pathway
- Numerical instability might be resolved by a different algorithm
- An alternative physical interpretation needs to be tested
- Different gauge choices or regularization schemes to compare
  </objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/branch-hypothesis.md
</execution_context>

<context>
Arguments: $ARGUMENTS (format: <description of hypothesis>)

@GPD/STATE.md
@GPD/ROADMAP.md
</context>

<process>
Execute the included branch-hypothesis workflow end-to-end.
Preserve all validation gates (argument parsing, git state checks, branch creation, hypothesis documentation).
</process>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
