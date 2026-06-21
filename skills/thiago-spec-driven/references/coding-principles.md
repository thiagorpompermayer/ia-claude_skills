# Coding Principles — Python Quality Bar

## Core philosophy

These principles apply to ALL code written during the Implement phase. They are not
negotiable — the skill enforces them via gate levels and scope guardrails.

---

## 1. Simplicity over cleverness

Write the simplest code that makes the test pass. Optimize only when there is a
measured performance problem.

```python
# Wrong: premature abstraction
class GenericHandlerFactory(Protocol[T_contra]):
    def create(self, type_: type[T_contra]) -> Handler[T_contra]: ...

# Right: just the function you need
def get_user(user_id: int, db: Session) -> User:
    return db.query(User).filter(User.id == user_id).first()
```

---

## 2. Surgical changes only

Change only what the task requires. Never refactor surrounding code as part of an
implementation task — if cleanup is needed, add it as a separate task in tasks.md.

Signs you are violating this:
- Renaming variables that aren't in the task scope
- Moving files that aren't in the task scope
- Adding docstrings to functions you didn't write
- Reformatting code you didn't change (let black handle it at the gate)

---

## 3. Test integrity

- **Never delete, comment out, or skip existing tests** to make the gate pass.
- If an existing test fails because of your change, the test is correct — your
  implementation broke something. Fix the implementation.
- Exception: the test was testing behavior that the spec explicitly changes.
  Document this in the commit message body.
- Tests must express intent, not implementation. Test the "Done when" condition
  from the task block, not the internal mechanics.

```python
# Wrong: testing implementation
def test_user_service_calls_db_query():
    mock_db.query.assert_called_once_with(User)  # brittle

# Right: testing behavior
def test_get_user_returns_correct_user():
    user = get_user(user_id=1, db=test_db)
    assert user.id == 1
```

---

## 4. No speculative code

Do not add:
- Parameters that no current caller uses
- Base classes for hypothetical future subclasses
- Config flags for behavior that isn't needed yet
- Error handling for errors that cannot currently occur

If a future requirement is in the spec, implement it when its task is reached.

---

## 5. Type annotations on all new code

Every new function, method, and class attribute must be typed. The mypy gate enforces this.

```python
# Wrong
def process(data, config=None):
    ...

# Right
def process(data: list[dict[str, Any]], config: ProcessConfig | None = None) -> ProcessResult:
    ...
```

---

## 6. Comments only when WHY is non-obvious

Write a comment when:
- A constraint is hidden (regulatory, performance, third-party bug)
- A workaround is non-obvious
- Behavior would surprise a future reader

Do not write comments that restate the code:
```python
# Wrong: restates the code
# Multiply x by 2
result = x * 2

# Right: explains the why
# Factor of 2 because the upstream API halves all values before sending
result = x * 2
```

---

## 7. Fail fast at boundaries

Validate inputs at API/service boundaries (Pydantic schemas, function signatures).
Do not add defensive checks inside internal functions that can only be called with
valid data — trust the type system and the boundary validation.

```python
# Wrong: internal defensive check that can't fail
def _compute_score(value: int) -> float:
    if value is None:  # mypy already catches this; this is dead code
        return 0.0
    return value / 100.0

# Right: boundary validation in the schema
class ScoreRequest(BaseModel):
    value: int = Field(..., ge=0, le=100)
```
