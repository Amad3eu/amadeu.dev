---
title: "Meu agente de IA lê 38 tokens para cada 1 que escreve"
description: Medi o custo de um agente com tool calling numa execução real com o Gemini. Apagar uma tarefa custou mais que criar duas, porque cada chamada ao modelo relê a conversa inteira.
date: 2026-12-15
category: IA
tags: [agentes-de-ia, llm, finops, postgresql, bun]
readingTime: 6
---

O [elysia-agents](https://github.com/Amad3eu/elysia-agents) é uma API de agente que cuida da lista de tarefas de cada usuário por tool calling. Ele grava cada passo no PostgreSQL, com tokens e latência. Em 14/12/2026 rodei o agente com um modelo de verdade, o `gemini-3.5-flash-lite`, e os números abaixo saíram desse banco. Não são estimativa.

![Custo por passo do agente: 1.767 tokens nas chamadas 1 e 2, zero na espera, 1.070 na chamada 3](/blog/custo-por-passo/custo.png)

## O que um pedido vira por dentro

Num chat, uma pergunta é uma chamada ao modelo. Num agente, um pedido vira um laço:

1. O agente manda ao modelo a conversa até ali e a lista de ferramentas.
2. O modelo responde com texto (fim) ou pede uma ferramenta.
3. O agente roda a ferramenta, junta o resultado à conversa e volta ao passo 1.

O ponto que pesa no custo está no passo 1: **cada chamada manda a conversa inteira de novo**. O modelo não lembra de nada entre uma chamada e outra.

## Os números

| Pedido | Chamadas ao modelo | Tokens lidos | Tokens escritos | Lido por escrito |
| --- | --- | --- | --- | --- |
| "Crie duas tarefas: pagar o boleto da internet até sexta e renovar o domínio do site." | 2 | 1.851 | 113 | 16 : 1 |
| "Apague a tarefa de renovar o domínio." | 3 | 2.837 | 75 | 38 : 1 |

Criar duas tarefas foi simples: uma chamada pediu `create_task` duas vezes, e a segunda chamada escreveu a resposta.

Apagar uma tarefa teve um passo a mais:

1. **Chamada 1:** o modelo não sabe o id da tarefa e pede `list_tasks`.
2. **Chamada 2:** com a lista na conversa, ele pede `delete_task`. Aqui o agente para em `awaiting_approval` e espera o sim de uma pessoa. As chamadas 1 e 2 juntas leram 1.767 tokens.
3. **A espera:** zero token. O estado fica no banco, não num processo aberto esperando.
4. **Chamada 3:** com o sim, o agente apaga e chama o modelo para escrever a resposta. Essa chamada sozinha leu 1.070 tokens, porque releu o pedido, a lista, o pedido de `delete_task` e o resultado.

O banco guarda o total da execução, por isso os 1.070 são uma conta: 2.837 do total menos os 1.767 que já estavam lá quando a execução pausou.

## Por que a entrada domina

O modelo escreveu 75 tokens no pedido de apagar. Leu 2.837. Quase tudo o que se paga num agente desses é leitura, e a leitura cresce a cada passo porque cada passo carrega os anteriores.

Isso numa lista com 2 tarefas. O `list_tasks` devolve até 50. Com 50, o resultado dele fica algo como 25 vezes maior, e toda chamada depois dele lê esse texto de novo. Essa conta é estimativa minha (50 dividido por 2); não medi com 50 tarefas.

## O que o código faz com isso

**Teto de chamadas.** Cada execução tem um máximo de 8 chamadas ao modelo (`DEFAULT_MAX_MODEL_CALLS`). Se o modelo entra num laço pedindo ferramenta atrás de ferramenta, a execução para como `failed` com o motivo gravado, em vez de girar até alguém olhar a fatura.

**Custo por passo no banco.** Cada chamada vira uma linha em `agent_steps` com `input_tokens`, `output_tokens` e `latency_ms`, e o total fica em `agent_runs`. Saber quanto custou uma tarefa é uma consulta:

```sql
select r.input, r.model_calls, r.input_tokens, r.output_tokens,
       round(r.input_tokens::numeric / nullif(r.output_tokens, 0), 1) as lido_por_escrito
from agent_runs r
where r.status = 'completed'
order by r.input_tokens desc
limit 10;
```

**A espera não custa.** A aprovação pode chegar horas depois. Como a conversa e as chamadas pendentes estão no banco, o processo pode até reiniciar no meio, e nenhum token é gasto enquanto a pessoa não responde.

## O que eu ainda não fiz

- **Preço em dinheiro.** O banco tem tokens, não reais. Falta multiplicar pelo preço do modelo, que muda por provedor.
- **Cache de prompt.** A parte fixa (instruções e ferramentas) se repete em toda chamada. Provedores com cache cobram menos por ela, e aqui ela é paga cheia.
- **Buscar em vez de listar.** Para apagar uma tarefa, o modelo lista todas (até 50) só para achar um id. Uma busca por título traria uma linha.

## A pergunta que fica

Você já mediu quantos passos o seu agente dá para concluir uma tarefa? Sem isso, o custo só aparece no fim do mês.

O código está em [github.com/Amad3eu/elysia-agents](https://github.com/Amad3eu/elysia-agents), e o [README](https://github.com/Amad3eu/elysia-agents#readme) mostra a execução real no terminal.
