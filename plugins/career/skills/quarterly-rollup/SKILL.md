---
name: quarterly-rollup
description: >-
  Reads three sanitized monthly files for one company slug (default
  codurance-protege), writes sanitized/quarterly/YYYY-QN.md with themes,
  top achievements, and skills growth, and updates sanitized/brag-doc.md
  with the best STAR-ready items. Explicit invocation only. Run every
  three months.
disable-model-invocation: true
argument-hint: "[YYYY-QN]"
---

# Quarterly rollup

Condense three sanitized month files into `sanitized/quarterly/YYYY-QN.md` and refresh that quarter's section in `sanitized/brag-doc.md`.

Resolve the clone in [../../references/clone.md](../../references/clone.md). Copy metric marks as written; the rules are [../../references/metrics.md](../../references/metrics.md). Save through [../../references/sanitize.md](../../references/sanitize.md). Shapes: [references/quarter-template.md](references/quarter-template.md).

A missing month is filled by [monthly-achievement-review](../monthly-achievement-review/SKILL.md). This skill only reads month files.

## 1. Choose the quarter

The argument `YYYY-QN` wins (`2026-Q4`). With no argument, use the quarter that contains the clock's month when that month is March, June, September, or December and the day is 26 or later. Otherwise use the most recently finished quarter.

Quarters are Q1 (January through March), Q2 (April through June), Q3 (July through September), and Q4 (October through December). In January, April, July, and October the finished quarter is the previous one, and January rolls up Q4 of the previous year. The file name is `sanitized/quarterly/YYYY-QN.md` (for example `sanitized/quarterly/2026-Q4.md`).

Resolve the slug in [../../references/clone.md](../../references/clone.md). Say the quarter and the slug in the first line. A correction replaces either one before reading.

Done when the slug, the three month keys, and both output paths are fixed.

## 2. Read the months

Read each `sanitized/<slug>/achievements/YYYY-MM.md`. List any missing file and tell the user to run `monthly-achievement-review` for that month and slug. Continue with the files that exist. When none exist, stop.

Done when every existing month file has been read and every missing one is named.

## 3. Draft both files

Follow [references/quarter-template.md](references/quarter-template.md).

Themes, top achievements, and skills growth come from the month files. The brag doc receives at most three STAR items for this quarter. Ask once which three, when the candidates exceed three and the user has not chosen.

Done when both drafts follow the template and each STAR result carries the month file's metric mark.

## 4. Sanitize and save

One sanitization pass over both drafts, then one accept. Write `sanitized/quarterly/YYYY-QN.md` and `sanitized/brag-doc.md`. The brag section heading stays `## YYYY-QN`.

Done when both files on disk equal the accepted text.

## 5. Hand over

Print both paths and one commit message, for example `Atualiza rollup YYYY-QN e brag doc`.
