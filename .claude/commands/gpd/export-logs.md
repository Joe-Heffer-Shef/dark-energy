---
name: /gpd:export-logs
description: Export session logs and traces to files for external review or archival
argument-hint: "[--format jsonl|json|markdown] [--session <id>] [--last N] [--command <label>] [--phase <phase>] [--category <name>] [--no-traces] [--output-dir <path>]"
context_mode: project-required
allowed-tools:
  - Read
  - Write
  - Bash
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
- Glob
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: project-required
    project_reentry_mode: disallowed
```

<objective>
Export GPD observability session logs and execution traces for review, sharing, debugging, or archival.

The local-only CLI passthrough filters `--command`, `--phase`, and `--category` narrow the underlying export only. Supported options are `--format jsonl|json|markdown`, `--session <id>`, `--last N`, `--command <label>`, `--phase <phase>`, `--category <name>`, `--no-traces`, and `--output-dir <path>`.

The raw export validates the requested format before creating directories, refuses missing session logs, and labels filtered empty exports with `empty_export: true`.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/export-logs.md
</execution_context>

<context>
Format and filters: $ARGUMENTS (all optional)

@GPD/STATE.md
</context>

<process>
Execute the included export-logs workflow end-to-end.

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.

## Step 1: Validate context

Run the raw prefixless command-context preflight before export:

```bash
CONTEXT=$(/home/joe/.gpd/venv/bin/python -m gpd.runtime_cli --runtime claude-code --config-dir ./.claude --install-scope local --raw validate command-context export-logs "$ARGUMENTS")
if [ $? -ne 0 ]; then
  echo "$CONTEXT"
  exit 1
fi
```

## Step 2: Parse arguments as data

Extract format, filters, and output directory from `$ARGUMENTS` as data only. Do not evaluate it, run it through a shell-interpreter wrapper, or concatenate it into a shell command.

Use only the recognized flags listed above. Preserve spaces inside values such as output paths or command/category labels. If a value cannot be unambiguously assigned to a known flag, stop and ask for the exact format, filter, or output path instead of guessing.

## Step 3: Run export

Invoke `gpd --raw observe export` once. Pass only requested recognized options, with each value as its own quoted argv value:

`--format "$FORMAT"`, `--session "$SESSION"`, `--last "$LAST"`, `--command "$COMMAND"`, `--phase "$PHASE"`, `--category "$CATEGORY"`, `--output-dir "$OUTPUT_DIR"`, `--no-traces`.

Never pass raw `$ARGUMENTS` to `observe export`, never build `EXPORT_ARGS`, and never run the export through a shell-interpreter wrapper. For example, a spaced path must be passed as one quoted `--output-dir` value.

## Step 4: Report results

Display files written, event counts, and output location. If `empty_export: true`, state that the requested filters matched no sessions, events, or traces.
</process>

<success_criteria>

- [ ] Command-context preflight passed
- [ ] Filters applied correctly (session, command, phase, last N)
- [ ] Output files written in requested format
- [ ] Empty filtered exports explicitly labeled when no content matched
- [ ] Traces included unless --no-traces specified
- [ ] File locations and counts reported to user
      </success_criteria>
