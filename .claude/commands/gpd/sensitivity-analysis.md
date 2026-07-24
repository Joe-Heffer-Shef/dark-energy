---
name: /gpd:sensitivity-analysis
description: Systematic sensitivity analysis -- which parameters matter most and how uncertainties propagate
argument-hint: "[--target quantity] [--params p1,p2,...] [--method analytical|numerical]"
context_mode: project-aware
command-policy:
  schema_version: 1
  subject_policy:
    explicit_input_kinds:
      - --target quantity
      - --params p1,p2,...
  supporting_context_policy:
    project_context_mode: project-aware
    project_reentry_mode: disallowed
    optional_file_patterns:
      - GPD/STATE.md
      - GPD/ROADMAP.md
      - GPD/analysis/PARAMETERS.md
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
    - --target quantity
    - --params p1,p2,...
  supporting_context_policy:
    project_context_mode: project-aware
    project_reentry_mode: disallowed
    optional_file_patterns:
    - GPD/STATE.md
    - GPD/ROADMAP.md
    - GPD/analysis/PARAMETERS.md
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD/analysis
    stage_artifact_policy: gpd_owned_outputs_only
```

<objective>
Determine which input parameters most strongly affect an output quantity or uncertainty budget.

Keep any standalone/current-workspace durable artifacts under `GPD/analysis/` rooted at the invoking workspace. Only authoritative phase-backed project runs may persist phase-local reports or update project state; standalone/current-workspace runs stop after writing the analysis artifact and presenting the findings.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/sensitivity-analysis.md
</execution_context>

<context>
Target: $ARGUMENTS

Interpretation:

- Use `--target` to name the observable or stored result to analyze
- Use `--params` to name the parameters included in the analysis
- If `--method` is omitted, let the workflow choose analytical, numerical, or combined
- In standalone/current-workspace mode, centralized preflight requires explicit `--target` and `--params`
- `GPD/STATE.md`, `GPD/ROADMAP.md`, and `GPD/analysis/PARAMETERS.md` are optional current-workspace background context when they exist
- Validated command-context owns optional current-workspace supporting context; the workflow re-loads needed background through its workspace-locked init step instead of this wrapper attaching raw project-file includes
</context>

<process>
Run centralized context preflight before executing the workflow:

```bash
CONTEXT=$(/home/joe/.gpd/venv/bin/python -m gpd.runtime_cli --runtime claude-code --config-dir ./.claude --install-scope local --raw validate command-context sensitivity-analysis "$ARGUMENTS")
if [ $? -ne 0 ]; then
  echo "$CONTEXT"
  exit 1
fi
```

Execute the included sensitivity-analysis workflow end-to-end.

If authoritative phase-backed project context exists, the workflow may write `${phase_dir}/SENSITIVITY-REPORT.md` and update uncertainty state through the CLI.
If no authoritative phase-backed context exists, the durable output must stay under `GPD/analysis/sensitivity-{slug}.md` in the invoking workspace, with no `STATE.md` or `state.json` mutation and no standalone commit step.
</process>

<success_criteria>

- [ ] Target quantity and parameter list resolved from the explicit request or canonical current-workspace result lookup
- [ ] Sensitivity method chosen and justified
- [ ] Parameters ranked by contribution to the output uncertainty
- [ ] Critical thresholds, stiff directions, and null directions documented
- [ ] Recommendations written for which inputs deserve more effort
- [ ] Standalone/current-workspace runs write only under `GPD/analysis/` and do not mutate project state

</success_criteria>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
