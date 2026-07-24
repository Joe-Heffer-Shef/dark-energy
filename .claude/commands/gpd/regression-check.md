---
name: /gpd:regression-check
description: Scan completed phase summaries and verifications for convention conflicts and verification-state regressions
argument-hint: "[phase] [--quick]"
context_mode: project-required
allowed-tools:
  - Read
  - Bash
  - Glob
  - Grep
---
## Command Requirements

Command YAML rules. Use this YAML. Closed schema; no extra keys. Strict booleans only; omit empty optional fields. `command_policy` is the typed additive command-policy wrapper (frontmatter `command-policy`) with integer `schema_version: 1`. Its list fields are string lists, suffix lists use dotted suffixes, and context modes use `global` or `projectless` or `project-aware` or `project-required`. When present, typed command policy controls intake, supporting-context routing, and managed outputs. `allowed_tools` is a tool-name list. `requires` supports only `files`, as a string or string list. `agent` must match a built-in canonical agent label exactly. `project_reentry_capable` is boolean and may be true only with `context_mode: project-required`. Any user-visible completion, checkpoint, blocked return, failed return, retry gate, or stop that expects later action must end with `## > Next Up`; include concrete GPD commands and `gpd:suggest-next` for project-backed recovery.

```yaml
context_mode: project-required
project_reentry_capable: false
allowed_tools:
- Read
- Bash
- Glob
- Grep
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: project-required
    project_reentry_mode: disallowed
```

<objective>
Run the lightweight regression audit implemented by `gpd regression-check`.

This command does **not** re-run physics, numerical, dimensional, or contract verification. It scans already-recorded phase artifacts for regressions in verification state:

1. Convention conflicts across completed summary frontmatter (`SUMMARY.md` and `*-SUMMARY.md`)
2. Missing, invalid, or non-canonical `*-VERIFICATION.md` statuses
3. Completed phases whose `*-VERIFICATION.md` still reports unresolved gaps

Use `/gpd:verify-work <phase>` when a flagged phase needs actual re-verification.

The local CLI `--quick` flag is a wrapper-only scope reducer: it keeps the two most recent completed phases after any phase filter is applied, but it does not change the audit rules.

Output: structured CLI/JSON result with `passed`, `phases_checked`, and `issues`.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/regression-check.md
</execution_context>

<context>
Scope: $ARGUMENTS (optional)
- If a number (e.g., "3"): scan only that completed phase
- If empty: scan all completed phases
- Local CLI flag `--quick` additionally limits the scan to the two most recent completed phases after scope filtering

@GPD/STATE.md
@GPD/ROADMAP.md
</context>

<process>
Execute the included regression-check workflow end-to-end.
Preserve the workflow gates that mirror the shipped implementation:

1. Validate command context and determine phase scope
2. Discover completed phases from plan + summary artifacts
3. Scan completed summary frontmatter (`SUMMARY.md` and `*-SUMMARY.md`) for conflicting convention definitions
4. Scan `*-VERIFICATION.md` frontmatter for parse failures, invalid statuses, or unresolved gaps
5. Return the structured issue list without inventing a synthetic report file or claiming physics was re-verified
</process>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
