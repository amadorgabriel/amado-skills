---
name: ai-output-triage
description: >-
  Triage an AI-generated output before Gabriel reads it. Use when he pastes
  or references an agent report, a PR summary, a long answer, a plan, or a
  code change, or when he asks to triage or review one.
argument-hint: "[saída de IA ou referência]"
---

# Triagem de saída de IA

Leia a saída inteira antes de mostrar qualquer trecho. A primeira entrega é só o que Gabriel precisa revisar. Cada passo fecha com uma frase de ancoragem no formato `entendi isso, faço aquilo`.

## 1. Ler e separar

Leia a saída inteira em silêncio. A resposta usa os blocos; a saída original fica fechada.

Separe o conteúdo em três blocos. Cada trecho entra em um só.

- **O que mudou:** o que a saída afirma ter alterado.
- **O que eu preciso revisar:** decisões, riscos, ambiguidades e o que pede julgamento ou aprovação de Gabriel.
- **O que posso ignorar:** boilerplate, ruído, repetição e o que é seguro pular.

Pronto quando os três blocos existem, cada trecho está em um deles, e a saída ainda não apareceu na resposta.

## 2. Entregar o que revisar

A primeira mensagem traz somente **O que eu preciso revisar**: lista numerada, um item por linha.

Na mesma mensagem, diga quantos itens há em **O que mudou** e em **O que posso ignorar**, e que cada bloco abre sob pedido. Zero é uma contagem válida. Se **O que eu preciso revisar** estiver vazio, diga isso e mantenha as contagens.

Aplique o passo 5 e encerre a mensagem.

Pronto quando a mensagem tem a lista curta (ou o aviso de lista vazia), as duas contagens e o pedido da frase.

## 3. Aprofundar um nível

Gabriel revisa o bloco aberto e pode pedir um item. Abra só esse item, um nível abaixo do que já está na tela.

Um pedido, um item, um nível. O nível seguinte espera outro pedido. A saída inteira permanece fechada.

Aplique o passo 4 ao trecho aberto e o passo 5 no fim. A mensagem para no pedido da frase.

Pronto quando a resposta cobre um único item, um único nível, e pede a frase.

## 4. Diff e decisão

Esta regra vale em todo trecho mostrado nos passos 2 e 3.

Mostre o diff e a decisão. Código integral e texto integral entram quando Gabriel pede isso de forma explícita.

Pronto quando a resposta traz a decisão ou o diff, e o texto integral só aparece com esse pedido.

## 5. Frase de ancoragem

Depois de cada bloco e de cada aprofundamento, peça uma frase no formato `entendi isso, faço aquilo`.

Se esta conversa já nomeia um documento em andamento, peça a frase e, quando ela chegar, acrescente-a nesse documento. Sem documento indicado, peça a frase no chat e diga que ela fica nele. Não crie arquivo.

A resposta de Gabriel pode ser a frase, um pulo explícito, ou o pedido de um item do bloco atual. **O que mudou** e **O que posso ignorar** abrem depois da frase ou do pulo.

Depois de registrar a frase, confirme em uma linha e espere. O próximo conteúdo espera um pedido.

Pronto quando a frase está no chat ou no documento nomeado, ou quando Gabriel pulou, e nenhum bloco novo abriu sem isso.

## 6. Recapitular

Feche com o resumo quando Gabriel encerrar, ou quando cada item de **O que eu preciso revisar** já tiver frase ou pulo e ele não pedir outro bloco.

O resumo traz só as frases de ancoragem dele, na ordem em que ele escreveu, e as decisões que continuam abertas. Itens pulados entram como decisão aberta.

Pronto quando o resumo contém essas frases e essas decisões, e a saída original fica de fora.

## Exemplo

Gabriel cola um resumo de PR e pede triagem.

Agente:

O que eu preciso revisar:

1. O timeout do checkout passa de 5s para 30s.
2. A migração remove a coluna legacy_id sem plano de rollback.

O que mudou: 4 itens. O que posso ignorar: 6 itens. Peça um bloco para abrir.

Escreva uma frase no formato "entendi isso, faço aquilo". Pode ser aqui no chat.

Gabriel: entendi que o timeout sobe e a coluna sai, peço o rollback antes de aprovar.

Agente: Frase no chat. Pode pedir um item, um bloco ou o resumo.

Gabriel: resumo.

Agente:

- entendi que o timeout sobe e a coluna sai, peço o rollback antes de aprovar.
- Decisão aberta: o rollback da coluna legacy_id.
