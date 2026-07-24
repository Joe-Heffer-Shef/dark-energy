---
name: /gpd:show-phase
description: Inspect a single phase's artifacts, status, and results
argument-hint: "<phase-number>"
context_mode: project-required
requires:
  files: ["GPD/ROADMAP.md"]
allowed-tools:
  - Read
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
- Bash
- Grep
- Glob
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
Inspect a single research phase in detail: its artifacts, completion status, key results, convention changes, and verification state. Produces a structured report for quick situational awareness.

Use this when you want a deep look at one specific phase rather than overall project progress.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/show-phase.md
</execution_context>

<context>
Phase: $ARGUMENTS (required)
- Phase number to inspect (e.g., "3", "2.1")

@GPD/STATE.md
@GPD/ROADMAP.md
</context>

<process>
Execute the included show-phase workflow end-to-end.
Preserve all report sections and formatting.

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.

## Step 1: Init Context

```bash
INIT=$(/home/joe/.gpd/venv/bin/python -m gpd.runtime_cli --runtime claude-code --config-dir ./.claude --install-scope local --raw init phase-op "$ARGUMENTS")
```

Extract from init JSON: `phase_dir`, `phase_number`, `phase_name`, `phase_found`, `phase_slug`, `padded_phase`.

**If `phase_found` is false:** Error with available phases and exit.

## Step 2: Load Phase Directory

List all files in the phase directory and categorize them (PLANs, SUMMARYs, CONTEXT, RESEARCH, VERIFICATION, VALIDATION, scripts, data).

## Step 3: Parse Roadmap

Read ROADMAP.md to extract this phase's description, goal, dependencies, and current status indicator.

## Step 4: Plan Completion

For standalone `PLAN.md` and numbered `*-PLAN.md`, check whether the matching `SUMMARY.md` / `*-SUMMARY.md` artifact exists. Present the results as a completion table.

## Step 5: Key Results

Extract key results from standalone `SUMMARY.md` and numbered `*-SUMMARY.md` files using `summary-extract`:

```bash
/home/joe/.gpd/venv/bin/python -m gpd.runtime_cli --runtime claude-code --config-dir ./.claude --install-scope local --raw summary-extract <path> --field one_liner --field key_results --field equations
```

## Step 6: Verification Status

Check for `*-VERIFICATION.md` and `*-VALIDATION.md` files. Report their status (passed, issues found, pending).

## Step 7: Convention Changes

Check `SUMMARY.md` / `*-SUMMARY.md` frontmatter for `affects` fields that indicate convention changes introduced in this phase.

## Step 8: File Listing

List all files produced with sizes and modification dates.

Present everything as a structured ASCII report.
</process>

<success_criteria>

- [ ] Phase validated against roadmap
- [ ] All artifacts listed with completion status
- [ ] Key results extracted from summaries
- [ ] Verification/validation status shown
- [ ] Convention changes highlighted
- [ ] File listing with sizes
- [ ] Clear ASCII-formatted report
      </success_criteria>
