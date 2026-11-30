---
name: experience-backfill
description: >-
  Guided self-interview that writes one employer to
  sanitized/<slug>/profile.md in the career-data clone, with Ação +
  Impacto + Métrica + Evidência and STAR. Slugs: codurance-protege
  (default), spott, etiqueta-certa, senai-istic. Explicit invocation only.
disable-model-invocation: true
argument-hint: "[empresa]"
---

# Experience backfill

Write one past employer from a short self-interview. The current month stays with [monthly-achievement-review](../monthly-achievement-review/SKILL.md).

Resolve the clone in [../../references/clone.md](../../references/clone.md). Metrics: [../../references/metrics.md](../../references/metrics.md). Save: [../../references/sanitize.md](../../references/sanitize.md). Shape: [references/company-template.md](references/company-template.md).

## 1. Name the company

The argument is the company name or slug. Resolve it in [../../references/clone.md](../../references/clone.md). When it is missing, ask once: "Qual empresa? Slugs: codurance-protege, spott, etiqueta-certa, senai-istic." If the answer skips the name, use `codurance-protege`.

Read `sanitized/<slug>/profile.md` when it already exists; this run updates that file.

Done when the company name, the slug, and `sanitized/<slug>/profile.md` are fixed.

## 2. Interview

One message, then wait. Skip anything the user already answered. When the file exists, show its current role, period, and conquista titles so the user can correct them.

- Papel e período (`AAAA-MM` a `AAAA-MM`)
- Contexto do time, em duas ou três frases
- Três a cinco conquistas: o que você fez, o efeito, o número se souber, e onde está a evidência
- O que você passou a saber fazer
- O que você repetiria

A second message is only for metrics still unmarked on the two strongest conquistas: confirm, call it an estimate, or leave `[MÉTRICA A CONFIRMAR]`.

Done when role, period, and at least one conquista are answered or explicitly skipped.

## 3. Draft, sanitize, save

Follow the company template. Pair each conquista with a STAR block of the same title. Write two or three CV bullets.

On a re-run, keep `confirmada` lines and `## Notas do usuário`.

Run the sanitization pass and write `sanitized/<slug>/profile.md` after the user accepts. The denylist is `companies/<slug>/confidencial.md`.

Done when the file on disk equals the accepted text.

## 4. Hand over

Print the path, the CV bullets, and one commit message, for example `Adiciona backfill de <slug>`.
