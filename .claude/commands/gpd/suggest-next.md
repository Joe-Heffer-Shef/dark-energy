---
name: /gpd:suggest-next
description: Suggest the most impactful next action based on current project state
context_mode: projectless
allowed-tools:
  - Read
  - Bash
  - Grep
  - Glob
---
## Command Requirements

Command YAML rules. Use this YAML. Closed schema; no extra keys. Strict booleans only; omit empty optional fields. `command_policy` is the typed additive command-policy wrapper (frontmatter `command-policy`) with integer `schema_version: 1`. Its list fields are string lists, suffix lists use dotted suffixes, and context modes use `global` or `projectless` or `project-aware` or `project-required`. When present, typed command policy controls intake, supporting-context routing, and managed outputs. `allowed_tools` is a tool-name list. `requires` supports only `files`, as a string or string list. `agent` must match a built-in canonical agent label exactly. `project_reentry_capable` is boolean and may be true only with `context_mode: project-required`. Any user-visible completion, checkpoint, blocked return, failed return, retry gate, or stop that expects later action must end with `## > Next Up`; include concrete GPD commands and `gpd:suggest-next` for project-backed recovery.

```yaml
context_mode: projectless
project_reentry_capable: false
allowed_tools:
- Read
- Bash
- Grep
- Glob
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: projectless
    project_reentry_mode: disallowed
```

<objective>
Analyze current project state and suggest the most impactful next action. Uses `gpd --raw suggest` to scan phases, plans, verification status, blockers, and todos to produce a prioritized action list.

Local CLI fallback: `gpd --raw suggest` when the installed runtime surface is unavailable.

This is the fastest way to answer "what should I do next?" without reading through progress reports.
Use it after `/gpd:resume-work` when you want the next recommended command without reading the broader project snapshot. If you still need to rediscover the project first, do that in your normal terminal with `gpd resume` for the current workspace or `gpd resume --recent` for the explicit multi-project picker before reopening the runtime. Start the recommended command in a fresh context window; do not treat the fresh context reset as project recovery.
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

## Step 1: Run the suggest CLI

```bash
SUGGESTIONS=$(/home/joe/.gpd/venv/bin/python -m gpd.runtime_cli --runtime claude-code --config-dir ./.claude --install-scope local --raw suggest)
if [ $? -ne 0 ]; then
  echo "ERROR: suggest-next failed: $SUGGESTIONS"
  echo ""
  echo "Try /gpd:progress for manual project status."
  exit 1
fi
```

## Step 2: Parse and present

Parse the JSON output. It contains:
- `suggestions`: Array of `{priority, action, command, reason, phase?}` sorted by priority (1=highest)
- `total_suggestions`: Total number of recommendations before limiting
- `suggestion_count`: Number of recommendations returned after applying `limit`
- `top_action`: The first recommendation or `null`
- `context`: Object with `current_phase`, `status`, `progress_percent`, `paused_at`, `phase_count`, `completed_phases`, `active_blockers`, `unverified_results`, `open_questions`, `active_calculations`, `pending_todos`, `missing_conventions`, `has_paper`, `has_literature_review`, `has_referee_report`, `autonomy`, `research_mode`, and `adaptive_approach_locked`

## Step 3: Display

```
## What's Next

[For each suggestion, ordered by priority:]

**{priority}. {command}**
   {reason}

---

Context: Phase {current_phase} | {progress_percent}% complete | {status}
```

If there's only one suggestion, present it as the clear next step:

```
## > Next Up

**{command}**
{reason}

<sub>Start a fresh context window, then run `{command}`. If you still need to rediscover the project first, do that in your normal terminal with `gpd resume` for the current workspace or `gpd resume --recent` for a different project before reopening the runtime.</sub>
```

If there are blockers, highlight them before suggestions:

```
## Blockers

Resolve before continuing:
- {blocker description}

---
```

</process>

<success_criteria>

- [ ] suggest-next command executed successfully
- [ ] Suggestions presented in priority order
- [ ] Context shown (phase, progress, status)
- [ ] Blockers highlighted if present
- [ ] User has a clear next action
      </success_criteria>
