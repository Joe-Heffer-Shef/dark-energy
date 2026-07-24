---
name: /gpd:compare-results
description: Compare internal results, baselines, or methods and emit decisive verdicts
argument-hint: "[comparison target or source-a vs source-b]"
context_mode: project-aware
command-policy:
  schema_version: 1
  subject_policy:
    subject_kind: comparison
    resolution_mode: explicit_or_interactive_internal_comparison
    explicit_input_kinds:
      - comparison target, phase, artifact path, or source-a vs source-b
    allow_external_subjects: true
    allow_interactive_without_subject: true
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD/comparisons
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
    subject_kind: comparison
    resolution_mode: explicit_or_interactive_internal_comparison
    explicit_input_kinds:
    - comparison target, phase, artifact path, or source-a vs source-b
    allow_external_subjects: true
    allow_interactive_without_subject: true
  supporting_context_policy:
    project_context_mode: project-aware
    project_reentry_mode: disallowed
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD/comparisons
```

<objective>
Compare internal results in a machine-readable way: analytics vs numerics, method A vs method B, benchmark vs produced quantity, expected vs observed behavior, or baseline vs modified run.

This command exists because "the two plots look similar" is not a decisive comparison. When a result is load-bearing, GPD should produce an explicit comparison artifact with thresholds, verdicts, and follow-up actions keyed to contract IDs when available.
</objective>

<context>
Comparison subject: $ARGUMENTS

Interpretation:

- If a phase number or artifact path: compare that result against the relevant baseline, alternate method, or benchmark available in the current workspace context
- If a named comparison target or explicit `source-a vs source-b` request: resolve both sides directly
- If empty: ask one focused clarification question to identify Source A, Source B, and the decisive metric before proceeding

External comparison inputs may live anywhere, but keep the generated GPD-authored comparison package under the current workspace `GPD/comparisons/` subtree.
</context>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/compare-results.md
</execution_context>

<process>
```bash
CONTEXT=$(/home/joe/.gpd/venv/bin/python -m gpd.runtime_cli --runtime claude-code --config-dir ./.claude --install-scope local --raw validate command-context compare-results "$ARGUMENTS")
if [ $? -ne 0 ]; then
  echo "$CONTEXT"
  exit 1
fi
```

Execute the included compare-results workflow end-to-end.
Preserve all validation gates (target mapping, metric selection, verdict emission, and follow-up routing), and keep the final comparison package under the current workspace `GPD/comparisons/` subtree.
</process>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
