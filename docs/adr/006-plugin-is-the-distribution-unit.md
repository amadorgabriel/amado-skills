# ADR 006: O plugin é a unidade de distribuição

- **Status:** Aceita
- **Data:** 2026-11-30
- **Substitui:** o eixo `skills/in-progress/` da [ADR 004](./004-plugin-external-and-in-progress-buckets.md) e o item 5 da [ADR 005](./005-plugins-marketplace.md) que mantinha esse bucket

## Contexto

O repositório distribuía skills por dois caminhos. O marketplace e o Cursor instalam a pasta inteira de `plugins/<plugin>/`. Não há campo no catálogo para omitir uma skill que esteja commitada ali. Ao mesmo tempo, `skills/in-progress/` e `skills/external/` eram copiadas pelos scripts como skills soltas.

Um rascunho dentro do plugin seria publicado. Uma skill de terceiro dentro de um plugin autoral misturaria autoria e tema.

## Decisão

1. O que está em `plugins/<plugin>/` é distribuído. Skills ativas ficam em `plugins/<plugin>/skills/<skill>/SKILL.md`.
2. Rascunho autoral versionado fica em `drafts/<plugin>/<skill>/`. Os scripts o instalam como skill solta. O marketplace não o lista.
3. Rascunho só da máquina fica em `plugins/<plugin>/skills/_/` e é gitignored. O nome `_` também é omitido na cópia do script para o Cursor.
4. `skills/external/<autor>/<skill>/` continua cópia congelada de terceiro, instalada só pelo script, fora dos catálogos.
5. Plugin que sai de circulação vai para `frozen-plugins/<plugin>/`. Os scripts não varrem essa pasta e recusam `diary` e `job` se reaparecerem em `plugins/`.

## Consequências

- Publicar uma skill é movê-la de `drafts/<plugin>/` para `plugins/<plugin>/skills/` e registrá-la no README e em `docs/<plugin>/`.
- `skills/in-progress/` deixa de existir.
- `code-review`, `lesson` e `writing-for-agents` permanecem em `skills/external/`.

## Nota (2026-11-30)

Plugins distribuídos em `plugins/`: `career` e `productivity` (skill `/understand`, uma issue Linear no Backlog). Publicar `productivity` seguiu a decisão desta ADR: pasta autocontida, os dois catálogos e a doc em `docs/productivity/`.

## Nota (2026-12-14)

Entraram no plugin `productivity`, ao lado de `/understand`: `ai-output-triage` (tria uma saída de IA antes da leitura; as frases de ancoragem ficam no chat ou num documento que o usuário já mantém) e `daily-routine-skeleton` (esqueleto do próximo dia útil, no fim do expediente). Publicar seguiu esta ADR: skills em `plugins/productivity/skills/`, docs em `docs/productivity/`, versão `0.3.0` nos dois `plugin.json`.
