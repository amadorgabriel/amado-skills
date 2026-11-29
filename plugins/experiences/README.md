# Plugin experiences

Conquistas de trabalho ao longo do mês, do trimestre e de empresas anteriores. Os registros ficam no clone local do repositório privado `amadorgabriel/Experiences`, fora deste plugin.

O caminho do clone é `EXPERIENCES_DIR` ou o arquivo `~/.experiences/clone-path`.

```text
<clone>/
├── inbox/YYYY-MM.md
├── achievements/YYYY/YYYY-MM.md
├── quarterly/YYYY-QN.md
├── companies/<empresa>.md
├── brag-doc.md
├── templates/
└── prompts/
```

| Skill | Invocação | O que entrega | Doc |
| --- | --- | --- | --- |
| [`achievement-inbox`](./skills/achievement-inbox/SKILL.md) | Modelo | Um bullet com data e hora em `inbox/AAAA-MM.md`, ou o scan do dia (PRs mergeados e Jira em done) | [doc](../../docs/experiences/achievement-inbox.md) |
| [`monthly-achievement-review`](./skills/monthly-achievement-review/SKILL.md) | Usuário | `achievements/AAAA/AAAA-MM.md` em Ação + Impacto + Métrica + Evidência, com sanitização antes de gravar | [doc](../../docs/experiences/monthly-achievement-review.md) |
| [`quarterly-rollup`](./skills/quarterly-rollup/SKILL.md) | Usuário | `quarterly/AAAA-QN.md` e a seção STAR do trimestre em `brag-doc.md` | [doc](../../docs/experiences/quarterly-rollup.md) |
| [`experience-backfill`](./skills/experience-backfill/SKILL.md) | Usuário | `companies/<empresa>.md` a partir de uma autoentrevista | [doc](../../docs/experiences/experience-backfill.md) |
