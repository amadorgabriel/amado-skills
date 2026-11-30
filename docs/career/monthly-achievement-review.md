# monthly-achievement-review

## O que faz

Fecha um mês de uma empresa (slug padrão `codurance-protege`) em `sanitized/<slug>/achievements/AAAA-MM.md`. O rascunho cru fica em `companies/<slug>/achievements/AAAA-MM.md` e as fontes em `companies/<slug>/sources/`. Junta o inbox com as fontes que existirem na máquina (Jira, Confluence, GitHub, Teams, Outlook, calendário, transcrições do Whisper Flow, Slack da Codurance, Gmail, cursos e horas do Memento). Fonte ausente é pulada e registrada na seção Fontes.

Em seguida faz cinco perguntas (maior conquista, problema resolvido, feedback, aprendizado, o que melhorar) e condensa em Ação + Impacto + Métrica + Evidência. Métrica só entra como confirmada, estimada ou `[MÉTRICA A CONFIRMAR]`. Números que ninguém informou não aparecem.

Antes de gravar, um passe tira nomes confidenciais do cliente, código, segredos e dados pessoais de outras pessoas, e mostra o diff. A skill também propõe dois ou três bullets de CV e uma mensagem de commit.

## Quando usar

- **Modo de invocação:** explícita (`/monthly-achievement-review`). O dia previsto é o dia 26.
- **Use quando:** o mês está maduro o bastante para virar registro de carreira.
- **Durante o mês:** use [achievement-inbox](./achievement-inbox.md).
- **A cada três meses:** use [quarterly-rollup](./quarterly-rollup.md).
- **Empresa anterior:** use [experience-backfill](./experience-backfill.md), que grava `sanitized/<slug>/profile.md`.

## Dúvidas comuns

**Ela inventa métrica quando a fonte não tem número?**
Não. O campo fica `[MÉTRICA A CONFIRMAR]`, ou `estimada` se você disser que é estimativa. `confirmada` cita a fonte.

**O que acontece com Teams e Outlook sem conector?**
A skill pede, na mesma mensagem das cinco perguntas, para colar ou exportar. `pular` segue sem essas fontes.

**O inbox some depois da revisão?**
Não. Ele continua cru. Cada bullet do mês entra numa conquista ou na lista "Inbox não promovido".

**Posso rodar de novo?**
Sim. Linhas marcadas `confirmada` e a seção "Notas do usuário" permanecem. O diff mostra o resto antes de gravar.

## Está funcionando se

- Existe `sanitized/<slug>/achievements/AAAA-MM.md` com as seções do modelo, em português, e o rascunho cru em `companies/<slug>/achievements/AAAA-MM.md`.
- Cada conquista tem Ação, Impacto, Métrica e Evidência, e a métrica está marcada.
- A seção Fontes diz `coletado`, `vazio` ou `ausente` para cada fonte.
- O passe de sanitização mostrou o diff e só então gravou.
- A resposta traz dois ou três bullets de CV e uma mensagem de commit, sem commitar sozinha.
