---
name: /gpd:explain
description: Explain a physics concept rigorously in the context of the active project or a standalone question with an explicit topic
argument-hint: "[concept, result, method, notation, or paper]"
context_mode: project-aware
command-policy:
  schema_version: 1
  subject_policy:
    subject_kind: explanation_subject
    resolution_mode: explanation_input
    explicit_input_kinds:
      - concept, result, method, notation, or paper
    allow_interactive_without_subject: true
  supporting_context_policy:
    project_context_mode: project-aware
    project_reentry_mode: disallowed
    optional_file_patterns:
      - GPD/STATE.md
      - GPD/ROADMAP.md
      - GPD/explanations/*.md
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD/explanations
allowed-tools:
  - Read
  - Write
  - Bash
  - Grep
  - Glob
  - Task
  - WebSearch
  - WebFetch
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
- WebSearch
- WebFetch
- AskUserQuestion
command_policy:
  schema_version: 1
  subject_policy:
    subject_kind: explanation_subject
    resolution_mode: explanation_input
    explicit_input_kinds:
    - concept, result, method, notation, or paper
    allow_interactive_without_subject: true
  supporting_context_policy:
    project_context_mode: project-aware
    project_reentry_mode: disallowed
    optional_file_patterns:
    - GPD/STATE.md
    - GPD/ROADMAP.md
    - GPD/explanations/*.md
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD/explanations
```

<objective>
Route a request for a rigorous explanation into the workflow-owned implementation.

This wrapper owns command-context validation and the public output-root boundary only. The same-named workflow owns scope clarification, context gathering, explainer delegation, citation audit, result lookup, and reporting.

**Why subagent:** Fresh context lets `gpd-explainer` handle the explanation and `gpd-bibliographer` audit citations without bloating the orchestrator.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/explain.md
</execution_context>

<context>
Concept, result, method, notation, or paper: $ARGUMENTS

GPD-authored explanation artifacts stay under `GPD/explanations/` rooted at the current workspace.
Use `./.claude/get-physics-done/references/results/result-lookup-policy.md` for upstream result dependencies.
If `$ARGUMENTS` is empty in standalone mode, stop and ask the user to rerun with an explicit concept/topic.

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
CONTEXT=$(/home/joe/.gpd/venv/bin/python -m gpd.runtime_cli --runtime claude-code --config-dir ./.claude --install-scope local --raw validate command-context explain "$ARGUMENTS")
if [ $? -ne 0 ]; then
  echo "$CONTEXT"
  exit 1
fi
```

## 1. Parse Request

Let the included workflow handle target clarification, project/standalone mode, result-registry lookup, explainer delegation, citation auditing, and final reporting.

Follow the included explain workflow end-to-end.
</process>

<success_criteria>

- [ ] Standalone or project context validated
- [ ] Explain workflow executed as the authority for mechanics
- [ ] Explanation artifacts kept under the current workspace's `GPD/explanations/`
</success_criteria>
