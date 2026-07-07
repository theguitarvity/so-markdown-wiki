# P1 - Processos, Threads e Troca de Contexto

Fontes usadas na geracao: slide `03-gerenciamento-processos` e livro Tanenbaum, capitulo de processos e threads.

## Processo

Processo e um programa em execucao com estado proprio. Ele inclui:

- codigo;
- dados;
- heap;
- pilha;
- registradores;
- contador de programa;
- arquivos abertos;
- informacoes de memoria;
- estado de escalonamento.

Programa e arquivo passivo. Processo e execucao ativa.

## Estados de processo

Estados basicos:

- Novo: processo esta sendo criado.
- Pronto: pode executar, esperando CPU.
- Executando: esta usando CPU.
- Bloqueado/esperando: aguarda evento, como E/S.
- Terminado: finalizou.

```mermaid
stateDiagram-v2
    [*] --> Novo
    Novo --> Pronto: admitido
    Pronto --> Executando: despacho
    Executando --> Pronto: quantum/preempcao
    Executando --> Bloqueado: E/S ou espera
    Bloqueado --> Pronto: evento concluido
    Executando --> Terminado: exit
```

![Estados de processo](../assets/process-states.svg)

## PCB

PCB, bloco de controle de processo, e a estrutura do kernel que representa o processo.

Guarda:

- PID;
- estado;
- contador de programa;
- registradores;
- ponteiro de pilha;
- prioridade;
- informacoes de escalonamento;
- mapa de memoria/tabelas;
- arquivos abertos;
- informacoes de E/S;
- contabilidade.

Resposta de prova:

> O PCB permite interromper um processo e retoma-lo depois exatamente do ponto em que parou, pois preserva seu contexto de CPU e seus metadados de execucao.

## Troca de contexto

Troca de contexto ocorre quando a CPU deixa de executar um processo e passa a executar outro.

Fluxo:

1. Interrupcao, trap ou bloqueio faz kernel ganhar controle.
2. Kernel salva registradores e PC do processo atual no PCB.
3. Escalonador escolhe outro processo pronto.
4. Kernel carrega contexto do novo processo.
5. CPU retorna para modo usuario no novo processo.

Custo:

- nao faz trabalho util da aplicacao;
- invalida ou reduz eficiencia de caches/TLB;
- quanto mais frequente, maior overhead.

## Chamadas de sistema ligadas a processo

Criar processo:

- `fork`: cria processo filho;
- `exec`: substitui imagem do processo por outro programa.

Finalizar:

- `exit`: termina processo;
- `wait`: pai espera filho terminar.

Esse modelo aparece em UNIX/Linux, mas a ideia geral vale para outros SOs.

## Threads

Thread e fluxo de execucao dentro de um processo.

Threads do mesmo processo compartilham:

- espaco de enderecamento;
- codigo;
- dados globais;
- arquivos abertos.

Cada thread tem:

- contador de programa;
- registradores;
- pilha;
- estado.

Vantagens:

- paralelismo em multiprocessadores;
- responsividade;
- menor custo que processos;
- compartilhamento facil.

Riscos:

- corrida por dados compartilhados;
- necessidade de sincronizacao;
- bug em uma thread afeta o processo inteiro.

## Processo vs thread

| Criterio | Processo | Thread |
|---|---|---|
| Isolamento | maior | menor |
| Criacao/troca | mais cara | mais barata |
| Memoria | propria | compartilhada no processo |
| Comunicacao | IPC | variaveis compartilhadas |
| Falha | tende a isolar melhor | afeta o processo |

## CPU-bound e I/O-bound

CPU-bound:

- passa muito tempo computando;
- usa surtos longos de CPU.

I/O-bound:

- faz muitas operacoes de E/S;
- alterna CPU curta com espera por dispositivo.

Ponto de escalonamento:

> Sistemas interativos precisam favorecer boa resposta para processos I/O-bound sem deixar CPU-bound passar fome.

## Respostas prontas

O que acontece quando processo faz E/S bloqueante?

> Ele sai de executando para bloqueado. Quando a E/S termina, uma interrupcao acorda o processo, que volta para pronto. Depois o escalonador pode coloca-lo novamente em execucao.

O que acontece quando o quantum termina?

> Timer interrompe a CPU, kernel salva contexto, processo volta para pronto e outro processo pode ser despachado.

Por que troca de contexto tem custo?

> Porque o kernel salva e restaura estado sem executar trabalho util da aplicacao, alem de prejudicar cache e TLB.

## Proximo Artigo

[Ir para P1 - escalonamento de CPU](04-p1-escalonamento.md)
