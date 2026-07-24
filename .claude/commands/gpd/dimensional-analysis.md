---
name: /gpd:dimensional-analysis
description: Systematic dimensional analysis audit on all equations in a derivation or phase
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
      - GPD/research-map/FORMALISM.md
      - GPD/research-map/VALIDATION.md
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD/analysis
allowed-tools:
  - Read
  - Bash
  - Grep
  - Glob
  - Write
  - AskUserQuestion
---
## Command Requirements

Command YAML rules. Use this YAML. Closed schema; no extra keys. Strict booleans only; omit empty optional fields. `command_policy` is the typed additive command-policy wrapper (frontmatter `command-policy`) with integer `schema_version: 1`. Its list fields are string lists, suffix lists use dotted suffixes, and context modes use `global` or `projectless` or `project-aware` or `project-required`. When present, typed command policy controls intake, supporting-context routing, and managed outputs. `allowed_tools` is a tool-name list. `requires` supports only `files`, as a string or string list. `agent` must match a built-in canonical agent label exactly. `project_reentry_capable` is boolean and may be true only with `context_mode: project-required`. Any user-visible completion, checkpoint, blocked return, failed return, retry gate, or stop that expects later action must end with `## > Next Up`; include concrete GPD commands and `gpd:suggest-next` for project-backed recovery.

```yaml
context_mode: project-aware
project_reentry_capable: false
allowed_tools:
- Read
- Bash
- Grep
- Glob
- Write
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
    - GPD/research-map/FORMALISM.md
    - GPD/research-map/VALIDATION.md
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD/analysis
```

<objective>
Perform a systematic dimensional analysis audit on every equation in a derivation, computation, or phase. Track dimensions through all algebraic steps, verify consistency, and flag any dimensional anomalies.

Dimensional analysis is the cheapest and most powerful diagnostic in physics. It catches ~30% of errors at near-zero cost. This command applies it systematically rather than ad hoc.

**Why a dedicated command:** Dimensional analysis is often done informally -- "looks right" -- but rigorous tracking through multi-step derivations catches errors that informal checks miss. A factor of hbar dropped on line 12 of a derivation propagates silently until the final answer is off by orders of magnitude.

Keep any standalone/current-workspace GPD-authored audit artifact under `GPD/analysis/` rooted at the invoking workspace. Phase-backed context may change how the target is interpreted, but it should not silently relocate a standalone/current-workspace audit into some other recovered project.
</objective>

<context>
Target: $ARGUMENTS

Interpretation:

- If a number (e.g., "3"): analyze all equations in phase 3 when current-workspace project context can resolve that phase
- If a file path: analyze equations in that specific file
- If empty and project context exists: prompt for the target
- If empty outside a project: command-context validation rejects the request; rerun with an explicit target

Load unit system:

```bash
cat GPD/research-map/FORMALISM.md 2>/dev/null | grep -A 10 "Unit System"
cat GPD/research-map/FORMALISM.md 2>/dev/null | grep -A 20 "Notation and Conventions"
```

</context>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/dimensional-analysis.md
</execution_context>

<process>

**Pre-flight check:**
```bash
CONTEXT=$(/home/joe/.gpd/venv/bin/python -m gpd.runtime_cli --runtime claude-code --config-dir ./.claude --install-scope local --raw validate command-context dimensional-analysis "$ARGUMENTS")
if [ $? -ne 0 ]; then
  echo "$CONTEXT"
  exit 1
fi
```

Follow the included dimensional-analysis workflow.
Preserve workspace-locked initialization, keep standalone/current-workspace durable outputs under `GPD/analysis/`, treat missing conventions as explicit user input instead of a fake project failure, and do not promise a standalone commit.

**For comprehensive verification** (dimensional analysis + limiting cases + symmetries + convergence), use `/gpd:verify-work`.
</process>

<success_criteria>

- [ ] Command context validated
- [ ] Dimensional-analysis workflow executed as the authority for audit mechanics
- [ ] Standalone/current-workspace outputs kept under `GPD/analysis/`
</success_criteria>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
