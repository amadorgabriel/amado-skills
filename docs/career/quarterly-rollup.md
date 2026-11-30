# quarterly-rollup

## O que faz

Lê os três arquivos `sanitized/<slug>/achievements/AAAA-MM.md` de um trimestre (slug padrão `codurance-protege`) e grava `sanitized/quarterly/AAAA-QN.md` com temas, principais conquistas e crescimento de competência. Atualiza `sanitized/brag-doc.md` com até três itens prontos para entrevista, no formato STAR (Situação, Tarefa, Ação, Resultado), na seção `## AAAA-QN`.

As métricas são copiadas dos meses, com a mesma marca (confirmada, estimada ou placeholder). O passe de sanitização mostra o diff dos dois arquivos antes de gravar.

## Quando usar

- **Modo de invocação:** explícita (`/quarterly-rollup`). Rode a cada três meses, no fim de março, junho, setembro ou dezembro.
- **Use quando:** os três meses já tiverem arquivo em `sanitized/<slug>/achievements/`, ou quando você aceitar seguir com os meses que existirem.
- **Para produzir um mês que falta:** use [monthly-achievement-review](./monthly-achievement-review.md). Esta skill não escreve o arquivo mensal.

## Dúvidas comuns

**E se um mês não foi fechado?**
A skill nomeia o arquivo ausente, indica a revisão mensal e segue com os meses que existem. Sem nenhum mês, ela para.

**O brag doc inteiro é reescrito?**
Só a seção daquele trimestre. As outras seções ficam como estão. Na primeira vez, o arquivo é criado.

**Quantos itens vão para o brag doc?**
No máximo três. Se houver mais candidatos e você não tiver escolhido, a skill pergunta uma vez.

## Está funcionando se

- `sanitized/quarterly/AAAA-QN.md` cita os arquivos mensais lidos e nomeia os que faltaram.
- Cada conquista principal repete a métrica do mês, sem número novo.
- `sanitized/brag-doc.md` tem a seção `## AAAA-QN` em STAR, e o restante do arquivo permaneceu.
- O diff foi mostrado antes de gravar, e a resposta sugere uma mensagem de commit.
