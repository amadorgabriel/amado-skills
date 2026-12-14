# Plugin productivity

Triagem para o Linear, triagem de saídas de IA e o esqueleto do próximo dia útil. Este plugin não grava dados locais.

`/understand` transforma uma descrição livre em uma issue no Linear, na coluna Backlog do projeto certo. A issue fica no Linear.

`ai-output-triage` lê uma saída de IA e entrega primeiro só o que revisar. A frase de ancoragem fica no chat ou num documento que você já mantém.

`/daily-routine-skeleton` monta o esqueleto do próximo dia útil no fim do expediente. O texto fica no chat ou onde você já guarda a rotina.

| Skill | Invocação | O que entrega | Doc |
| --- | --- | --- | --- |
| [`understand`](./skills/understand/SKILL.md) | Usuário (`/understand`) | Uma issue em Backlog, depois do OK | [doc](../../docs/productivity/understand.md) |
| [`ai-output-triage`](./skills/ai-output-triage/SKILL.md) | Modelo | A lista do que revisar, um item por linha, antes da leitura completa | [doc](../../docs/productivity/ai-output-triage.md) |
| [`daily-routine-skeleton`](./skills/daily-routine-skeleton/SKILL.md) | Usuário (`/daily-routine-skeleton`) | O esqueleto do próximo dia útil, com foco e revisão da manhã | [doc](../../docs/productivity/daily-routine-skeleton.md) |
