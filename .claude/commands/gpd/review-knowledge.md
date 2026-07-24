---
name: /gpd:review-knowledge
description: Review a current-workspace knowledge document for approval, changes, or promotion gating
argument-hint: "[current-workspace GPD/knowledge/{knowledge_id}.md | canonical K-* knowledge_id]"
context_mode: project-aware
command-policy:
  schema_version: 1
  subject_policy:
    subject_kind: knowledge_document
    resolution_mode: explicit_current_workspace_canonical_target
    explicit_input_kinds:
      - knowledge_document_path
      - knowledge_id
    allow_external_subjects: false
    supported_roots:
      - GPD/knowledge
    allowed_suffixes:
      - .md
  supporting_context_policy:
    project_context_mode: project-aware
    project_reentry_mode: disallowed
    optional_file_patterns:
      - GPD/knowledge/*.md
      - GPD/knowledge/reviews/*.md
      - GPD/STATE.md
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD/knowledge
    stage_artifact_policy: gpd_owned_outputs_only
review-contract:
  review_mode: review
  schema_version: 1
  required_outputs:
    - "GPD/knowledge/reviews/{knowledge_id}-R{review_round}-REVIEW.md"
    - "GPD/knowledge/{knowledge_id}.md"
  required_evidence:
    - current-workspace canonical knowledge document
    - knowledge sources and coverage summary
    - current knowledge frontmatter/body snapshot
    - prior review artifact when revisiting a document
  blocking_conditions:
    - missing knowledge document
    - ambiguous knowledge target
    - non-canonical knowledge target
    - degraded review integrity
    - stale approved review evidence
  preflight_checks:
    - command_context
    - knowledge_target
    - knowledge_document
    - knowledge_review_freshness
allowed-tools:
  - Read
  - Write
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
- Bash
- Grep
- Glob
- Task
- AskUserQuestion
command_policy:
  schema_version: 1
  subject_policy:
    subject_kind: knowledge_document
    resolution_mode: explicit_current_workspace_canonical_target
    explicit_input_kinds:
    - knowledge_document_path
    - knowledge_id
    allow_external_subjects: false
    supported_roots:
    - GPD/knowledge
    allowed_suffixes:
    - .md
  supporting_context_policy:
    project_context_mode: project-aware
    project_reentry_mode: disallowed
    optional_file_patterns:
    - GPD/knowledge/*.md
    - GPD/knowledge/reviews/*.md
    - GPD/STATE.md
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD/knowledge
    stage_artifact_policy: gpd_owned_outputs_only
```

## Review Contract

Review-contract YAML rules. Use this YAML. Closed schema; no extra keys. `review_contract` is the wrapper key; `schema_version` must be the integer `1`; Omit empty optional fields. `review_mode`, `required_state`, `preflight_checks`, `conditional_requirements[].when`, and scope-variant preflight fields must use the closed review-contract vocabularies; active YAML values below are authoritative. List fields when present: `required_outputs`, `required_evidence`, `blocking_conditions`, `preflight_checks`, `stage_artifacts`, `scope_variants`; `conditional_requirements[].preflight_checks` and `conditional_requirements[].blocking_preflight_checks` are lists of valid preflight-check values when present. Each `conditional_requirements[].when` value may appear at most once. List fields reject blank entries and duplicates. Each conditional requirement needs one non-empty field. `scope_variants[].scope`/`.activation` must be non-empty strings. `scope_variants[].relaxed_preflight_checks`/`.optional_preflight_checks` are lists of valid preflight-check values when present. Scope override fields `required_outputs_override`, `required_evidence_override`, `blocking_conditions_override` are lists when present. `relaxed_preflight_checks` make named checks non-blocking for that scope; `optional_preflight_checks` make missing inputs advisory. Non-empty scope override lists replace matching top-level lists. Each `scope_variants[].scope` may appear at most once. Each scope variant needs one non-empty override or preflight field. Runtime applies active scope variants additively.

```yaml
review_contract:
  schema_version: 1
  review_mode: review
  required_outputs:
  - GPD/knowledge/reviews/{knowledge_id}-R{review_round}-REVIEW.md
  - GPD/knowledge/{knowledge_id}.md
  required_evidence:
  - current-workspace canonical knowledge document
  - knowledge sources and coverage summary
  - current knowledge frontmatter/body snapshot
  - prior review artifact when revisiting a document
  blocking_conditions:
  - missing knowledge document
  - ambiguous knowledge target
  - non-canonical knowledge target
  - degraded review integrity
  - stale approved review evidence
  preflight_checks:
  - command_context
  - knowledge_target
  - knowledge_document
  - knowledge_review_freshness
```

<objective>
Review a current-workspace knowledge document and decide whether it can be promoted to stable, needs changes, or should remain under review.

The review target must resolve to the current workspace's canonical `GPD/knowledge/{knowledge_id}.md` path. Review artifacts and lifecycle updates stay under the same current-workspace `GPD/knowledge/` tree.

Keep the wrapper thin and let the workflow own target resolution, review artifact writing, freshness checks, and lifecycle updates.

**Why subagent:** Review and promotion decisions burn context fast. Fresh context keeps the orchestrator lean.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/review-knowledge.md
</execution_context>

<context>
Review target: $ARGUMENTS

Validated command-context owns knowledge target resolution. Use the explicit current-workspace canonical target returned by preflight; the workflow reads `GPD/knowledge/{knowledge_id}.md` and prior `GPD/knowledge/reviews/` artifacts only after the target is validated. Do not attach raw knowledge-directory includes from this wrapper.

Use `GPD/STATE.md` only as optional background context when it exists. Strict knowledge review preflight is anchored to the explicit current-workspace knowledge target, not to project-state recovery.

Resolve the target deterministically from the explicit argument:

- an exact current-workspace `GPD/knowledge/{knowledge_id}.md` path
- or a canonical `K-*` knowledge_id that resolves to that path

Reject lookalikes such as `notes/K-*.md` or any other non-canonical `K-*.md` path outside the current workspace `GPD/knowledge/` tree.
If the target is ambiguous, the workflow must stop and ask for clarification.
</context>

<process>
Follow the included review-knowledge workflow exactly. The workflow owns schema loading, target validation, review artifact writing, freshness checks, and lifecycle updates.
</process>

<success_criteria>
- [ ] Review target resolved exactly from a current-workspace canonical path or canonical knowledge_id
- [ ] Review artifact written under `GPD/knowledge/reviews/`
- [ ] Review metadata records round, reviewer identity, artifact path/hash, reviewed-content hash, and stale handling
- [ ] `approved` promotes the document to `stable` only when the review is fresh
- [ ] `needs_changes` and `rejected` keep or mark the document `in_review`
- [ ] Validation fails closed on non-canonical lookalikes, ambiguous targets, or stale approved evidence
- [ ] No automatic import, beginner onboarding exposure, or full supersession orchestration is claimed
</success_criteria>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
