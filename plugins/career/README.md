# Plugin career

Conquistas de trabalho ao longo do mês, do trimestre e de empresas anteriores. Os registros ficam no clone local do repositório privado `amadorgabriel/career-data`, fora deste plugin.

O caminho do clone é `CAREER_DATA_DIR`, com fallback em `EXPERIENCES_DIR` e `~/.experiences/clone-path`. Um caminho novo fica em `~/.career-data/clone-path`. O slug padrão é `codurance-protege` (também `spott`, `etiqueta-certa`, `senai-istic`).

```text
<clone>/
├── companies/<slug>/
│   ├── inbox/YYYY-MM.md              # cru, gitignored
│   ├── achievements/YYYY-MM.md       # rascunho cru, gitignored
│   ├── sources/                      # cru, gitignored
│   └── confidencial.md               # gitignored
├── sanitized/
│   ├── <slug>/achievements/YYYY-MM.md
│   ├── <slug>/profile.md
│   ├── quarterly/YYYY-QN.md
│   └── brag-doc.md
└── docs/
    ├── templates/
    ├── prompts/
    └── schema/frontmatter.md
```

| Skill | Invocação | O que entrega | Doc |
| --- | --- | --- | --- |
| [`achievement-inbox`](./skills/achievement-inbox/SKILL.md) | Modelo | Um bullet com data e hora em `companies/<slug>/inbox/AAAA-MM.md`, ou o scan do dia | [doc](../../docs/career/achievement-inbox.md) |
| [`monthly-achievement-review`](./skills/monthly-achievement-review/SKILL.md) | Usuário | Rascunho cru e `sanitized/<slug>/achievements/AAAA-MM.md` em Ação + Impacto + Métrica + Evidência | [doc](../../docs/career/monthly-achievement-review.md) |
| [`quarterly-rollup`](./skills/quarterly-rollup/SKILL.md) | Usuário | `sanitized/quarterly/AAAA-QN.md` e a seção `## AAAA-QN` em `sanitized/brag-doc.md` | [doc](../../docs/career/quarterly-rollup.md) |
| [`experience-backfill`](./skills/experience-backfill/SKILL.md) | Usuário | `sanitized/<slug>/profile.md` a partir de uma autoentrevista | [doc](../../docs/career/experience-backfill.md) |
