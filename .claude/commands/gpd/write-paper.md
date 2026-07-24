---
name: /gpd:write-paper
description: Structure and write a physics paper from project research results or a bounded external-authoring intake
argument-hint: "[--intake path/to/write-paper-authoring-input.json]"
context_mode: project-aware
command-policy:
  schema_version: 1
  subject_policy:
    subject_kind: publication
    resolution_mode: project_manuscript_or_bootstrap
    explicit_input_kinds:
      - authoring_intake_manifest
    allow_external_subjects: false
    allow_interactive_without_subject: false
    supported_roots:
      - paper
      - manuscript
      - draft
    bootstrap_allowed: true
  supporting_context_policy:
    project_context_mode: project-aware
    project_reentry_mode: disallowed
  output_policy:
    output_mode: manuscript_local_plus_gpd_auxiliary
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD/publication/{subject_slug}/manuscript
    stage_artifact_policy: allowed
review-contract:
  review_mode: publication
  schema_version: 1
  required_outputs:
    - "${PAPER_DIR}/{topic_specific_stem}.tex"
    - "${PAPER_DIR}/PAPER-CONFIG.json"
    - "${PAPER_DIR}/ARTIFACT-MANIFEST.json"
    - "${PAPER_DIR}/BIBLIOGRAPHY-AUDIT.json"
    - "${PAPER_DIR}/reproducibility-manifest.json"
    - "GPD/review/REVIEW-LEDGER{round_suffix}.json"
    - "GPD/review/REFEREE-DECISION{round_suffix}.json"
    - "GPD/REFEREE-REPORT{round_suffix}.md"
    - "GPD/REFEREE-REPORT{round_suffix}.tex"
  required_evidence:
    - "project-backed lane: research artifacts and verification reports"
    - "external-authoring lane: explicit `--intake` manifest with claim-to-evidence bindings"
    - bibliography / citation-source input
  blocking_conditions:
    - missing project state for project-backed runs
    - missing roadmap for project-backed runs
    - missing conventions for project-backed runs without explicit intake conventions
    - no research artifacts for project-backed runs
    - missing or incomplete explicit `--intake` manifest for external-authoring runs
    - claim without explicit evidence binding in the external-authoring intake
    - degraded review integrity
  preflight_checks:
    - command_context
    - project_state
    - roadmap
    - conventions
    - research_artifacts
    - verification_reports
    - manuscript
    - artifact_manifest
    - bibliography_audit
    - bibliography_audit_clean
    - reproducibility_manifest
    - reproducibility_ready
    - manuscript_proof_review
  scope_variants:
    - scope: explicit_intake_manifest
      activation: validated explicit external authoring intake manifest was supplied outside a project
      relaxed_preflight_checks:
        - project_state
        - roadmap
        - conventions
        - research_artifacts
        - verification_reports
        - manuscript_proof_review
      optional_preflight_checks:
        - artifact_manifest
        - bibliography_audit
        - bibliography_audit_clean
        - reproducibility_manifest
        - reproducibility_ready
      required_outputs_override:
        - "${PAPER_DIR}/{topic_specific_stem}.tex"
        - "${PAPER_DIR}/PAPER-CONFIG.json"
        - "${PAPER_DIR}/ARTIFACT-MANIFEST.json"
        - "${PAPER_DIR}/BIBLIOGRAPHY-AUDIT.json"
        - "${PAPER_DIR}/reproducibility-manifest.json"
      required_evidence_override:
        - validated external authoring intake manifest with explicit claim-to-evidence bindings
      blocking_conditions_override:
        - invalid or incomplete external authoring intake manifest
  conditional_requirements:
    - when: theorem-bearing claims are present
      required_outputs:
        - "GPD/review/PROOF-REDTEAM{round_suffix}.md"
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Grep
  - Glob
  - Task
  - WebSearch
  - AskUserQuestion
---
## Command Requirements

Command YAML rules. Use this YAML. Closed schema; no extra keys. Strict booleans only; omit empty optional fields. `command_policy` is the typed additive command-policy wrapper (frontmatter `command-policy`) with integer `schema_version: 1`. Its list fields are string lists, suffix lists use dotted suffixes, and context modes use `global` or `projectless` or `project-aware` or `project-required`. When present, typed command policy controls intake, supporting-context routing, and managed outputs. `allowed_tools` is a tool-name list. `requires` supports only `files`, as a string or string list. `agent` must match a built-in canonical agent label exactly. `project_reentry_capable` is boolean and may be true only with `context_mode: project-required`. Any user-visible completion, checkpoint, blocked return, failed return, retry gate, or stop that expects later action must end with `## > Next Up`; include concrete GPD commands and `gpd:suggest-next` for project-backed recovery.

```yaml
context_mode: project-aware
project_reentry_capable: false
allowed_tools:
- Read
- Write
- Edit
- Bash
- Grep
- Glob
- Task
- WebSearch
- AskUserQuestion
command_policy:
  schema_version: 1
  subject_policy:
    subject_kind: publication
    resolution_mode: project_manuscript_or_bootstrap
    explicit_input_kinds:
    - authoring_intake_manifest
    allow_external_subjects: false
    allow_interactive_without_subject: false
    supported_roots:
    - paper
    - manuscript
    - draft
    allowed_suffixes:
    - .tex
    - .md
    bootstrap_allowed: true
  supporting_context_policy:
    project_context_mode: project-aware
    project_reentry_mode: disallowed
  output_policy:
    output_mode: manuscript_local_plus_gpd_auxiliary
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD/publication/{subject_slug}/manuscript
    stage_artifact_policy: allowed
```

## Review Contract

Review-contract YAML rules. Use this YAML. Closed schema; no extra keys. `review_contract` is the wrapper key; `schema_version` must be the integer `1`; Omit empty optional fields. `review_mode`, `required_state`, `preflight_checks`, `conditional_requirements[].when`, and scope-variant preflight fields must use the closed review-contract vocabularies; active YAML values below are authoritative. List fields when present: `required_outputs`, `required_evidence`, `blocking_conditions`, `preflight_checks`, `stage_artifacts`, `scope_variants`; `conditional_requirements[].preflight_checks` and `conditional_requirements[].blocking_preflight_checks` are lists of valid preflight-check values when present. Each `conditional_requirements[].when` value may appear at most once. List fields reject blank entries and duplicates. Each conditional requirement needs one non-empty field. `scope_variants[].scope`/`.activation` must be non-empty strings. `scope_variants[].relaxed_preflight_checks`/`.optional_preflight_checks` are lists of valid preflight-check values when present. Scope override fields `required_outputs_override`, `required_evidence_override`, `blocking_conditions_override` are lists when present. `relaxed_preflight_checks` make named checks non-blocking for that scope; `optional_preflight_checks` make missing inputs advisory. Non-empty scope override lists replace matching top-level lists. Each `scope_variants[].scope` may appear at most once. Each scope variant needs one non-empty override or preflight field. Runtime applies active scope variants additively.

```yaml
review_contract:
  schema_version: 1
  review_mode: publication
  required_outputs:
  - ${PAPER_DIR}/{topic_specific_stem}.tex
  - ${PAPER_DIR}/PAPER-CONFIG.json
  - ${PAPER_DIR}/ARTIFACT-MANIFEST.json
  - ${PAPER_DIR}/BIBLIOGRAPHY-AUDIT.json
  - ${PAPER_DIR}/reproducibility-manifest.json
  - GPD/review/REVIEW-LEDGER{round_suffix}.json
  - GPD/review/REFEREE-DECISION{round_suffix}.json
  - GPD/REFEREE-REPORT{round_suffix}.md
  - GPD/REFEREE-REPORT{round_suffix}.tex
  required_evidence:
  - 'project-backed lane: research artifacts and verification reports'
  - 'external-authoring lane: explicit `--intake` manifest with claim-to-evidence
    bindings'
  - bibliography / citation-source input
  blocking_conditions:
  - missing project state for project-backed runs
  - missing roadmap for project-backed runs
  - missing conventions for project-backed runs without explicit intake conventions
  - no research artifacts for project-backed runs
  - missing or incomplete explicit `--intake` manifest for external-authoring runs
  - claim without explicit evidence binding in the external-authoring intake
  - degraded review integrity
  preflight_checks:
  - command_context
  - project_state
  - roadmap
  - conventions
  - research_artifacts
  - verification_reports
  - manuscript
  - artifact_manifest
  - bibliography_audit
  - bibliography_audit_clean
  - reproducibility_manifest
  - reproducibility_ready
  - manuscript_proof_review
  conditional_requirements:
  - when: theorem-bearing claims are present
    required_outputs:
    - GPD/review/PROOF-REDTEAM{round_suffix}.md
  scope_variants:
  - scope: explicit_intake_manifest
    activation: validated explicit external authoring intake manifest was supplied
      outside a project
    relaxed_preflight_checks:
    - project_state
    - roadmap
    - conventions
    - research_artifacts
    - verification_reports
    - manuscript_proof_review
    optional_preflight_checks:
    - artifact_manifest
    - bibliography_audit
    - bibliography_audit_clean
    - reproducibility_manifest
    - reproducibility_ready
    required_outputs_override:
    - ${PAPER_DIR}/{topic_specific_stem}.tex
    - ${PAPER_DIR}/PAPER-CONFIG.json
    - ${PAPER_DIR}/ARTIFACT-MANIFEST.json
    - ${PAPER_DIR}/BIBLIOGRAPHY-AUDIT.json
    - ${PAPER_DIR}/reproducibility-manifest.json
    required_evidence_override:
    - validated external authoring intake manifest with explicit claim-to-evidence
      bindings
    blocking_conditions_override:
    - invalid or incomplete external authoring intake manifest
```

<objective>
Structure and write a physics paper from completed research results or a bounded explicit external-authoring intake.

Keep the wrapper thin and let the workflow own the full pipeline.

**Why subagent:** Publication drafting and review coordination burn context fast.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/write-paper.md
</execution_context>

<context>
Project manuscript context or intake: $ARGUMENTS

This wrapper supports two truthful lanes only:
- project-backed authoring from the current GPD project and its resolved manuscript subject
- bounded external authoring from `--intake path/to/write-paper-authoring-input.json`

The workflow normalizes either lane before calling `validate command-context` or `validate review-preflight`. External authoring is fail-closed and intake-manifest driven: no generic workspace mining, no positional-folder discovery, and no reuse of `PAPER-CONFIG.json` as the intake contract. See `./.claude/get-physics-done/references/publication/publication-pipeline-modes.md` for the canonical publication boundary.
All durable external-authoring state lives under `GPD/publication/{subject_slug}/...`: `GPD/publication/{subject_slug}/intake/` for intake/provenance only, and `GPD/publication/{subject_slug}/manuscript/` as the only authoritative manuscript/build root.
Project-backed runs may use the `paper/` root or a managed project manuscript lane such as `GPD/publication/{subject_slug}/manuscript`; GPD-owned review/response auxiliaries stay under `GPD/`.
</context>

<process>
Follow the included workflow file exactly.
</process>

<success_criteria>
- [ ] Workflow ran end to end
- [ ] Final manuscript artifacts exist on disk
- [ ] Project-backed lane: final review artifacts exist on disk when embedded staged review runs
- [ ] External-authoring lane: manuscript-root artifacts were produced and the workflow routed to standalone `/gpd:peer-review`
- [ ] Theorem-bearing manuscripts retain the proof-redteam gate
</success_criteria>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
