# Tasks Phase — Atomic Work Units

## Purpose
Break the approved design into atomic, independently verifiable tasks with explicit
dependencies, parallel flags, and gate assignments.

## Inputs
- `.specs/NNN-<slug>/design.md` (approved) — or `spec.md` directly in quick mode
- `.specs/NNN-<slug>/spec.md` (for CA-NN traceability)

## Output artifact
`.specs/NNN-<slug>/tasks.md`

---

## tasks.md content

Instantiate `assets/templates/TASKS_TEMPLATE.md` (PT-BR) — tasks are listed in the table
`# | Tarefa | Arquivo(s)/área | Depende de | Gate | Verificação (DoD)`. The template lives
only in this skill — instantiate it directly into `.specs/NNN-<slug>/tasks.md`; do not copy
the template file into the repo.

Rules (applied to the table format):
- **One task = one concern** — one file change OR one isolated behavior. Split if a task
  touches more than one concern.
- **Tests co-located with the task:** the test that proves a task goes in that task's
  `Verificação (DoD)` cell — never a separate cleanup task at the end.
- **`Depende de`** lists task numbers, or `—` for none (encouraged — independent tasks are faster).
- **`[P]`** after the task number = no data dependency on the previous task, CAN run in
  parallel with it. Only set if genuinely independent.
- **Dependencies must be acyclic.**
- The **`Verificação (DoD)`** cell states the verifiable condition (observable behavior or
  test name) that proves the task done.
- Suggested ordering: DB (creation script + migration) → models/schemas → services →
  routes/contracts → front → tests → docs.

Mandatory sections (from the template):
- **Critérios de aceite cobertos** — map every CA-NN from spec.md to the task(s) that satisfy
  it. Criterion without a task = planning gap; task without a criterion = possible scope creep.
- **Definition of Done da feature** — the feature-level checklist (tests pass, Gotchas, docs,
  schema dual-artifact rule, status/registry update).

---

## Validation gates (3 levels)

| Gate | Command | Pass condition |
|---|---|---|
| **quick** | `pytest -q` | Exit 0, all tests pass |
| **full** | `pytest && ruff check .` | Exit 0, no lint errors |
| **build** | `pytest && ruff check . && mypy . && black --check .` | Exit 0, types + format clean |

Assignment rules:
- New logic or data transformation → **quick** gate minimum
- New API endpoint or integration point → **full** gate minimum
- Feature-complete milestone (last task of a feature) → **build** gate mandatory
- Pure test additions → **quick** gate

---

## Dependency graph (optional, recommended for >6 tasks)

After the table, draw a compact dependency graph:

```
1 ──► 3 ──► 5 (build gate)
2 ──► 3
4 ──[P]──► 5
```

Legend: `──►` depends on · `──[P]──►` parallel (no wait needed) · *(standalone)* = no deps

---

## Process steps

1. **List tasks** derived from each component in design.md (or directly from spec.md in
   quick mode), filling the table.
2. **Assign deps and [P] flags.** Verify dependencies are acyclic (draw the graph if >6 tasks).
3. **Fill "Critérios de aceite cobertos".** Every CA-NN from spec.md must appear.
4. **Assign gate levels** per rules above; last task gets `build`.
5. **Fill the feature Definition of Done** checklist.
6. **Present tasks.md** and wait for explicit confirmation before advancing to Implement.
7. **On confirmation:** set spec status → **em implementação**.
