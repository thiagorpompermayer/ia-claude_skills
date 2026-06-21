# Specify Phase — What to Build

## Purpose
Transform a user request into a structured, traceable specification with acceptance criteria,
priority classification, explicit out-of-scope boundaries, and a closed reconciliation gate.

## Inputs
- User feature request (from SKILL.md phase routing)
- The project's **SDD Governance** section (location recorded at bootstrap — e.g. `docs/index.md`)
  for principles, invariant pointers, and the reconciliation gate — read before starting
- The listing of `.specs/NNN-*` folders (feature registry — check for duplicates and find the
  next number)
- Any linked PRD, issue, or conversation context the user provides

## Output artifacts
- `.specs/NNN-<slug>/spec.md` — single convention for all sizes; quick mode uses the
  condensed variant described in `quick-mode.md`
- Optionally triggers `discuss.md` for gray-area capture → `.specs/NNN-<slug>/context.md`

### Feature numbering
Determine `NNN` by listing existing `NNN-*` folders in `.specs/` (e.g. `ls -d .specs/[0-9]*`),
taking max + 1, zero-padded to 3 digits (`001`, `002`, …). The sequence is shared by all
feature sizes, including quick mode. Slug = kebab-case feature name.

---

## spec.md content

Instantiate `assets/templates/SPEC_TEMPLATE.md` (PT-BR) — the generated spec.md is written
in PT-BR following that template's sections (Objetivo, Histórias de usuário, Cenários de
aceite, Critérios de aceite, Escopo, Impacto, Gate de reconciliação, Regras de negócio,
Dúvidas em aberto, Métricas). The template lives only in this skill — instantiate it
directly into `.specs/NNN-<slug>/spec.md`; do not copy the template file into the repo.

Mapping notes:
- Acceptance criteria carry **CA-NN** IDs (`CA-01`, `CA-02`, …) — these are the traceability
  unit, tracked through design.md, tasks.md and tests. An optional category prefix
  (functional, API, data, security, …) may be noted in parentheses after the ID if useful.
- Annotate priority per criterion: `(P1)`, `(P2)`, `(P3)`.
- Acceptance scenarios (§3) use Given/When/Then (Dado/Quando/Então) and must include
  error/limit cases.

---

## Acceptance-criteria language

Each CA-NN must be objective and verifiable. Use one of these forms — never mix in the same clause:

- **WHEN / THEN** (event-driven): `WHEN <event or condition> THEN <observable outcome>`
- **SHALL** (invariant): `The system SHALL <invariant>.`
- **GIVEN / WHEN / THEN** (state-dependent): `GIVEN <state> WHEN <trigger> THEN <outcome>`

Rules:
- One criterion per CA-NN.
- No implementation detail in the criterion (say WHAT, not HOW).
- Every criterion must be verifiable by an automated test or a concrete manual step.

---

## Priority classification

| Label | Meaning | Default gate level |
|---|---|---|
| **P1 — Must Have** | Feature is broken/incomplete without this | `build` |
| **P2 — Should Have** | High value, acceptable to defer one cycle | `full` |
| **P3 — Nice to Have** | Opportunistic; drop if scope grows | `quick` |

Assign priority during specification. Document rationale for P2/P3 in a parenthetical.

---

## Process steps

1. **Read the project's SDD Governance section** (location from bootstrap) to understand
   project invariants and the reconciliation gate, and **list `.specs/NNN-*`** to find
   existing features and the next feature number.
2. **Extract requirements** from the user's request. One CA = one verifiable behavior.
3. **Assign CA-NN IDs and priorities.** Ask the user to confirm P1/P2/P3 if ambiguous.
4. **Write acceptance criteria** in WHEN/THEN/SHALL language; write Given/When/Then scenarios
   including error/limit cases.
5. **Map impact** (§6): services/modules, data/tables, domain rules, documented Gotchas.
6. **Fill the reconciliation gate table (spec §7).** For each point where the spec touches
   documented behavior, record the doc/source and a verdict: **alinhado** | **atualiza doc**
   | **rejeitado**. Design is **BLOCKED** until every row is `alinhado` or `atualiza doc`
   ("atualiza doc" puts the doc update inside the feature scope; "rejeitado" requires
   adjusting or abandoning the spec).
7. **List out-of-scope items** explicitly — at least two, even for small features.
8. **Surface open questions** as `[NEEDS CLARIFICATION: ...]` markers in §9. Trigger
   `discuss.md` if there are more than two gray areas.
9. **Set Status.** First draft → `rascunho`. Move to `clarificada` only when §9 (Dúvidas em
   aberto) is empty and the reconciliation gate (§7) is closed.
10. **Present the spec** to the user and wait for explicit confirmation before advancing to Design.

## Gray-area trigger
If the user's request contains ambiguous business rules, conflicting constraints, or missing
stakeholder decisions → load `references/discuss.md` and run the discussion sub-flow before
finalizing the spec. Every gray area is marked `[NEEDS CLARIFICATION: ...]` in spec.md until
resolved.
