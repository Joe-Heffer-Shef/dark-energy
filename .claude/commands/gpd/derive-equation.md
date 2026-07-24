---
name: /gpd:derive-equation
description: Perform a rigorous physics derivation with systematic verification at each step
argument-hint: "[equation or topic to derive]"
context_mode: project-aware
command-policy:
  schema_version: 1
  subject_policy:
    explicit_input_kinds:
      - equation or topic to derive
  supporting_context_policy:
    project_context_mode: project-aware
    project_reentry_mode: disallowed
    optional_file_patterns:
      - GPD/STATE.md
      - GPD/analysis/*.md
      - GPD/phases/*/DERIVATION-*.md
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD/analysis
    stage_artifact_policy: gpd_owned_outputs_only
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
    explicit_input_kinds:
    - equation or topic to derive
  supporting_context_policy:
    project_context_mode: project-aware
    project_reentry_mode: disallowed
    optional_file_patterns:
    - GPD/STATE.md
    - GPD/analysis/*.md
    - GPD/phases/*/DERIVATION-*.md
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD/analysis
    stage_artifact_policy: gpd_owned_outputs_only
```

<objective>
Perform a rigorous physics derivation with systematic verification at each step.

Provide the equation or topic to derive as an argument (e.g., `/gpd:derive-equation "effective mass from self-energy"`). If project context already exists and the request is omitted or ambiguous, ask one focused clarification question. Outside a project, an explicit derivation target is required and empty standalone launches stay blocked.

Keep standalone/current-workspace durable derivation artifacts under `GPD/analysis/` rooted at the invoking workspace. Only runs with authoritative phase context may additionally write sibling phase artifacts and persist project registry state.

- States assumptions explicitly, establishes notation and conventions
- Performs step-by-step derivation with dimensional analysis at each stage
- Verifies intermediate results against known limits and symmetry properties
- Justifies and bounds all approximations with error estimates
- For theorem-bearing derivations, spawns `gpd-check-proof` as a separate proof critic and fails closed without its audit
- Produces a complete, self-contained derivation document with boxed final result
  </objective>

<context>
Target: $ARGUMENTS

Validated command-context owns optional current-workspace state detection. Use the `CONTEXT` payload plus the workflow-owned init/result lookup for any available `GPD/STATE.md` background; this wrapper must not attach raw project-file includes.
</context>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/derive-equation.md
</execution_context>

<process>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.

## 0. Validate Context

```bash
CONTEXT=$(/home/joe/.gpd/venv/bin/python -m gpd.runtime_cli --runtime claude-code --config-dir ./.claude --install-scope local --raw validate command-context derive-equation "$ARGUMENTS")
if [ $? -ne 0 ]; then
  echo "$CONTEXT"
  exit 1
fi
```

## 1. Execute the Derivation Workflow

Execute the included derive-equation workflow end-to-end.
Preserve its gates: canonical result lookup via `gpd result search` and direct stored-result inspection via `gpd result show "{result_id}"`, assumptions, notation, derivation steps, dimensional checks, limiting cases, artifact write, and registry persistence only when authoritative phase context exists.
Registry writes use `gpd result persist-derived`, reuse or carry forward a stable `result_id`, preserve the actual canonical `result_id`, seed continuation, and stay disabled for standalone artifacts.
</process>
