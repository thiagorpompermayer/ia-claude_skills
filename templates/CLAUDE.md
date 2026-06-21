# CLAUDE.md — <NOME DO PROJETO>

> Cole na raiz do projeto-alvo. Delega a engenharia às skills `thiago` (instaladas via marketplace).
> Em conflito, este arquivo vence. Mantido curto de propósito. Preencha os `<...>` e apague o que não se aplica.

## Visão geral

<O que o app faz em 1–3 linhas: tipo (web/CLI/serviço/lib), público e a decisão de arquitetura mais marcante.>

## Stack

- **Linguagem/runtime**: `<ex.: Python 3.12 | Node 20 | HTML/JS puro>`
- **Frameworks/libs**: `<ex.: FastAPI, Pydantic | React | nenhum>`
- **Pacotes/build**: `<ex.: uv | npm | nenhum>`

## Estrutura

```text
<arquivo/pasta>     # <papel>
.specs/             # artefatos spec-driven (PT-BR), um folder por feature: NNN-slug/
CLAUDE.md           # este arquivo
```

## Como rodar / testar

```bash
# run (dev):  <ex.: uvicorn app:api --reload | npm run dev | xdg-open index.html>
# test:       <ex.: pytest -q | npm test | (estratégia, se não houver framework)>
```

## Como trabalhar neste projeto

- **Ideia ainda crua → `thiago-prompt-optimizer`.** Ela estrutura o pedido e **delega para `thiago-spec-driven`**.
- **Feature/módulo já definido → `thiago-spec-driven` direto.** Auto-sizing + Specify → Design → Tasks → Implement → Validate, gravando `.specs/NNN-slug/`.
- Não improvise um fluxo paralelo: as skills já encodificam o pipeline.

## Invariantes (valem mesmo fora das skills)

- **Sem implementação antes da spec confirmada.** "Looks good" não é confirmação — pergunte.
- **RED antes de GREEN.** Teste que falha primeiro; se o gate passa antes da implementação, o teste está errado.
- **Sem commit automático.** Proponha a mensagem (Conventional Commits, schema do `.cz.toml`); o usuário roda `git commit`.
- **Commits atômicos:** 1 tarefa = 1 commit = 1 gate verde. Stage por nome de arquivo, nunca `git add -A`.
- **Gate verde obrigatório.** Nunca dar tarefa como concluída com gate vermelho.
- **Sem scope creep.** Mudança não planejada → parar e trazer à tona.
- **Knowledge chain:** Codebase → docs do projeto → Context7/web → sinalizar incerteza. NUNCA inventar API/assinatura/pacote/versão.
- **Reconciliation gate:** docs de fonte-da-verdade vencem `.specs/`. Todo touchpoint: `alinhado | atualiza doc | rejeitado`.
- **Artefatos e comentários em PT-BR.**

## Gates por stack

Escolha a linha do seu stack; remova as demais.

| Stack | quick | full | build |
|---|---|---|---|
| Python | `pytest -q` | `pytest && ruff check .` | `pytest && ruff check . && mypy . && black --check .` |
| JS/TS | testes | testes + lint | testes + lint + typecheck + build |
| HTML/JS puro | caso(s) do núcleo passam | suite do núcleo verde | suite verde + verificação no navegador |
| Outro (C/C++/Lua/embarcado) | `<ctest/busted/...>` | `<+ lint>` | `<+ tipos/formato>` |

A última tarefa de cada feature tem gate `build` obrigatório. Nunca commitar com gate vermelho.

## Arquitetura

<Pontos de entrada + caminho principal de dados/controle. Nomeie módulos/funções centrais e o porquê das decisões não óbvias (ex.: "parser próprio em vez de eval, por segurança").>

## Gotchas

<Armadilhas conhecidas que o assistente deve respeitar: comportamentos não óbvios, decisões contra-intuitivas, bugs já corrigidos que não devem voltar.>

## Memória entre sessões

Ao retomar, ler `STATE.md`/`HANDOFF.md` na pasta `.specs/NNN-slug/` ativa.
Ao pausar num marco, atualizar: decisões, blockers, lições, pendências.
