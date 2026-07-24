---
name: /gpd:digest-knowledge
description: Create or update a draft knowledge document in the current workspace from a topic, source file, arXiv ID, or canonical knowledge path
argument-hint: "[topic | source file | arXiv ID | current-workspace GPD/knowledge/K-*.md]"
context_mode: project-aware
command-policy:
  schema_version: 1
  subject_policy:
    subject_kind: knowledge_document
    resolution_mode: explicit_input_to_canonical_current_workspace_target
    explicit_input_kinds:
      - knowledge_document_path
      - source_path
      - arxiv_id
      - topic
    allow_external_subjects: true
  supporting_context_policy:
    project_context_mode: project-aware
    project_reentry_mode: disallowed
    optional_file_patterns:
      - GPD/knowledge/*.md
      - GPD/literature/*.md
      - GPD/research-map/*.md
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD/knowledge
    stage_artifact_policy: gpd_owned_outputs_only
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
    resolution_mode: explicit_input_to_canonical_current_workspace_target
    explicit_input_kinds:
    - knowledge_document_path
    - source_path
    - arxiv_id
    - topic
    allow_external_subjects: true
  supporting_context_policy:
    project_context_mode: project-aware
    project_reentry_mode: disallowed
    optional_file_patterns:
    - GPD/knowledge/*.md
    - GPD/literature/*.md
    - GPD/research-map/*.md
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD/knowledge
    stage_artifact_policy: gpd_owned_outputs_only
```

<objective>
Route a knowledge-digest request into the workflow-owned authoring/update implementation.

This wrapper owns command-context validation, current-workspace target boundaries, and out-of-lifecycle routing only. The same-named workflow owns classification, deterministic target resolution, source intake, draft synthesis, schema validation, and create/update decisions.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/digest-knowledge.md
</execution_context>

<context>
Input: $ARGUMENTS

External source material may live anywhere. The canonical knowledge target itself must stay under the current workspace's `GPD/knowledge/` tree.

Treat explicit source-file intake as including `.md`, `.txt`, `.pdf`, `.docx`, `.csv`, `.tsv`, and `.xlsx` when those paths are supplied directly. For `.pdf`, `.docx`, and `.xlsx`, keep any text extraction inside the workflow via `gpd validate artifact-text <path> --output <txt-path>`.

Do not treat lookalike `K-*.md` files outside the current workspace `GPD/knowledge/` tree as canonical knowledge targets. If the requested action is review, approval, promotion to `stable`, supersession, or mutation of an existing stable target, route to `/gpd:review-knowledge`.
</context>

<process>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.

## 1. Validate Context

```bash
CONTEXT=$(/home/joe/.gpd/venv/bin/python -m gpd.runtime_cli --runtime claude-code --config-dir ./.claude --install-scope local --raw validate command-context digest-knowledge "$ARGUMENTS")
if [ $? -ne 0 ]; then
  echo "$CONTEXT"
  exit 1
fi
```

## 2. Delegate To Workflow

Execute the included digest-knowledge workflow end-to-end.
Preserve its current-workspace bootstrap, canonical `GPD/knowledge/` output root, draft-only lifecycle boundary, and review-knowledge routing.
</process>

<success_criteria>

- [ ] Command context validated
- [ ] Digest-knowledge workflow executed as the authority for mechanics
- [ ] Canonical target kept under current-workspace `GPD/knowledge/`
- [ ] External sources used only as sources, not durable target roots
- [ ] Review, approval, promotion, and stable-target mutation routed to `/gpd:review-knowledge`
</success_criteria>
