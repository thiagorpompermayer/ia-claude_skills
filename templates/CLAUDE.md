# CLAUDE.md — <NOME DO PROJETO>

> Cole na raiz do projeto-alvo. Delega a engenharia às skills `thiago` (instaladas via marketplace).
> Em conflito, este arquivo vence. Mantido curto de propósito.

## Como trabalhar neste projeto

- **Criar um app/projeto a partir de uma ideia ainda crua → use `thiago-prompt-optimizer`.**
  Ela estrutura o pedido e **delega para `thiago-spec-driven`**, que faz o build com gates.
- **Feature/módulo já bem definido → chame `thiago-spec-driven` direto.**
  Ela faz auto-sizing (small/medium/large/complex) e roteia Specify → Design → Tasks → Implement → Validate, gravando `.specs/NNN-slug/`.
- Não improvise um fluxo paralelo: as skills já encodificam o pipeline.

## Invariantes (valem mesmo fora das skills)

- **Sem implementação antes da spec confirmada.** "Looks good" não é confirmação — pergunte.
- **RED antes de GREEN.** Teste que falha primeiro; se o gate passa antes da implementação, o teste está errado.
- **Sem commit automático.** Proponha a mensagem (Conventional Commits, schema do `.cz.toml`); eu rodo `git commit`.
- **Commits atômicos:** 1 tarefa = 1 commit = 1 gate verde. Stage por nome de arquivo, nunca `git add -A`.
- **Gate verde obrigatório.** Nunca dar tarefa como concluída com gate vermelho.
- **Sem scope creep.** Mudança não planejada → parar e trazer à tona.
- **Knowledge chain:** Codebase → docs do projeto → Context7/web → sinalizar incerteza. NUNCA inventar API/assinatura/pacote/versão.
- **Reconciliation gate:** docs de fonte-da-verdade vencem `.specs/`. Todo touchpoint: `alinhado | atualiza doc | rejeitado`.
- **Artefatos e comentários em PT-BR.**

## Stack & comandos — PREENCHER

```bash
# linguagem(ns):
# gate (test):      pytest -q
# gate (full):      pytest && ruff check .
# gate (build):     pytest && ruff check . && mypy . && black --check .
# run (dev):
```

<!-- Para stacks não-Python (C/C++/Lua/embarcado), substitua os comandos de gate acima
     pelos equivalentes do projeto (ex.: ctest, luacheck+busted, clang-tidy). -->

## Memória entre sessões

Ao retomar, ler `STATE.md`/`HANDOFF.md` na pasta `.specs/NNN-slug/` ativa.
Ao pausar num marco, atualizar: decisões, blockers, lições, pendências.
