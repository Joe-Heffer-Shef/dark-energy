---
name: /gpd:literature-review
description: Structured literature review for a physics research topic with citation network analysis and open question identification
argument-hint: "[topic or research question]"
context_mode: project-aware
command-policy:
  schema_version: 1
  subject_policy:
    subject_kind: literature_topic
    resolution_mode: literature_topic
    explicit_input_kinds:
      - topic or research question
    allow_interactive_without_subject: true
  supporting_context_policy:
    project_context_mode: project-aware
    project_reentry_mode: disallowed
    optional_file_patterns:
      - GPD/STATE.md
      - GPD/ROADMAP.md
      - GPD/literature/*.md
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD/literature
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
    subject_kind: literature_topic
    resolution_mode: literature_topic
    explicit_input_kinds:
    - topic or research question
    allow_interactive_without_subject: true
  supporting_context_policy:
    project_context_mode: project-aware
    project_reentry_mode: disallowed
    optional_file_patterns:
    - GPD/STATE.md
    - GPD/ROADMAP.md
    - GPD/literature/*.md
  output_policy:
    output_mode: managed
    managed_root_kind: gpd_managed_durable
    default_output_subtree: GPD/literature
```

<objective>
Run the literature-review workflow as a thin wrapper around the staged review pipeline for an explicit topic or research question. Produce `GPD/literature/{slug}-REVIEW.md` and the matching `GPD/literature/{slug}-CITATION-SOURCES.json` sidecar under `GPD/literature/` rooted at the current workspace. In project-backed mode that is the resolved project root's `GPD/literature/`; in standalone mode it is `./GPD/literature/` in the invoking workspace.

**Why subagent:** Literature searches burn context fast. Fresh context keeps the survey lean and gives the dedicated reviewer handoff room to synthesize cleanly.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/literature-review.md
</execution_context>

<context>
Topic: $ARGUMENTS (project context can narrow the framing, but it does not replace the review topic)
</context>

<process>
```bash
CONTEXT=$(/home/joe/.gpd/venv/bin/python -m gpd.runtime_cli --runtime claude-code --config-dir ./.claude --install-scope local --raw validate command-context literature-review "$ARGUMENTS")
if [ $? -ne 0 ]; then
  echo "$CONTEXT"
  exit 1
fi
```

Follow the included literature-review workflow exactly. The workflow owns staged loading, scope fixing, artifact gating, and citation verification.
If the invocation is empty in project-backed mode, ask one focused question to set the review topic before handing off. Standalone empty invocations should already have failed preflight.
</process>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
