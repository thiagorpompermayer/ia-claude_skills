# Validate Phase — 9 Checkpoints + UAT

## Purpose
Verify that the implemented feature satisfies every requirement in spec.md, passes all
quality gates, and is ready for the user to accept.

## Inputs
- `.specs/NNN-<slug>/spec.md`
- `.specs/NNN-<slug>/tasks.md` (all tasks checked off)
- Codebase (read relevant files to verify each checkpoint)

---

## 9 Validation checkpoints

Run these in order. Record pass/fail for each in the validation report.

### CP-01 — Acceptance-criteria coverage
Verify every `CA-NN` in spec.md is implemented.
```bash
grep -n "CA-[0-9]" .specs/NNN-<slug>/spec.md
```
For each CA-NN: locate the corresponding code and confirm behavior matches the criterion.

### CP-02 — Test coverage
```bash
pytest --tb=short -q
```
All tests pass. Every P1 criterion has at least one automated test.

### CP-03 — Lint clean
```bash
ruff check .
```
Zero errors. Zero warnings (unless pre-existing — document if so).

### CP-04 — Type clean
```bash
mypy .
```
Zero errors on new/modified files.

### CP-05 — Format clean
```bash
black --check .
```
Exit 0. All new/modified files formatted.

### CP-06 — No scope creep
Compare the set of modified files against the "Arquivos a tocar" list in spec.md (quick mode)
or the task table in tasks.md. Any unplanned file change must be explained.

### CP-07 — Out-of-scope boundaries respected
Re-read the "Fora de escopo" section of spec.md. Confirm none of those items were accidentally
implemented (check git diff for unexpected additions).

### CP-08 — No broken existing tests
```bash
pytest --tb=short
```
Confirm test count did not drop and no previously-passing test now fails.

### CP-09 — Documentation & migration DoD
- Docs of every affected service updated, including their Gotchas section (per the
  reconciliation gate "atualiza doc" rows and design §10).
- If the schema changed: the declarative creation script is updated AND the idempotent
  incremental migration was verified in an ephemeral DB (e.g. Postgres in Docker) — both in
  the same PR.

---

## UAT — User Acceptance Testing

After all 9 checkpoints pass, prompt the user:

> "All 9 checkpoints passed. Please perform acceptance testing:
>
> For each P1 criterion below, test the behavior manually or confirm the automated test covers it:
> - **CA-01:** WHEN <event> THEN <outcome>
> - **CA-02:** <criterion>
>
> Mark each as: ✓ Accepted · ✗ Failed · ~ Partial"

Wait for user response. Map results to severity:

| UAT result | Severity | Action |
|---|---|---|
| ✗ Failed on P1 | **Critical** | Create fix tasks immediately, re-run from Implement |
| ✗ Failed on P2 | **High** | Create fix task; user decides to block or defer |
| ~ Partial on P1 | **Medium** | Create a targeted fix task; re-run affected checkpoint |
| ~ Partial on P2/P3 | **Low** | Record the deferred item where the project tracks deferred work (docs/roadmap); proceed |
| ✓ All accepted | — | Proceed to completion |

---

## Fix-plan protocol

When UAT reveals a failure:
1. Write a minimal fix spec (one paragraph: what failed, root cause hypothesis, fix approach).
2. Add fix tasks to tasks.md under a "Fix: UAT-<NN>" section.
3. Return to Implement phase for those tasks only.
4. Re-run all 9 checkpoints after fixes.

---

## Completion

After UAT acceptance:
1. Set spec status → **concluída**. The feature is recorded by its `.specs/NNN-<slug>/`
   folder plus the spec's Status line — there is no separate registry file to update.
2. Record any deferred items where the project tracks deferred work (its docs/roadmap).

---

## Validation report (append to tasks.md)

```markdown
## Validation report
_Date: YYYY-MM-DD_

| Checkpoint | Result | Notes |
|---|---|---|
| CP-01 CA coverage | ✓ Pass | All 5 criteria covered |
| CP-02 Tests | ✓ Pass | 12 tests, 0 failures |
| CP-03 Lint | ✓ Pass | — |
| CP-04 Types | ✓ Pass | — |
| CP-05 Format | ✓ Pass | — |
| CP-06 Scope | ✓ Pass | 3 files as planned |
| CP-07 Out-of-scope | ✓ Pass | — |
| CP-08 Regression | ✓ Pass | 47 → 59 tests, 0 failures |
| CP-09 Docs & migration | ✓ Pass | docs/serviço-x.md updated; no schema change |

## UAT
| Criterion | Result |
|---|---|
| CA-01 | ✓ Accepted |
| CA-02 | ✓ Accepted |

**Status: ACCEPTED — spec marked concluída**
```
