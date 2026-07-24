---
name: /gpd:graph
description: Visualize dependency graph across phases and identify gaps
context_mode: project-required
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
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: project-required
    project_reentry_mode: disallowed
```

<objective>
Build and visualize the dependency graph across all research phases. Shows how results flow between phases (provides/requires/affects) and identifies gaps where a phase requires something no other phase provides.

Use this for:

- Understanding how phases connect before planning
- Identifying missing dependencies or orphaned results
- Checking that the research roadmap is internally consistent
- Visualizing the critical path through the research
  </objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/graph.md
</execution_context>

<context>
@GPD/ROADMAP.md
</context>

<process>
Execute the included graph workflow end-to-end.

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.

## Step 1: Read All SUMMARY.md Frontmatter

Scan all phase directories for SUMMARY.md files. Extract `provides`, `requires`, and `affects` from frontmatter.

## Step 2: Build Dependency Graph

Construct a directed graph: edges from providers to consumers.

## Step 3: Generate Graph Visualization

Build the graph directly from `ROADMAP.md` plus SUMMARY frontmatter, then present it in the format that best fits the user's request:

- ASCII for quick terminal inspection
- Mermaid for markdown embedding
- DOT if the user explicitly wants Graphviz-compatible output
- JSON only if a downstream tool or workflow needs structured graph data

## Step 4: Validate Dependencies

Run cycle detection and gap analysis from the graph you assembled manually.

Report: cycles found, unsatisfied requirements, missing plan dependencies, wave ordering gaps.

## Step 5: Present Results

Display the graph, gap analysis, and critical path. Highlight any cycles or unsatisfied requirements.

## Step 6: Optionally Write

Offer to write the graph and analysis to `GPD/DEPENDENCY-GRAPH.md`.
</process>

<success_criteria>

- [ ] All SUMMARY.md frontmatter parsed for provides/requires/affects
- [ ] Dependency graph constructed with cycle detection
- [ ] Graph visualization generated (ASCII, Mermaid, or DOT)
- [ ] Dependency validation run (cycles, gaps, unsatisfied requirements)
- [ ] Results presented clearly with any issues highlighted
- [ ] Optional write to GPD/DEPENDENCY-GRAPH.md offered
      </success_criteria>
