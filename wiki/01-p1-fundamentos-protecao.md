# P1 - Fundamentos, Protecao e Chamadas de Sistema

Fontes usadas na geracao: slides `01-introducao`, `02-estrutura-so`, `04-arquitetura-padrao` e livro Tanenbaum, capitulos iniciais.

## Ideia central

Um sistema operacional existe para oferecer abstracoes convenientes e controlar recursos compartilhados. Ele fica entre aplicacoes e hardware, escondendo detalhes complicados e impedindo que um programa comum destrua o sistema inteiro.

## Dois papeis do SO

Maquina estendida:

- transforma hardware dificil em abstracoes mais simples;
- oferece arquivos em vez de blocos crus de disco;
- oferece processos em vez de CPU nua;
- oferece chamadas de sistema em vez de acesso direto a dispositivos.

Gerenciador de recursos:

- decide quem usa CPU, memoria, disco e dispositivos;
- aplica protecao e isolamento;
- tenta equilibrar desempenho, justica e seguranca.

## Modo usuario e modo kernel

O hardware moderno usa um bit de modo para separar execucao normal e privilegiada.

Modo usuario:

- executa aplicacoes comuns;
- nao pode acessar E/S diretamente;
- nao pode alterar tabela de paginas, timer ou registradores privilegiados;
- se tentar algo proibido, ocorre trap/excecao.

Modo kernel:

- executa codigo do SO;
- pode usar instrucoes privilegiadas;
- controla memoria, dispositivos, interrupcoes e escalonamento.

```mermaid
flowchart LR
    App["Programa usuario"] --> Trap["Chamada de sistema / trap"]
    Trap --> Kernel["Kernel valida pedido"]
    Kernel --> HW["Hardware / recurso protegido"]
    HW --> Kernel
    Kernel --> App
```

![Fluxo usuario-kernel](../assets/kernel-mode-flow.svg)

## Chamadas de sistema

Chamada de sistema e a porta controlada entre aplicacao e kernel.

Exemplos:

- processo: `fork`, `exec`, `exit`, `wait`;
- arquivo: `open`, `read`, `write`, `close`;
- diretorio: criar, remover, listar;
- memoria: mapear, desalocar;
- E/S: requisitar operacao em dispositivo.

Fluxo classico:

1. Aplicacao chama uma API/biblioteca.
2. Biblioteca prepara parametros.
3. Instrucao especial gera trap.
4. CPU muda para modo kernel.
5. Kernel identifica a chamada e valida parametros.
6. Kernel executa ou agenda o servico.
7. Retorna ao modo usuario com resultado ou erro.

## Interrupcoes, traps e excecoes

Interrupcao:

- evento externo ao fluxo do processo;
- exemplo: timer, disco terminou E/S, teclado.

Trap:

- transicao intencional para o kernel;
- exemplo: chamada de sistema.

Excecao/falha:

- erro ou evento causado pela instrucao atual;
- exemplo: divisao por zero, acesso de memoria invalido, instrucao privilegiada em modo usuario.

## Timer

O timer e essencial para preempcao.

Por que deve ser privilegiado?

> Porque ele garante que o kernel retome o controle da CPU. Se usuario pudesse desativar ou ajustar livremente o timer, um processo poderia monopolizar o processador e impedir o escalonamento.

## Protecao de memoria

Protecao de memoria impede que um processo acesse memoria do kernel ou de outro processo. Pode usar base/limite, tabelas de paginas, bits de permissao e validacao pela MMU.

Resposta de prova:

> O SO nao confia em programas de usuario. O hardware executa aplicacoes em modo usuario e bloqueia instrucoes privilegiadas. Para usar recurso protegido, o programa precisa chamar o kernel. Se tenta burlar, ocorre trap/excecao e o SO trata a falha.

## Boot em alto nivel

Sequencia conceitual:

1. Firmware inicializa hardware basico.
2. Bootloader carrega kernel.
3. Kernel inicializa memoria, interrupcoes, drivers e estruturas internas.
4. Kernel cria primeiros processos/servicos.
5. Sistema fica pronto para usuarios e aplicacoes.

## Pegadinhas comuns

Usuario vs kernel nao e a mesma coisa que usuario humano vs administrador. E um modo de CPU.

API nao e exatamente chamada de sistema. API e interface de programacao; a implementacao pode ou nao invocar uma syscall.

Interrupcao nao e sempre erro. Timer e E/S geram interrupcoes normais.

## Respostas prontas

Por que modo dual aumenta confiabilidade?

> Porque limita o que codigo de usuario pode fazer. Erros ficam confinados ao processo e recursos sensiveis so sao acessados pelo kernel.

Por que E/S direta deve ser privilegiada?

> Porque dispositivos podem ler/escrever dados sensiveis, corromper disco, travar hardware ou usar DMA para afetar memoria.

Qual a diferenca entre trap e interrupcao?

> Trap e causada intencionalmente pelo programa, como syscall. Interrupcao vem de evento externo, como timer ou termino de E/S.

## Proximo Artigo

[Ir para P1 - estruturas de sistemas operacionais](02-p1-estruturas-so.md)
