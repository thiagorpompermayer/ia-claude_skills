# State and Handoff — Session Continuity

## Purpose
Maintain a persistent state log so that any session can be paused and resumed without
losing context. Produce a handoff document when handing off between agents or sessions.

---

## STATE.md — per-feature state log

Location: `.specs/NNN-<slug>/STATE.md` — single location for all feature sizes, including
quick mode. There is no session-level state file outside the feature folder.

The "Current phase" field must agree with the spec Status lifecycle
(`rascunho → clarificada → planejada → em implementação → concluída`).

### Log entry format

Every significant action gets a log entry. Use these prefixes:

| Prefix | Meaning |
|---|---|
| `AD-` | Architecture Decision |
| `B-` | Blocker encountered |
| `L-` | Learning (discovery that changes the approach) |

```markdown
# State: <Feature Name>
_Last updated: YYYY-MM-DD HH:MM_

## Current phase
Implement — working on T03

## Log

### AD-01 — Used existing UserRepository instead of raw DB queries
_Phase: Design | Date: YYYY-MM-DD_
Decision: Reuse UserRepository.get_by_id() (found in src/repositories/user.py) rather than
writing raw SQLAlchemy. Saves ~20 lines and keeps data access patterns consistent.
Impact: T01 reuses UserRepository; T02 extends it with get_by_email().

### B-01 — mypy fails on third-party stub missing for httpx
_Phase: Implement (T02) | Date: YYYY-MM-DD_
Blocker: `httpx` has no bundled stubs; mypy strict fails at import.
Resolution: Added `types-httpx` to dev dependencies. Gate now passes.

### L-01 — Pydantic v2 model_validator replaces root_validator
_Phase: Implement (T03) | Date: YYYY-MM-DD_
Learning: The project uses Pydantic v2. `@root_validator` is removed; use
`@model_validator(mode="before")`. Updated design.md accordingly.
```

---

## Session pause protocol

When a session must pause mid-feature:

1. Write the last STATE.md log entry describing exactly where you stopped.
2. Mark the current task as in-progress in tasks.md:
   ```markdown
   - [ ] T03 — ⏸ IN PROGRESS — RED done, GREEN in progress
   ```
3. Note any open blockers (B- entries) that need resolution before resuming.

---

## Session resume protocol

When resuming a paused session:

1. Read `.specs/NNN-<slug>/STATE.md` — find "Current phase" and last log entry.
2. Read `.specs/NNN-<slug>/tasks.md` — find the ⏸ IN PROGRESS task.
3. Read `.specs/NNN-<slug>/spec.md` and `design.md` for context (≤40k token target).
4. Announce the resume point to the user:
   > "Resuming <feature>. Last checkpoint: T03 RED done. Continuing with GREEN phase."
5. Continue from where you left off — do not restart from T01.

---

## HANDOFF.md — inter-agent / inter-session handoff

Create `.specs/NNN-<slug>/HANDOFF.md` when explicitly handing off to another agent
or a different user. This is optional for solo sessions.

```markdown
# Handoff: <Feature Name>
_Date: YYYY-MM-DD | From: <session/agent> | To: <next session/agent>_

## Status summary
- Phase: Implement
- Tasks completed: T01, T02
- Tasks remaining: T03 (in progress — RED done), T04, T05
- Build gate: NOT yet run (blocked on T03)

## What the next session must do first
1. Open `src/services/user_service.py` — T03 GREEN is half-written, needs the `update_profile()` method body.
2. Run `pytest -q` to confirm current state.
3. Resume from implement.md RED→GREEN→GATE cycle for T03.

## Known blockers
- B-01 (see STATE.md): types-httpx must be installed (`pip install types-httpx`)

## Do NOT do
- Do not restart from T01 — T01 and T02 are complete and committed.
- Do not change the schema in `schemas/user.py` — it was finalized in Design and confirmed by user.
```

---

## Context loading strategy (≤40k token target)

When resuming, load files in this order and stop when you have enough context:

| Priority | File | Size estimate |
|---|---|---|
| 1 | STATE.md | ~2k |
| 2 | tasks.md (current task block only) | ~1k |
| 3 | spec.md | ~3–5k |
| 4 | design.md | ~3–8k |
| 5 | Relevant source files (task scope only) | ~5–15k |

Do not load all reference files at session start — load `references/<file>.md` on demand
when the phase requires it.
