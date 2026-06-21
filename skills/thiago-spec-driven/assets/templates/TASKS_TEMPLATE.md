# Tarefas: <nome da feature>

> **Template.** Copie para `.specs/NNN-slug/tasks.md`. Artefato da fase **Tasks**: quebra o
> `design.md` (ou a spec, em quick mode) em passos **ordenados, pequenos e testáveis**.
> Marque `[P]` tarefas paralelizáveis (sem dependência entre si).

- **Feature**: `NNN-slug` · **Status**: `<...>` · **Design**: `design.md` (ou `—` em quick mode)

## Ordem de execução

> Convenção sugerida: banco (script de criação + migração) → models/schemas →
> services/regra → rotas/contratos → front → testes → docs.

| # | Tarefa | Arquivo(s)/área | Depende de | Gate | Verificação (DoD) |
|---|--------|-----------------|-----------|------|-------------------|
| 1 | `<...>` | `<path>` | — | quick | `<teste/critério que prova a tarefa>` |
| 2 | `<...>` | `<path>` | 1 | full | `<...>` |
| 3 [P] | `<...>` | `<path>` | 1 | quick | `<...>` |

> Gates: `quick` = testes · `full` = testes + lint · `build` = testes + lint + tipos + formato.
> A **última tarefa** da feature tem gate `build` obrigatório.

## Critérios de aceite cobertos

Mapeie cada critério do `spec.md` → tarefa(s) que o satisfazem:

- **CA-01** → tarefas `#x, #y`
- ...

> Critério sem tarefa = lacuna de planejamento; tarefa sem critério = possível scope creep.

## Definition of Done da feature

- [ ] Todos os cenários de aceite da spec passam (testes automatizados).
- [ ] Sem regressão nos Gotchas relevantes (ou Gotcha atualizado conscientemente).
- [ ] Documentação do(s) serviço(s) afetado(s) atualizada (incl. seção de Gotchas, se houver).
- [ ] **Mudança de schema** (se houver): script de criação declarativo atualizado **e**
      migração incremental idempotente **testada em banco efêmero** — ambos no mesmo PR.
- [ ] Status da spec atualizado para `concluída` (a feature é registrada pela própria pasta `.specs/NNN-<slug>/` + a linha de Status da spec).
