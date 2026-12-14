# amado-skills

Marketplace pessoal de plugins para agentes de IA (Claude Code e Cursor), com skills de carreira, triagem de issues no Linear, triagem de saídas de IA, esqueleto do dia útil, rascunhos em evolução e uma curadoria de skills externas.

## Estrutura

```text
.claude-plugin/marketplace.json   # marketplace para Claude Code (amadorgabriel)
.cursor-plugin/marketplace.json   # mesmo catálogo para Cursor
plugins/
├── career/                       # plugin: inbox, revisão mensal, trimestre e backfill
└── productivity/                 # plugin: /understand, ai-output-triage, daily-routine-skeleton
drafts/                           # rascunhos autorais por plugin, só o script
skills/
└── external/                     # cópias congeladas de skills de terceiros, por autor
frozen-plugins/                   # plugins congelados, fora do catálogo e da instalação
scripts/
├── install.ps1                   # instalador Windows (PowerShell)
└── install.sh                    # instalador WSL / Linux / macOS / Git Bash
docs/
├── adr/                          # decisões de arquitetura do repositório
├── career/                       # docs humanas do plugin career
├── productivity/                 # docs humanas do plugin productivity
└── writing-skills.md             # guia de autoria e publicação de skills
```

Cada plugin é uma pasta autocontida com `.claude-plugin/plugin.json`, `.cursor-plugin/plugin.json` e `skills/<skill>/SKILL.md`. Dados pessoais nunca ficam dentro dos plugins: o `career` grava no clone local de `amadorgabriel/career-data` (`CAREER_DATA_DIR`). O `productivity` grava a issue de `/understand` no Linear. As frases de `ai-output-triage` e o esqueleto de `/daily-routine-skeleton` ficam no chat ou num documento que você já mantém.

## Plugins

### career

| Skill | Invocação | O que entrega | Documentação |
| --- | --- | --- | --- |
| [`achievement-inbox`](plugins/career/skills/achievement-inbox/SKILL.md) | Modelo | Bullet com data e hora em `companies/<slug>/inbox/AAAA-MM.md`, ou scan do dia | [docs/career/achievement-inbox.md](docs/career/achievement-inbox.md) |
| [`monthly-achievement-review`](plugins/career/skills/monthly-achievement-review/SKILL.md) | Usuário | Mês sanitizado em `sanitized/<slug>/achievements/AAAA-MM.md` | [docs/career/monthly-achievement-review.md](docs/career/monthly-achievement-review.md) |
| [`quarterly-rollup`](plugins/career/skills/quarterly-rollup/SKILL.md) | Usuário | `sanitized/quarterly/AAAA-QN.md` e a seção STAR em `sanitized/brag-doc.md` | [docs/career/quarterly-rollup.md](docs/career/quarterly-rollup.md) |
| [`experience-backfill`](plugins/career/skills/experience-backfill/SKILL.md) | Usuário | Autoentrevista em `sanitized/<slug>/profile.md` | [docs/career/experience-backfill.md](docs/career/experience-backfill.md) |

### productivity

| Skill | Invocação | O que entrega | Documentação |
| --- | --- | --- | --- |
| [`understand`](plugins/productivity/skills/understand/SKILL.md) | Usuário (`/understand`) | Uma issue Linear em Backlog, no projeto certo, depois do OK | [docs/productivity/understand.md](docs/productivity/understand.md) |
| [`ai-output-triage`](plugins/productivity/skills/ai-output-triage/SKILL.md) | Modelo | Lista do que revisar, um item por linha, antes da leitura completa | [docs/productivity/ai-output-triage.md](docs/productivity/ai-output-triage.md) |
| [`daily-routine-skeleton`](plugins/productivity/skills/daily-routine-skeleton/SKILL.md) | Usuário (`/daily-routine-skeleton`) | Esqueleto do próximo dia útil, com foco e revisão da manhã | [docs/productivity/daily-routine-skeleton.md](docs/productivity/daily-routine-skeleton.md) |

## Outros buckets

- **Rascunhos ([drafts/](drafts/)):** `drafts/<plugin>/<skill>/`, instalados pelos scripts como skills soltas. Fora do marketplace.
- **Skills externas ([skills/external/](skills/external/)):** cópias congeladas em `skills/external/<autor>/<skill>/` (`code-review`, `lesson`, `writing-for-agents`). Instaladas pelos scripts, nunca exportadas em plugins.
- **Plugins congelados ([frozen-plugins/](frozen-plugins/)):** fora dos catálogos e dos scripts.

## Instalação

### Claude Code

```text
/plugin marketplace add amadorgabriel/amado-skills
/plugin install career@amadorgabriel
/plugin install productivity@amadorgabriel
```

### Cursor

Para conta individual, o Cursor carrega plugins locais de `~/.cursor/plugins/local/`. Os scripts copiam os plugins para lá; depois, recarregue a janela (`Developer: Reload Window`).

### Scripts

Instalam os plugins no Cursor e as skills soltas (`drafts/` e `external/`) em `~/.claude/skills` e `~/.cursor/skills`. Para o Claude Code, apenas mostram o comando do marketplace. É seguro rodar de novo.

**Windows (PowerShell):**

```powershell
.\scripts\install.ps1                         # tudo, para Claude Code e Cursor
.\scripts\install.ps1 career lesson           # só um plugin e uma skill
.\scripts\install.ps1 -Agents cursor career   # só o plugin career, só no Cursor
```

**WSL / Linux / macOS / Git Bash:**

```sh
scripts/install.sh                            # tudo, para Claude Code e Cursor
scripts/install.sh career lesson              # só um plugin e uma skill
AGENTS=cursor scripts/install.sh career       # só o plugin career, só no Cursor
```

## Regras, autoria e decisões

- [AGENTS.md](./AGENTS.md) (referenciado por [CLAUDE.md](./CLAUDE.md)): regras agnósticas de agente para trabalhar neste repositório, incluindo a política sem travessão.
- [docs/writing-skills.md](./docs/writing-skills.md): guia de autoria e publicação de skills em plugins (junto de [writing-for-agents](skills/external/mattpocock/writing-for-agents/SKILL.md)).
- [docs/adr/](./docs/adr/): registro de decisões de arquitetura do repositório.

## Licença

[MIT](./LICENSE)
