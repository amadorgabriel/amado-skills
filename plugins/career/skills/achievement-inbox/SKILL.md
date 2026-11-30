---
name: achievement-inbox
description: >-
  Appends one timestamped achievement bullet to
  companies/<slug>/inbox/YYYY-MM.md in the career-data clone, with an
  optional tag and evidence link. Use when the user says "anota conquista"
  or "inbox de conquistas" (capture), or asks for "scan do dia" (today's
  merged pull requests and Jira tickets moved to done). Default slug is
  codurance-protege.
argument-hint: "[texto da conquista | scan do dia]"
---

# Achievement inbox

Capture one achievement during the month. Speed beats completeness: at most two questions, then write.

Resolve the clone and the company slug in [../../references/clone.md](../../references/clone.md). The month file is `companies/<slug>/inbox/YYYY-MM.md` for the clock's current month.

## Branch

- **Scan:** the user asked for `scan do dia`, or the argument is that phrase. Follow Scan.
- **Capture:** every other invocation. Follow Capture.

## Capture

The achievement text is the user message after the trigger phrase, or the skill argument. A `[tag]` and a URL or ticket key in that text are the optional tag and the evidence link. Strip the trigger phrase from the bullet.

When the text already states the achievement, append it and stop.

When the message is only the trigger, ask once: "O que você quer registrar? Tag e link são opcionais." A second question is allowed only when that answer still has no achievement: "Qual foi a conquista, em uma frase?" After two questions without an achievement, write nothing and stop.

Done when one bullet was appended, or when two questions produced no achievement and nothing was written.

## Scan

Collect today's local date, then the two lists. A failed command is an empty list plus one line naming the failure.

Merged pull requests authored by the authenticated user:

```bash
gh search prs --author=@me --merged --merged-at=YYYY-MM-DD --limit=20 --json repository,number,title,url
```

Jira tickets assigned to the current user whose status category became Done today. Use an Atlassian MCP tool that runs JQL when one is in the session. Otherwise:

```bash
jira issue list -q 'assignee = currentUser() AND statusCategory CHANGED TO Done AFTER startOfDay()' --plain
```

When `docs/prompts/jira-done.jql` exists, use that JQL with `{{TODAY}}` set to the local date.

Show the combined list numbered. Ask once: "Quais itens entram no inbox? Responda com os números e, se quiser, uma frase por item." An empty choice keeps nothing.

When both sources failed, say so and stop. When both succeeded and the lists are empty, say that today is empty and stop. A scan ends in that reply. A capture starts only when the user sends one.

Done when each kept item is a bullet and items the user left out are absent.

## Append

When `companies/<slug>/inbox/YYYY-MM.md` is missing, create it from `docs/templates/inbox.md` in the clone, or from [references/inbox-template.md](references/inbox-template.md). Substitute `{{YYYY-MM}}`. When `docs/schema/frontmatter.md` exists, its keys are the frontmatter.

Append after the existing body. Preserve every existing line.

```markdown
- YYYY-MM-DD HH:mm [tag] Texto da conquista. Evidência: REF
```

Timestamp comes from the clock. A tag is one token; turn spaces into hyphens. Omit `[tag]` when there is no tag. Omit `Evidência:` when there is no link. Evidence is the short ref the user gave (`PR #n`, `PROJ-123`, `org/repo#n`) or the URL they pasted.

When the same `Evidência:` value is already in the file, skip that bullet and name it in the reply.

This file stays raw. The monthly review sanitizes what it promotes.

Done when each new bullet is at the end of `companies/<slug>/inbox/YYYY-MM.md` and every previous line is unchanged.

## Reply

Reply with the slug, the file path, and the bullets written. Stop.
