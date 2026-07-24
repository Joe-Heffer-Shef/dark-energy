---
name: /gpd:numerical-convergence
description: Systematic convergence testing for numerical physics computations
argument-hint: "[phase number or file path]"
context_mode: project-aware
command-policy:
  schema_version: 1
  subject_policy:
    explicit_input_kinds:
      - phase number or file path
  supporting_context_policy:
    project_context_mode: project-aware
    project_reentry_mode: disallowed
    optional_file_patterns:
      - GPD/STATE.md
      - GPD/ROADMAP.md
      - GPD/research-map/VALIDATION.md
      - GPD/analysis/*.md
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
- AskUserQuestion
command_policy:
  schema_version: 1
  subject_policy:
    explicit_input_kinds:
    - phase number or file path
  supporting_context_policy:
    project_context_mode: project-aware
    project_reentry_mode: disallowed
    optional_file_patterns:
    - GPD/STATE.md
    - GPD/ROADMAP.md
    - GPD/research-map/VALIDATION.md
    - GPD/analysis/*.md
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD/analysis
    stage_artifact_policy: gpd_owned_outputs_only
```

<objective>
Perform systematic convergence tests on numerical computations in the active physics project or on an explicit current-workspace target.

Keep standalone/current-workspace durable outputs under `GPD/analysis/` rooted at the invoking workspace. Only authoritative phase-backed runs may write phase-local reports. Standalone/current-workspace runs stop after writing the analysis artifact, do not mutate `STATE.md` or `state.json`, and do not assume a standalone commit step.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/numerical-convergence.md
</execution_context>

<context>
Target: $ARGUMENTS

Interpretation:

- If a number (e.g., "3"): test convergence for all numerical results in that current-workspace phase
- If a file path: test convergence for computations in that file
- If empty in current-workspace project mode: ask one focused question to identify the phase or file target
- If empty outside a project: command-context validation rejects the request; require an explicit phase number or file path
- Phase-local reports are honest only when authoritative phase context exists in the current workspace. Otherwise write the durable artifact under `GPD/analysis/numerical-{slug}.md`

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

## 0. Validate Context

```bash
CONTEXT=$(/home/joe/.gpd/venv/bin/python -m gpd.runtime_cli --runtime claude-code --config-dir ./.claude --install-scope local --raw validate command-context numerical-convergence "$ARGUMENTS")
if [ $? -ne 0 ]; then
  echo "$CONTEXT"
  exit 1
fi
```

Execute the included numerical-convergence workflow end-to-end.
Keep its workspace-locked bootstrap, explicit target/output resolution, and the phase-backed vs standalone/current-workspace persistence split intact.

If authoritative phase-backed project context exists, the workflow may write `${phase_dir}/NUMERICAL-VALIDATION.md`.
If no authoritative phase-backed context exists, the durable output must stay under `GPD/analysis/numerical-{slug}.md` in the invoking workspace, with no `STATE.md` or `state.json` mutation and no standalone commit step.
</process>

<success_criteria>

- [ ] Numerical target resolved from the explicit request or authoritative current-workspace phase context
- [ ] Convergence study design and grading recorded for each computation tested
- [ ] Output path is phase-local only when authoritative phase context exists
- [ ] Standalone/current-workspace runs write only under `GPD/analysis/` and do not mutate project state
- [ ] Final report contains enough detail to reproduce the convergence study

</success_criteria>
