# P1 - Escalonamento de CPU

Fontes usadas na geracao: slide `05-escalonamento` e livro Tanenbaum, secao de escalonamento.

## Ideia central

Escalonamento decide qual processo pronto usa a CPU. O objetivo depende do tipo de sistema: lote quer throughput; interativo quer resposta; tempo real quer cumprir prazos.

## Criterios

Utilizacao da CPU:

- manter CPU ocupada.

Throughput:

- quantidade de processos terminados por unidade de tempo.

Tempo de turnaround:

- tempo total da chegada ate termino.

Tempo de espera:

- tempo acumulado na fila de prontos.

Tempo de resposta:

- tempo ate a primeira resposta perceptivel.

Justica:

- evitar starvation.

## Preemptivo vs nao preemptivo

Nao preemptivo:

- processo fica com CPU ate bloquear ou terminar;
- mais simples;
- pode ter resposta ruim.

Preemptivo:

- kernel pode retirar CPU via timer;
- melhora interatividade;
- exige protecao e sincronizacao mais cuidadosas.

## FCFS

First-Come, First-Served executa na ordem de chegada.

Vantagens:

- simples;
- justo por ordem de chegada;
- sem preempcao.

Desvantagens:

- efeito comboio;
- processos curtos podem esperar muito;
- ruim para interatividade.

Efeito comboio:

> Um processo longo segura a CPU e muitos processos curtos ficam atras dele, aumentando tempo medio de espera.

## SJF

Shortest Job First escolhe o menor proximo surto de CPU.

Vantagens:

- minimiza tempo medio de espera em condicoes ideais;
- favorece tarefas curtas.

Desvantagens:

- precisa prever duracao do surto;
- pode causar starvation de processos longos.

Versao preemptiva:

- Shortest Remaining Time First;
- se chega processo com tempo restante menor, pode preemptar o atual.

## Round-Robin

Round-Robin da um quantum para cada processo pronto em fila circular.

Vantagens:

- bom para sistemas interativos;
- todos recebem CPU periodicamente;
- resposta melhor que FCFS quando ha muitos processos.

Desvantagens:

- quantum pequeno demais gera muitas trocas de contexto;
- quantum grande demais vira parecido com FCFS.

```mermaid
gantt
    title Round-Robin com quantum 4
    dateFormat X
    axisFormat %s
    P1 :0, 4
    P2 :4, 4
    P3 :8, 4
    P1 :12, 4
    P2 :16, 2
```

![Linha do tempo RR](../assets/scheduler-timeline.svg)

## Prioridade

Cada processo recebe uma prioridade. O escalonador escolhe maior prioridade.

Risco:

- starvation de processos de baixa prioridade.

Solucao:

- aging, aumentando prioridade de quem espera muito.

## Comparacao rapida

| Politica | Boa para | Problema principal |
|---|---|---|
| FCFS | simplicidade | efeito comboio |
| SJF | menor espera media | prever tempo e starvation |
| RR | interatividade | quantum mal escolhido |
| Prioridade | importancia relativa | starvation |

## Como fazer contas de escalonamento

Para cada processo:

```text
turnaround = tempo de termino - tempo de chegada
espera = turnaround - tempo de CPU total
resposta = primeira execucao - tempo de chegada
```

Exemplo FCFS:

| Processo | Chegada | CPU |
|---|---:|---:|
| P1 | 0 | 8 |
| P2 | 0 | 4 |
| P3 | 0 | 2 |

Ordem FCFS: P1, P2, P3.

- P1 espera 0, termina 8.
- P2 espera 8, termina 12.
- P3 espera 12, termina 14.
- espera media = `(0 + 8 + 12) / 3 = 6,67`.

Ordem SJF: P3, P2, P1.

- P3 espera 0.
- P2 espera 2.
- P1 espera 6.
- espera media = `(0 + 2 + 6) / 3 = 2,67`.

## Respostas prontas

Qual favorece interatividade?

> Round-Robin, porque preempta processos por quantum e da chances frequentes aos processos prontos, reduzindo tempo ate resposta.

Quando RR fica ruim?

> Quando quantum e pequeno demais em relacao ao custo da troca de contexto; a CPU passa muito tempo escalonando e pouco tempo executando trabalho util.

Por que SJF reduz espera media?

> Porque concluir tarefas curtas cedo diminui a quantidade de processos esperando atras de um processo longo.

## Proximo Artigo

[Ir para P1 - concorrencia e sincronizacao](05-p1-sincronizacao.md)
