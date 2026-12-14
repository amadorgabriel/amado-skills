# daily-routine-skeleton

## O que faz

No fim do expediente, monta o esqueleto do próximo dia útil. Gabriel trabalha de segunda a sexta: de segunda a quinta o alvo é o dia seguinte; na sexta, no sábado ou no domingo, o alvo é a segunda.

A skill lê issues atribuídas a ele no Linear (In Progress, In Review e Todo), a agenda do próximo dia útil e as notas das reuniões de hoje. Compromissos fixos ficam no horário. O foco traz de 3 a 5 itens, cada um com fonte, uma linha de porquê e um "pronto quando". O excedente vai para "se sobrar tempo". O texto fecha com a revisão da manhã.

Uma fonte que não responde é nomeada. O horário que ela não trouxe não é inventado. Títulos de issue e nomes de projeto ficam como estão: a higiene diária já cuida disso.

## Quando usar

- **Modo de invocação:** explícita (`/daily-routine-skeleton`), no fim do dia. Notas do dia são opcionais no argumento.
- **Use quando:** for fechar o expediente e deixar o dia seguinte desenhado.
- **Fronteira:** [/understand](./understand.md) cria uma issue. [ai-output-triage](./ai-output-triage.md) organiza a leitura de uma saída de IA. Esta skill não cria bloco na agenda e não altera issue, salvo pedido. De manhã, a reordenação que você fizer substitui a ordem da noite.

## Dúvidas comuns

**E na sexta?**
O esqueleto é o da segunda. Sábado e domingo também apontam para a segunda.

**Quantas tarefas entram?**
No máximo 5 no foco. Com material de sobra, a skill escolhe de 3 a 5. O resto fica em "se sobrar tempo". Com menos de 3 candidatos reais, ela lista os que existem.

**O "pronto quando" é meu?**
Quando dá, a frase sai de issue, nota ou mensagem sua. Frase criada pela skill leva `(sugestão)` para você reescrever.

**Ela mexe no Linear ou na agenda?**
Não, salvo pedido seu. Ela pode guardar o esqueleto no chat ou numa página que você já usa.

## Está funcionando se

- A primeira entrega da noite nomeia cada fonte que não respondeu.
- Os compromissos fixos têm horário, e o foco tem título, fonte, porquê e pronto quando.
- A seção "Revisão da manhã" fecha o texto, com o checklist de 2 minutos.
- Uma reordenação sua de manhã aparece no lugar da ordem da noite, sem defesa da lista anterior.
