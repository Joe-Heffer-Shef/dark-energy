---
name: /gpd:tour
description: Show a guided beginner walkthrough of the core GPD commands without taking action
argument-hint: "[optional short goal]"
context_mode: projectless
allowed-tools:
  - Read
---
## Command Requirements

Command YAML rules. Use this YAML. Closed schema; no extra keys. Strict booleans only; omit empty optional fields. `command_policy` is the typed additive command-policy wrapper (frontmatter `command-policy`) with integer `schema_version: 1`. Its list fields are string lists, suffix lists use dotted suffixes, and context modes use `global` or `projectless` or `project-aware` or `project-required`. When present, typed command policy controls intake, supporting-context routing, and managed outputs. `allowed_tools` is a tool-name list. `requires` supports only `files`, as a string or string list. `agent` must match a built-in canonical agent label exactly. `project_reentry_capable` is boolean and may be true only with `context_mode: project-required`. Any user-visible completion, checkpoint, blocked return, failed return, retry gate, or stop that expects later action must end with `## > Next Up`; include concrete GPD commands and `gpd:suggest-next` for project-backed recovery.

```yaml
context_mode: projectless
project_reentry_capable: false
allowed_tools:
- Read
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: projectless
    project_reentry_mode: disallowed
```

<objective>
Provide a safe beginner walkthrough of the core GPD command paths.

Explain what the main commands are for, when to use each one, and how they fit
together in plain language for a first-time user. Explain advanced terms the
first time they appear instead of assuming GPD terminology, CLI familiarity, or
prior workflow knowledge. Do not create project artifacts, do not create files,
and do not silently route into another workflow.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/tour.md
</execution_context>

<inline_guidance>

@/home/joe/code/get-physics-done/.claude/get-physics-done/references/onboarding/beginner-command-taxonomy.md

- `/gpd:tour` is a teaching surface, not a chooser
- `/gpd:progress`, `/gpd:suggest-next`, `/gpd:explain`, `/gpd:quick`, `/gpd:set-tier-models`, `/gpd:settings`, and `/gpd:help` are the common follow-up commands

</inline_guidance>

<process>
Follow the included tour workflow end-to-end.
Keep the response instructional and self-contained. Show the main command paths
and the situations they fit, but do not hand off to another workflow or create
any artifacts.

Start with the exact read-only opener from the workflow:
`This is a read-only tour of the main GPD commands. It will not change your files.`
Use the runtime-native command labels shown by this command surface in examples
and include visible examples for `/gpd:start`, `/gpd:tour`, and `/gpd:help` after
runtime projection. Do not answer a chooser, infer a setup path, or route into a
follow-up command.
</process>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
