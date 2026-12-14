---
name: daily-routine-skeleton
description: >-
  Draft the next workday skeleton at the end of the day. Explicit invocation
  only (/daily-routine-skeleton). Weekdays are Monday to Friday; Friday
  plans Monday.
disable-model-invocation: true
argument-hint: "[notas do dia, opcional]"
---

# Esqueleto do próximo dia útil

`/daily-routine-skeleton` monta o esqueleto do próximo dia de trabalho. Gabriel trabalha de segunda a sexta. De segunda a quinta, o alvo é o dia seguinte. Na sexta, no sábado ou no domingo, o alvo é a segunda.

Use os conectores que estiverem disponíveis. Quando uma fonte não responder, diga o nome dela e siga com as outras. Não preencha o buraco com suposição.

Uma rotina de higiene diária já normaliza títulos (minúsculas com hífen) e nomes de projeto. Esta skill não renomeia issue. Não crie bloco na agenda e não altere issue no Linear, salvo pedido explícito de Gabriel.

## Ramo

- **Manhã:** já existe um esqueleto e Gabriel reordena, corta ou troca itens. Aplique a ordem dele e pare. Essa ordem substitui a da noite.
- **Noite:** qualquer outra chamada. Siga do passo 1.

## 1. Reunir contexto

Três fontes.

**Linear.** Workspace `amadorgabriel`. Os times incluem `personal` e `Work`. Colunas: Backlog, Todo, In Progress, In Review, Done, Canceled. Leia as issues abertas atribuídas a Gabriel em In Progress, In Review e Todo. Deixe Backlog, Done e Canceled de fora.

**Agenda.** Eventos do próximo dia útil, inclusive recorrentes. Blocos fixos conhecidos: "reporte do Pellissari", segundas e quintas, 10:00; almoço, 12:00 às 13:00. Se a agenda confirmar o horário, use o dela. Se a agenda não responder, inclua só o bloco fixo que cai nesse dia, com o rótulo "bloco fixo, agenda indisponível", e diga que a agenda não respondeu.

**Notas de hoje.** Action items e compromissos que Gabriel assumiu nas reuniões de hoje. Use notas ou transcrições conectadas (Notion, Wispr Flow) ou o texto que ele colar.

Pronto quando cada fonte foi lida ou nomeada como indisponível, e a lista de candidatos existe.

## 2. Perguntar só o crítico

Faça no máximo duas perguntas curtas, e só quando faltar algo crítico para ordenar o dia. Exemplos: qual é a prioridade de amanhã, se as fontes não apontam uma; qual é o fim observável, se uma candidata ainda é atividade.

Se nada crítico falta, monte o esqueleto no mesmo turno. Se perguntar, a mensagem termina aí. O esqueleto espera a resposta.

Pronto quando saíram no máximo duas perguntas, ou quando o esqueleto segue sem pergunta.

## 3. Montar o esqueleto

Ordem: compromissos da agenda ancorados no horário, depois o foco por prioridade.

O foco tem no máximo 5 itens. Com candidatos de sobra, escolha de 3 a 5. Com menos de 3 candidatos reais, liste os que existem. Não invente tarefa para completar o número. O que ficou de fora vai para **Se sobrar tempo**, em lista curta.

Cada item de foco traz título, fonte (link da issue no Linear, reunião ou agenda), por que importa em uma linha, e **Pronto quando**. Cada item de **Se sobrar tempo** traz título, fonte e **Pronto quando**.

Não atribua horário novo às tarefas de foco.

### Pronto quando

Obrigatório em toda tarefa do esqueleto, no foco e em **Se sobrar tempo**. A linha diz o fim observável, em uma linha, concreto e verificável. Estado final, não atividade: "PR revisado e comentário postado", não "revisar o PR".

Tarefa sem essa linha fica de fora. Se o fim não cabe numa frase, quebre a tarefa em partes que tenham fim, ou esclareça antes (isso entra nas duas perguntas do passo 2).

Escreva nas palavras de Gabriel, nesta ordem:

1. Texto que ele já escreveu no Linear: **Critérios de aceite**, depois a descrição, o título e os comentários.
2. Notas da reunião ou mensagens dele.

Frase que você monta a partir desse material, em vez de copiar uma frase pronta, leva `(sugestão)`. A sugestão sai do que ele já escreveu, primeiro na issue. Não invente um fim que o texto dele não sustenta.

| Atividade | Pronto quando |
| --- | --- |
| revisar o PR | PR revisado e comentário postado |
| fazer o deploy | deploy feito em staging e link enviado ao Pellissari |
| escrever o plano | plano de rollback escrito na issue |

Pronto quando a agenda está ancorada, o foco cabe no teto, toda tarefa do foco e de **Se sobrar tempo** tem a linha de fim observável, e nenhuma tarefa entrou sem ela.

## 4. Revisão da manhã

Feche com a seção **Revisão da manhã**. Convide Gabriel a reordenar, cortar ou trocar itens de manhã. Checklist de 2 minutos:

1. Isto ainda é a prioridade?
2. O pronto quando ainda vale?
3. Entrou algo de noite?

Quando ele reordenar, cortar ou trocar, aplique essa ordem e pare. Não argumente para restaurar a ordem da noite. Tarefa nova que ele acrescentar também leva **Pronto quando** antes de entrar na lista.

Pronto quando a seção fecha o esqueleto e uma mudança posterior de Gabriel fica no lugar da ordem anterior.

## 5. Oferecer onde guardar

Ofereça uma vez guardar o esqueleto onde ele já guarda a rotina: uma página que ele indicar, ou o chat. Sem lugar indicado, o esqueleto fica no chat. Não crie arquivo no plugin.

Pronto quando a oferta foi feita uma vez, e nada foi criado na agenda nem alterado no Linear sem pedido.

## Exemplo

Sexta à noite. Linear respondeu. A agenda não respondeu. Ele colou: "mando o número de sexta no canal antes do reporte". A issue WOR-14 descreve "escrever o plano de rollback na issue". A WOR-9 traz em Critérios de aceite: "PR revisado e comentário postado".

Agente:

Agenda indisponível nesta rodada.

# Segunda

## Agenda

- 10:00 reporte do Pellissari. Bloco fixo, agenda indisponível.
- 12:00 às 13:00 almoço. Bloco fixo, agenda indisponível.

## Foco

1. Número de sexta no canal
   Fonte: reunião de hoje com o Pellissari.
   Por quê: você se comprometeu a enviar o número antes do reporte.
   Pronto quando: número de sexta enviado no canal, antes do reporte. (sugestão)
2. Plano de rollback da coluna legacy_id
   Fonte: https://linear.app/amadorgabriel/issue/WOR-14
   Por quê: a migração de segunda remove a coluna.
   Pronto quando: plano de rollback escrito na issue. (sugestão)

## Se sobrar tempo

- PR do timeout do checkout. Fonte: https://linear.app/amadorgabriel/issue/WOR-9. Pronto quando: PR revisado e comentário postado.

## Revisão da manhã

De manhã você reordena, corta ou troca o que quiser. A ordem que você mandar substitui esta.

Em 2 minutos:

1. Isto ainda é a prioridade?
2. O pronto quando ainda vale?
3. Entrou algo de noite?

Quer que eu guarde isto no chat, ou numa página que você já usa?
