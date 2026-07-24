---
name: /gpd:audit-milestone
description: Audit research milestone completion against original research goals
argument-hint: "[version]"
context_mode: project-required
requires:
  files: ["GPD/ROADMAP.md", "GPD/STATE.md"]
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash
  - Task
  - Write
---
## Command Requirements

Command YAML rules. Use this YAML. Closed schema; no extra keys. Strict booleans only; omit empty optional fields. `command_policy` is the typed additive command-policy wrapper (frontmatter `command-policy`) with integer `schema_version: 1`. Its list fields are string lists, suffix lists use dotted suffixes, and context modes use `global` or `projectless` or `project-aware` or `project-required`. When present, typed command policy controls intake, supporting-context routing, and managed outputs. `allowed_tools` is a tool-name list. `requires` supports only `files`, as a string or string list. `agent` must match a built-in canonical agent label exactly. `project_reentry_capable` is boolean and may be true only with `context_mode: project-required`. Any user-visible completion, checkpoint, blocked return, failed return, retry gate, or stop that expects later action must end with `## > Next Up`; include concrete GPD commands and `gpd:suggest-next` for project-backed recovery.

```yaml
context_mode: project-required
project_reentry_capable: false
allowed_tools:
- Read
- Glob
- Grep
- Bash
- Task
- Write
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
Verify a research milestone achieved its definition of done. Check whether the original research question has been answered, whether all claims are supported by derivations or data, whether results are internally consistent, and whether cross-phase integration is sound.

**This command IS the orchestrator.** Reads existing `*-VERIFICATION.md` files (phases already verified during execute-phase), aggregates open questions and deferred gaps, then spawns an integration checker for cross-phase consistency (e.g., do numerical results match analytical predictions? do approximations used in phase 3 remain valid given the parameter regime explored in phase 5?).
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/audit-milestone.md
</execution_context>

<context>
Version: $ARGUMENTS (optional — defaults to current milestone)

**Original Research Goals:**
@GPD/PROJECT.md
@GPD/REQUIREMENTS.md

**Planned Work:**
@GPD/ROADMAP.md
@GPD/config.json (if exists)

**Completed Work:**
Glob: GPD/phases/*/*SUMMARY.md

Use canonical phase helpers for verification artifacts:
- Local CLI: `gpd phase list`
- Runtime command: `/gpd:show-phase <phase-number>`
- Do not preload raw `*-VERIFICATION.md` globs here.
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

## What Constitutes a Complete Milestone

- **All phases verified:** Every phase has a `*-VERIFICATION.md` with pass/conditional-pass status. No phase should be left unverified.
- **Cross-phase consistency checked:** Results from different phases must agree where they overlap. Analytical predictions from phase N match numerical results from phase M. Parameters used consistently across all phases.
- **Notation stable:** The same symbol means the same thing in every phase. No silent redefinitions of variables, conventions, or normalizations between phases.
- **Requirements 100% covered:** Every REQ-ID from REQUIREMENTS.md is mapped to a completed phase with supporting evidence (derivation, numerical result, or explicit deferral with justification).
- **Open questions catalogued:** Any unresolved issues or surprising results are explicitly listed for the next milestone, not left implicit.

## Common Audit Findings

- **Notation drift between phases:** Phase 1 uses omega for angular frequency, phase 4 uses omega for a solid angle. This silently corrupts any expression that combines results from both phases.
- **Approximation regime mismatch:** Phase 2 derives a result valid for T >> T_c, but phase 5 evaluates it at T = 1.1 T_c where corrections are large.
- **Missing limiting cases:** Results were obtained but never checked against known limits. The audit should flag any result that lacks at least one limiting-case verification.
- **Disconnected phases:** Two phases solve related problems but never compare answers. The integration checker should verify that results are compatible.
- **Deferred items forgotten:** Requirements marked "deferred" during planning that were never revisited or explicitly carried to the next milestone.
- **Inconsistent error bars:** Numerical results from different phases quote uncertainties estimated with different methods or at different confidence levels.

</inline_guidance>

<process>
Execute the included audit-milestone workflow end-to-end.
Preserve all workflow gates (scope determination, verification reading, integration check, requirements coverage, routing).

The audit evaluates research completeness across these dimensions:

1. **Research question coverage** — Has each stated research question been answered or explicitly deferred with justification?
2. **Derivation completeness** — Are all analytical results derived from stated assumptions with no gaps in the logical chain?
3. **Claim support** — Is every claim in summaries backed by either a derivation, a numerical result, or a literature reference?
4. **Internal consistency** — Do results from different phases agree? Do analytical and numerical results match where they should?
5. **Limiting cases** — Have all expected limiting behaviors been checked (e.g., weak coupling, high temperature, non-relativistic limit)?
6. **Dimensional consistency** — Do all expressions have correct dimensions throughout?
7. **Error analysis** — Are uncertainties quantified for numerical results? Are approximation errors bounded?
8. **Literature comparison** — Have results been compared with existing literature where applicable?
9. **Open questions** — Are remaining open questions explicitly catalogued for the next milestone?
   </process>
