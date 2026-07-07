# P1 - Estruturas de Sistemas Operacionais

Fontes usadas na geracao: slide `02-estrutura-so` e livro Tanenbaum, secoes sobre estruturas de SO.

## Ideia central

A estrutura do SO define onde ficam seus servicos, como eles se comunicam e qual o equilibrio entre desempenho, isolamento e facilidade de manutencao.

## Sistemas monoliticos

No kernel monolitico, grande parte dos servicos roda em modo kernel:

- gerenciamento de processos;
- memoria;
- sistema de arquivos;
- drivers;
- rede;
- chamadas de sistema.

Vantagens:

- chamadas internas rapidas;
- menos troca de contexto;
- bom desempenho.

Desvantagens:

- kernel grande e complexo;
- bug em driver pode derrubar o sistema;
- menor isolamento interno.

## Sistemas em camadas

O sistema e dividido em niveis. Cada camada usa servicos da camada inferior e oferece servicos para a superior.

Vantagens:

- organizacao clara;
- facilita verificacao e manutencao;
- separa responsabilidades.

Desvantagens:

- pode ser dificil definir camadas perfeitas;
- atravessar muitas camadas pode custar desempenho.

## Microkernel

Microkernel mantem no kernel apenas o minimo:

- comunicacao entre processos;
- escalonamento basico;
- tratamento de interrupcoes;
- memoria essencial.

Servicos como drivers, sistemas de arquivos e rede podem rodar como servidores em espaco de usuario.

Vantagens:

- kernel pequeno;
- maior isolamento;
- falha de servidor/driver tende a ser mais recuperavel;
- bom para sistemas que priorizam confiabilidade.

Desvantagens:

- comunicacao por mensagens;
- mais trocas usuario/kernel;
- pode ter overhead maior.

## Modulos carregaveis de kernel

Modulos permitem adicionar funcionalidades ao kernel em tempo de execucao, como drivers e sistemas de arquivos.

Vantagens:

- extensibilidade;
- desempenho proximo de monolitico;
- chamadas internas diretas.

Risco:

- modulo roda em modo kernel;
- bug no modulo pode comprometer todo o sistema.

```mermaid
flowchart TD
    subgraph Mono["Monolitico / Modular"]
      A1["Apps"] --> K1["Kernel grande + modulos"]
      K1 --> H1["Hardware"]
    end
    subgraph Micro["Microkernel"]
      A2["Apps"] --> S2["Servidores usuario"]
      S2 --> K2["Microkernel"]
      K2 --> H2["Hardware"]
    end
```

![Estruturas de SO](../assets/os-structures.svg)

## Cliente-servidor

No modelo cliente-servidor, processos clientes pedem servicos a processos servidores. Em microkernel, esse modelo aparece naturalmente: servidor de arquivos, servidor de rede, servidor de driver.

Ponto de prova:

> Cliente-servidor melhora organizacao e isolamento, mas depende de IPC eficiente.

## Maquinas virtuais

Maquina virtual cria a ilusao de uma maquina completa para cada sistema convidado.

Hipervisor:

- controla hardware real;
- isola VMs;
- multiplexa CPU, memoria e dispositivos.

Vantagens:

- isolamento forte;
- consolidacao de servidores;
- testes e compatibilidade.

Desvantagens:

- overhead;
- complexidade de virtualizar dispositivos e instrucoes privilegiadas.

## Comparacao rapida

| Estrutura | Desempenho | Isolamento | Manutencao | Risco de falha |
|---|---|---|---|---|
| Monolitico | alto | menor | mais dificil | bug pode derrubar kernel |
| Camadas | medio | medio | boa | depende da implementacao |
| Microkernel | menor/medio | alto | boa | falhas mais isoladas |
| Modular | alto | menor | boa | modulo ruim afeta kernel |

## Resposta modelo: microkernel vs modulos

> Microkernel move servicos para espaco de usuario, aumentando isolamento e confiabilidade, mas paga custo de mensagens e trocas de contexto. Modulos carregaveis mantem extensibilidade sem sair do modo kernel, entao a comunicacao interna e mais rapida, porem um erro no modulo pode comprometer o nucleo inteiro.

## Pegadinhas comuns

Microkernel nao significa que tudo fica fora do kernel. O minimo essencial continua privilegiado.

Modulo carregavel nao e mais seguro so porque e modular. Ele roda em kernel.

Camadas sao uma ideia de organizacao; sistemas reais podem misturar estrategias.

## Proximo Artigo

[Ir para P1 - processos, threads e troca de contexto](03-p1-processos-threads.md)
