# understand

## O que faz

Transforma uma descrição livre de um problema em uma única issue no Linear, na coluna Backlog do projeto certo. Antes de criar, a skill resume o problema em uma frase, pergunta só o que falta, escolhe o projeto, procura issues parecidas e confere o rascunho contra o documento `contrato de issues` (time `work`, https://linear.app/amadorgabriel/document/contrato-de-issues-f2af0c18806b).

A issue sai no idioma da mensagem de quem chamou. Os títulos das seções ficam os do modelo: Problema, Contexto, Critérios de aceite, Fora do escopo e, quando houver nota, Notas técnicas.

## Quando usar

- **Modo de invocação:** explícita (`/understand`, com a descrição do problema).
- **Use quando:** um problema ainda não está escrito como issue.
- **Fronteira:** a issue fica em Backlog. Uma skill futura transforma itens do Backlog em histórias na coluna Todo. Esta skill não faz essa passagem.

## Dúvidas comuns

**Quantas perguntas são?**
No máximo três, e só sobre o que ainda falta: quem é afetado, onde acontece e o que conta como resolvido. A escolha do projeto, a checagem de duplicata e o OK final são passos separados.

**A issue nasce na hora?**
O rascunho aparece primeiro. A skill cria a issue depois de um OK explícito, com status Backlog, e devolve o link.

**E se já existir uma issue igual?**
A skill mostra as parecidas no projeto (identificador, título, status e link). Se for a mesma, ela para e devolve o link da que já existe.

**Onde está o contrato de título, projeto e travessão?**
No documento do Linear `contrato de issues`, no time `work`: https://linear.app/amadorgabriel/document/contrato-de-issues-f2af0c18806b. Ele é a fonte da verdade. O título fica em kebab-case minúsculo, o nome do projeto em minúsculas, e o texto não leva travessão (U+2014) nem meia-risca (U+2013). Hífen simples em palavra composta e no título continua válido.

## Está funcionando se

- A primeira resposta traz o problema em uma frase.
- O rascunho tem título em kebab-case minúsculo, projeto em minúsculas e as seções do modelo.
- O título e o corpo não contêm travessão nem meia-risca.
- A issue só aparece no Linear depois do OK, na coluna Backlog, e a resposta traz o link.
