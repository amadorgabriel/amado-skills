---
name: monthly-achievement-review
description: >-
  Monthly achievement review for the Experiences clone: collects the month
  from the inbox and from work tools that are present, asks five reflection
  questions, writes achievements/YYYY/YYYY-MM.md as Ação + Impacto +
  Métrica + Evidência, sanitizes the draft, and proposes two or three CV
  bullets. Explicit invocation only. Run on day 26.
disable-model-invocation: true
argument-hint: "[YYYY-MM]"
---

# Monthly achievement review

Turn one month of work into `achievements/YYYY/YYYY-MM.md`. Numbers follow [../../references/metrics.md](../../references/metrics.md). The save follows [../../references/sanitize.md](../../references/sanitize.md).

Past employers are a separate interview: [experience-backfill](../experience-backfill/SKILL.md). This run does not write `companies/`.

## 1. Resolve the clone and the month

Resolve `ROOT` in [../../references/clone.md](../../references/clone.md).

The argument `YYYY-MM` is the target month. With no argument: on local day 26 or later, use the current month; before day 26, use the previous month when its achievement file is missing, otherwise the current month.

Say the chosen month in the first line of the run. A correction from the user replaces it before collection starts.

Done when the month key and the path `achievements/YYYY/YYYY-MM.md` are fixed.

## 2. Collect

Follow [references/sources.md](references/sources.md) for every source. Read an existing month file before drafting.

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

A re-run keeps every `confirmada` line and the whole `## Notas do usuário` section.

Done when the draft matches the template, every inbox bullet is promoted or listed under `## Inbox não promovido`, and every metric has one of the three marks.

## 5. Sanitize and save

Run the sanitization pass. After the user accepts, write `achievements/YYYY/YYYY-MM.md`.

Done when the file on disk equals the accepted text.

## 6. Hand over

Print the file path, the two or three CV bullets, every remaining `[MÉTRICA A CONFIRMAR]`, and one commit message, for example `Registra conquistas de YYYY-MM`.

When the user asks about a past employer, point at `experience-backfill`.
