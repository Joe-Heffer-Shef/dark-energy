---
name: /gpd:start
description: Choose the right first GPD action for this folder and route into the real workflow
argument-hint: "[optional short goal]"
context_mode: projectless
allowed-tools:
  - Read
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
- Bash
- AskUserQuestion
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: projectless
    project_reentry_mode: disallowed
```

<objective>
Provide a beginner-friendly first-run entry point for GPD.

Inspect the current folder, show the safest next step first, then explain the broader options in plain language. Keep the language novice-friendly, explain official terms the first time they appear, and do not invent a parallel onboarding state machine.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/start.md
</execution_context>

<arguments>
Requested choice or short goal: $ARGUMENTS
</arguments>

<inline_guidance>

@/home/joe/code/get-physics-done/.claude/get-physics-done/references/onboarding/beginner-command-taxonomy.md

`gpd resume` remains the local read-only current-workspace recovery snapshot; `gpd resume --recent` remains the normal-terminal advisory recent-project picker; choose the workspace there, then `/gpd:resume-work` reloads canonical state in the reopened project. `/gpd:suggest-next` is the fastest post-resume next command when you only need the next action. `/gpd:suggest-next`, `/gpd:quick`, `/gpd:explain`, and `/gpd:help` remain separate downstream entry points.

</inline_guidance>

<process>
Follow the included start workflow end-to-end. Preserve the routing-first rule: detect the folder state, show plain-language choices, then hand off to the real existing workflow instead of duplicating its logic here.

In one-shot or headless runtime prompts, render the first chooser as plain text and stop instead of calling a structured input tool that cannot receive a reply. If the same user message that invokes `/gpd:start` already includes an explicit choice such as `tour`, `fast start`, `full guided setup`, or the matching choice number after the command label, treat that text as the user's answer and route once through the normal choice mapping instead of stopping at the chooser. Add `Reply with the number or the option name.` and do not choose an option, infer approval, create files, or route into a downstream command until the user answers. A same-message explicit choice counts only as the chooser answer. It is not downstream write approval and not approval for downstream intake, scope approval, file creation, git initialization, state repair, map creation, mapper spawning, progress writes, or executing a recommended next action. Surrounding automation instructions, goals, or explanations do not count as chooser answers or downstream approval.
</process>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
