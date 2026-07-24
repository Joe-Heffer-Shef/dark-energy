---
name: /gpd:peer-review
description: Conduct a staged six-pass peer review of a manuscript and supporting research artifacts from the current GPD project or an explicit external artifact
argument-hint: "[paper directory or manuscript/artifact path]"
context_mode: project-aware
requires:
  files: ["paper/*.tex", "paper/*.md", "manuscript/*.tex", "manuscript/*.md", "draft/*.tex", "draft/*.md"]
command-policy:
  schema_version: 1
  subject_policy:
    subject_kind: publication
    resolution_mode: explicit_or_project_manuscript
    explicit_input_kinds:
      - manuscript_root
      - manuscript_path
      - publication_artifact_path
    allow_external_subjects: true
    allow_interactive_without_subject: true
    supported_roots:
      - paper
      - manuscript
      - draft
    allowed_suffixes:
      - .tex
      - .md
      - .txt
      - .pdf
      - .docx
      - .csv
      - .tsv
      - .xlsx
      - .xlsm
    bootstrap_allowed: false
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD
review-contract:
  review_mode: publication
  schema_version: 1
  required_outputs:
    - "${REVIEW_ROOT}/CLAIMS{round_suffix}.json"
    - "${REVIEW_ROOT}/STAGE-reader{round_suffix}.json"
    - "${REVIEW_ROOT}/STAGE-literature{round_suffix}.json"
    - "${REVIEW_ROOT}/STAGE-math{round_suffix}.json"
    - "${REVIEW_ROOT}/STAGE-physics{round_suffix}.json"
    - "${REVIEW_ROOT}/STAGE-interestingness{round_suffix}.json"
    - "${REVIEW_ROOT}/REVIEW-LEDGER{round_suffix}.json"
    - "${REVIEW_ROOT}/REFEREE-DECISION{round_suffix}.json"
    - "${PUBLICATION_ROOT}/REFEREE-REPORT{round_suffix}.md"
    - "${PUBLICATION_ROOT}/REFEREE-REPORT{round_suffix}.tex"
  required_evidence:
    - "existing manuscript or explicit external artifact target"
  blocking_conditions:
    - "missing manuscript or explicit external artifact target"
    - "degraded review integrity"
    - "unsupported physical significance claims"
    - "collapsed novelty or venue fit"
  preflight_checks:
    - "command_context"
    - "manuscript"
    - "manuscript_proof_review"
  stage_artifacts:
    - "${REVIEW_ROOT}/CLAIMS{round_suffix}.json"
    - "${REVIEW_ROOT}/STAGE-reader{round_suffix}.json"
    - "${REVIEW_ROOT}/STAGE-literature{round_suffix}.json"
    - "${REVIEW_ROOT}/STAGE-math{round_suffix}.json"
    - "${REVIEW_ROOT}/STAGE-physics{round_suffix}.json"
    - "${REVIEW_ROOT}/STAGE-interestingness{round_suffix}.json"
    - "${REVIEW_ROOT}/REVIEW-LEDGER{round_suffix}.json"
    - "${REVIEW_ROOT}/REFEREE-DECISION{round_suffix}.json"
  conditional_requirements:
    - when: project-backed manuscript review
      required_evidence:
        - "phase summaries or milestone digest"
        - "verification reports"
        - "manuscript-root bibliography audit"
        - "manuscript-root artifact manifest"
        - "manuscript-root reproducibility manifest"
        - "manuscript-root publication artifacts"
      blocking_conditions:
        - "missing project state"
        - "missing roadmap"
        - "missing conventions"
        - "no research artifacts"
      preflight_checks:
        - "project_state"
        - "roadmap"
        - "conventions"
        - "research_artifacts"
        - "verification_reports"
        - "artifact_manifest"
        - "bibliography_audit"
        - "bibliography_audit_clean"
        - "reproducibility_manifest"
        - "reproducibility_ready"
      blocking_preflight_checks:
        - "project_state"
        - "roadmap"
        - "conventions"
        - "research_artifacts"
        - "verification_reports"
        - "artifact_manifest"
        - "bibliography_audit"
        - "bibliography_audit_clean"
        - "reproducibility_manifest"
        - "reproducibility_ready"
    - when: theorem-bearing claims are present
      required_outputs:
        - "${REVIEW_ROOT}/PROOF-REDTEAM{round_suffix}.md"
      stage_artifacts:
        - "${REVIEW_ROOT}/PROOF-REDTEAM{round_suffix}.md"
  scope_variants:
    - scope: explicit_artifact
      activation: explicit external artifact subject was supplied
      relaxed_preflight_checks:
        - "project_state"
        - "roadmap"
        - "conventions"
        - "research_artifacts"
        - "verification_reports"
        - "manuscript_proof_review"
      optional_preflight_checks:
        - "artifact_manifest"
        - "bibliography_audit"
        - "bibliography_audit_clean"
        - "reproducibility_manifest"
        - "reproducibility_ready"
allowed-tools:
  - Read
  - Write
  - Bash
  - Glob
  - Grep
  - Task
  - AskUserQuestion
  - WebSearch
---
## Command Requirements

Command YAML rules. Use this YAML. Closed schema; no extra keys. Strict booleans only; omit empty optional fields. `command_policy` is the typed additive command-policy wrapper (frontmatter `command-policy`) with integer `schema_version: 1`. Its list fields are string lists, suffix lists use dotted suffixes, and context modes use `global` or `projectless` or `project-aware` or `project-required`. When present, typed command policy controls intake, supporting-context routing, and managed outputs. `allowed_tools` is a tool-name list. `requires` supports only `files`, as a string or string list. `agent` must match a built-in canonical agent label exactly. `project_reentry_capable` is boolean and may be true only with `context_mode: project-required`. Any user-visible completion, checkpoint, blocked return, failed return, retry gate, or stop that expects later action must end with `## > Next Up`; include concrete GPD commands and `gpd:suggest-next` for project-backed recovery.

```yaml
context_mode: project-aware
project_reentry_capable: false
allowed_tools:
- Read
- Write
- Bash
- Glob
- Grep
- Task
- AskUserQuestion
- WebSearch
requires:
  files:
  - paper/*.tex
  - paper/*.md
  - manuscript/*.tex
  - manuscript/*.md
  - draft/*.tex
  - draft/*.md
command_policy:
  schema_version: 1
  subject_policy:
    subject_kind: publication
    resolution_mode: explicit_or_project_manuscript
    explicit_input_kinds:
    - manuscript_root
    - manuscript_path
    - publication_artifact_path
    allow_external_subjects: true
    allow_interactive_without_subject: true
    supported_roots:
    - paper
    - manuscript
    - draft
    allowed_suffixes:
    - .tex
    - .md
    - .txt
    - .pdf
    - .docx
    - .csv
    - .tsv
    - .xlsx
    - .xlsm
    bootstrap_allowed: false
  supporting_context_policy:
    project_context_mode: project-aware
    project_reentry_mode: disallowed
    required_file_patterns:
    - paper/*.tex
    - paper/*.md
    - manuscript/*.tex
    - manuscript/*.md
    - draft/*.tex
    - draft/*.md
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD
```

## Review Contract

Review-contract YAML rules. Use this YAML. Closed schema; no extra keys. `review_contract` is the wrapper key; `schema_version` must be the integer `1`; Omit empty optional fields. `review_mode`, `required_state`, `preflight_checks`, `conditional_requirements[].when`, and scope-variant preflight fields must use the closed review-contract vocabularies; active YAML values below are authoritative. List fields when present: `required_outputs`, `required_evidence`, `blocking_conditions`, `preflight_checks`, `stage_artifacts`, `scope_variants`; `conditional_requirements[].preflight_checks` and `conditional_requirements[].blocking_preflight_checks` are lists of valid preflight-check values when present. Each `conditional_requirements[].when` value may appear at most once. List fields reject blank entries and duplicates. Each conditional requirement needs one non-empty field. `scope_variants[].scope`/`.activation` must be non-empty strings. `scope_variants[].relaxed_preflight_checks`/`.optional_preflight_checks` are lists of valid preflight-check values when present. Scope override fields `required_outputs_override`, `required_evidence_override`, `blocking_conditions_override` are lists when present. `relaxed_preflight_checks` make named checks non-blocking for that scope; `optional_preflight_checks` make missing inputs advisory. Non-empty scope override lists replace matching top-level lists. Each `scope_variants[].scope` may appear at most once. Each scope variant needs one non-empty override or preflight field. Runtime applies active scope variants additively.

```yaml
review_contract:
  schema_version: 1
  review_mode: publication
  required_outputs:
  - ${REVIEW_ROOT}/CLAIMS{round_suffix}.json
  - ${REVIEW_ROOT}/STAGE-reader{round_suffix}.json
  - ${REVIEW_ROOT}/STAGE-literature{round_suffix}.json
  - ${REVIEW_ROOT}/STAGE-math{round_suffix}.json
  - ${REVIEW_ROOT}/STAGE-physics{round_suffix}.json
  - ${REVIEW_ROOT}/STAGE-interestingness{round_suffix}.json
  - ${REVIEW_ROOT}/REVIEW-LEDGER{round_suffix}.json
  - ${REVIEW_ROOT}/REFEREE-DECISION{round_suffix}.json
  - ${PUBLICATION_ROOT}/REFEREE-REPORT{round_suffix}.md
  - ${PUBLICATION_ROOT}/REFEREE-REPORT{round_suffix}.tex
  required_evidence:
  - existing manuscript or explicit external artifact target
  blocking_conditions:
  - missing manuscript or explicit external artifact target
  - degraded review integrity
  - unsupported physical significance claims
  - collapsed novelty or venue fit
  preflight_checks:
  - command_context
  - manuscript
  - manuscript_proof_review
  stage_artifacts:
  - ${REVIEW_ROOT}/CLAIMS{round_suffix}.json
  - ${REVIEW_ROOT}/STAGE-reader{round_suffix}.json
  - ${REVIEW_ROOT}/STAGE-literature{round_suffix}.json
  - ${REVIEW_ROOT}/STAGE-math{round_suffix}.json
  - ${REVIEW_ROOT}/STAGE-physics{round_suffix}.json
  - ${REVIEW_ROOT}/STAGE-interestingness{round_suffix}.json
  - ${REVIEW_ROOT}/REVIEW-LEDGER{round_suffix}.json
  - ${REVIEW_ROOT}/REFEREE-DECISION{round_suffix}.json
  conditional_requirements:
  - when: project-backed manuscript review
    required_evidence:
    - phase summaries or milestone digest
    - verification reports
    - manuscript-root bibliography audit
    - manuscript-root artifact manifest
    - manuscript-root reproducibility manifest
    - manuscript-root publication artifacts
    blocking_conditions:
    - missing project state
    - missing roadmap
    - missing conventions
    - no research artifacts
    preflight_checks:
    - project_state
    - roadmap
    - conventions
    - research_artifacts
    - verification_reports
    - artifact_manifest
    - bibliography_audit
    - bibliography_audit_clean
    - reproducibility_manifest
    - reproducibility_ready
    blocking_preflight_checks:
    - project_state
    - roadmap
    - conventions
    - research_artifacts
    - verification_reports
    - artifact_manifest
    - bibliography_audit
    - bibliography_audit_clean
    - reproducibility_manifest
    - reproducibility_ready
  - when: theorem-bearing claims are present
    required_outputs:
    - ${REVIEW_ROOT}/PROOF-REDTEAM{round_suffix}.md
    stage_artifacts:
    - ${REVIEW_ROOT}/PROOF-REDTEAM{round_suffix}.md
  scope_variants:
  - scope: explicit_artifact
    activation: explicit external artifact subject was supplied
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
```

<objective>
Conduct a skeptical peer review of a completed manuscript from the current GPD project or an explicit external artifact, using whatever supporting research artifacts are actually available.
Peer review supports two intake modes: `project-backed manuscript review` and `standalone explicit-artifact review`.

See `./.claude/get-physics-done/references/publication/publication-pipeline-modes.md` for the canonical publication boundary. Keep the wrapper focused on the manuscript target, review prerequisites, and final routing. When announcing the panel to the user, say what each stage does in one concise sentence: Stage 1 maps the paper's claims; Stages 2-3 check prior work and mathematical soundness in parallel; theorem-bearing claims also trigger the auxiliary gpd-check-proof critic; Stage 4 checks whether the physical interpretation is supported; Stage 5 judges significance and venue fit; Stage 6 synthesizes everything into the final recommendation.
Use centralized preflight's selected publication/review roots for GPD-authored review artifacts. Never write managed-subject review artifacts to the global `GPD/review` fallback. Keep the manuscript and manuscript-local publication manifests rooted at the resolved manuscript directory.

**Why subagent:** Staged manuscript review burns context fast. Fresh context keeps the orchestrator lean.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/peer-review.md
</execution_context>

<context>
Review target: $ARGUMENTS (optional paper directory, manuscript path, or explicit artifact path). If no argument is provided, first ask whether to review an explicit artifact or the current GPD project's active manuscript when available.
Treat `project-backed manuscript review` as the strict publication-pipeline mode for the active manuscript under `paper/`, `manuscript/`, or `draft/`. Treat `standalone explicit-artifact review` as a path-driven mode that requires one explicit manuscript or artifact target and uses nearby project files only as additive context when present.

If the current folder is a GPD project, treat `GPD/STATE.md` and `GPD/ROADMAP.md` as optional project context. Do not require them for standalone external artifact review.
Interpret the review contract in two modes: project-backed review requires project state, roadmap, conventions, research artifacts, verification reports, and manuscript-root publication artifacts. Fail closed for project-backed review missing required manuscript-root publication artifacts. For explicit external-artifact review: the resolved manuscript target is required, while manuscript-local publication artifacts are optional supporting context when present.
If centralized preflight exposes a subject-owned publication root for a managed or explicit external publication subject, keep the round-artifact family bound there and do not infer a full publication-tree relocation from that one continuation path.

The default in-project manuscript family is limited to `paper/`, `manuscript/`, and `draft/`.
Centralized preflight may also hand you a resolved project-managed manuscript lane at `GPD/publication/{subject_slug}/manuscript`. Treat that as the active current-project manuscript subject, but write staged review outputs to the selected review root `GPD/publication/{subject_slug}/review`, not beside the manuscript and not under the default global `GPD/review` path.
Let centralized preflight resolve the active manuscript entrypoint from the explicit argument when provided, otherwise from the manuscript-root `ARTIFACT-MANIFEST.json`, then `PAPER-CONFIG.json`, then the canonical current manuscript entrypoint rules for those roots. Explicit external artifact intake may also target `.tex`, `.md`, `.txt`, or `.pdf`. Additional supported external artifact formats also include `.docx`, `.csv`, `.tsv`, `.xlsx`, and `.xlsm`. Keep canonical in-project manuscript-root discovery on the manifest/config-resolved `.tex` / `.md` entrypoint path for those roots. Do not use ad hoc wildcard discovery.
If no explicit target is supplied, the workflow may either use the current GPD project manuscript when available or ask the user to point at a specific artifact path.

</context>

<process>
Follow the included workflow file exactly.
</process>

<success_criteria>
- [ ] Manuscript target located or explicitly resolved from arguments
- [ ] Review preflight passed or blocking issues were surfaced clearly
- [ ] Claim index and specialist stage artifacts written under `${REVIEW_ROOT}`
- [ ] Theorem-bearing manuscripts also produce `${REVIEW_ROOT}/PROOF-REDTEAM{round_suffix}.md` from `gpd-check-proof`
- [ ] `${REVIEW_ROOT}/REVIEW-LEDGER{round_suffix}.json` and `${REVIEW_ROOT}/REFEREE-DECISION{round_suffix}.json` created
- [ ] Final adjudicating gpd-referee spawned with the stage artifacts and manuscript
- [ ] `${PUBLICATION_ROOT}/REFEREE-REPORT{round_suffix}.md` created with matching `.tex` companion
- [ ] `${PUBLICATION_ROOT}/CONSISTENCY-REPORT.md` created when supported by the referee workflow
- [ ] Recommendation, issue counts, and actionable next steps presented
- [ ] Revision rounds respected if prior author responses already exist
</success_criteria>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
