---
name: monthly-achievement-review
description: >-
  Monthly achievement review for the career-data clone: collects the month
  for one company slug (default codurance-protege) from the inbox and from
  work tools that are present, asks five reflection questions, writes the
  raw draft to companies/<slug>/achievements/YYYY-MM.md and the sanitized
  file to sanitized/<slug>/achievements/YYYY-MM.md as Ação + Impacto +
  Métrica + Evidência, and proposes two or three CV bullets. Explicit
  invocation only. Run on day 26.
disable-model-invocation: true
argument-hint: "[YYYY-MM]"
---

# Monthly achievement review

Turn one month of one company into `sanitized/<slug>/achievements/YYYY-MM.md`. The raw draft is `companies/<slug>/achievements/YYYY-MM.md`. Numbers follow [../../references/metrics.md](../../references/metrics.md). The save follows [../../references/sanitize.md](../../references/sanitize.md).

Past employers' profiles are [experience-backfill](../experience-backfill/SKILL.md), written to `sanitized/<slug>/profile.md`.

## 1. Resolve the clone, the slug, and the month

Resolve `ROOT` and the slug in [../../references/clone.md](../../references/clone.md).

The argument `YYYY-MM` is the target month. A known slug in the argument selects the company. With no month: on local day 26 or later, use the current month; before day 26, use the previous month when `sanitized/<slug>/achievements/YYYY-MM.md` is missing, otherwise the current month.

Say the chosen month and slug in the first line of the run. A correction replaces either one before collection starts.

Done when the month key, the slug, the raw path, and `sanitized/<slug>/achievements/YYYY-MM.md` are fixed.

## 2. Collect

Follow [references/sources.md](references/sources.md) for every source. Read an existing sanitized month file and the raw draft before drafting.

Done when every source in the template's Fontes list has a status, and inbox bullets of that month are in hand.

## 3. Ask once

One message, then wait. Skip a question the user already answered in this run.

Preface the message with the themes already found (PRs, tickets, hours, announcements), so the answers confirm rather than reconstruct the month.

- Qual foi a maior conquista do mês?
- Qual problema você resolveu?
- Que feedback você recebeu?
- O que você aprendeu?
- O que você quer melhorar?

In the same message, list metrics that are still `[MÉTRICA A CONFIRMAR]` and ask the user to confirm a number, mark it as an estimate, or leave the placeholder. Include the Teams, Outlook, and calendar paste request when [references/sources.md](references/sources.md) says to.

Done when each of the five questions has an answer or an explicit skip, and each listed metric has a mark.

## 4. Draft

Follow [references/month-template.md](references/month-template.md). Group related inbox bullets and tool evidence into conquistas. Write Ação, Impacto, Métrica, and Evidência on each.

Write two or three CV bullets in the file, Brazilian Portuguese, one sentence each, impact first, metric mark included. Propose those same bullets again in the closing reply.

A re-run keeps every `confirmada` line and the whole `## Notas do usuário` section from the sanitized file.

Write this draft to `companies/<slug>/achievements/YYYY-MM.md` before the sanitization pass.

Done when the draft matches the template, every inbox bullet is promoted or listed under `## Inbox não promovido`, every metric has one of the three marks, and the raw file is on disk.

## 5. Sanitize and save

Run the sanitization pass. After the user accepts, write `sanitized/<slug>/achievements/YYYY-MM.md`.

Done when the sanitized file on disk equals the accepted text.

## 6. Hand over

Print the slug, both file paths, the two or three CV bullets, every remaining `[MÉTRICA A CONFIRMAR]`, and one commit message, for example `Registra conquistas de YYYY-MM (<slug>)`. The commit names only the sanitized file.

When the user asks about a past employer, point at `experience-backfill`.
