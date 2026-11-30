# experience-backfill

## O que faz

Conduz uma autoentrevista sobre uma empresa e grava `sanitized/<slug>/profile.md` no clone de `amadorgabriel/career-data`. Os slugs conhecidos são `codurance-protege` (padrão), `spott`, `etiqueta-certa` e `senai-istic`. O arquivo traz contexto, de três a cinco conquistas em Ação + Impacto + Métrica + Evidência, um bloco STAR por conquista e dois ou três bullets de CV.

Vale para emprego passado, fora do alcance do Jira e do GitHub atuais. A skill escreve só o que você responder; o que faltar fica `[A CONFIRMAR]`. O passe de sanitização mostra o diff antes de gravar.

## Quando usar

- **Modo de invocação:** explícita (`/experience-backfill`, com o nome da empresa se quiser).
- **Use quando:** for registrar uma empresa que não entra no inbox do mês corrente.
- **Para o mês atual no cliente:** use [monthly-achievement-review](./monthly-achievement-review.md). O rollup lê os meses já sanitizados, não o inbox cru.

## Dúvidas comuns

**Quantas perguntas são?**
Uma mensagem com papel, período, contexto, conquistas, competências e o que você repetiria. Uma segunda mensagem só aparece para marcar a métrica das duas conquistas mais fortes.

**O nome da empresa é apagado na sanitização?**
Não. Empregadores ficam no arquivo. O passe tira código, segredos, dados de outras pessoas e os termos da lista `companies/<slug>/confidencial.md`.

**Posso completar depois?**
Sim. Rodar de novo no mesmo slug atualiza o arquivo e preserva métricas `confirmada` e as notas do usuário.

## Está funcionando se

- Existe `sanitized/<slug>/profile.md`, com um slug da lista (ou um slug confirmado por você).
- Cada conquista tem o par STAR com o mesmo título.
- Nenhuma frase descreve um projeto que você não contou.
- O diff foi aceito antes de gravar, e a resposta traz os bullets de CV e uma mensagem de commit.
