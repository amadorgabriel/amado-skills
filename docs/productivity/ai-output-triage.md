# ai-output-triage

## O que faz

Separa uma saída gerada por IA (relato de agente, resumo de PR, resposta longa, plano ou mudança de código) em três blocos: o que mudou, o que você precisa revisar e o que pode ignorar. A primeira resposta traz só o bloco do que revisar, em lista numerada de uma linha por item, mais a contagem dos outros dois.

Cada bloco e cada aprofundamento pede uma frase no formato "entendi isso, faço aquilo". O bloco seguinte espera essa frase ou um pulo explícito. Um pedido abre um item, um nível por vez, em diff e decisão. Código integral e texto integral entram quando você pede. No fim, o resumo é só as suas frases e as decisões que continuam abertas.

## Quando usar

- **Modo de invocação:** o modelo aciona quando você cola ou aponta uma saída de IA, ou quando pede para triar ou revisar essa saída. Também dá para chamar pelo nome.
- **Use quando:** a saída é longa e você quer revisar sem ler tudo de uma vez.
- **Fronteira:** [/understand](./understand.md) transforma um problema numa issue Linear. Esta skill não cria issue. Ela organiza a leitura.

## Dúvidas comuns

**A skill mostra o texto todo?**
A primeira mensagem é a lista do que revisar. Um pedido abre um item, um nível. O texto integral entra com um pedido explícito.

**Onde fica a frase de ancoragem?**
No chat, ou no documento em andamento que você já indicou. A skill não cria arquivo dentro do plugin.

**E se eu quiser pular a frase?**
Um pulo explícito libera o próximo bloco. A decisão que ficou sem frase entra no resumo final como aberta.

## Está funcionando se

- A primeira resposta é uma lista numerada curta, com a contagem dos outros dois blocos.
- Cada resposta seguinte aprofunda um item e pede a frase "entendi isso, faço aquilo".
- O resumo final só tem as suas frases e as decisões em aberto.
