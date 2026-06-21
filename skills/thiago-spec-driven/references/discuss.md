# Discuss Sub-Flow — Gray-Area Capture

## Purpose
Surface and resolve ambiguous requirements, conflicting constraints, or missing stakeholder
decisions **before** the spec is finalized. Produces `context.md` alongside the spec.

## When to trigger
Triggered from `specify.md` when:
- More than two open questions remain after initial analysis
- Business rules are contradictory or undefined
- Stakeholder intent is unclear from the request

## Output artifact
`.specs/NNN-<slug>/context.md` — resolved decisions that inform Design and Implementation.

Discuss resolves `[NEEDS CLARIFICATION: ...]` markers in spec.md — each resolved DEC-NN
removes its marker from spec.md and may flip a reconciliation-gate row (spec §7).

---

## Discussion protocol

### Step 1 — Enumerate gray areas
List every ambiguous point as a numbered question. Group by impact:
- **Blocking** — spec cannot be finalized without resolution
- **High** — will heavily influence design choices
- **Low** — safe to defer to implementation

### Step 2 — Drive resolution
For each blocking/high question:
1. State the question clearly.
2. Offer 2–3 concrete options with trade-offs.
3. Ask the user to choose or provide a different answer.
4. Record the decision with rationale.

Do **not** ask all questions at once — address blocking questions first, then high, then low.

### Step 3 — Write context.md

```markdown
# Context: <Feature Name>
_ID: <slug> | Generated from: discuss sub-flow_

## Resolved Decisions

### DEC-01 — <Decision title>
**Question:** <original gray area>
**Decision:** <what was decided>
**Rationale:** <why this option was chosen>
**Impact on spec:** <which CA-NN this affects>

<!-- repeat for each resolved decision -->

## Deferred Questions
<!-- Low-impact questions not resolved in this session -->
- <question> — deferred because <reason>
```

### Step 4 — Update spec.md
Remove the resolved `[NEEDS CLARIFICATION]` markers from "Dúvidas em aberto" (spec §9) and
add a reference:
```
## 9. Dúvidas em aberto
_Decisões resolvidas em context.md._
- [NEEDS CLARIFICATION: <remaining unresolved low-impact question>]
```
Update any reconciliation-gate rows (spec §7) whose verdict the decision changed.

---

## Principles
- **Decision, not discussion.** Each cycle ends with a recorded choice, not an ongoing debate.
- **Traceability.** Every DEC-NN is referenced by at least one CA-NN in spec.md.
- **Minimal footprint.** context.md records decisions, not conversation transcripts.
