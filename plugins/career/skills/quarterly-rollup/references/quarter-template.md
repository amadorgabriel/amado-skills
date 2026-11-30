# Quarter file and brag doc

Body text is Brazilian Portuguese. A clone template replaces the matching skeleton: `docs/templates/quarter.md`, `docs/templates/brag-doc.md`. Follow `docs/schema/frontmatter.md` when that file exists.

Substitute `{{YYYY}}` and `{{QN}}`. `{{QN}}` is the digit `1`, `2`, `3`, or `4`, so `{{YYYY}}-Q{{QN}}` becomes `2026-Q4`.

## Quarter file

Path: `sanitized/quarterly/{{YYYY}}-Q{{QN}}.md`. Read the months from `sanitized/<slug>/achievements/YYYY-MM.md`.

- **Temas:** three to six labels taken from the month files.
- **Principais conquistas:** the strongest items. Copy Ação, Impacto, Métrica, and Evidência from the month files, including the metric mark.
- **Crescimento:** what the month files already say under `## O que aprendi`, grouped. Add nothing the months do not say.
- Name a missing month file instead of filling its slot.

```markdown
---
quarter: {{YYYY}}-Q{{QN}}
months: []
generated: YYYY-MM-DD
---

# Trimestre {{YYYY}}-Q{{QN}}

## Temas

-

## Principais conquistas

### 1. Título

- **Meses:**
- **Ação:**
- **Impacto:**
- **Métrica:** [MÉTRICA A CONFIRMAR]
- **Evidência:**

## Crescimento

-

## Arquivos lidos

-
```

## Brag doc section

`sanitized/brag-doc.md` is the running STAR record. Create it from the skeleton below when it is missing. When `## {{YYYY}}-Q{{QN}}` already exists, replace that section and leave every other section as it is.

Pick at most three items for the section. Prefer what the user called the biggest win in each month file. When more than three candidates remain and the user has not chosen, ask once which three go into the brag doc.

Copy the metric mark into **Resultado**. Situation, task, and action come from the month file's ação, impacto, and evidência. A gap stays `[A CONFIRMAR]`.

```markdown
# Brag doc

Registro STAR das melhores conquistas. Cada seção trimestral é substituída quando o rollup daquele trimestre roda de novo.

## {{YYYY}}-Q{{QN}}

### 1. Título

- **Situação:**
- **Tarefa:**
- **Ação:**
- **Resultado:** [MÉTRICA A CONFIRMAR]
- **Evidência:**
```
