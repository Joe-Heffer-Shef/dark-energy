---
name: /gpd:health
description: Run project health checks and optionally auto-fix issues
argument-hint: "[--fix]"
context_mode: projectless
allowed-tools:
  - Read
  - AskUserQuestion
  - Bash
  - Glob
  - Grep
---
## Command Requirements

Command YAML rules. Use this YAML. Closed schema; no extra keys. Strict booleans only; omit empty optional fields. `command_policy` is the typed additive command-policy wrapper (frontmatter `command-policy`) with integer `schema_version: 1`. Its list fields are string lists, suffix lists use dotted suffixes, and context modes use `global` or `projectless` or `project-aware` or `project-required`. When present, typed command policy controls intake, supporting-context routing, and managed outputs. `allowed_tools` is a tool-name list. `requires` supports only `files`, as a string or string list. `agent` must match a built-in canonical agent label exactly. `project_reentry_capable` is boolean and may be true only with `context_mode: project-required`. Any user-visible completion, checkpoint, blocked return, failed return, retry gate, or stop that expects later action must end with `## > Next Up`; include concrete GPD commands and `gpd:suggest-next` for project-backed recovery.

```yaml
context_mode: projectless
project_reentry_capable: false
allowed_tools:
- Read
- AskUserQuestion
- Bash
- Glob
- Grep
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: projectless
    project_reentry_mode: disallowed
```

<objective>
Run comprehensive project health checks. Default to read-only inspection.

Checks include: environment, project structure, knowledge inventory, storage-path policy, state validity, compaction, roadmap consistency, orphaned phase directories, convention lock integrity, plan frontmatter, latest return envelope, config.json validity, checkpoint tags, and git status.

Use `--fix` only after explicit confirmation from the researcher, because it can modify project files.
</objective>

<process>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.

## Step 1: Parse Arguments

Check `$ARGUMENTS` for `--fix` flag.

Default mode is read-only. If `--fix` is absent, do not mutate files and run only `gpd --raw health`.

If `--fix` is present, stop before running the command and ask for explicit confirmation that auto-repair may modify project files. Do not run `gpd --raw health --fix` unless the researcher confirms.

## Step 2: Run health check

Let the raw CLI inspect project files conditionally from the current workspace.

```bash
HEALTH_ERR=$(mktemp)
if echo "$ARGUMENTS" | grep -q "\-\-fix"; then
  # Only after explicit confirmation in Step 1.
  HEALTH=$(/home/joe/.gpd/venv/bin/python -m gpd.runtime_cli --runtime claude-code --config-dir ./.claude --install-scope local --raw health --fix 2>"$HEALTH_ERR")
  HEALTH_STATUS=$?
else
  HEALTH=$(/home/joe/.gpd/venv/bin/python -m gpd.runtime_cli --runtime claude-code --config-dir ./.claude --install-scope local --raw health 2>"$HEALTH_ERR")
  HEALTH_STATUS=$?
fi
HEALTH_STDERR=$(cat "$HEALTH_ERR")
rm -f "$HEALTH_ERR"
```

Do not treat a nonzero `HEALTH_STATUS` as a wrapper failure when `HEALTH`
parses as the valid report JSON below. `gpd --raw health` may exit 1 to signal
an unhealthy project while still returning the report the researcher needs. If
`HEALTH` is not valid JSON, then report the raw command failure using
`HEALTH_STATUS` and `HEALTH_STDERR`.

## Step 3: Parse and present

Parse JSON output containing:
- `overall`: top-level `CheckStatus` for the full report
- `summary`: `HealthSummary` with `ok`, `warn`, `fail`, and `total`
- `checks`: Array of `HealthCheck` objects with `status`, `label`, `details`, `issues`, and `warnings`
- `fixes_applied`: top-level list of auto-applied fix descriptions

## Step 4: Display

```
## Project Health

| Check | Status | Details |
|-------|--------|---------|
| {name} | {pass/warn/fail} | {message} |
| ... | ... | ... |

---

**Overall:** {overall}
**{ok}/{total} ok** | {warn} warnings | {fail} failures
[If --fix was used:] | {fixed} auto-fixed
```

If there are failures and `--fix` was not used:

```
Run `/gpd:health --fix` only when you want auto-repair, then confirm the mutation prompt. Report any applied fixes from `fixes_applied`.
```

If all checks pass:

```
All {total} health checks passed.
```

</process>

<success_criteria>

- [ ] Health command executed successfully
- [ ] All checks reported with status
- [ ] Summary presented (pass/warn/fail counts)
- [ ] Auto-fix applied only if --fix flag present and the researcher explicitly confirmed mutation
- [ ] Clear guidance on how to fix remaining issues
      </success_criteria>
