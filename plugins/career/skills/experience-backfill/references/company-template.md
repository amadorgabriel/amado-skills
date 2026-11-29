# Company file template

Contract for `companies/<slug>.md`. Body text is Brazilian Portuguese.

A clone file `templates/company.md` replaces this skeleton. Substitute `{{COMPANY}}` and `{{SLUG}}`.

`<slug>` is the company name in lowercase ASCII, accents removed, spaces and punctuation turned into single hyphens.

## Rules

- Write only what the user said in this run. A missing field stays `[A CONFIRMAR]`.
- Three to five conquistas, each with Ação, Impacto, Métrica, and Evidência. Métrica uses the three marks in the metrics reference.
- One STAR block per conquista, paired by the same title.
- Two or three CV bullets.

## Template

```markdown
---
company: {{COMPANY}}
slug: {{SLUG}}
role:
period:
generated: YYYY-MM-DD
---

# {{COMPANY}}

## Contexto

## Conquistas

### 1. Título

- **Ação:**
- **Impacto:**
- **Métrica:** [MÉTRICA A CONFIRMAR]
- **Evidência:**

## STAR

### 1. Título

- **Situação:**
- **Tarefa:**
- **Ação:**
- **Resultado:** [MÉTRICA A CONFIRMAR]

## Competências

-

## O que eu repetiria

## Bullets de CV

1.
2.

## Notas do usuário
```
