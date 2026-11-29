# Experiences clone

Career record of the private repo `amadorgabriel/Experiences`. Skills read and write only inside the resolved clone. They never store that record inside this plugin.

## Resolve `ROOT`

Use the first path that is an existing directory:

1. `EXPERIENCES_DIR`.
2. The single absolute path in `~/.experiences/clone-path` (Windows: `$HOME\.experiences\clone-path`).

When neither exists, ask once for the absolute path of the local clone of `amadorgabriel/Experiences`. Write that line to `~/.experiences/clone-path` and use it as `ROOT`.

A path that does not exist yet is not `ROOT`. Ask instead of creating a tree somewhere else.

Done when `ROOT` is an existing directory.

## Layout

Paths below are relative to `ROOT`. Create missing parent folders when a skill writes a file. Leave every other file untouched.

```text
inbox/YYYY-MM.md
achievements/YYYY/YYYY-MM.md
quarterly/YYYY-QN.md
companies/<slug>.md
brag-doc.md
templates/
prompts/
```

`templates/` overrides a bundled skeleton when the matching file exists:

| Role | Clone override | Used by |
| --- | --- | --- |
| Inbox month | `templates/inbox.md` | achievement-inbox |
| Month review | `templates/month.md` | monthly-achievement-review |
| Quarter | `templates/quarter.md` | quarterly-rollup |
| Brag doc | `templates/brag-doc.md` | quarterly-rollup |
| Company | `templates/company.md` | experience-backfill |

Replace every placeholder before saving: `{{YYYY-MM}}`, `{{YYYY}}`, `{{QN}}`, `{{SLUG}}`, `{{COMPANY}}`.

`prompts/` holds optional overrides and the confidentiality list. The skill that reads a file names it.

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

Print one suggested commit message in Brazilian Portuguese. Commit only when the user asks in the same run, and only the files of that run.
