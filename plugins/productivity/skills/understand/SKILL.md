---
name: understand
description: >-
  Turn one free-form problem into a single Linear issue in Backlog on the
  right project. Explicit invocation only (/understand).
disable-model-invocation: true
argument-hint: "[problem description]"
---

# Understand

`/understand <problem>` files one Linear issue in **Backlog**. Write the title and the section bodies in the language of the user's message (often Brazilian Portuguese). Keep the section headings from the template.

A later skill turns Backlog items into Todo stories. This skill leaves the issue in Backlog.

Columns on every team: Backlog, Todo, In Progress, In Review, Done, Canceled.

The Linear workspace document `contrato de issues` (team `work`, https://linear.app/amadorgabriel/document/contrato-de-issues-f2af0c18806b) is the source of truth for the title, the project name, and the dash rules. Open that document when the Linear MCP can. When it states a stricter rule, follow the document.

Use the connected Linear MCP for every Linear read and write. When it is not connected, stop and say so.

## 1. Understand

Restate the problem in one sentence, in the user's language.

Then ask at most three questions, one for each gap still open: who is affected, where it happens, what solved looks like. Skip a question the message already answers. Send that message and wait.

When the invocation has no problem text, ask only for the problem and wait. The three questions come in the next message, after the problem is known.

When nothing is missing, continue to Locate in the same turn.

Done when the one-sentence restatement exists and each of the three points is answered or explicitly skipped.

## 2. Locate

List the teams and the projects, including later pages while a next page exists. Suggest one existing project and the team that owns it, with one line on why it fits.

When one project and one team fit, continue to Avoid duplicates in the same turn. When a project belongs to more than one team, ask which team. When two projects fit, or none fits, ask which project to use and wait. The issue joins an existing project.

Done when one project and one team are chosen.

## 3. Avoid duplicates

Search issues in that project for the distinctive words of the problem. When the search returns matches, show up to five (identifier, title, status, link) and ask whether this is the same problem. Wait.

When the user says it is the same, stop and return that issue's link.

When the user says it is new, continue. Put a related issue in **Contexto** when the user pointed at one.

When the search returns nothing, say so and continue in the same turn.

Done when the user has called it a new problem, the search was empty, or the run has stopped on an existing link.

## 4. Draft

Write a single issue.

- Title: lowercase ASCII kebab-case in the user's language, as in `corrigir-login-expirado`. Fold each accented letter to its ASCII base (`ç` to `c`, `ã` to `a`, `é` to `e`). Separate words with one hyphen. No spaces.
- Project: the chosen project's name in lowercase.
- Team: the chosen team.
- Status: Backlog.
- Body, in this order. Omit **Notas técnicas** when there is no technical note.

**Problema**
What happens, and why it matters.

**Contexto**
Links, repo, and where it shows up. Include only what the user supplied or what you opened.

**Critérios de aceite**
A checklist a reader can verify. Each item is a checkbox.

**Fora do escopo**
What this issue leaves out. When the user named nothing, one honest line is enough.

**Notas técnicas**
Optional.

Done when the title is lowercase kebab-case and every required section has content.

## 5. Contract check

Check the title, the project name, and the body before the user sees them. `contrato de issues` (team `work`, https://linear.app/amadorgabriel/document/contrato-de-issues-f2af0c18806b) is the source of truth. Read it in this step when it is not open yet.

- No em dash (U+2014) and no en dash (U+2013). Use a comma, a period, a colon, parentheses, or a plain hyphen (U+002D). A plain hyphen in a compound word or in the kebab-case title passes.
- The title is lowercase ASCII kebab-case.
- The project name is lowercase.

Rewrite until every check passes. When the document cannot be opened, keep these checks and say so in the message that shows the draft.

Done when the draft passes the document's rules and the checks above.

## 6. Confirm and create

Show the project (lowercase), the team, the status Backlog, the title, and the body. Ask for an explicit OK. That message ends the turn.

Create only after the user accepts the draft that passed the contract check. When they change the text, run the contract check again and show the revision. Create in that turn only when the same message accepts the revised text.

Create with the Linear MCP: team, the project id from the list, title, description, and state `Backlog`. Leave assignee, priority, labels, and cycle unset. When the name `Backlog` does not resolve, use the team's status named Backlog.

When create fails, show the error and the draft, and wait. Reply to a success with the new issue's link.

Done when the reply contains that link, or the run already stopped on an existing issue.
