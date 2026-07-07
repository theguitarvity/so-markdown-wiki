# Sistemas de E/S

Fontes usadas na geracao: slide `10-sistemas-eS` e livro Tanenbaum, capitulo 5.

## Ideia central

E/S conecta CPU/memoria ao mundo externo. O desafio do SO e esconder diferencas entre dispositivos, proteger o hardware, reduzir overhead e oferecer uma interface uniforme para aplicacoes.

## Componentes

- Dispositivo: disco, teclado, rede, monitor, impressora.
- Controlador: hardware que conversa com o dispositivo.
- Registradores de controle/status/dados: interface entre CPU e controlador.
- Driver: software do kernel que conhece detalhes do dispositivo.
- Subsistema de E/S: camada comum do kernel para escalonamento, buffering, cache, spooling, erros e protecao.

## Portas e E/S mapeada em memoria

Portas de E/S: CPU usa instrucoes especiais para acessar registradores do controlador.

E/S mapeada em memoria: registradores do dispositivo aparecem em enderecos de memoria. A CPU usa loads/stores comuns.

Em ambos, acesso direto deve ser privilegiado para impedir que programas de usuario controlem hardware arbitrariamente.

## E/S programada

CPU fica consultando status do dispositivo e movendo dados diretamente.

Vantagem: simples.

Desvantagem: gasta CPU em espera ocupada, ruim para dispositivos lentos ou transferencias grandes.

## E/S por interrupcao

CPU inicia a operacao e continua outro trabalho. Quando o dispositivo termina, controlador gera interrupcao; kernel executa tratador e acorda processos interessados.

Vantagem: evita polling constante.

Desvantagem: interrupcoes frequentes tambem tem overhead.

## DMA

DMA, acesso direto a memoria, permite que controlador transfira blocos entre dispositivo e memoria sem CPU copiar byte a byte.

Fluxo:

1. CPU configura controlador de DMA: endereco de memoria, quantidade, direcao e dispositivo.
2. Controlador realiza transferencia.
3. Ao terminar, gera interrupcao.
4. SO atualiza estado e acorda processo.

```mermaid
sequenceDiagram
    participant P as Processo
    participant K as Kernel/Driver
    participant D as DMA
    participant Dev as Dispositivo
    participant M as Memoria
    P->>K: read()
    K->>D: configura endereco, tamanho, direcao
    D->>Dev: solicita bloco
    Dev->>D: dados
    D->>M: escreve dados
    D->>K: interrupcao
    K->>P: processo pronto
```

![Fluxo de DMA](../assets/dma-flow.svg)

Resposta curta:

> DMA melhora desempenho porque tira da CPU a copia repetitiva de dados. A CPU configura a operacao e so volta a atuar no fim, via interrupcao.

## E/S bloqueante, nao bloqueante e assincrona

Bloqueante: chamada so retorna quando a E/S termina. Simples para programar, mas processo espera.

Nao bloqueante: chamada retorna imediatamente com o que estiver disponivel ou erro/status de indisponibilidade.

Assincrona: chamada inicia E/S e retorna; conclusao e notificada depois por sinal, callback, evento ou fila.

Resumo:

| Tipo | Retorno da chamada | Quando recebe resultado |
|---|---|---|
| Bloqueante | no fim da E/S | no retorno |
| Nao bloqueante | imediatamente | por novas tentativas/poll |
| Assincrona | imediatamente | por notificacao futura |

## Interface de E/S da aplicacao

O SO tenta padronizar:

- leitura/escrita;
- acesso sequencial/direto;
- dispositivo de bloco/caractere;
- chamadas sincronas/assincronas;
- tratamento de erros.

Isso permite que aplicacoes usem `read/write` sem conhecer detalhes do controlador.

## Subsistema de E/S do kernel

Funcoes:

- escalonamento de E/S;
- buffering;
- caching;
- spooling;
- reserva de dispositivos;
- tratamento de erros;
- protecao;
- contabilizacao.

## Buffering, caching e spooling

Buffering: area temporaria que adapta velocidades, tamanhos de transferencia ou semantica de bloqueio.

Caching: guarda copia de dados para acelerar acessos repetidos.

Spooling: coloca requisicoes em fila para dispositivo que atende uma por vez, como impressora.

## Protecao de E/S

Instrucoes de E/S e acesso a registradores de dispositivo devem ser privilegiados. Usuario pede via chamada de sistema; kernel valida permissao e aciona driver.

Por que isso importa?

> Sem protecao, processo malicioso ou com bug poderia sobrescrever disco, ler dados privados, travar dispositivos ou corromper memoria via DMA.

## Caminho de uma leitura de disco

```mermaid
flowchart TD
    A["Aplicacao chama read"] --> B["Trap para kernel"]
    B --> C["VFS/sistema de arquivos localiza blocos"]
    C --> D{"Esta no cache?"}
    D -- sim --> E["Copia dados para usuario"]
    D -- nao --> F["Driver envia requisicao ao controlador"]
    F --> G["DMA transfere bloco para memoria"]
    G --> H["Interrupcao de termino"]
    H --> I["Kernel atualiza cache e acorda processo"]
    I --> E
```

## Perguntas provaveis

Compare E/S programada, interrupcao e DMA.

> Programada e simples, mas ocupa CPU. Interrupcao libera CPU enquanto dispositivo trabalha, mas tem overhead por evento. DMA e melhor para blocos grandes porque controlador transfere direto entre dispositivo e memoria.

Por que drivers ficam no kernel?

> Porque precisam acessar registradores, interrupcoes e memoria de forma privilegiada. Alguns sistemas movem drivers para usuario para aumentar isolamento, mas pagam custo de comunicacao.

Explique E/S assincrona.

> A aplicacao inicia a operacao e continua executando. Quando a E/S termina, o SO notifica a aplicacao ou marca um evento/fila, evitando bloqueio do fluxo principal.

## Proximo Artigo

[Ir para Simulado - prova optativa](12-po-simulado.md)
