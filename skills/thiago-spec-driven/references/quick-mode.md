# Quick Mode — Express Path

## Purpose
Accelerate the spec-driven flow for small, well-understood changes: ≤3 files touched,
one-sentence scope, no ambiguous business rules.

## Trigger conditions (ALL must be true)
- Complexity auto-sized to **Small** (see SKILL.md auto-sizing table)
- User provides a one-sentence scope with no open questions
- Change touches ≤3 files OR is purely additive (new endpoint, new field, new test)

If ANY condition fails, fall back to the full flow starting at `specify.md`.

---

## Quick-mode artifact tree
```
.specs/
  NNN-<slug>/
    spec.md      # condensed PT-BR spec (see template below)
    tasks.md     # flat task table, no dep graph needed
```

Quick features use the **same sequential numbering** as full features — there is no separate
`quick/` namespace. Determine NNN as in `specify.md` (max existing `NNN-*` + 1, zero-padded
to 3 digits). Slug = kebab-case feature name.

---

## Condensed spec template (PT-BR)

A trimmed-down instance of `assets/templates/SPEC_TEMPLATE.md`, same headers:

```markdown
# Spec: <nome da feature>

- **Feature**: `NNN-slug` · **Modo**: quick
- **Status**: rascunho | clarificada | em implementação | concluída
- **Data**: YYYY-MM-DD

## Objetivo

<Exatamente o que muda e por quê — 1–2 frases.>

## Critérios de aceite

- [ ] **CA-01** — QUANDO <evento> ENTÃO <resultado observável>
- [ ] **CA-02** — O sistema DEVE <invariante>.

## Fora de escopo

- <exclusão explícita>

## Arquivos a tocar

- `<path>` — <o que muda>

## Gate de reconciliação

- [ ] Confirmado: nenhum comportamento documentado é contrariado por esta mudança.
```

Reconciliation gate in quick mode = the one-line confirmation above instead of the full
table. If the change DOES contradict documented behavior, escalate to the full flow.

---

## Quick task list (tasks.md)

Same table format as `assets/templates/TASKS_TEMPLATE.md`:

```markdown
# Tarefas: NNN-<slug>

| # | Tarefa | Arquivo(s)/área | Depende de | Gate | Verificação (DoD) |
|---|--------|-----------------|-----------|------|-------------------|
| 1 | <ação> | `<path>` | — | quick | <teste/critério> |
| 2 | <ação> | `<path>` | 1 | build | <teste/critério> |
```

No dependency graph. No [P] parallel flags needed for ≤3 tasks. Last task gate = `build`.

---

## Quick-mode process

1. Confirm complexity = Small and all trigger conditions are met.
2. Draft condensed spec (PT-BR). Present to user — get explicit "OK" before proceeding.
3. Derive tasks (usually 1–4). Assign gate level: prefer `quick` for logic, `full` for tests,
   `build` for the last task.
4. Execute RED→GREEN→GATE per task (see `implement.md`).
5. Run final gate: `pytest && ruff check . && mypy . && black --check .`
6. Set spec status → `concluída` (the `.specs/NNN-<slug>/` folder + the spec Status line are
   the registry — no separate file to update).
7. Propose Conventional Commit message. User commits manually.

---

## Escalation
If during execution the change grows beyond the trigger conditions (e.g., a "simple" field
addition requires a migration + API change + permission update), **stop and escalate**:

> "This change has grown beyond quick-mode scope. I recommend switching to the full flow.
> Do you want me to expand the spec in `.specs/NNN-<slug>/` to the full template?"

Promote the folder **in place**: keep `.specs/NNN-<slug>/` (same number), expand spec.md to
the full `assets/templates/SPEC_TEMPLATE.md` structure, and add design.md if the size now
requires it. Wait for user confirmation before continuing.
