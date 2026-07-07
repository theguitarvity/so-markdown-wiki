# Simulado - Conteudo da P1

Responda sem olhar. Depois confira o gabarito.

## Questoes

### 1. Protecao

Explique como modo usuario/kernel e chamadas de sistema protegem o SO contra erros de programas comuns.

### 2. Timer

Por que a instrucao que ajusta o temporizador deve ser privilegiada?

### 3. Chamadas de sistema

Descreva o caminho de uma chamada `read` desde a aplicacao ate o retorno.

### 4. Estruturas de SO

Compare kernel monolitico, microkernel e modulos carregaveis em desempenho e confiabilidade.

### 5. Processos

Diferencie programa, processo e thread.

### 6. Estados

O que acontece com o estado de um processo quando ele faz E/S bloqueante? E quando termina seu quantum?

### 7. PCB

Quais informacoes o PCB precisa guardar para permitir uma troca de contexto correta?

### 8. Escalonamento

Compare FCFS, SJF e Round-Robin considerando tempo de resposta, espera media e overhead.

### 9. Calculo de escalonamento

Considere tres processos chegando no tempo 0:

| Processo | CPU |
|---|---:|
| P1 | 6 |
| P2 | 2 |
| P3 | 4 |

Calcule a espera media em FCFS na ordem P1, P2, P3 e em SJF.

### 10. Sincronizacao

Defina exclusao mutua, progresso e espera limitada.

### 11. Race condition

Explique uma race condition usando incremento de contador como exemplo.

### 12. Semaforos

Explique `wait` e `signal`. Qual a diferenca entre semaforo binario e contador?

### 13. Deadlock

Cite e explique as quatro condicoes necessarias para deadlock.

### 14. Banqueiro

O que e sequencia segura? Estado inseguro significa deadlock inevitavel?

### 15. Prevencao

Como a imposicao de uma ordem total de recursos previne deadlock?

## Gabarito

### 1

Modo usuario restringe instrucoes privilegiadas e acesso direto a hardware/memoria protegida. Para pedir servicos, aplicacao faz syscall, gerando trap para modo kernel. O kernel valida parametros e executa a operacao. Tentativas indevidas geram excecao/trap e podem encerrar apenas o processo faltoso.

### 2

Porque o timer garante preempcao e retorno do controle ao kernel. Se usuario pudesse ajusta-lo, poderia monopolizar CPU ou impedir escalonamento.

### 3

Aplicacao chama biblioteca `read`; biblioteca prepara parametros; ocorre trap; CPU entra em modo kernel; kernel valida descritor, buffer e permissao; sistema de arquivos/driver busca dados; se necessario bloqueia processo ate E/S terminar; retorna quantidade lida ou erro.

### 4

Monolitico tem alto desempenho por chamadas internas diretas, mas menor isolamento. Microkernel isola servicos em usuario e melhora confiabilidade, mas paga custo de IPC/trocas. Modulos carregaveis mantem desempenho e extensibilidade, mas rodam em kernel, entao bugs podem derrubar o sistema.

### 5

Programa e arquivo/codigo passivo. Processo e programa em execucao com estado e recursos. Thread e fluxo de execucao dentro de processo, compartilhando memoria e recursos do processo.

### 6

E/S bloqueante: executando -> bloqueado; ao terminar E/S: bloqueado -> pronto; depois pronto -> executando. Quantum termina: executando -> pronto por interrupcao do timer.

### 7

PID, estado, contador de programa, registradores, pilha, prioridade, dados de escalonamento, memoria/tabelas, arquivos abertos, E/S e contabilidade.

### 8

FCFS e simples, mas sofre efeito comboio. SJF reduz espera media idealmente, mas precisa prever surtos e pode causar starvation. RR melhora resposta e interatividade, mas quantum pequeno demais aumenta overhead de troca de contexto.

### 9

FCFS P1, P2, P3:

- P1 espera 0;
- P2 espera 6;
- P3 espera 8;
- media = `(0 + 6 + 8) / 3 = 4,67`.

SJF P2, P3, P1:

- P2 espera 0;
- P3 espera 2;
- P1 espera 6;
- media = `(0 + 2 + 6) / 3 = 2,67`.

### 10

Exclusao mutua: apenas um na secao critica. Progresso: se a secao esta livre e alguem quer entrar, a decisao nao pode ser adiada indefinidamente. Espera limitada: ha limite para quantas vezes outros entram antes de quem ja pediu.

### 11

Duas threads leem contador 5, ambas calculam 6, ambas gravam 6. Uma atualizacao se perde. O resultado depende da intercalacao.

### 12

`wait` tenta adquirir permissao/recurso; se nao houver, bloqueia. `signal` libera permissao/recurso e pode acordar alguem. Binario tem 0/1 e serve para exclusao mutua; contador representa varias unidades de recurso.

### 13

Exclusao mutua, posse e espera, nao preempcao e espera circular. Todas precisam ocorrer simultaneamente.

### 14

Sequencia segura e ordem em que processos podem terminar usando recursos disponiveis mais recursos liberados pelos anteriores. Estado inseguro nao implica deadlock inevitavel; apenas nao ha garantia.

### 15

Se todos pedem recursos em uma ordem global fixa, nao se forma ciclo de espera. Sem ciclo, a condicao de espera circular e quebrada.

## Proximo Artigo

[Ir para PO - plano de estudo](08-po-plano-estudo.md)
