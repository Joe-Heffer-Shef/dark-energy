---
name: /gpd:verify-work
description: Verify research results through physics consistency checks
argument-hint: "[phase] [--dimensional] [--limits] [--convergence] [--regression] [--all]"
context_mode: project-required
requires:
  files: ["GPD/ROADMAP.md"]
review-contract:
  review_mode: review
  schema_version: 1
  required_outputs:
    - "GPD/phases/XX-name/XX-VERIFICATION.md"
  required_evidence:
    - roadmap
    - phase summaries
    - artifact files
  blocking_conditions:
    - missing project state
    - missing roadmap
    - missing phase artifacts
    - degraded review integrity
  preflight_checks:
    - command_context
    - project_state
    - roadmap
    - phase_lookup
    - phase_artifacts
    - phase_summaries
    - phase_proof_review
  required_state: phase_executed
allowed-tools:
  - Read
  - AskUserQuestion
  - Bash
  - Glob
  - Grep
  - Edit
  - Write
  - Task
  - mcp__gpd_verification__get_bundle_checklist
  - mcp__gpd_verification__suggest_contract_checks
  - mcp__gpd_verification__run_contract_check
---
## Command Requirements

Command YAML rules. Use this YAML. Closed schema; no extra keys. Strict booleans only; omit empty optional fields. `command_policy` is the typed additive command-policy wrapper (frontmatter `command-policy`) with integer `schema_version: 1`. Its list fields are string lists, suffix lists use dotted suffixes, and context modes use `global` or `projectless` or `project-aware` or `project-required`. When present, typed command policy controls intake, supporting-context routing, and managed outputs. `allowed_tools` is a tool-name list. `requires` supports only `files`, as a string or string list. `agent` must match a built-in canonical agent label exactly. `project_reentry_capable` is boolean and may be true only with `context_mode: project-required`. Any user-visible completion, checkpoint, blocked return, failed return, retry gate, or stop that expects later action must end with `## > Next Up`; include concrete GPD commands and `gpd:suggest-next` for project-backed recovery.

```yaml
context_mode: project-required
project_reentry_capable: false
allowed_tools:
- Read
- AskUserQuestion
- Bash
- Glob
- Grep
- Edit
- Write
- Task
- mcp__gpd_verification__get_bundle_checklist
- mcp__gpd_verification__suggest_contract_checks
- mcp__gpd_verification__run_contract_check
requires:
  files:
  - GPD/ROADMAP.md
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: project-required
    project_reentry_mode: disallowed
    required_file_patterns:
    - GPD/ROADMAP.md
```

## Review Contract

Review-contract YAML rules. Use this YAML. Closed schema; no extra keys. `review_contract` is the wrapper key; `schema_version` must be the integer `1`; Omit empty optional fields. `review_mode`, `required_state`, `preflight_checks`, `conditional_requirements[].when`, and scope-variant preflight fields must use the closed review-contract vocabularies; active YAML values below are authoritative. List fields when present: `required_outputs`, `required_evidence`, `blocking_conditions`, `preflight_checks`, `stage_artifacts`, `scope_variants`; `conditional_requirements[].preflight_checks` and `conditional_requirements[].blocking_preflight_checks` are lists of valid preflight-check values when present. Each `conditional_requirements[].when` value may appear at most once. List fields reject blank entries and duplicates. Each conditional requirement needs one non-empty field. `scope_variants[].scope`/`.activation` must be non-empty strings. `scope_variants[].relaxed_preflight_checks`/`.optional_preflight_checks` are lists of valid preflight-check values when present. Scope override fields `required_outputs_override`, `required_evidence_override`, `blocking_conditions_override` are lists when present. `relaxed_preflight_checks` make named checks non-blocking for that scope; `optional_preflight_checks` make missing inputs advisory. Non-empty scope override lists replace matching top-level lists. Each `scope_variants[].scope` may appear at most once. Each scope variant needs one non-empty override or preflight field. Runtime applies active scope variants additively.

```yaml
review_contract:
  schema_version: 1
  review_mode: review
  required_outputs:
  - GPD/phases/XX-name/XX-VERIFICATION.md
  required_evidence:
  - roadmap
  - phase summaries
  - artifact files
  blocking_conditions:
  - missing project state
  - missing roadmap
  - missing phase artifacts
  - degraded review integrity
  preflight_checks:
  - command_context
  - project_state
  - roadmap
  - phase_lookup
  - phase_artifacts
  - phase_summaries
  - phase_proof_review
  required_state: phase_executed
```

<objective>
Run the staged verification workflow for an executed phase.

Output: `GPD/phases/XX-name/XX-VERIFICATION.md`. This workflow is only valid once the phase has reached the `phase_executed` state.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/verify-work.md
</execution_context>

<context>
Phase: $ARGUMENTS (optional)
- If provided: Verify specific phase (e.g., "4")
- If not provided: Check for active sessions or prompt for phase

@GPD/STATE.md
@GPD/ROADMAP.md
</context>

<process>
**CRITICAL: First, read the full workflow file using the Read tool:**
Follow the included workflow file exactly.

The workflow file owns the detailed check taxonomy; this wrapper only bootstraps the canonical verification surfaces and delegates the physics checks.
  </process>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
