---
name: /gpd:slides
description: Create presentation slides from a GPD project or the current folder
argument-hint: "[topic, talk title, audience, or source path]"
context_mode: projectless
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
context_mode: projectless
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
  supporting_context_policy:
    project_context_mode: projectless
    project_reentry_mode: disallowed
```

<objective>
Create a presentation deck tailored to the user's source material, audience, and delivery format.

This command works from either:

- an active GPD project, or
- the current folder's papers, notes, figures, code, data, or existing slide assets

It should first establish the presentation brief, then produce a concrete slide structure and deck source files in a user-visible `slides/` directory.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/slides.md
</execution_context>

<context>
Presentation request: $ARGUMENTS

Scan the workspace for likely source material:

```bash
ls -d GPD paper manuscript draft slides presentation deck figures data notebooks docs 2>/dev/null
find . -maxdepth 2 \( -name "*.tex" -o -name "*.md" -o -name "*.ipynb" -o -name "*.csv" -o -name "*.json" -o -name "*.pdf" -o -name "*.png" -o -name "*.svg" -o -name "*.pptx" -o -name "*.odp" -o -name "*.key" \) 2>/dev/null | head -120
```

If a GPD project exists, use it:
include the discovered project files as source material, but do not require a project for folder-backed decks.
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

## 1. Inspect Context

Identify the best available source material in the current workspace before asking questions.

## 2. Establish the Presentation Brief

Ask a compact set of high-leverage questions for any missing requirements, including:

- presentation goal and takeaway
- audience and technical level
- talk length or target slide count
- output format/toolchain (for example Beamer, native deck, markdown-based slides)
- template, branding, or existing slide deck constraints
- whether to refresh, update, or skip any existing slide artifacts
- emphasis (paper, derivation, data, code, demo, project status)
- level of verbosity, speaker notes, appendix/backups, and citation density

## 3. Execute the Slides Workflow

Follow the included slides workflow end-to-end.

## 4. Write Deliverables

Create or update `slides/` artifacts for the selected format and report exactly what was produced.
</process>

<success_criteria>
- [ ] Relevant project or folder context identified
- [ ] Missing presentation requirements clarified with the user
- [ ] Presentation brief written with audience, scope, and format locked
- [ ] Slide outline created with a clear narrative arc
- [ ] Existing slide outputs handled explicitly (refresh, update, or skip)
- [ ] Deck source files written to `slides/`
- [ ] Any compile/render limitations or unresolved assumptions clearly reported
</success_criteria>
