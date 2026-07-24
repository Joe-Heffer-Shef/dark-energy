---
name: /gpd:export
description: Export research results to HTML, LaTeX, or ZIP package
argument-hint: "[--format html|latex|zip|all] [--commit]"
context_mode: project-required
allowed-tools:
  - Read
  - Write
  - Bash
  - Grep
  - Glob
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
- Grep
- Glob
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: project-required
    project_reentry_mode: disallowed
```

<objective>
Export research results into shareable formats. Collects key results, equations, derivations, and figures from all completed phases and packages them for external consumption.

**Formats:**

- `html`: Standalone HTML with MathJax equations, structured results, and figures
- `latex`: LaTeX document with derivations as appendices, ready for journal submission scaffold
- `zip`: Package of scripts, data files, derivations, and a README for reproducibility
- `all`: Generate all formats

Use this when sharing results with collaborators, preparing for publication, or archiving a milestone.

</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/export.md
</execution_context>

<context>
Format and commit intent: $ARGUMENTS (optional -- if not provided, ask user)

@GPD/PROJECT.md
@GPD/ROADMAP.md
@GPD/STATE.md
</context>

<process>
Execute the included export workflow end-to-end.
The workflow owns loading, format resolution, generation, file writing, and reporting.
Write files to `exports/`.
Files written to exports/ are reported by the workflow.
Do not commit generated exports unless `$ARGUMENTS` includes `--commit`.
</process>

<success_criteria>

- [ ] Export workflow executed as the authority for export mechanics
- [ ] Requested format from `$ARGUMENTS` handed to workflow-owned resolution
- [ ] Workflow-owned output and reporting contract preserved
- [ ] Text export commit skipped unless `--commit` was explicitly requested
</success_criteria>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
