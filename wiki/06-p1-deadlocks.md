# P1 - Deadlocks

Fontes usadas na geracao: slide `07-deadlocks` e livro Tanenbaum, topicos de impasses.

## Ideia central

Deadlock ocorre quando processos ficam bloqueados esperando eventos que so poderiam ser causados por processos tambem bloqueados.

## Exemplo simples

```text
P1 segura R1 e espera R2
P2 segura R2 e espera R1
```

Nenhum prossegue.

```mermaid
flowchart LR
    P1["P1"] -->|"espera R2"| R2["R2"]
    R2 -->|"alocado a"| P2["P2"]
    P2 -->|"espera R1"| R1["R1"]
    R1 -->|"alocado a"| P1
```

![Ciclo de deadlock](../assets/deadlock-cycle.svg)

## Quatro condicoes necessarias

Exclusao mutua:

- pelo menos um recurso nao pode ser compartilhado.

Posse e espera:

- processo segura recursos enquanto espera outros.

Nao preempcao:

- recurso nao pode ser tomado a forca.

Espera circular:

- existe ciclo de processos esperando recursos uns dos outros.

Todas devem ocorrer simultaneamente.

## Grafo de alocacao de recursos

No grafo:

- processo -> recurso: requisicao;
- recurso -> processo: alocacao.

Se ha uma instancia por recurso, ciclo implica deadlock.

Se ha multiplas instancias, ciclo indica possibilidade, mas nao garante deadlock.

## Estrategias

Ignorar:

- abordagem do "problema raro";
- comum em sistemas gerais quando custo de prevencao e alto.

Prevenir:

- negar uma das quatro condicoes.

Evitar:

- analisar cada alocacao antes de conceder;
- so concede se o estado continuar seguro.

Detectar e recuperar:

- permite deadlock;
- roda algoritmo de deteccao;
- recupera abortando processos ou preemptando recursos.

## Prevencao

Quebrar exclusao mutua:

- nem sempre possivel;
- impressora/disco podem precisar uso exclusivo.

Quebrar posse e espera:

- processo pede tudo antes de executar;
- ou libera o que tem antes de pedir mais.

Problemas:

- baixa utilizacao;
- starvation;
- processo pode nao saber tudo que vai precisar.

Quebrar nao preempcao:

- se nao pode obter recurso, perde os que ja tem;
- funciona melhor com recursos cujo estado pode ser salvo/restaurado.

Quebrar espera circular:

- impor ordem total aos recursos;
- processo so requisita em ordem crescente.

## Estado seguro

Estado seguro e aquele em que existe uma sequencia segura.

Sequencia segura:

> Uma ordem de processos tal que cada processo consegue terminar usando recursos disponiveis mais os recursos liberados pelos anteriores.

Estado inseguro:

- nao garante deadlock;
- apenas significa que nao ha garantia de conclusao para todos se as demandas maximas ocorrerem.

## Algoritmo do banqueiro

Ideia:

- cada processo declara demanda maxima;
- ao pedir recurso, sistema simula alocacao;
- se continuar seguro, concede;
- se ficar inseguro, processo espera.

Estruturas:

- Disponivel: recursos livres;
- Maximo: demanda maxima de cada processo;
- Alocacao: o que cada processo ja possui;
- Necessidade: `Maximo - Alocacao`.

Resposta de prova:

> O banqueiro evita deadlock ao recusar alocacoes que levariam o sistema a estado inseguro. Ele e conservador: estado inseguro nao e deadlock inevitavel, mas e risco sem garantia.

## Deteccao

Quando o sistema nao previne nem evita, pode detectar periodicamente.

Perguntas:

- com que frequencia rodar deteccao?
- quantos processos sao afetados?
- qual processo abortar?
- e possivel recuperar sem perder trabalho?

## Recuperacao

Abortar processos:

- todos os envolvidos;
- ou um por vez ate quebrar o ciclo.

Preemptar recursos:

- retirar recurso de um processo;
- restaurar processo para estado anterior;
- cuidado com starvation.

## Respostas prontas

Quais sao as quatro condicoes?

> Exclusao mutua, posse e espera, nao preempcao e espera circular.

Estado inseguro e deadlock certo?

> Nao. Estado inseguro significa ausencia de sequencia segura garantida; o deadlock depende dos pedidos futuros.

Como prevenir espera circular?

> Impor ordem total aos recursos e exigir que todos os processos requisitem nessa ordem.

## Proximo Artigo

[Ir para Simulado - conteudo da P1](07-p1-simulado.md)
