---
name: /gpd:new-milestone
description: Start a new research milestone cycle — staged init, requirements, and roadmap
argument-hint: "[milestone name, e.g., 'v1.1 Finite-Temperature Extension']"
context_mode: project-required
allowed-tools:
  - Read
  - Write
  - Bash
  - Task
  - AskUserQuestion
---
## Command Requirements

Command YAML rules. Use this YAML. Closed schema; no extra keys. Strict booleans only; omit empty optional fields. `command_policy` is the typed additive command-policy wrapper (frontmatter `command-policy`) with integer `schema_version: 1`. Its list fields are string lists, suffix lists use dotted suffixes, and context modes use `global` or `projectless` or `project-aware` or `project-required`. When present, typed command policy controls intake, supporting-context routing, and managed outputs. `allowed_tools` is a tool-name list. `requires` supports only `files`, as a string or string list. `agent` must match a built-in canonical agent label exactly. `project_reentry_capable` is boolean and may be true only with `context_mode: project-required`. Any user-visible completion, checkpoint, blocked return, failed return, retry gate, or stop that expects later action must end with `## > Next Up`; include concrete GPD commands and `gpd:suggest-next` for project-backed recovery.

```yaml
context_mode: project-required
project_reentry_capable: false
allowed_tools:
- Read
- Write
- Bash
- Task
- AskUserQuestion
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: project-required
    project_reentry_mode: disallowed
```

<objective>
Start a new research milestone: questioning -> literature research (optional) -> requirements -> staged roadmap handoff.

Continuation equivalent of new-project. Research project exists, PROJECT.md has history. Gathers "what's next", updates PROJECT.md, then runs requirements → roadmap cycle while honoring `planning.commit_docs` for milestone artifact commits.

**Creates/Updates:**

- `GPD/PROJECT.md` — updated with new milestone goals
- `GPD/literature/` — domain and literature survey (optional, NEW research objectives only)
- `GPD/REQUIREMENTS.md` — scoped requirements for this milestone
- `GPD/ROADMAP.md` — phase structure (continues numbering)
- `GPD/STATE.md` — reset for new milestone

**After:** `/gpd:discuss-phase [N]` to clarify the first new phase before planning. Use `/gpd:plan-phase [N]` only when the phase context is already clear.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/new-milestone.md
</execution_context>

<context>
Milestone name: $ARGUMENTS (optional - will prompt if not provided)

**Load project context:**
@GPD/PROJECT.md
@GPD/STATE.md
@GPD/MILESTONES.md
@GPD/config.json

**Load milestone context (if exists, from /gpd:discuss-phase):**
@GPD/MILESTONE-CONTEXT.md
</context>

<process>
**Follow the included new-milestone workflow.**
Use the workflow's staged init: bootstrap context first, then a fresh late-stage init before roadmapping. The roadmapper handoff must prove freshness with a typed return and `files_written`.

Load late-stage authorities only when the workflow reaches the matching stage:
- Read ./.claude/get-physics-done/references/research/questioning.md only when you need guided milestone questioning.
- Read ./.claude/get-physics-done/templates/project.md only when updating `GPD/PROJECT.md`.
- Read ./.claude/get-physics-done/templates/requirements.md only when writing `GPD/REQUIREMENTS.md`.
- Read ./.claude/get-physics-done/references/ui/ui-brand.md only when rendering branded completion or status blocks.

**Argument parsing:**

- `$ARGUMENTS` → milestone name (optional, will prompt if not provided)
- Parse milestone name from arguments if present

**Flags:** None currently defined.
</process>

<success_criteria>

- [ ] New-milestone workflow executed as the authority for staged milestone mechanics
- [ ] Late-stage authorities loaded only at their workflow-owned stages
- [ ] `planning.commit_docs` and next-step routing preserved by the workflow contract
</success_criteria>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
