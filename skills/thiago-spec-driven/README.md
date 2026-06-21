# thiago-spec-driven

Spec-Driven Development workflow for Python projects.

## What it does

Guides you through **Specify → Design → Tasks → Execute** with traceable PT-BR artifacts
under flat `.specs/NNN-slug/` feature folders in your project (Thiago repo standard).
Governance lives in the project's source-of-truth docs; `.specs/` holds only the specs.
Auto-sizes process depth based on request complexity and enforces quality gates using
`pytest`, `ruff`, `mypy`, and `black`.

A core invariant is the **reconciliation gate** (docs = source of truth): every point where
a spec touches documented behavior gets a verdict — **alinhado** | **atualiza doc** |
**rejeitado** — and no unreconciled contradiction advances to Design.

## Layout

`.specs/` contains **only** feature folders — one flat, sequentially numbered folder per
feature. No root files, no templates, no constitution inside `.specs/`:

```
.specs/
  NNN-<slug>/
    spec.md                  # always
    design.md                # Large/Complex (optional in Medium)
    tasks.md                 # always
    context.md / STATE.md / HANDOFF.md   # optional
```

Quick mode uses the **same** `NNN-<slug>` numbering sequence — just fewer files
(condensed spec.md + tasks.md, no design.md).

Governance (reconciliation gate, flow, project bindings) lives in the project's
source-of-truth docs, not in `.specs/`. Templates live in this skill's
`assets/templates/` and are instantiated directly into each feature folder — never copied
into the repo. The feature registry is the listing of `.specs/NNN-*` folders plus each
spec's Status line; there is no separate registry file.

## Bootstrap

On first use in a repo, the skill: (1) locates the project's source-of-truth docs (asks the
user; default `docs/` if present, else the README) and records that location; (2) ensures an
**SDD Governance** section exists there — if absent, instantiates
`GOVERNANCE_TEMPLATE.md` into the project docs (a section in `docs/index.md`, a new
`docs/sdd-governance.md`, or the README), filling project name, docs location,
schema/migrations paths, and invariant-location pointers (pointing to existing project docs
rather than duplicating where they already cover it); (3) ensures a root `CLAUDE.md` exists,
instantiating it from the plugin's `templates/CLAUDE.md` if absent (never overwriting an
existing one — reconcile instead); and (4) creates an empty `.specs/` (feature folders are
added per-feature). Spec/design/tasks templates are **not** copied into the repo.

## Phases

| Phase | Output | Gate |
|---|---|---|
| **Specify** | `.specs/NNN-<slug>/spec.md` | reconciliation gate closed |
| **Design** | `.specs/NNN-<slug>/design.md` | — |
| **Tasks** | `.specs/NNN-<slug>/tasks.md` | — |
| **Implement** | Working code + tests | `quick` / `full` / `build` |
| **Validate** | Validation report appended to tasks.md | `build` |

Spec status lifecycle: `rascunho → clarificada → planejada → em implementação → concluída`.

## Gate levels

| Level | Command |
|---|---|
| `quick` | `pytest -q` |
| `full` | `pytest && ruff check .` |
| `build` | `pytest && ruff check . && mypy . && black --check .` |

## Stack

Optimized for **FastAPI / Pydantic** projects. Package manager neutral (pip, uv, poetry).

## Usage

```
/thiago-spec-driven add user profile completion endpoint
```

Or just describe the feature — the skill classifies complexity and picks the right phase automatically.

## Install

From the skills repo root:
```bash
ln -sfn "$PWD"/skills/*/ ~/.claude/skills/
```

## Templates (PT-BR)

Under `assets/templates/` — generated artifacts are PT-BR; skill instructions stay in English.
Templates live **only in this skill** and are instantiated directly into each feature folder
(or, for governance, into the project docs) — they are never copied into the repo:

| File | Purpose |
|---|---|
| `SPEC_TEMPLATE.md` | → `.specs/NNN-slug/spec.md` — o quê/porquê, CA-NN, gate de reconciliação |
| `DESIGN_TEMPLATE.md` | → `.specs/NNN-slug/design.md` — o como, reuso, banco, contratos |
| `TASKS_TEMPLATE.md` | → `.specs/NNN-slug/tasks.md` — tabela de tarefas, gates, DoD |
| `GOVERNANCE_TEMPLATE.md` | → SDD Governance section in the project docs — princípios + gate + bindings |

## Reference files

| File | Purpose |
|---|---|
| `references/specify.md` | CA-NN criteria, priorities, reconciliation gate, numbering |
| `references/discuss.md` | Gray-area discussion sub-flow ([NEEDS CLARIFICATION]) |
| `references/quick-mode.md` | Express path for small changes (same NNN-slug folder) |
| `references/design.md` | Architecture patterns, FastAPI/Pydantic examples |
| `references/python-stack.md` | Gate commands, tool config, conventions |
| `references/tasks.md` | Task table rules, gates, CA coverage |
| `references/implement.md` | RED→GREEN→GATE cycle, scope guardrail |
| `references/validate.md` | 9 checkpoints + UAT severity map |
| `references/coding-principles.md` | Python quality bar |
| `references/state-and-handoff.md` | STATE.md logs, pause/resume, HANDOFF.md |
