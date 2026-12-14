# AGENTS

Regras para qualquer agente de IA (Claude Code, Cursor e ferramentas compatíveis) trabalhando neste repositório.

## Onde vivem as skills

O repositório é um marketplace de plugins para Claude Code (`.claude-plugin/marketplace.json`) e Cursor (`.cursor-plugin/marketplace.json`):

| Pasta | Uso | Exportada em plugin? |
| --- | --- | --- |
| `plugins/<plugin>/skills/<skill>/` | Skills autorais publicadas (`career`, `productivity`) | Sim |
| `drafts/<plugin>/<skill>/` | Rascunho autoral versionado, instalado só pelo script | Não |
| `plugins/<plugin>/skills/_/` | Rascunho só da máquina (gitignored) | Não |
| `skills/external/<autor>/<skill>/` | Cópias congeladas de skills de terceiros, por autor | Nunca |

- Cada plugin é autocontido: `.claude-plugin/plugin.json`, `.cursor-plugin/plugin.json` e `skills/`. Links entre skills só valem dentro do mesmo plugin (sem `..` para fora dele).
- Ao adicionar ou remover um plugin, atualize os dois `marketplace.json` e valide com `claude plugin validate .`.
- Dados pessoais nunca ficam dentro de um plugin: `career` grava no clone local de `amadorgabriel/career-data` (`CAREER_DATA_DIR`). `productivity` grava a issue de `/understand` no Linear. As frases de ancoragem de `ai-output-triage` e o esqueleto de `daily-routine-skeleton` ficam no chat ou num documento que o usuário já mantém, fora da pasta do plugin.
- `frozen-plugins/` guarda plugins congelados. Catálogos e scripts não leem essa pasta.
- Os scripts em `scripts/` copiam os plugins para `~/.cursor/plugins/local/` e as skills soltas (`drafts/` e `external/`) para `~/.claude/skills` e `~/.cursor/skills`, falhando em colisão de nome.
- `plugins/<plugin>/skills/_/` é gitignored: local, fora do repositório e da instalação.

## Como criar ou editar skills e documentação

Antes de criar uma nova skill, editar um `SKILL.md` ou atualizar `AGENTS.md`:

- Leia o guia de manutenção do repositório em [docs/writing-skills.md](./docs/writing-skills.md).
- Consulte a referência vendored [skills/external/mattpocock/writing-for-agents/SKILL.md](./skills/external/mattpocock/writing-for-agents/SKILL.md) e [SKILL-MECHANICS.md](./skills/external/mattpocock/writing-for-agents/SKILL-MECHANICS.md).

## Pull requests

O arquivo [`.github/PULL_REQUEST_TEMPLATE.md`](./.github/PULL_REQUEST_TEMPLATE.md) é o corpo de todo PR.

- Ao criar o PR por API, envie esse modelo já preenchido. A API não cola o arquivo sozinha.
- Ao abrir pelo compare do GitHub, o arquivo aparece vazio e a mensagem do commit pode vir acima. Substitua cada linha `PREENCHA`. Não deixe o modelo em branco.
- Marque ao menos um tipo e repita os nomes na linha `Tipo marcado`.
- Na checklist, marque só o que foi verificado. No resto, deixe a caixa vazia e escreva `(não se aplica)`.
- Um corpo que ainda contém `PREENCHA`, ou com o tipo inteiro desmarcado, não está pronto.

## Skills pessoais de engenharia fora do repo

Estas skills ficam apenas localmente em `~/.cursor/skills/` (ou `~/.claude/skills/`): `grilling`, `domain-modeling`, `grill-with-docs`, `tlc-spec-driven` e `autofix`. `code-review` fica versionada em `skills/external/coderabbitai/code-review/`.

## Regra de estilo: sem travessão (em-dash)

Nunca use o caractere travessão (U+2014) em nenhum conteúdo gerado: documentos, currículos, cover letters, textos de LinkedIn, comentários de código, mensagens de commit ou respostas no chat.

Motivo: travessão em texto corrido é percebido como marca de conteúdo gerado por IA.

### Como substituir

- Pausa ou aposto explicativo: use vírgula, dois-pontos, ponto e vírgula ou parênteses.
  - Ruim: `Entreguei o projeto [travessão] com todas as métricas [travessão] no prazo`
  - Bom: `Entreguei o projeto, com todas as métricas, no prazo`
- Separação empresa/cidade em CV: use vírgula (`Spott, São Paulo, Brasil`).
- Rótulo de projeto em CV: use dois-pontos (`Projeto QES: liderei...`).
- Seta em texto corrido: escreva por extenso (`KingHost para AWS`).

### Exceções permitidas

- En-dash (U+2013) somente em intervalos de datas e faixas numéricas: `2023–2026`, `70–90 mil`.
- Citação literal de texto de terceiros.
- Código que exija o caractere por restrição técnica (por exemplo, entidade HTML `&mdash;` com motivo documentado).