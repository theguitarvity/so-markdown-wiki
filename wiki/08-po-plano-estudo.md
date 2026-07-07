# Plano de Estudo - Prova Optativa

## Escopo mais provavel

A optativa deve misturar:

- P1 inteira: modo dual, estruturas de SO, processos, PCB, escalonamento, sincronizacao e deadlocks. Para isso, use a trilha `wiki/01` ate `wiki/07`.
- Pos-P1: gerencia de memoria, sistema de arquivos e sistemas de E/S.

## Previsoes fortes

Alta chance:

- Traducao de endereco logico para fisico: MMU, registrador de relocacao, base/limite, paginacao.
- Diferenca entre paginacao e segmentacao, com fragmentacao interna/externa.
- Calculo de pagina/deslocamento e tabela de paginas.
- TLB e memoria efetiva.
- Estrutura de diretorios e metodos de alocacao de arquivos.
- E/S programada, por interrupcao e DMA.
- E/S bloqueante, nao bloqueante e assincrona.
- Buffering, caching, spooling e protecao de E/S.

Media chance:

- Swapping e problema de E/S pendente.
- Paginas multinivel.
- Compartilhamento/protecao de arquivos.
- Journaling e consistencia.
- Caminho de uma chamada de E/S ate o hardware.

Baixa, mas possivel:

- Detalhes historicos.
- Perguntas muito numericas de disco.
- Exemplo especifico do livro nao visto nos slides.

## Estrategia de prova

Quando vier pergunta comparativa, use a formula:

> X resolve A por meio de B, mas paga custo C. Y resolve D de outro jeito, ganhando E e perdendo F.

Quando vier pergunta de fluxo, desenhe estados:

> processo faz chamada -> trap -> kernel valida -> bloqueia/agenda -> dispositivo trabalha -> interrupcao -> acorda processo.

Quando vier pergunta de memoria, sempre separe:

- endereco logico/virtual: gerado pela CPU;
- endereco fisico: visto pela memoria;
- MMU: traduz e protege;
- tabela: registra mapeamento;
- TLB: cache da traducao.

## Revisao relampago de P1

- Timer privilegiado existe para garantir preempcao.
- PCB permite salvar/restaurar contexto.
- RR melhora resposta, mas quantum pequeno demais aumenta overhead.
- SJF minimiza espera media idealmente, mas pode causar starvation.
- Race condition e dependencia indevida da ordem de execucao.
- Deadlock precisa das quatro condicoes simultaneas.
- Estado inseguro no banqueiro nao e deadlock certo; e ausencia de garantia.

## Proximo Artigo

[Ir para PO - gerencia de memoria](09-po-gerencia-memoria.md)
