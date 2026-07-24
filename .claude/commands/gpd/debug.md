---
name: /gpd:debug
description: Systematic debugging of physics calculations with persistent state across context resets
argument-hint: "[issue description]"
context_mode: project-required
allowed-tools:
  - Read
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
Route a physics debugging request into the workflow-owned debugging orchestrator.

This wrapper owns the public command surface and request text. The workflow owns workspace bootstrap, active-session handling, symptom gathering, `gpd-debugger` delegation, typed child-return routing, checkpoint continuation, and next-step presentation.
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/debug.md
</execution_context>

<context>
User's issue: $ARGUMENTS

Debug session artifact: `GPD/debug/{slug}.md`

</context>

<process>
Follow the included debug workflow end-to-end.

Keep these command-surface invariants visible while delegating mechanics to the workflow:

- The workflow resolves `DEBUGGER_MODEL=$(gpd resolve-model gpd-debugger)` and spawns `subagent_type="gpd-debugger"`.
- Debugger prompts start by asking the child to read `./.claude/agents/gpd-debugger.md` for its role and instructions.
- New and continued runs are diagnosis-first with `goal: find_root_cause_only`.
- Continuations are file-backed: the child reads `GPD/debug/{slug}.md` before continuing instead of relying on an inline `@...` attachment.
- The workflow routes only on the typed `gpd_return.status` envelope and verifies the debug session artifact before treating a root cause as confirmed.

</process>

<success_criteria>

- [ ] Debug workflow executed as the authority for mechanics
- [ ] `gpd-debugger` delegation remains diagnosis-first and file-backed
- [ ] Typed child-return status, checkpoint continuation, and artifact verification follow the workflow contract
      </success_criteria>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
