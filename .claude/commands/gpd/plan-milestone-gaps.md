---
name: /gpd:plan-milestone-gaps
description: Create phases to close all gaps identified by research milestone audit
context_mode: project-required
requires:
  files: ["GPD/v*-MILESTONE-AUDIT.md"]
allowed-tools:
  - Read
  - Write
  - Bash
  - Glob
  - Grep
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
- Bash
- Glob
- Grep
- AskUserQuestion
requires:
  files:
  - GPD/v*-MILESTONE-AUDIT.md
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: project-required
    project_reentry_mode: disallowed
    required_file_patterns:
    - GPD/v*-MILESTONE-AUDIT.md
```

<objective>
Create all phases necessary to close gaps identified by `/gpd:audit-milestone`.

Reads MILESTONE-AUDIT.md, groups gaps into logical phases, creates phase entries in ROADMAP.md, and offers to plan each phase.

One command creates all fix phases — no manual `/gpd:add-phase` per gap.

Physics research gaps fall into distinct categories that map naturally to phase types:

- **Missing derivations** — An intermediate step was assumed without proof, or a result was quoted without re-derivation in the current notation. Phase type: analytical calculation.
- **Unchecked limiting cases** — A formula should reduce to a known result in some limit (e.g., weak coupling, large N, zero temperature) but this was never verified. Phase type: analytical verification.
- **Unvalidated numerical results** — Code produces numbers but they were never checked against analytical predictions, known benchmarks, or convergence tests. Phase type: numerical validation.
- **Missing error analysis** — Numerical results lack error bars, convergence studies, or systematic error estimates. Approximation bounds were never computed. Phase type: error analysis.
- **Incomplete literature comparison** — Results were not compared with prior work, or discrepancies with published results were noted but not resolved. Phase type: literature review.
- **Unsupported claims** — A summary or conclusion makes a claim that is not backed by any derivation or data in the completed phases. Phase type: depends on the claim.
- **Internal inconsistencies** — Results from different phases disagree (e.g., analytical prediction does not match numerics, or two derivations give different answers). Phase type: debugging / reconciliation.
- **Dimensional or symmetry violations** — An expression has wrong dimensions, or breaks a symmetry that should be preserved. Phase type: analytical correction.
  </objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/plan-milestone-gaps.md
</execution_context>

<context>
**Audit results:**
Glob: GPD/v*-MILESTONE-AUDIT.md (use most recent)

**Original intent (for prioritization):**
@GPD/PROJECT.md
@GPD/REQUIREMENTS.md

**Current state:**
@GPD/ROADMAP.md
@GPD/STATE.md
</context>

<process>
Execute the included plan-milestone-gaps workflow end-to-end.
Preserve all workflow gates (audit loading, prioritization, phase grouping, user confirmation, roadmap updates).

Prioritization should consider:

1. **Correctness blockers first** — Dimensional errors, sign errors, and internal inconsistencies must be resolved before anything else. A wrong result cannot be published or built upon.
2. **Foundations before extensions** — Missing derivations and unchecked limits come before literature comparisons or error analysis, because if the core result is wrong, everything downstream is wasted effort.
3. **Publishability gates** — Error analysis and literature comparison are required for publication but can be deferred if the milestone goal is "establish the result" rather than "write the paper."
4. **Scope control** — Some gaps may be intentionally deferred to the next milestone. The user decides; the system presents options with clear consequences.
   </process>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
