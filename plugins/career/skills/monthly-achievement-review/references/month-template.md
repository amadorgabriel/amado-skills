# Month file template

Contract for `sanitized/<slug>/achievements/YYYY-MM.md` and for the raw draft `companies/<slug>/achievements/YYYY-MM.md`. Keep these headings. Body text is Brazilian Portuguese.

A clone file `docs/templates/month.md` replaces this skeleton. Substitute `{{YYYY-MM}}` and `{{YYYY}}`. Follow `docs/schema/frontmatter.md` when that file exists.

## Rules

- One file per month.
- Every bullet in `companies/<slug>/inbox/YYYY-MM.md` is either folded into a conquista or listed under `## Inbox não promovido`.
- Every conquista has Ação, Impacto, Métrica, and Evidência. Métrica uses the three marks in [the metrics reference](../../../references/metrics.md).
- `## Resumo` is two to four sentences.
- `## Bullets de CV` has two or three bullets.
- `## Fontes` lists every source, in the order below, with `coletado`, `vazio`, or `ausente`.
- `## Notas do usuário` is preserved verbatim on a re-run.

## Template

```markdown
---
month: {{YYYY-MM}}
generated: YYYY-MM-DD
---

# Conquistas {{YYYY-MM}}

## Resumo

## Conquistas

### 1. Título

- **Ação:**
- **Impacto:**
- **Métrica:** [MÉTRICA A CONFIRMAR]
- **Evidência:**

## Maior conquista

## Problema resolvido

## Feedback recebido

## O que aprendi

## O que melhorar

## Inbox não promovido

- Nenhum.

## Bullets de CV

1.
2.

## Fontes

- inbox:
- jira:
- confluence:
- github:
- teams:
- outlook:
- calendar:
- transcripts:
- slack:
- gmail:
- cursos:
- memento:

## Notas do usuário
```
