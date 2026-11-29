# achievement-inbox

## O que faz

Acrescenta um bullet com data e hora em `inbox/AAAA-MM.md`, no clone local de `amadorgabriel/Experiences`. O bullet pode levar uma tag e um link de evidência. Se o arquivo do mês não existe, a skill cria a partir de `templates/inbox.md` nesse clone ou do modelo que vem com a skill.

No modo scan do dia, lista os pull requests mergeados hoje (`gh`) e os tickets Jira que passaram para done, e grava só os itens que você escolher.

A captura pede no máximo duas perguntas, e nenhuma quando a frase já traz a conquista. O inbox fica cru: a sanitização acontece na revisão mensal.

## Quando usar

- **Modo de invocação:** o modelo aciona ao ouvir "anota conquista", "inbox de conquistas" ou "scan do dia". Também dá para chamar pelo nome.
- **Use quando:** quiser registrar uma entrega no meio do mês, em um ou dois minutos.
- **Para fechar o mês:** use [monthly-achievement-review](./monthly-achievement-review.md).
- **Para o diário anonimizado da sessão:** use [diary](../diary/diary.md), que grava em `~/.diary/` e não neste clone.

## Dúvidas comuns

**Onde ela grava?**
No clone configurado por `EXPERIENCES_DIR`. Sem a variável, usa o caminho em `~/.experiences/clone-path`, ou pergunta uma vez e guarda esse arquivo.

**E se o Jira ou o `gh` não estiverem disponíveis no scan?**
A fonte que falhou fica de fora. Se as duas falharem, a skill avisa e para, sem transformar o scan em entrevista.

**Posso repetir o mesmo PR?**
Um bullet com a mesma evidência já presente no arquivo é ignorado, e a resposta diz qual foi.

## Está funcionando se

- O bullet novo está no final de `inbox/AAAA-MM.md`, com a hora do relógio da máquina.
- As linhas anteriores do arquivo continuam iguais.
- A resposta traz o caminho do arquivo e encerra sem uma terceira pergunta.
