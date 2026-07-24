---
name: /gpd:complete-milestone
description: Archive completed research milestone and prepare for next phase of investigation
argument-hint: <version>
context_mode: project-required
requires:
  files: ["GPD/ROADMAP.md"]
allowed-tools:
  - Read
  - Write
  - Bash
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
requires:
  files:
  - GPD/ROADMAP.md
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: project-required
    project_reentry_mode: disallowed
    required_file_patterns:
    - GPD/ROADMAP.md
```

<objective>
Mark research milestone {version} complete, archive to milestones/, and update ROADMAP.md and REQUIREMENTS.md.

This wrapper owns the public command surface and required version argument. The workflow owns audit/readiness checks, milestone statistics, archive generation, PROJECT.md evolution, MILESTONES.md updates, commit/tag behavior, and next-step routing.
</objective>

<execution_context>
**Load these files NOW (before proceeding):**

- @/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/complete-milestone.md (main workflow)
- @/home/joe/code/get-physics-done/.claude/get-physics-done/templates/milestone.md (milestone template)
- @/home/joe/code/get-physics-done/.claude/get-physics-done/templates/milestone-archive.md (archive template)
  </execution_context>

<context>
**User input:**

- Version: {version} (e.g., "1.0", "1.1", "2.0")

Primary outputs remain workflow-owned:

- `GPD/milestones/v{version}-ROADMAP.md`
- `GPD/milestones/v{version}-REQUIREMENTS.md`
  </context>

<process>
Follow the included complete-milestone workflow end-to-end after loading the execution-context files above.

Use the workflow's readiness, audit, confirmation, archive, commit, and tag gates as the authority. The wrapper must not restate or fork those mechanics.

</process>

<success_criteria>

- Milestone archived to `GPD/milestones/v{version}-ROADMAP.md`
- Requirements archived to `GPD/milestones/v{version}-REQUIREMENTS.md`
- Complete-milestone workflow executed as the authority for readiness, archive, commit, tag, and next-step mechanics
  </success_criteria>

<critical_rules>

- **Load workflow first:** Read complete-milestone.md before executing
- **Do not fork workflow gates:** Audit, readiness, archive-before-delete, commit, tag, and next-milestone routing come from the workflow
  </critical_rules>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
