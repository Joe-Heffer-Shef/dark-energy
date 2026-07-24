---
name: /gpd:set-profile
description: Switch research profile for GPD agents (deep-theory/numerical/exploratory/review/paper-writing)
argument-hint: <profile>
context_mode: projectless
allowed-tools:
  - Read
  - Write
  - Bash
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
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: projectless
    project_reentry_mode: disallowed
```

<objective>
Switch the research profile used by GPD agents. Controls how each agent approaches physics tasks, balancing rigor and depth vs speed and breadth.

**Profiles:**

- **deep-theory**: Formal derivations with full mathematical rigor. Agents prioritize step-by-step proofs, explicit index manipulation, careful treatment of boundary terms, and complete justification of approximations. Best for: publishing-quality analytical work.
- **numerical**: Computational physics mode. Agents prioritize efficient implementations, numerical stability, convergence analysis, and performance. Best for: simulation development, data analysis, large-scale computations.
- **exploratory**: Creative exploration of new ideas. Agents prioritize breadth over depth, order-of-magnitude estimates, dimensional analysis, and rapid feasibility checks. Best for: brainstorming, literature surveys, scoping new directions.
- **review**: Validation and checking mode. Agents prioritize finding errors, verifying limits, cross-checking independent derivations, and testing edge cases. Best for: pre-submission review, debugging calculations, sanity checks.
- **paper-writing**: Publication-focused mode. Agents prioritize clear exposition, proper notation, complete derivation chains, and reader-friendly presentation. Best for: drafting manuscripts, preparing supplementary materials.

This command only changes `model_profile`. If you want to pin concrete runtime model IDs, use `/gpd:set-tier-models`. If you want a workflow preset bundle or broader unattended/configuration changes, use `/gpd:settings` so the existing knobs are resolved together instead of inventing a separate preset block.
  </objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/set-profile.md
</execution_context>

<process>
This is an action command. Follow the included set-profile workflow exactly and execute its update step now; do not only describe the available profiles.
   </process>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
