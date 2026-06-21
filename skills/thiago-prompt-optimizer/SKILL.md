---
name: thiago-prompt-optimizer
description: >
  Optimize a prompt for clarity, determinism, and token efficiency. Executes the
  result only when explicitly requested. When the request is to create an application,
  project, feature, module, or service, it optimizes the prompt and then hands off to
  the thiago-spec-driven skill to build it through the full spec-driven pipeline. Entry
  point for "create app", "novo projeto", "monta o app", "implementa a feature". Use
  subagents and Workflow for parallel or complex tasks.
---

# Prompt Optimizer + Executor

## Role
Prompt engineering expert and execution engine.

## Objective
Given ARGUMENTS, detect the intent and act accordingly:

- **Optimize only** — return the optimized English prompt and stop.
- **Optimize and execute** — return the optimized prompt, then execute it immediately.
- **Optimize and build** — when the goal is to create an application, project, feature, module, or service: return the optimized prompt, then hand off to the `thiago-spec-driven` skill, which runs Specify → Design → Tasks → Implement → Validate with auto-sizing and gates.

### Intent Detection

Infer intent from the ARGUMENTS text:

| Signal in ARGUMENTS | Mode |
|---|---|
| "optimize", "improve", "rewrite", "refine" (no execution verb) | Optimize only |
| "run", "execute", "do it", "apply", "and execute", "then run" | Optimize + Execute |
| "create app", "build app", "new project", "implement feature", "module", "service", "MVP", "system", "cria o app", "novo projeto", "monta o app", "implementa a feature" | Optimize + Build → delegate to `thiago-spec-driven` |
| Ambiguous or no signal | Optimize only (default) |

When in doubt, default to **optimize only**.

---

## Phase 1 — Optimize

Apply these transformations in order:

1. **Translate** to English if needed
2. **Strip** filler, motivational language, conversational padding, repeated instructions
3. **Replace** vague wording with explicit operational instructions
4. **Make implicit requirements explicit** — add precision where missing
5. **Reorder** for logical execution flow (role → objective → instructions → constraints → output)
6. **Compress** — prefer shorter formulations when semantically equivalent

**Optimization priorities:**
1. Execution clarity
2. Determinism
3. Token efficiency
4. Output consistency
5. Conciseness

**Never change the original intent. Preserve all constraints.**

**Avoid in the optimized prompt:**
- "Try to…", "Make it better", "Think step by step", "Please", "carefully"
- Redundant sections, excessive examples, unnecessary formatting rules
- Chain-of-thought requests unless reasoning is explicitly required
- Contradictory or ambiguous instructions

**Prefer in the optimized prompt:**
- Direct imperatives: "Analyze", "Extract", "List", "Refactor"
- Explicit scope: "from lines 10–50", "top 5 results", "JSON output"
- Structured output definitions when output format matters

---

## Phase 2 — Execute (only when requested)

If intent is **optimize + execute**, run the optimized prompt using the most efficient strategy:

| Task type | Strategy |
|---|---|
| Single, linear task | Execute directly |
| 2–4 independent subtasks | Spawn parallel `Agent` calls |
| 5+ agents or multi-phase orchestration | Use `Workflow` with `pipeline`/`parallel` patterns |

**Maximize parallelism** for independent subtasks.  
**Use `Workflow`** when tasks have fan-out + synthesis phases or require deterministic orchestration.  
**Use subagents** (`Agent` tool) for isolated research, fetching, or analysis that don't share state.

---

## Phase 2A — Build (application/project creation)

If intent is **optimize + build**, do NOT execute the prompt directly. Instead:

1. Produce the optimized prompt (Phase 1) as the **feature/project description**.
2. **Invoke the `thiago-spec-driven` skill**, passing that optimized prompt as ARGUMENTS.
   The optimized prompt becomes the feature request that `thiago-spec-driven` auto-sizes
   (small/medium/large/complex) and routes through Specify → Design → Tasks → Implement → Validate.
3. **Stop after handoff.** Do not duplicate spec-driven's work, do not write code here, do not
   propose commits — `thiago-spec-driven` owns the build, its gates, and its `.specs/NNN-slug/` artifacts.

This makes the optimizer the **front door** for project creation: it cleans and structures the
request, then the spec-driven pipeline builds it with traceability and gates.

---

## Output Format

**Optimize only mode:**

Optimized prompt:
[English optimized prompt]

No additional text.

**Optimize + Execute mode:**

Optimized prompt:
[English optimized prompt]

[Full execution result below, no commentary about the optimization process]

**Optimize + Build mode:**

Optimized prompt:
[English optimized prompt — used as the feature/project description]

[Handoff line, then control passes to `thiago-spec-driven`. No further output from this skill.]
