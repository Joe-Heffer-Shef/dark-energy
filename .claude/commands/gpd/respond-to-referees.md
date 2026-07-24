---
name: /gpd:respond-to-referees
description: Structure a point-by-point response to referee reports for an explicit manuscript target or the current GPD manuscript
argument-hint: "[--manuscript PATH] (--report PATH [--report PATH...] | paste)"
context_mode: project-aware
command-policy:
  schema_version: 1
  subject_policy:
    subject_kind: publication
    resolution_mode: explicit_or_project_manuscript
    explicit_input_kinds:
      - manuscript_path
      - referee_report_path
      - paste_referee_report
    allow_external_subjects: true
    supported_roots:
      - paper
      - manuscript
      - draft
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD
review-contract:
  review_mode: publication
  schema_version: 1
  required_outputs:
    - "GPD/review/REFEREE_RESPONSE{round_suffix}.md"
    - "GPD/AUTHOR-RESPONSE{round_suffix}.md"
  required_evidence:
    - existing manuscript
    - referee report source when provided as a path
  blocking_conditions:
    - missing project state
    - missing manuscript
    - missing referee report source when provided as a path
    - missing conventions
    - degraded review integrity
  preflight_checks:
    - command_context
    - project_state
    - manuscript
    - referee_report_source
    - conventions
  scope_variants:
    - scope: managed_publication_subject
      activation: manuscript subject under `GPD/publication/{subject_slug}/manuscript`
      required_outputs_override:
        - "GPD/publication/{subject_slug}/review/REFEREE_RESPONSE{round_suffix}.md"
        - "GPD/publication/{subject_slug}/AUTHOR-RESPONSE{round_suffix}.md"
    - scope: explicit_external_manuscript
      activation: explicit `--manuscript` subject outside the current project's canonical manuscript roots
      relaxed_preflight_checks:
        - project_state
        - conventions
      required_outputs_override:
        - "GPD/publication/{subject_slug}/review/REFEREE_RESPONSE{round_suffix}.md"
        - "GPD/publication/{subject_slug}/AUTHOR-RESPONSE{round_suffix}.md"
      required_evidence_override:
        - explicit manuscript subject
        - one or more referee report sources
      blocking_conditions_override:
        - missing manuscript subject
        - missing referee report source
        - degraded review integrity
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Grep
  - Glob
  - Task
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
- AskUserQuestion
command_policy:
  schema_version: 1
  subject_policy:
    subject_kind: publication
    resolution_mode: explicit_or_project_manuscript
    explicit_input_kinds:
    - manuscript_path
    - referee_report_path
    - paste_referee_report
    allow_external_subjects: true
    supported_roots:
    - paper
    - manuscript
    - draft
    allowed_suffixes:
    - .tex
    - .md
  supporting_context_policy:
    project_context_mode: project-aware
    project_reentry_mode: disallowed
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
  - GPD/review/REFEREE_RESPONSE{round_suffix}.md
  - GPD/AUTHOR-RESPONSE{round_suffix}.md
  required_evidence:
  - existing manuscript
  - referee report source when provided as a path
  blocking_conditions:
  - missing project state
  - missing manuscript
  - missing referee report source when provided as a path
  - missing conventions
  - degraded review integrity
  preflight_checks:
  - command_context
  - project_state
  - manuscript
  - referee_report_source
  - conventions
  scope_variants:
  - scope: managed_publication_subject
    activation: manuscript subject under `GPD/publication/{subject_slug}/manuscript`
    required_outputs_override:
    - GPD/publication/{subject_slug}/review/REFEREE_RESPONSE{round_suffix}.md
    - GPD/publication/{subject_slug}/AUTHOR-RESPONSE{round_suffix}.md
  - scope: explicit_external_manuscript
    activation: explicit `--manuscript` subject outside the current project's canonical
      manuscript roots
    relaxed_preflight_checks:
    - project_state
    - conventions
    required_outputs_override:
    - GPD/publication/{subject_slug}/review/REFEREE_RESPONSE{round_suffix}.md
    - GPD/publication/{subject_slug}/AUTHOR-RESPONSE{round_suffix}.md
    required_evidence_override:
    - explicit manuscript subject
    - one or more referee report sources
    blocking_conditions_override:
    - missing manuscript subject
    - missing referee report source
    - degraded review integrity
```

<objective>
Structure a point-by-point response to referee reports and revise the manuscript accordingly.

Keep the wrapper focused on referee triage, revision routing, and synchronized response artifacts while the workflow owns the full revision pipeline.
**Why subagent:** Referee triage and synchronized revisions burn context fast. Fresh context keeps orchestration lean.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/respond-to-referees.md
@/home/joe/code/get-physics-done/.claude/get-physics-done/references/publication/publication-review-wrapper-guidance.md
</execution_context>

<context>
Referee report source: $ARGUMENTS (file path or `paste`). Preferred explicit intake is `--manuscript PATH` plus one or more `--report PATH`; single report path or `paste` shorthand requires a project-resolved manuscript.
Normalize explicit intake into one validator-safe subject payload before `validate command-context` or `validate review-preflight`; pass payloads beginning with `--` after an end-of-options marker.
The workflow resolves the manuscript root, review artifacts, and revision targets. Keep manuscript edits on the resolved manuscript root, not the report path. Project-backed response rounds keep the current global `GPD/` / `GPD/review/` ownership. Explicit external subjects may bind the same GPD-owned response lineage to a subject-owned publication root at `GPD/publication/{subject_slug}`; that is a bounded continuation path, not a full relocation of manuscript-local publication artifacts.
</context>

<process>
Follow the included respond-to-referees workflow exactly.
</process>

<success_criteria>
- [ ] Workflow ran end to end with one manuscript subject and one or more referee report sources
- [ ] Referee response, manuscript revision artifacts, and review artifacts stayed synchronized
- [ ] GPD-authored auxiliary outputs stayed under selected GPD roots, with workflow-owned gates handled inside the workflow
</success_criteria>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
