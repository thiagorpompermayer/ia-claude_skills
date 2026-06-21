# Design técnico: <nome da feature>

> **Template.** Copie para `.specs/NNN-slug/design.md`. Artefato da fase **Design**: **o COMO**,
> derivado de `spec.md` (mesma pasta). Não comece sem a spec clarificada
> (status ≥ clarificada, sem `[NEEDS CLARIFICATION]` em aberto, gate de reconciliação fechado).

- **Feature**: `NNN-slug` · **Status**: `<...>` · **Data**: `<YYYY-MM-DD>`
- **Spec**: `spec.md`

## 1. Abordagem

<Resumo da solução técnica em 3–6 linhas: decisão principal + alternativas descartadas.>

## 2. Análise de reuso

| Componente | Veredito (Reusa \| Estende \| Novo) | Justificativa |
|---|---|---|
| `<componente existente ou novo>` | `<...>` | `<todo "Novo" exige justificativa>` |

## 3. Serviços e camadas afetados

- **`<serviço/módulo>`** — mudanças por camada:
  - rotas/controllers: `<...>`
  - services/regra de negócio: `<...>`
  - models/schemas: `<...>`
  - seguir os padrões documentados do serviço (`<doc do serviço, se houver>`).

## 4. Mudanças no banco (se houver)

Toda mudança de schema entrega **dois artefatos no mesmo PR** (ver `CONSTITUTION.md` §5):

- **Script de criação (declarativo)**: `<novas tabelas/colunas/constraints; ON DELETE; índices>`
  na fonte única de schema do projeto (`<caminho — ver CONSTITUTION.md>`).
- **Migração incremental (antigo→novo)**: `<ALTER/UPDATE>` em `<caminho das migrations>` —
  **transação única**, **valida-antes-de-aplicar** (aborta e reporta, sem corromper dado),
  **idempotente**, **verificada num banco efêmero** (ex.: Postgres em Docker) antes do merge.
- **Impacto referencial**: afeta exclusão/cascata, FKs, auditoria? **Dados existentes violam
  alguma nova constraint?** (defina a política: abortar+reportar ou corrigir).

## 5. Contratos (API) (se houver)

| Método | Rota | Request | Response | Status | Permissão |
|---|---|---|---|---|---|
| `<...>` | `<...>` | `<...>` | `<...>` | `<...>` | `<...>` |

- Paginação/filtros, telas/rotas de front afetadas (se aplicável).

## 6. Regras de domínio

<Como o design preserva/altera os invariantes listados na spec §8 e na CONSTITUTION.>

## 7. Segurança

- Autorização **server-side** (front é só UX, nunca segurança), escopo por cliente/tenant,
  dados sensíveis. Respeitar/mitigar os Gotchas de segurança documentados.

## 8. Riscos e mitigação

- `<risco>` → `<mitigação>` (inclua os Gotchas relevantes da spec §6).

## 9. Estratégia de testes

- Unidade / integração / E2E; **todo cenário de aceite da spec coberto**; casos de erro/limite.

## 10. Atualização de documentação

- `<quais docs (e seções de Gotchas) serão atualizados ao final — a doc é fonte de verdade>`

## 11. Decisões de design em aberto

- [ ] `<decisão que precisa de input do usuário>`
