# Spec: <nome da feature>

> **Template.** Copie para `.specs/NNN-slug/spec.md` e preencha. Artefato da fase **Specify**:
> descreve **o QUÊ e o PORQUÊ** — nunca o como (stack/tabela/endpoint é do `design.md`).
> Regras: requisitos **testáveis**; toda ambiguidade vira `[NEEDS CLARIFICATION: pergunta]`
> (não invente) — resolva antes do Design.

- **Feature**: `NNN-slug`
- **Status**: rascunho | clarificada | planejada | em implementação | concluída
- **Data**: `<YYYY-MM-DD>` · **Autor(es)**: `<...>`

## 1. Objetivo (porquê)

<Qual problema/necessidade isto resolve, e para quem (perfil/usuário). 2–4 linhas.>

## 2. Histórias de usuário

- Como `<perfil>`, quero `<ação>`, para `<benefício>`.

## 3. Cenários de aceite (Given/When/Then)

1. **Dado** `<contexto>` **quando** `<ação>` **então** `<resultado observável>`.
2. ...

> Inclua cenários de **erro/limite** (sem permissão, dado inexistente, valor fora de faixa).

## 4. Critérios de aceite (testáveis)

- [ ] **CA-01** — `<critério objetivo e verificável>`
- [ ] **CA-02** — `<...>`

> Cada critério recebe um ID `CA-NN` — ele é rastreado até as tarefas em `tasks.md`
> e até os testes. Priorize com `(P1)`, `(P2)`, `(P3)` se útil.

## 5. Escopo

**Inclui:** `<...>`
**Fora de escopo (não-objetivos):** `<liste pelo menos dois>`

## 6. Impacto

- **Serviços/módulos afetados**: `<quais e por quê>`
- **Dados/tabelas**: `<entidades ou tabelas tocadas>`
- **Regras de domínio afetadas**: `<...>`
- **Gotchas tocados**: `<armadilhas conhecidas dos docs/código que esta feature respeita ou altera>`

## 7. Gate de reconciliação (docs = fonte de verdade)

Classifique **cada ponto de contato** da spec com o comportamento documentado:

| Ponto de contato | Doc/fonte | Veredito (alinhado \| atualiza doc \| rejeitado) | Ação |
|---|---|---|---|
| `<...>` | `<doc/arquivo>` | `<...>` | `<ex.: atualizar doc X — entra no escopo>` |

> **Nenhuma contradição não reconciliada avança para o Design.** "Atualiza doc" coloca a
> atualização do doc dentro do escopo da feature; "rejeitado" exige ajustar ou abandonar a spec.

## 8. Regras de negócio e invariantes

- `<regras que devem continuar valendo / novas regras>`

## 9. Dúvidas em aberto

- `[NEEDS CLARIFICATION: ...]`

## 10. Métricas de sucesso (se aplicável)

- `<como saberemos que deu certo>`
