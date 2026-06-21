# Governança SDD — <nome do projeto>

> **Template de seção.** No bootstrap, instancie esta seção **dentro da documentação
> fonte de verdade do projeto** (ex.: `docs/index.md`, um novo `docs/sdd-governance.md`,
> ou o README do projeto) — **não** dentro de `.specs/`. Preencha os trechos `<...>`.
> Princípios **inegociáveis** que toda spec deve respeitar; em conflito, esta governança
> prevalece sobre conveniência. `.specs/` guarda apenas as specs (`NNN-slug/`); a
> governança vive aqui, junto da doc do projeto.

## Princípios

1. **A documentação do projeto é a fonte de verdade.** Toda spec é reconciliada contra
   `<onde vive a doc: docs/, README, wiki, repo de docs...>`, que descreve o comportamento
   verificado do código.
2. **Reconciliação obrigatória — atualiza-ou-rejeita.** Cada ponto em que a spec toca o
   sistema é classificado como:
   - **Alinhado** — a spec condiz com o documentado → segue.
   - **Atualiza doc** — a spec **muda** comportamento documentado → a atualização do(s) doc(s)
     entra **no escopo** da spec (a doc continua fonte de verdade).
   - **Rejeitado** — a spec parte de premissa falsa sobre o sistema, ou viola um invariante
     abaixo sem justificativa → é ajustada ou rejeitada.

   **Nenhuma contradição não reconciliada** avança para implementação.
3. **Spec antes de código (SDD).** Fluxo `specify → clarify → design → tasks → implement`.
   Não implementar sem spec clarificada e (quando exigido pelo porte) design.
4. **Separação de altitude.** `spec.md` = o **quê/porquê** (sem tecnologia);
   `design.md` = o **como**.
5. **Definition of Done inclui documentação e migração.** Ao concluir, o(s) doc(s) do(s)
   serviço(s) afetado(s) (e seções de Gotchas, se houver) são atualizados. **Toda mudança de
   schema entrega dois artefatos no mesmo PR:** (a) o **script de criação** (declarativo)
   atualizado na fonte única; e (b) uma **migração incremental antigo→novo**, que roda em
   **transação única**, **valida-antes-de-aplicar** (aborta e reporta, sem corromper dado),
   é **idempotente** e é **verificada num banco efêmero** antes do merge. Ver bindings abaixo.
6. **Sem invenção.** Não afirmar comportamento sem confirmar no doc ou no código-fonte.

## Bindings do projeto

Ponteiros para onde a governança específica deste projeto **já está documentada**.
Aponte; **não** copie conteúdo para cá (a doc do projeto é a fonte única — duplicar gera drift).

- **Documentação fonte de verdade:** `<onde vive a doc, ex.: docs/index.md>`
- **Fonte única do schema (script declarativo):** `<caminho do schema, ex.: database/create_database.sql>`
- **Migrações incrementais:** `<caminho das migrations, ex.: database/migrations/>`
  > Se o projeto já documenta a disciplina de schema (dois artefatos no mesmo PR, migração
  > idempotente testada em banco efêmero), **aponte para essa seção** em vez de repeti-la aqui.

## Invariantes do domínio (ponteiros)

Os invariantes do domínio **não são reescritos aqui** — eles já vivem na doc do projeto
(fonte única de verdade). Liste apenas **onde cada um está documentado**. Só podem ser
alterados se a spec **declarar explicitamente** a mudança e atualizar a doc correspondente.

- `<onde estão documentadas as cascatas/regras de exclusão → docs/...>`
- `<onde está documentado o modelo de autorização (server-side) → docs/...>`
- `<onde está documentada a fonte única do schema → docs/...>`

## Gate (resumo operacional)

```
spec → mapear impacto → cross-check vs docs do projeto
     → cada contato: [alinhado | atualiza doc X | conflito]
     → conflito não resolvido?  →  ajustar spec ou REJEITAR
     → tudo reconciliado?       →  design → tasks → implement → atualizar docs
```
