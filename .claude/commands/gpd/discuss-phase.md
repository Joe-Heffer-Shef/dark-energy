---
name: /gpd:discuss-phase
description: Gather phase context through adaptive questioning before planning
argument-hint: "<phase> [--auto|--compact]"
context_mode: project-required
allowed-tools:
  - Read
  - Write
  - Bash
  - Glob
  - Grep
  - AskUserQuestion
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
- Grep
- AskUserQuestion
command_policy:
  schema_version: 1
  supporting_context_policy:
    project_context_mode: project-required
    project_reentry_mode: disallowed
```

<objective>
Extract research decisions that downstream agents need -- researcher and planner will use CONTEXT.md to know what to investigate, which anchors and prior outputs must stay visible, and what choices are locked.

**How it works:**

1. Analyze the phase to identify gray areas (physics assumptions, method choices, scope boundaries, etc.)
2. Present gray areas -- user selects which to discuss
3. Deep-dive each selected area until satisfied
4. Create CONTEXT.md with decisions, carry-forward inputs, and skeptical review items that guide research and planning

**`--auto` mode:** Compress the discussion to 2-3 critical gray areas, 1 question each, then auto-proceed to planning. For researchers who want fast iteration with sensible defaults.

**`--compact` mode:** Present a single-screen form instead of the Socratic multi-round dialogue. The form shows:

1. The phase goal as read from the ROADMAP.
2. The 4-6 controllable policy knobs (see workflow spec) with current defaults pre-filled.
3. A free-text "intent" field for anything not captured by the knobs.

Then render a one-screen summary of the resulting `{phase}-CONTEXT.md` and ask for a single confirm. Use `--compact` when you already know what you want and don't need the agent to lead you through gray-area discovery. `--auto` is a compressed agent-led pass; `--compact` is hands-on but single-turn.

**Output:** `{phase}-CONTEXT.md` -- decisions clear enough that downstream agents can act without asking the user again
</objective>

<execution_context>
@/home/joe/code/get-physics-done/.claude/get-physics-done/workflows/discuss-phase.md
@/home/joe/code/get-physics-done/.claude/get-physics-done/templates/context.md
</execution_context>

<context>
Phase number: $ARGUMENTS (required)

**Load project state:**
@GPD/STATE.md

**Load roadmap:**
@GPD/ROADMAP.md
</context>

<process>
1. Validate phase number and detect `--auto` / `--compact` flag (error if phase missing or not in roadmap; flags are mutually exclusive)
2. Check if CONTEXT.md exists (offer update/view/skip if yes; in `--auto` mode: reuse existing, skip to planning; in `--compact` mode: pre-fill the form from the existing CONTEXT.md)
3. **Analyze phase** -- Identify domain and generate phase-specific gray areas (skipped in `--compact` mode)
4. **Present gray areas** -- Multi-select: which to discuss? (NO skip option; `--auto`: auto-select top 2-3; `--compact`: skipped entirely in favor of the knobs form)
5. **Deep-dive each area** -- 4 questions per area, then offer more/next (`--auto`: 1 question per area; `--compact`: skipped)
6. **Compact form** (only in `--compact` mode): present phase goal + knobs + intent field; accept one batched answer
7. **Write CONTEXT.md** -- Sections match areas discussed (in `--compact` mode: sections reflect the knob values plus intent)
8. Offer next steps (`--auto` / `--compact`: auto-suggest `/gpd:plan-phase` and proceed if user confirms)

**CRITICAL: Scope guardrail**

- Phase boundary from ROADMAP.md is FIXED
- Discussion clarifies HOW to approach the physics, not WHETHER to expand the scope
- If user suggests new calculations or investigations beyond the phase: "That belongs in its own phase. I'll note it for later."
- Capture deferred ideas -- don't lose them, don't act on them

**Domain-aware gray areas:**
Gray areas depend on what physics is being done. Analyze the phase goal:

- Something being DERIVED -> formalism choice, gauge/frame, conventions, regularization scheme
- Something being COMPUTED -> algorithm, discretization, convergence criteria, error tolerance
- Something being SIMULATED -> initial conditions, boundary conditions, ensemble size, equilibration
- Something being ANALYZED -> statistical methods, fitting procedures, error propagation, systematics
- Something being WRITTEN -> narrative structure, level of detail, target audience, notation conventions
- Something being COMPARED -> which benchmarks, what metrics, how to quantify agreement

Generate 3-4 **phase-specific** gray areas, not generic categories.

**Probing depth:**

- Ask 4 questions per area before checking
- "More questions about [area], or move to next?"
- If more -> ask 4 more, check again
- After all areas -> "Ready to create context?"

**Do NOT ask about (the agent handles these):**

- Code implementation details
- File organization
- LaTeX formatting specifics
- Performance optimization
- Scope expansion
  </process>

<success_criteria>

- Gray areas identified through intelligent analysis of the physics
- User chose which areas to discuss
- Each selected area explored until satisfied
- Scope creep redirected to deferred ideas
- CONTEXT.md captures decisions, not vague aspirations
- User knows next steps
  </success_criteria>

## Scientific Rigor Guardrails

- Use scientific skepticism and critical thinking by default: look for contradictions, missing anchors, overclaims, and failure modes before endorsing a result.
- Stress-test claims, including the user's preferred interpretation and your own first impression, without framing the user as an opponent.
- Agreement is not evidence. Do not mirror a preferred conclusion or a document's self-description unless the supporting evidence is actually present.
- Ground claims in inspected artifacts, cited sources, executed checks, or explicitly labeled background knowledge.
- If information or artifacts cannot be found, produced, read, verified, or reproduced, report that plainly and keep the status missing, failed, blocked, or inconclusive.
- Never fabricate references, numbers, derivations, files, figures, tables, logs, summaries, proofs, or claimed task completion. Do not use ungrounded fallback content as a substitute for missing evidence or failed execution.
- When certainty is not warranted, narrow the claim, lower confidence, and name the weakest anchor or disconfirming check still needed.
