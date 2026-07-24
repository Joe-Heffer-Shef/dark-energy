---
name: /gpd:route
description: Decide whether a scope change is a new phase, a revision, a new milestone, or a milestone completion
argument-hint: "[--frozen=yes|no] [--change=extend|revise] [--layer=new|change]"
context_mode: project-required
allowed-tools:
  - Read
  - Bash
  - AskUserQuestion
---
## Command Requirements

Command YAML rules. Use this YAML. Closed schema; no extra keys. Strict booleans only; omit empty optional fields. `command_policy` is the typed additive command-policy wrapper (frontmatter `command-policy`) with integer `schema_version: 1`. Its list fields are string lists, suffix lists use dotted suffixes, and context modes use `global` or `projectless` or `project-aware` or `project-required`. When present, typed command policy controls intake, supporting-context routing, and managed outputs. `allowed_tools` is a tool-name list. `requires` supports only `files`, as a string or string list. `agent` must match a built-in canonical agent label exactly. `project_reentry_capable` is boolean and may be true only with `context_mode: project-required`. Any user-visible completion, checkpoint, blocked return, failed return, retry gate, or stop that expects later action must end with `## > Next Up`; include concrete GPD commands and `gpd:suggest-next` for project-backed recovery.

```yaml
context_mode: project-required
project_reentry_capable: false
allowed_tools:
- Read
- Bash
- AskUserQuestion
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: project-required
    project_reentry_mode: disallowed
```

<objective>
Answer the implicit question "should this be a new phase, a new milestone, a revision of the existing one, or complete + new?" — a recurring research-workflow decision point the user has to make whenever scope changes.

Rather than guessing, ask three focused questions:

1. Is the ranking / prior conclusion frozen?
2. Are you extending the scope or revising the same result?
3. Are you adding a new deliverable layer or changing prior conclusions?

Then return one recommended next action. Most recommendations are a single command (`/gpd:add-phase`, `/gpd:revise-phase`, or `/gpd:new-milestone`); the frozen-scope-expansion path is intentionally a compound action: `/gpd:complete-milestone` first, then `/gpd:new-milestone` after the archive is confirmed.

This is the single-purpose sibling of `/gpd:suggest-next`. `suggest-next` infers the best next command from current project state; `route` infers it from the user's intent when that intent is about scope.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/route.md
</execution_context>

<context>
@GPD/STATE.md
@GPD/ROADMAP.md
</context>

<process>
Follow the included route workflow. It:

1. Reads the current milestone + active phase from state.
2. Asks three `AskUserQuestion` questions (or accepts pre-provided answers via `--frozen=yes|no`, `--change=extend|revise`, `--layer=new|change`).
3. Maps the three answers to one recommendation.
4. Emits a `## > Next Up` block with one recommendation, rendering compound recommendations as ordered commands.
</process>

<success_criteria>

- [ ] Current milestone + phase surfaced from state
- [ ] Three routing questions asked (or pre-provided)
- [ ] One recommendation returned; compound recommendations list the required commands in order
- [ ] Rationale mentions which answers drove the decision
</success_criteria>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
