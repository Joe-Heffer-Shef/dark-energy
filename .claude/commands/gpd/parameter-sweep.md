---
name: /gpd:parameter-sweep
description: Systematic parameter sweep with parallel execution and result aggregation
argument-hint: "[phase | computation anchor] [--param name --range start:end:steps] [--adaptive] [--log]"
context_mode: project-aware
command-policy:
  schema_version: 1
  subject_policy:
    explicit_input_kinds:
      - computation anchor or file path
      - --param name
      - --range start:end:steps
  supporting_context_policy:
    project_context_mode: project-aware
    project_reentry_mode: disallowed
    optional_file_patterns:
      - GPD/STATE.md
      - GPD/ROADMAP.md
      - GPD/phases/*/README.md
      - GPD/analysis/*.md
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD/sweeps
    stage_artifact_policy: gpd_owned_outputs_only
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
  - Grep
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
- Glob
- Grep
- Task
- AskUserQuestion
command_policy:
  schema_version: 1
  subject_policy:
    explicit_input_kinds:
    - computation anchor or file path
    - --param name
    - --range start:end:steps
  supporting_context_policy:
    project_context_mode: project-aware
    project_reentry_mode: disallowed
    optional_file_patterns:
    - GPD/STATE.md
    - GPD/ROADMAP.md
    - GPD/phases/*/README.md
    - GPD/analysis/*.md
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD/sweeps
    stage_artifact_policy: gpd_owned_outputs_only
```

<objective>
Route a parameter-sweep request into the workflow-owned implementation.

This wrapper owns command-context validation and output-root boundaries only. The same-named workflow owns sweep design, wave execution, convergence monitoring, adaptive refinement, result aggregation, and reporting.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/parameter-sweep.md
</execution_context>

<context>
Request: $ARGUMENTS

Output boundaries:

- Durable sweep artifacts stay under the invoking workspace's `GPD/sweeps/` tree.
- Do not invent standalone `GPD/phases/XX-sweep` directories or `artifacts/` sweep dataset roots.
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
CONTEXT=$(/home/joe/.gpd/venv/bin/python -m gpd.runtime_cli --runtime claude-code --config-dir ./.claude --install-scope local --raw validate command-context parameter-sweep "$ARGUMENTS")
if [ $? -ne 0 ]; then
  echo "$CONTEXT"
  exit 1
fi
```

## 2. Delegate To Workflow

Execute the included parameter-sweep workflow end-to-end.
</process>

<success_criteria>

- [ ] Command context validated
- [ ] Parameter-sweep workflow executed as the authority for mechanics
- [ ] Output-root boundaries preserved
</success_criteria>
