# Month sources

Collect the target month, then draft. A missing tool, command, or path skips that source. Record one status per source: `coletado` (with a count), `vazio`, or `ausente` (with the first line of the error when a command failed). Continue after every skip.

The month window is local: `YYYY-MM-01` inclusive through the first instant of the next month. `START` is `YYYY-MM-01`, `END` is the last calendar day, `NEXT` is the first day of the next month.

Use the `gh` login already configured on the machine. A failed `gh` or `jira` command ends that source.

Optional files in `docs/prompts/` override a probe when they exist. Read them before probing that source. Write the collected notes for the month to `companies/<slug>/sources/YYYY-MM.md`, including each status. That directory is the raw source store.

## Inbox

Read `companies/<slug>/inbox/YYYY-MM.md`. A missing file is `vazio`.

## Jira

Tickets whose status category became Done in the window and that are assigned to the current user.

Default JQL:

```text
assignee = currentUser() AND statusCategory CHANGED TO Done DURING ("START", "END")
```

When `docs/prompts/jira-done.jql` exists, use it instead, with `{{START}}`, `{{END}}`, and `{{TODAY}}` replaced.

Probe order:

1. An Atlassian MCP tool in this session whose description runs JQL. Call that tool with the JQL.
2. Otherwise the `jira` CLI:

```bash
jira issue list -q "<jql>" --plain
```

Keep the ticket key and summary. Drop descriptions that are code or logs; the sanitization pass repeats that cut later.

## Confluence

Pages the current user changed in the window.

```text
contributor = currentUser() AND lastmodified >= "START" AND lastmodified < "NEXT"
```

Use an Atlassian MCP tool that searches Confluence, or a `confluence` / `jira` command that accepts CQL when one is on the machine. Otherwise `ausente`. Keep title and a short page reference.

## GitHub

Pull requests the user authored and merged, pull requests the user reviewed, and commits the user authored. Review dates are not in the search payload: keep a reviewed PR when `updatedAt` falls in the window and label it `revisão (atualização do PR na janela)`.

```bash
gh search prs --author=@me --merged --merged-at=START..END --limit=50 --json repository,number,title,url,updatedAt
gh search prs --reviewed-by=@me --updated=START..END --limit=50 --json repository,number,title,url,updatedAt
gh search commits --author=@me --committer-date=START..END --limit=50 --json repository,sha,url,commit
```

Cluster commits and PRs into themes before the draft. The Fontes line stores counts plus up to five representative refs (`org/repo#n`, short sha). The conquista's Evidência field holds the refs that support that item.

## Teams, Outlook, and calendar

Use an MCP tool in this session when its description covers Teams messages, Outlook mail, or calendar events for the window. Collect delivery, feedback, announcements, and meetings the user attended.

When no such tool exists, mark `teams`, `outlook`, and `calendar` as `ausente` and ask once, inside the guided-question message: paste or export the Teams messages, Outlook mail, and calendar blocks from the month that show delivery, feedback, or an announcement. `pular` leaves the three sources `ausente`.

A paste moves the source to `coletado`.

## Whisper Flow transcripts

Read text files from the first directory that exists:

1. `TRANSCRIPTS_DIR`
2. The single path in `docs/prompts/transcripts-path`

Keep files whose name or last-modified time falls in the window. Pull decisions, feedback, and commitments attributed to the user. Other people's personal data is removed in the sanitization pass.

## Codurance Slack

Use a Slack tool in this session when one exists. When `docs/prompts/slack-channels.md` lists channels, search those. Otherwise use workspace search for the window. Keep announcements, kudos, and training notes that involve the user. A tool that requires a channel and has no list is `ausente`.

## Gmail

Use a Gmail tool in this session when one exists. Search the window for announcements, recognition, and course mail (Codurance, treinamento, certificado). Keep subject, date, and one-line relevance.

## Courses

Use a training-platform tool in this session when one exists, or read an export path in `docs/prompts/courses-path`. Keep completed courses and dates in the window.

## Memento

Use a Memento tool, or an export path in `docs/prompts/memento-path`, or `MEMENTO_EXPORT`. Copy hour totals the export already shows, per project or client label. A missing total is not calculated later; the metric stays `[MÉTRICA A CONFIRMAR]`.
