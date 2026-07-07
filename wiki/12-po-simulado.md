# Simulado - Prova Optativa

Use como treino final. Tente responder antes de olhar o gabarito.

## Parte A - Questoes discursivas

### 1. Memoria: MMU e protecao

Explique como a MMU traduz enderecos logicos em fisicos e como esse mecanismo ajuda a proteger processos entre si.

### 2. Paginacao

Considere paginas de 4 KB. Um processo gera o endereco logico 10500. Calcule pagina e deslocamento. Se a pagina estiver no quadro 9, qual e o endereco fisico?

### 3. Fragmentacao

Compare fragmentacao interna e externa. Relacione cada uma com paginacao, segmentacao e alocacao contigua.

### 4. TLB

Por que a TLB melhora desempenho? O que acontece em um TLB miss?

### 5. Segmentacao

Explique por que segmentacao combina melhor com a visao logica do programador, mas pode sofrer fragmentacao externa.

### 6. Sistema de arquivos

Compare alocacao contigua, encadeada e indexada de arquivos em termos de desempenho, crescimento do arquivo e acesso aleatorio.

### 7. Diretorios

Por que estruturas de diretorios em arvore substituem diretorios de nivel unico em sistemas multiusuario?

### 8. Journaling

Explique como journaling ajuda a recuperar consistencia apos queda de energia durante uma escrita.

### 9. E/S

Compare E/S programada, E/S por interrupcao e DMA. Em que situacao DMA e mais vantajoso?

### 10. E/S bloqueante vs assincrona

Explique a diferenca entre E/S bloqueante, nao bloqueante e assincrona usando uma chamada `read` como exemplo.

## Parte B - P1 remix

### 11. Timer

Por que o timer deve ser controlado apenas pelo kernel?

### 12. Escalonamento

Explique por que RR com quantum pequeno demais pode piorar desempenho mesmo melhorando a ideia de interatividade.

### 13. Deadlock

Estado inseguro no algoritmo do banqueiro significa deadlock inevitavel? Justifique.

## Gabarito comentado

### 1

A CPU gera endereco logico. A MMU consulta registradores/tabelas para mapear para endereco fisico e verifica permissao. Se o acesso esta fora da area permitida ou viola permissao, ocorre trap. Assim, um processo nao acessa memoria do kernel ou de outro processo.

### 2

4 KB = 4096 bytes. `10500 // 4096 = 2`; deslocamento `10500 % 4096 = 2308`. Quadro 9: endereco fisico `9 * 4096 + 2308 = 39172`.

### 3

Interna e espaco nao usado dentro da unidade alocada; aparece em paginacao, especialmente na ultima pagina. Externa e memoria livre quebrada em buracos; aparece em alocacao contigua variavel e segmentacao. Paginacao elimina externa ao usar quadros fixos.

### 4

TLB guarda traducoes recentes de paginas para quadros. Em hit, evita consultar tabela de paginas na memoria. Em miss, o hardware ou SO consulta a tabela, valida a entrada, carrega a TLB e repete/continua o acesso.

### 5

Segmentos representam unidades logicas como codigo, dados, pilha e heap, com permissao e compartilhamento por segmento. Como segmentos tem tamanho variavel e precisam de espaco contiguo, a memoria pode ficar cheia de buracos.

### 6

Contigua: rapida e simples, otima leitura sequencial, mas sofre fragmentacao e crescimento dificil. Encadeada: cresce facil e evita contiguidade, mas acesso aleatorio ruim. Indexada: boa para acesso direto e crescimento, mas exige bloco(s) de indice.

### 7

Arvore evita conflitos de nomes, organiza por usuario/projeto, permite caminhos absolutos/relativos e escala melhor. Diretorio unico fica confuso e conflita em ambientes multiusuario.

### 8

Journaling registra a intencao de mudancas antes de aplica-las. Se houver queda, o sistema consulta o diario para completar ou desfazer operacoes, voltando a um estado consistente.

### 9

Programada usa CPU fazendo polling/copia. Interrupcao libera CPU ate o dispositivo avisar. DMA permite transferencia direta dispositivo-memoria e interrompe ao final. DMA e melhor para transferencias grandes/blocos, como disco ou rede.

### 10

Bloqueante: `read` so retorna quando ha dados. Nao bloqueante: retorna imediatamente, mesmo sem dados, informando indisponibilidade. Assincrona: inicia leitura e retorna; resultado chega depois por evento/notificacao.

### 11

Porque o timer garante que o kernel retome controle e faca preempcao. Se usuario ajustasse o timer, poderia monopolizar CPU e negar servico aos demais.

### 12

Quantum pequeno aumenta frequencia de trocas de contexto. Se o custo de salvar/restaurar contexto fica comparavel ao tempo util de execucao, a CPU gasta muito tempo no kernel e pouco executando processos.

### 13

Nao. Estado inseguro significa que nao ha garantia de sequencia segura se todos pedirem seu maximo. O deadlock depende dos pedidos futuros; pode ocorrer ou nao.

## Proximo Artigo

[Voltar para o guia da jornada](../wiki-guide.md)
