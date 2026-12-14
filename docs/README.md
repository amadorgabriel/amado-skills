# Documentação

As skills de agente **não** ficam nesta pasta. A fonte (o `SKILL.md` que o agente executa) vive em `plugins/` e `skills/`. Aqui está a documentação humana do repositório e das skills.

## Onde está cada coisa

- **Fonte da skill:**
  - Publicadas em plugins: `plugins/<plugin>/skills/<skill>/`
  - Rascunhos versionados: `drafts/<plugin>/<skill>/`
  - Skills de terceiros: `skills/external/<autor>/<skill>/`
  - Plugins congelados: `frozen-plugins/<plugin>/`
- **Docs humanas:** `docs/<plugin>/<skill>.md` para skills publicadas. Rascunhos e skills externas não têm página.
- **ADRs:** [docs/adr/](./adr/) registra decisões de estrutura e instalação.
- **Guia de autoria:** [writing-skills.md](./writing-skills.md).

## Plugin career

| Skill | Doc |
| --- | --- |
| [`achievement-inbox`](../plugins/career/skills/achievement-inbox/SKILL.md) | [career/achievement-inbox.md](./career/achievement-inbox.md) |
| [`monthly-achievement-review`](../plugins/career/skills/monthly-achievement-review/SKILL.md) | [career/monthly-achievement-review.md](./career/monthly-achievement-review.md) |
| [`quarterly-rollup`](../plugins/career/skills/quarterly-rollup/SKILL.md) | [career/quarterly-rollup.md](./career/quarterly-rollup.md) |
| [`experience-backfill`](../plugins/career/skills/experience-backfill/SKILL.md) | [career/experience-backfill.md](./career/experience-backfill.md) |

## Plugin productivity

| Skill | Doc |
| --- | --- |
| [`understand`](../plugins/productivity/skills/understand/SKILL.md) | [productivity/understand.md](./productivity/understand.md) |
| [`ai-output-triage`](../plugins/productivity/skills/ai-output-triage/SKILL.md) | [productivity/ai-output-triage.md](./productivity/ai-output-triage.md) |
| [`daily-routine-skeleton`](../plugins/productivity/skills/daily-routine-skeleton/SKILL.md) | [productivity/daily-routine-skeleton.md](./productivity/daily-routine-skeleton.md) |
