# Implement Phase — RED → GREEN → GATE

## Purpose
Execute each approved task in order, following a strict RED→GREEN→GATE cycle. Propose a
Conventional Commit message after each task. Never commit or push automatically.

## Inputs
- `.specs/NNN-<slug>/tasks.md` (approved)
- `.specs/NNN-<slug>/design.md` (reference during coding)

---

## RED → GREEN → GATE cycle

For each task:

### RED — Write the failing test first
1. Create or open the test file specified in the task block.
2. Write a test that expresses the "Done when" condition.
3. Run the gate command: it **must** fail (exit non-zero). If it passes, the test is wrong — fix it.
4. Do not write any implementation code until RED is confirmed.

```bash
pytest -q  # expect: FAILED or ERROR
```

### GREEN — Minimum implementation
1. Write the minimum code to make the test pass.
2. No gold-plating: no extra abstraction, no unused parameters, no speculative features.
3. Run the gate command: it **must** pass (exit 0).

```bash
pytest -q  # expect: passed
```

### GATE — Quality check
Run the gate level assigned to the task:

```bash
# quick gate
pytest -q

# full gate
pytest && ruff check .

# build gate
pytest && ruff check . && mypy . && black --check .
```

If the gate fails:
- **Lint failure:** run `ruff check . --fix` to auto-fix safe issues; manually fix the rest.
- **Type failure:** fix type annotations — do not add `# type: ignore` unless it is a known
  third-party stub issue. Document it with a comment.
- **Format failure:** run `black .` then rerun the gate.
- **Test failure:** diagnose root cause; do not comment out or delete tests.

Gate must be green before proposing the commit message.

---

## Scope guardrail

During implementation, if you discover that the task requires touching files or behaviors
**not listed in tasks.md**, stop immediately:

> "I found that implementing T<NN> requires changing `<file>` which is not in the task list.
> This is outside the approved scope. Do you want me to:
> (A) Add a new task for this change, or
> (B) Proceed with a minimal workaround that stays in scope?"

Wait for user input before continuing.

---

## Conventional Commit proposal (after GATE passes)

After each task's gate is green, propose the commit message. Format:

```
<type>(<scope>): <imperative summary>

- <bullet: what changed>
- <bullet: why / which requirement>
```

Example:
```
feat(users): add profile completion endpoint

- POST /api/v1/users/me/profile accepts ProfileUpdate schema
- Satisfies CA-03 (profile completion required for onboarding)
```

**Never run `git commit` or `git push`.** The user commits manually when ready.

---

## Parallel tasks ([P] flag)

For tasks marked [P] in tasks.md (no data dependency on the previous task):
- Open both files simultaneously.
- Implement RED for both, then GREEN for both, then run a combined gate.
- Propose a single commit covering both tasks if they form a logical unit.

---

## Progress tracking

After each task completes, update `.specs/NNN-<slug>/tasks.md`:
```markdown
- [x] T01 — <action> ✓ gate: quick
```

Update `STATE.md` (see `state-and-handoff.md`) with an implementation log entry.

---

## Completion signal

When all tasks are checked off and the final build gate is green:
> "All tasks complete. Build gate passed. Feature is ready for validation.
> Proposed final commit: `<message>`
> When you're ready, run: `git add -p && git commit`
> Type 'validate' or 'next' to start the Validate phase."
