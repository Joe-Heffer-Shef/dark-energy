---
name: /gpd:arxiv-submission
description: Prepare a GPD-owned manuscript for arXiv submission with validation and packaging
argument-hint: "[manuscript root or .tex entrypoint]"
context_mode: project-aware
requires:
  files: ["paper/*.tex", "manuscript/*.tex", "draft/*.tex", "GPD/publication/*/manuscript/*.tex"]
command-policy:
  schema_version: 1
  subject_policy:
    subject_kind: publication
    resolution_mode: explicit_or_project_manuscript
    explicit_input_kinds:
      - manuscript_path
      - manuscript_root
    allow_external_subjects: false
    allow_interactive_without_subject: false
    supported_roots:
      - paper
      - manuscript
      - draft
    bootstrap_allowed: false
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD/publication/{subject_slug}/arxiv
    stage_artifact_policy: gpd_owned_outputs_only
review-contract:
  review_mode: publication
  schema_version: 1
  required_outputs:
    - GPD/publication/{subject_slug}/arxiv/arxiv-submission.tar.gz
  required_evidence:
    - compiled manuscript
    - manuscript-root bibliography audit
    - manuscript-root artifact manifest
    - manuscript-root reproducibility manifest
    - latest peer-review review ledger
    - latest peer-review referee decision
    - latest response-round freshness status
  blocking_conditions:
    - missing project state
    - missing manuscript
    - missing manuscript-root artifact manifest
    - missing manuscript-root bibliography audit
    - missing manuscript-root reproducibility manifest
    - missing compiled manuscript
    - missing conventions
    - missing latest staged peer-review decision evidence
    - manuscript-root reproducibility state is not ready for submission
    - unresolved publication blockers
    - same-round or newer response artifacts without newer staged peer-review clearance
    - latest staged peer-review recommendation blocks submission packaging
    - degraded review integrity
  preflight_checks:
    - command_context
    - project_state
    - manuscript
    - artifact_manifest
    - bibliography_audit
    - bibliography_audit_clean
    - reproducibility_manifest
    - reproducibility_ready
    - compiled_manuscript
    - conventions
    - publication_blockers
    - review_ledger
    - review_ledger_valid
    - referee_decision
    - referee_decision_valid
    - publication_review_outcome
    - manuscript_proof_review
  conditional_requirements:
    - when: theorem-bearing manuscripts are present
      required_evidence:
        - cleared manuscript proof review for theorem-bearing manuscripts
      blocking_conditions:
        - missing or stale manuscript proof review for theorem-bearing manuscripts
      blocking_preflight_checks:
        - manuscript_proof_review
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Grep
  - Glob
  - Task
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
requires:
  files:
  - paper/*.tex
  - manuscript/*.tex
  - draft/*.tex
  - GPD/publication/*/manuscript/*.tex
command_policy:
  schema_version: 1
  subject_policy:
    subject_kind: publication
    resolution_mode: explicit_or_project_manuscript
    explicit_input_kinds:
    - manuscript_path
    - manuscript_root
    allow_external_subjects: false
    allow_interactive_without_subject: false
    supported_roots:
    - paper
    - manuscript
    - draft
    allowed_suffixes:
    - .tex
    bootstrap_allowed: false
  supporting_context_policy:
    project_context_mode: project-aware
    project_reentry_mode: disallowed
    required_file_patterns:
    - paper/*.tex
    - manuscript/*.tex
    - draft/*.tex
    - GPD/publication/*/manuscript/*.tex
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD/publication/{subject_slug}/arxiv
    stage_artifact_policy: gpd_owned_outputs_only
```

## Review Contract

Review-contract YAML rules. Use this YAML. Closed schema; no extra keys. `review_contract` is the wrapper key; `schema_version` must be the integer `1`; Omit empty optional fields. `review_mode`, `required_state`, `preflight_checks`, `conditional_requirements[].when`, and scope-variant preflight fields must use the closed review-contract vocabularies; active YAML values below are authoritative. List fields when present: `required_outputs`, `required_evidence`, `blocking_conditions`, `preflight_checks`, `stage_artifacts`, `scope_variants`; `conditional_requirements[].preflight_checks` and `conditional_requirements[].blocking_preflight_checks` are lists of valid preflight-check values when present. Each `conditional_requirements[].when` value may appear at most once. List fields reject blank entries and duplicates. Each conditional requirement needs one non-empty field. `scope_variants[].scope`/`.activation` must be non-empty strings. `scope_variants[].relaxed_preflight_checks`/`.optional_preflight_checks` are lists of valid preflight-check values when present. Scope override fields `required_outputs_override`, `required_evidence_override`, `blocking_conditions_override` are lists when present. `relaxed_preflight_checks` make named checks non-blocking for that scope; `optional_preflight_checks` make missing inputs advisory. Non-empty scope override lists replace matching top-level lists. Each `scope_variants[].scope` may appear at most once. Each scope variant needs one non-empty override or preflight field. Runtime applies active scope variants additively.

```yaml
review_contract:
  schema_version: 1
  review_mode: publication
  required_outputs:
  - GPD/publication/{subject_slug}/arxiv/arxiv-submission.tar.gz
  required_evidence:
  - compiled manuscript
  - manuscript-root bibliography audit
  - manuscript-root artifact manifest
  - manuscript-root reproducibility manifest
  - latest peer-review review ledger
  - latest peer-review referee decision
  - latest response-round freshness status
  blocking_conditions:
  - missing project state
  - missing manuscript
  - missing manuscript-root artifact manifest
  - missing manuscript-root bibliography audit
  - missing manuscript-root reproducibility manifest
  - missing compiled manuscript
  - missing conventions
  - missing latest staged peer-review decision evidence
  - manuscript-root reproducibility state is not ready for submission
  - unresolved publication blockers
  - same-round or newer response artifacts without newer staged peer-review clearance
  - latest staged peer-review recommendation blocks submission packaging
  - degraded review integrity
  preflight_checks:
  - command_context
  - project_state
  - manuscript
  - artifact_manifest
  - bibliography_audit
  - bibliography_audit_clean
  - reproducibility_manifest
  - reproducibility_ready
  - compiled_manuscript
  - conventions
  - publication_blockers
  - review_ledger
  - review_ledger_valid
  - referee_decision
  - referee_decision_valid
  - publication_review_outcome
  - manuscript_proof_review
  conditional_requirements:
  - when: theorem-bearing manuscripts are present
    required_evidence:
    - cleared manuscript proof review for theorem-bearing manuscripts
    blocking_conditions:
    - missing or stale manuscript proof review for theorem-bearing manuscripts
    blocking_preflight_checks:
    - manuscript_proof_review
```

<objective>
Prepare a completed paper for arXiv submission.

Keep the wrapper thin and let the workflow own validation, packaging, and submission-gate details.

arXiv-specific upload rules stay in the workflow, not this wrapper.

Output: A submission-ready tarball and checklist of manual steps remaining.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/arxiv-submission.md
</execution_context>

<context>
Paper target: $ARGUMENTS (optional manuscript root or `.tex` entrypoint; when omitted, the workflow resolves the active GPD-owned manuscript root).

Explicit manuscript subjects must stay under `paper/`, `manuscript/`, `draft/`, or `GPD/publication/{subject_slug}/manuscript/`.
When `$ARGUMENTS` is omitted, use the current GPD project's resolved manuscript subject only; do not switch to standalone interactive intake or arbitrary external directories.
This remains a project-backed manuscript workflow: package the resolved built manuscript root or its `.tex` entrypoint, not a standalone peer-review artifact such as `.pdf`, `.docx`, `.csv`, `.tsv`, or `.xlsx`.
</context>

<process>
Follow the included arxiv-submission workflow exactly.
</process>

<success_criteria>
- [ ] Workflow ran end to end
- [ ] `GPD/publication/{subject_slug}/arxiv/arxiv-submission.tar.gz` was created
- [ ] The submission checklist was presented
- [ ] The resolved manuscript root and its build, reproducibility, and staged-review artifacts satisfied the workflow gates
</success_criteria>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
