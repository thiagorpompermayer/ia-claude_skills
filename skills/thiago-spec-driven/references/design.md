# Design Phase — How to Build It

## Purpose
Translate the approved spec into a concrete technical architecture: components, data models,
API contracts, dependency injection points, and reuse analysis. All decisions are recorded
before any code is written.

## Precondition
Spec status must be **clarificada**: no open `[NEEDS CLARIFICATION]` markers in spec §9 and
the reconciliation gate (spec §7) closed — every row `alinhado` or `atualiza doc`. If not,
go back to Specify/Discuss first.

## Inputs
- `.specs/NNN-<slug>/spec.md` (status: clarificada)
- `.specs/NNN-<slug>/context.md` (if discuss sub-flow ran)
- Existing codebase (read relevant modules before designing)

## Output artifact
`.specs/NNN-<slug>/design.md`

---

## design.md content

Instantiate `assets/templates/DESIGN_TEMPLATE.md` (PT-BR) — the generated design.md is
written in PT-BR following that template. The template lives only in this skill —
instantiate it directly into `.specs/NNN-<slug>/design.md`; do not copy the template file
into the repo.

Mapping notes:
- Reuse analysis (below) → **§2 Análise de reuso** (Reusa | Estende | Novo table).
- Components/layers and the DI map → **§3 Serviços e camadas afetados**.
- Data model / migrations → **§4 Mudanças no banco**. Every schema change delivers **two
  artifacts in the same PR**: the declarative creation script (single schema source) AND an
  idempotent incremental migration (single transaction, validate-before-apply) **verified in
  an ephemeral DB** before merge.
- API contracts → **§5 Contratos (API)**.
- Security (server-side authorization, tenant scoping, sensitive data) → **§7 Segurança**.

---

## Reuse analysis (mandatory first step)

Before proposing any new code, scan the codebase for reusable components:

```bash
# Find existing routers, services, schemas, utilities
grep -r "APIRouter\|BaseModel\|Depends(" --include="*.py" -l
grep -r "def <keyword>" --include="*.py" -l
```

Document what you found (design §2):
- **Reusa:** existing component that can be used as-is
- **Estende:** existing component that needs a small addition
- **Novo:** nothing suitable found, create fresh

Every "Novo" decision requires a brief justification.

---

## Architecture patterns (FastAPI/Pydantic)

### Router / Service separation
```
api/
  routers/
    <domain>.py       # FastAPI APIRouter — HTTP layer only
  services/
    <domain>.py       # Business logic — no HTTP concerns
  schemas/
    <domain>.py       # Pydantic request/response models
  models/
    <domain>.py       # SQLAlchemy / ODM models (if persistence needed)
  dependencies/
    <domain>.py       # FastAPI Depends() factories
```

### Dependency injection
```python
# dependencies/<domain>.py
from fastapi import Depends
from .services.<domain> import DomainService

def get_domain_service(db: Session = Depends(get_db)) -> DomainService:
    return DomainService(db)
```

### Pydantic schemas
```python
# schemas/<domain>.py
from pydantic import BaseModel, Field

class DomainCreate(BaseModel):
    name: str = Field(..., min_length=1, max_length=255)

class DomainResponse(BaseModel):
    id: int
    name: str
    model_config = {"from_attributes": True}
```

### Error handling
Raise `HTTPException` in routers; raise domain-specific exceptions in services.
Map domain exceptions to HTTP status codes in an exception handler or middleware.

---

## Process steps

1. **Verify the precondition** (spec status = clarificada).
2. **Read spec.md and context.md.** Extract every CA-NN that has implementation impact.
3. **Scan codebase for reuse** (grep commands above). Document findings in §2.
4. **Draft the design** — approach, components/layers, data model + migration plan,
   API contracts, security, risks, test strategy, doc updates.
5. **Map every CA-NN** to at least one component or API entry.
6. **Present design.md** and wait for explicit confirmation before advancing to Tasks.
7. **On confirmation:** set spec status → **planejada**.
8. **Traceability check:** every CA-NN in spec.md must appear in design.md or tasks.md.
