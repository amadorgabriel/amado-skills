# Sanitization pass

Run this pass on monthly, quarterly, and backfill drafts before any of those files are written. The inbox capture does not run it.

The pass keeps the user's own work, employers, public tools, and evidence keys. It removes client-confidential material, source code, secrets, and personal data of other people.

## Denylist

`companies/<slug>/confidencial.md` in the clone, one term per line. `<slug>` is the company slug of this run.

```markdown
- NomeDoCliente: cliente
- CodinomeInterno: projeto interno
```

The text before the colon is the term. The text after it is the substitute.

When the file is missing, ask once, in the same message that asks to save: which client names, internal project codenames, and other people's names must leave the text, and what to write instead. Write the file from the answer. An answer of "nenhum" still creates the file, with a line saying there are no extra terms.

Match each term case-insensitively, as a whole word or as a full phrase. Substitute from the same line. The denylist file is not copied into achievement files.

Employer names and the user's own name stay, including names under `companies/`.

## Remove

- Fenced or indented source code, diffs, stack traces, and SQL. Substitute `[código removido]`.
- Tokens, keys, passwords, connection strings, and private keys. Substitute `[segredo removido]`.
- E-mails, phone numbers, government ids, home addresses, and other people's pay, health, or performance reviews. When the story needs the kind of datum, name the kind ("removi um e-mail de um log") and drop the value.
- Internal hostnames and URLs. Keep a short evidence key already present (`PR #123`, `PROJ-456`, commit `abc1234`). Otherwise substitute `[link interno removido]`.

Public tool names stay (Jira, GitHub, Teams, Slack).

## Sweep, diff, save

1. When `companies/<slug>/confidencial.md` is missing, create it as described above, then continue.
2. Rewrite the draft until a full reread finds no denylist term, no code block, no secret, and no item from the remove list.
3. Show a sanitization diff: the draft before this pass against the draft after it. Say when the pass changed nothing.
4. When the sanitized target already exists, also show the unified diff of the accepted text against that file. For a quarter run, show that diff for `sanitized/quarterly/YYYY-QN.md` and for `sanitized/brag-doc.md`.
5. Wait. On edits, apply them, sweep again, and show the diffs again.
6. Write the accepted text under `sanitized/`. The monthly raw draft is the separate file `companies/<slug>/achievements/YYYY-MM.md`, written before this diff. Do not write another draft beside the sanitized file.

On a re-run, keep every existing line marked `confirmada` and the whole `## Notas do usuário` section, including when that section is empty.

Done when the bytes on disk equal the accepted text.
