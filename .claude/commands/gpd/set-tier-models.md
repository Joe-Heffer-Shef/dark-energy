---
name: /gpd:set-tier-models
description: Configure concrete tier-1/tier-2/tier-3 model IDs for the active runtime
context_mode: projectless
allowed-tools:
  - Read
  - Write
  - Bash
  - AskUserQuestion
---
## Command Requirements

Command YAML rules. Use this YAML. Closed schema; no extra keys. Strict booleans only; omit empty optional fields. `command_policy` is the typed additive command-policy wrapper (frontmatter `command-policy`) with integer `schema_version: 1`. Its list fields are string lists, suffix lists use dotted suffixes, and context modes use `global` or `projectless` or `project-aware` or `project-required`. When present, typed command policy controls intake, supporting-context routing, and managed outputs. `allowed_tools` is a tool-name list. `requires` supports only `files`, as a string or string list. `agent` must match a built-in canonical agent label exactly. `project_reentry_capable` is boolean and may be true only with `context_mode: project-required`. Any user-visible completion, checkpoint, blocked return, failed return, retry gate, or stop that expects later action must end with `## > Next Up`; include concrete GPD commands and `gpd:suggest-next` for project-backed recovery.

```yaml
context_mode: projectless
project_reentry_capable: false
allowed_tools:
- Read
- Write
- Bash
- AskUserQuestion
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: projectless
    project_reentry_mode: disallowed
```

<objective>
Set the concrete runtime-native model strings GPD should use for `tier-1`, `tier-2`, and `tier-3`.

Keep this command narrow and direct:

- It changes only `model_overrides.<runtime>` in `GPD/config.json`
- It does **not** change `model_profile`, autonomy, review cadence, budgets, workflow toggles, or git settings
- Use `/gpd:set-profile` when you want to change the abstract research profile
- Use `/gpd:settings` when you want the broader unattended/configuration flow

Explain the capability/cost tradeoff plainly:

- `tier-1` = strongest reasoning, usually highest cost
- `tier-2` = balanced default
- `tier-3` = fastest / most economical

Recommend runtime defaults when the user is unsure.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/set-tier-models.md
</execution_context>

<process>
1. Read and follow the included set-tier-models workflow.
2. Keep the flow limited to the active runtime's concrete tier model mapping.
3. Preserve runtime-native model string syntax exactly; do not normalize provider-specific ids.
4. Keep the distinction explicit:
   - `/gpd:set-profile` = abstract profile / agent tier behavior
   - `/gpd:set-tier-models` = concrete runtime model ids for `tier-1`, `tier-2`, `tier-3`
   - `/gpd:settings` = broad unattended/configuration bundle
</process>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
