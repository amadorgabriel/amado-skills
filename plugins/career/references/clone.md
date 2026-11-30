# career-data clone

Career record of the private repo `amadorgabriel/career-data`. Skills read and write only inside the resolved clone. They never store that record inside this plugin.

## Resolve `ROOT`

Use the first path that is an existing directory:

1. `CAREER_DATA_DIR`.
2. The single absolute path in `~/.career-data/clone-path` (Windows: `$HOME\.career-data\clone-path`).
3. `EXPERIENCES_DIR`.
4. The single absolute path in `~/.experiences/clone-path` (Windows: `$HOME\.experiences\clone-path`).

When none of these exist, ask once for the absolute path of the local clone of `amadorgabriel/career-data`. Write that line to `~/.career-data/clone-path` and use it as `ROOT`.

A path that does not exist yet is not `ROOT`. Ask instead of creating a tree somewhere else.

Done when `ROOT` is an existing directory.

## Company slug

Known slugs, in this order:

| Slug | Names that map to it |
| --- | --- |
| `codurance-protege` | Codurance, Protege, cliente atual. This is the default. |
| `spott` | Spott |
| `etiqueta-certa` | Etiqueta Certa |
| `senai-istic` | SENAI, ISTIC |

Resolve the slug in this order:

1. A known slug the user already wrote.
2. A name in the table.
3. Otherwise `codurance-protege`.

Say the slug before writing. On a monthly or quarterly run, say it in the first line, with the month or quarter. A correction replaces it before any write. A name that matches none of the four is one question: which slug, in kebab-case. On the inbox, that question counts toward the two-question cap.

## Layout

Paths below are relative to `ROOT`. `<slug>` is the slug from the section above. Create missing parent folders when a skill writes a file. Leave every other file untouched.

Raw files. The data repo gitignores them. Skills still write them. A suggested commit never includes them.

```text
companies/<slug>/inbox/YYYY-MM.md
companies/<slug>/achievements/YYYY-MM.md
companies/<slug>/sources/
companies/<slug>/confidencial.md
```

Sanitized files. These are the ones a commit may include.

```text
sanitized/<slug>/achievements/YYYY-MM.md
sanitized/quarterly/YYYY-QN.md
sanitized/brag-doc.md
sanitized/<slug>/profile.md
```

`docs/templates/` overrides a bundled skeleton when the matching file exists:

| Role | Clone override | Used by |
| --- | --- | --- |
| Inbox month | `docs/templates/inbox.md` | achievement-inbox |
| Month review | `docs/templates/month.md` | monthly-achievement-review |
| Quarter | `docs/templates/quarter.md` | quarterly-rollup |
| Brag doc | `docs/templates/brag-doc.md` | quarterly-rollup |
| Company profile | `docs/templates/company.md` | experience-backfill |

Replace every placeholder before saving: `{{YYYY-MM}}`, `{{YYYY}}`, `{{QN}}`, `{{SLUG}}`, `{{COMPANY}}`.

When `docs/schema/frontmatter.md` exists, its keys are the frontmatter contract. The bundled skeleton's keys apply when that file is missing.

`docs/prompts/` holds optional source overrides: `jira-done.jql`, `transcripts-path`, `slack-channels.md`, `courses-path`, `memento-path`. The confidentiality list is `companies/<slug>/confidencial.md`, not a file under `docs/prompts/`.

## Clock

Read the local date and time from the system clock on every run.

```powershell
Get-Date -Format 'yyyy-MM-dd HH:mm'
```

```bash
date '+%Y-%m-%d %H:%M'
```

Month keys, quarter keys, and "today" all use that local calendar.

## Files written into the clone

Brazilian Portuguese. Headings of a bundled template stay as written. A clone template's headings win when that template is the one applied.

## Commit

Print one suggested commit message in Brazilian Portuguese. Commit only when the user asks in the same run, and only paths under `sanitized/`.
