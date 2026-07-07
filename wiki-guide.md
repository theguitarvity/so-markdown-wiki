# Wiki Guide - Jornada de Estudos de SO

Este guia e o ponto de partida. Use ele para navegar pelos arquivos da wiki sem perder tempo decidindo o proximo passo.

## Comece aqui

1. Leia este arquivo inteiro uma vez.
2. Abra [README.md](README.md) se quiser entender a organizacao da pasta.
3. Va para [p1.md](p1.md) para revisar a prova original e suas respostas.
4. Se precisa reforcar a base, siga a trilha P1:
   - [wiki/01-p1-fundamentos-protecao.md](wiki/01-p1-fundamentos-protecao.md)
   - [wiki/02-p1-estruturas-so.md](wiki/02-p1-estruturas-so.md)
   - [wiki/03-p1-processos-threads.md](wiki/03-p1-processos-threads.md)
   - [wiki/04-p1-escalonamento.md](wiki/04-p1-escalonamento.md)
   - [wiki/05-p1-sincronizacao.md](wiki/05-p1-sincronizacao.md)
   - [wiki/06-p1-deadlocks.md](wiki/06-p1-deadlocks.md)
   - [wiki/07-p1-simulado.md](wiki/07-p1-simulado.md)
5. Siga para [wiki/08-po-plano-estudo.md](wiki/08-po-plano-estudo.md) para ver previsoes e prioridades da PO.
6. Estude os capitulos novos em ordem:
   - [wiki/09-po-gerencia-memoria.md](wiki/09-po-gerencia-memoria.md)
   - [wiki/10-po-sistema-arquivos.md](wiki/10-po-sistema-arquivos.md)
   - [wiki/11-po-sistemas-es.md](wiki/11-po-sistemas-es.md)
7. Feche com [wiki/12-po-simulado.md](wiki/12-po-simulado.md).

## Trilha rapida - 60 a 90 minutos

Use se voce estiver perto da prova e precisar maximizar retorno.

1. [p1.md](p1.md)
   - Foque nas respostas curtas de prova.
   - Decore o padrao: definicao, mecanismo, consequencia.

2. [wiki/08-po-plano-estudo.md](wiki/08-po-plano-estudo.md)
   - Leia "Previsoes fortes".
   - Marque mentalmente: memoria, arquivos, E/S.

3. [wiki/04-p1-escalonamento.md](wiki/04-p1-escalonamento.md), [wiki/05-p1-sincronizacao.md](wiki/05-p1-sincronizacao.md) e [wiki/06-p1-deadlocks.md](wiki/06-p1-deadlocks.md)
   - Reforce os temas que mais conectam P1 e PO.

4. [wiki/09-po-gerencia-memoria.md](wiki/09-po-gerencia-memoria.md)
   - Leia: endereco logico vs fisico, MMU, paginacao, TLB, segmentacao.
   - Treine o exemplo de pagina/deslocamento.

5. [wiki/11-po-sistemas-es.md](wiki/11-po-sistemas-es.md)
   - Leia: E/S programada, interrupcao, DMA, bloqueante/nao bloqueante/assincrona.

6. [wiki/12-po-simulado.md](wiki/12-po-simulado.md)
   - Responda as questoes 1, 2, 3, 4, 9, 10, 11, 12 e 13.

## Trilha completa - 2 a 4 horas

Use se ainda da tempo de estudar com calma.

1. [p1.md](p1.md)
   - Leia todas as questoes.
   - Tente explicar cada resposta em voz alta sem olhar.

2. [wiki/08-po-plano-estudo.md](wiki/08-po-plano-estudo.md)
   - Leia escopo, previsoes e estrategia de prova.

3. Trilha P1 completa
   - [wiki/01-p1-fundamentos-protecao.md](wiki/01-p1-fundamentos-protecao.md)
   - [wiki/02-p1-estruturas-so.md](wiki/02-p1-estruturas-so.md)
   - [wiki/03-p1-processos-threads.md](wiki/03-p1-processos-threads.md)
   - [wiki/04-p1-escalonamento.md](wiki/04-p1-escalonamento.md)
   - [wiki/05-p1-sincronizacao.md](wiki/05-p1-sincronizacao.md)
   - [wiki/06-p1-deadlocks.md](wiki/06-p1-deadlocks.md)
   - [wiki/07-p1-simulado.md](wiki/07-p1-simulado.md)

4. [wiki/09-po-gerencia-memoria.md](wiki/09-po-gerencia-memoria.md)
   - Estude tudo.
   - Refaca os exemplos numericos.
   - Confira o diagrama de traducao de enderecos em [assets/address-translation.svg](assets/address-translation.svg).

5. [wiki/10-po-sistema-arquivos.md](wiki/10-po-sistema-arquivos.md)
   - Foque em atributos, operacoes, diretorios, alocacao e journaling.
   - Confira o diagrama em [assets/filesystem-tree.svg](assets/filesystem-tree.svg).

6. [wiki/11-po-sistemas-es.md](wiki/11-po-sistemas-es.md)
   - Foque em camadas, drivers, interrupcoes, DMA, buffering/caching/spooling.
   - Confira o fluxo em [assets/dma-flow.svg](assets/dma-flow.svg).

7. [wiki/12-po-simulado.md](wiki/12-po-simulado.md)
   - Responda sem olhar.
   - Corrija pelo gabarito.
   - Volte aos arquivos dos temas em que travou.

## Trilha por dificuldade

Se voce travar em "como responder discursiva":

- Va para [p1.md](p1.md), secao "Padrao de resposta da P1".
- Depois responda [wiki/07-p1-simulado.md](wiki/07-p1-simulado.md).

Se voce travar em modo usuario/kernel:

- Va para [wiki/01-p1-fundamentos-protecao.md](wiki/01-p1-fundamentos-protecao.md).

Se voce travar em processos, PCB ou estados:

- Va para [wiki/03-p1-processos-threads.md](wiki/03-p1-processos-threads.md).

Se voce travar em FCFS, SJF ou RR:

- Va para [wiki/04-p1-escalonamento.md](wiki/04-p1-escalonamento.md).

Se voce travar em race condition, secao critica ou semaforos:

- Va para [wiki/05-p1-sincronizacao.md](wiki/05-p1-sincronizacao.md).

Se voce travar em banqueiro ou quatro condicoes:

- Va para [wiki/06-p1-deadlocks.md](wiki/06-p1-deadlocks.md).

Se voce travar em calculo:

- Va para [wiki/09-po-gerencia-memoria.md](wiki/09-po-gerencia-memoria.md), secao "Paginacao".
- Depois responda a questao 2 do simulado.

Se voce confundir cache, buffer e spooling:

- Va para [wiki/11-po-sistemas-es.md](wiki/11-po-sistemas-es.md), secao "Buffering, caching e spooling".

Se voce confundir arquivos e E/S:

- Arquivos: abstracao persistente, nomes, diretorios, metadados, alocacao.
- E/S: dispositivos, controladores, drivers, interrupcoes, DMA, chamadas de sistema.
- Leia [wiki/10-po-sistema-arquivos.md](wiki/10-po-sistema-arquivos.md) e depois [wiki/11-po-sistemas-es.md](wiki/11-po-sistemas-es.md).

## Checklist antes da prova

Voce esta pronto se consegue responder sem olhar:

- Por que o timer e privilegiado?
- O que o PCB salva numa troca de contexto?
- Por que RR melhora interatividade, mas quantum pequeno demais atrapalha?
- Quais sao as quatro condicoes de deadlock?
- Estado inseguro no banqueiro e deadlock inevitavel?
- Como a MMU traduz e protege memoria?
- Como calcular pagina e deslocamento?
- Diferenca entre fragmentacao interna e externa?
- O que a TLB acelera?
- Paginacao vs segmentacao?
- Alocacao contigua vs encadeada vs indexada?
- Para que serve journaling?
- E/S programada vs interrupcao vs DMA?
- Bloqueante vs nao bloqueante vs assincrona?
- Buffer vs cache vs spooling?

## Fontes brutas

As fontes brutas usadas para gerar a wiki nao estao no repositorio remoto. Isso deixa o clone leve para o tablet e evita subir PDFs, livro extraido e prints. Para estudar, use os arquivos principais deste repo; eles ja consolidam o conteudo necessario.

## Ordem recomendada final

```text
wiki-guide.md
  -> p1.md
  -> wiki/01-p1-fundamentos-protecao.md
  -> wiki/02-p1-estruturas-so.md
  -> wiki/03-p1-processos-threads.md
  -> wiki/04-p1-escalonamento.md
  -> wiki/05-p1-sincronizacao.md
  -> wiki/06-p1-deadlocks.md
  -> wiki/07-p1-simulado.md
  -> wiki/08-po-plano-estudo.md
  -> wiki/09-po-gerencia-memoria.md
  -> wiki/10-po-sistema-arquivos.md
  -> wiki/11-po-sistemas-es.md
  -> wiki/12-po-simulado.md
```

## Proximo Artigo

[Ir para P1 - prova original respondida](p1.md)
