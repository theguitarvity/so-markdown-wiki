# P1 - Concorrencia e Sincronizacao

Fontes usadas na geracao: slide `06-sincronismo` e livro Tanenbaum, secoes de IPC e sincronizacao.

## Ideia central

Concorrencia permite que processos e threads avancem de forma intercalada ou paralela. O problema e que acessos simultaneos a dados compartilhados podem gerar resultados incorretos.

## Condicao de corrida

Race condition ocorre quando o resultado depende da ordem/timing de execucao.

Exemplo:

```text
contador = 5
T1 le contador -> 5
T2 le contador -> 5
T1 grava 6
T2 grava 6
resultado correto seria 7, mas ficou 6
```

Ponto de prova:

> O erro nao esta em uma instrucao isolada, mas na intercalacao sem sincronizacao.

## Secao critica

Secao critica e trecho de codigo que acessa recurso compartilhado.

Estrutura:

```text
entrada
secao critica
saida
restante
```

## Tres requisitos

Exclusao mutua:

- no maximo um processo/thread na secao critica.

Progresso:

- se ninguem esta na secao critica e alguem quer entrar, a decisao nao pode ser adiada indefinidamente.

Espera limitada:

- deve haver limite para quantas vezes outros entram antes de um processo que ja pediu entrada.

## Espera ocupada

Espera ocupada ocorre quando a thread fica em loop testando uma condicao.

Vantagem:

- pode ser eficiente se a espera for curtissima.

Desvantagem:

- gasta CPU enquanto espera.

Spinlock:

- trava baseada em espera ocupada;
- comum em kernel/multiprocessador para regioes muito pequenas.

## Mutex

Mutex e trava de exclusao mutua.

Uso conceitual:

```text
lock(mutex)
  secao critica
unlock(mutex)
```

Se a trava ja esta ocupada, a thread espera.

## Semaforos

Semaforo e variavel inteira acessada por operacoes atomicas.

Operacoes:

- `wait/down/P`: decrementa; se nao puder prosseguir, bloqueia.
- `signal/up/V`: incrementa; pode acordar alguem.

Semaforo binario:

- valores 0/1;
- parecido com mutex.

Semaforo contador:

- controla varias instancias de recurso;
- exemplo: 3 impressoras, 10 conexoes.

```mermaid
flowchart TD
    A["Thread chama wait(S)"] --> B{"S > 0?"}
    B -- sim --> C["S = S - 1"]
    C --> D["entra na secao critica"]
    B -- nao --> E["bloqueia na fila de S"]
    D --> F["signal(S)"]
    F --> G["acorda uma thread ou incrementa S"]
```

![Fluxo de semaforo](../assets/semaphore-flow.svg)

## Deadlock com semaforos

Exemplo:

```text
P1: wait(S); wait(Q)
P2: wait(Q); wait(S)
```

Se P1 pega S e P2 pega Q, cada um espera o recurso do outro.

## Starvation

Starvation ocorre quando um processo espera indefinidamente, mesmo sem deadlock global. Pode acontecer por prioridade ruim, fila injusta ou implementacao de semaforo que sempre acorda outros.

## Problemas classicos

Produtor-consumidor:

- produtores inserem itens em buffer;
- consumidores retiram;
- precisa evitar buffer cheio/vazio e corrida no acesso ao buffer.

Leitores-escritores:

- varios leitores podem ler juntos;
- escritor precisa exclusao;
- politica deve evitar starvation de leitores ou escritores.

Jantar dos filosofos:

- representa disputa por recursos multiplos;
- mostra risco de deadlock e starvation.

## Respostas prontas

O que e race condition?

> Resultado incorreto ou imprevisivel causado por acessos concorrentes a dados compartilhados sem sincronizacao adequada.

Por que exclusao mutua sozinha nao basta?

> Porque tambem e preciso garantir progresso e espera limitada; caso contrario, o sistema pode travar ou deixar alguem esperando para sempre.

Qual a diferenca entre mutex e semaforo contador?

> Mutex protege uma secao critica com dono/uso exclusivo. Semaforo contador controla uma quantidade de permissoes ou recursos identicos.

## Proximo Artigo

[Ir para P1 - deadlocks](06-p1-deadlocks.md)
