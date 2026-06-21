# ia-claude_skills — Marketplace Thiago para Claude Code

Skills de engenharia e produtividade empacotadas como **plugin do Claude Code**, distribuídas via marketplace no GitHub. Linkar uma vez, usar em qualquer projeto.

## Estrutura

```
ia-claude_skills/
├── .claude-plugin/
│   ├── marketplace.json     # catálogo (marketplace: "thiago")
│   └── plugin.json          # manifesto do plugin (name: "thiago")
├── skills/                  # auto-descoberto pelo plugin
│   ├── thiago-spec-driven/      # pipeline TLC Spec-Driven Development
│   └── thiago-prompt-optimizer/ # otimizador/executor de prompts
├── templates/
│   └── CLAUDE.md            # template para colar na raiz dos seus projetos
├── .cz.toml                 # commitizen (commits convencionais)
└── .pre-commit-config.yaml
```

## Como linkar no Claude Code (terminal ou VS Code)

> Troque `thiagorpompermayer` pelo seu usuário/org do GitHub e suba o repo antes.

```bash
# 1. registrar o marketplace a partir do GitHub (atalho owner/repo)
/plugin marketplace add thiagorpompermayer/ia-claude_skills

# 2. instalar o plugin (formato <plugin>@<marketplace>)
/plugin install thiago@thiago
```

Equivalentes não-interativos (úteis em script/CI):

```bash
claude plugin marketplace add thiagorpompermayer/ia-claude_skills
claude plugin install thiago@thiago
```

Fixar em branch/tag: `thiagorpompermayer/ia-claude_skills@v0.2.0`.
Atualizar depois de um push: `/plugin marketplace update thiago`.

## Skills disponíveis (após instalar, ficam namespaced em `/thiago:`)

| Invocação | O que faz |
|---|---|
| `/thiago:thiago-prompt-optimizer [pedido]` | **Porta de entrada para criar apps.** Otimiza o pedido; se a intenção for criar app/projeto/feature, **delega para a `thiago-spec-driven`**. Em outros casos, só otimiza (ou otimiza+executa) o prompt. |
| `/thiago:thiago-spec-driven [feature]` | Pipeline Specify → Design → Tasks → Implement → Validate, com auto-sizing e gate pytest/ruff/mypy/black. Gera `.specs/NNN-slug/` em PT-BR. Pode ser chamada direto ou recebida da optimizer. |

Também são acionadas automaticamente pela descrição — não precisa do slash. Ex.: "cria o app de X" dispara a `thiago-prompt-optimizer`, que encadeia na `thiago-spec-driven`; "implementa X passo a passo" dispara a `thiago-spec-driven` direto.

## Criação de projetos — fluxo recomendado

1. Cole `templates/CLAUDE.md` na raiz do projeto-alvo (ajuste stack/comandos).
2. `/thiago:thiago-prompt-optimizer cria o app que faz <...>` → ela limpa/estrutura o pedido e **passa o bastão** para a `thiago-spec-driven`.
3. A `thiago-spec-driven` faz o auto-sizing, roteia as fases e implementa em tarefas atômicas (RED→GREEN→GATE); você roda os commits.

## Notas

- **Stack:** a `thiago-spec-driven` está calibrada para Python (FastAPI/Pydantic; gate pytest/ruff/mypy/black). Para C/C++/Lua/embarcado, ver "Próximos passos" abaixo.
- **Skill planejada:** `.cz.toml`/`.gitignore` referenciam `thiago-escopo-projeto`, ainda não presente em `skills/`.

## Próximos passos sugeridos

- Generalizar o gate por linguagem (detectar stack → escolher build/test/lint) para cobrir embarcado e Lua, mantendo Python como default.
- Adicionar a skill `thiago-escopo-projeto` ao `skills/` (já versionada nas convenções).

## Licença

MIT.
