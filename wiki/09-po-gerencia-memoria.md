# Gerencia de Memoria

Fontes usadas na geracao: slide `08-gerenciamento-memoria` e livro Tanenbaum, capitulo 3.

## Ideia central

Gerenciar memoria e decidir onde cada processo fica, como seus enderecos logicos viram enderecos fisicos, como proteger processos entre si e como usar memoria de forma eficiente mesmo quando a RAM e limitada.

## Endereco logico vs fisico

- Endereco logico ou virtual: gerado pela CPU dentro do processo.
- Endereco fisico: endereco real visto pela memoria.
- MMU: hardware que traduz enderecos logicos para fisicos e aplica protecao.

```mermaid
flowchart LR
    CPU["CPU gera endereco logico"] --> MMU["MMU traduz e verifica permissao"]
    MMU --> TLB{"TLB tem traducao?"}
    TLB -- sim --> RAM["Memoria fisica"]
    TLB -- nao --> PT["Tabela de paginas"]
    PT --> TLB
    TLB --> RAM
```

![Traducao de enderecos](../assets/address-translation.svg)

## Momentos de vinculacao de endereco

Tempo de compilacao: se o endereco fisico ja e conhecido, gera codigo absoluto. Pouco flexivel.

Tempo de carga: codigo relocavel; o endereco e definido quando o processo entra na memoria.

Tempo de execucao: o processo pode mover durante a execucao. Exige suporte de hardware, como MMU, registradores de base/limite ou tabelas de paginas.

## Registradores de base e limite

Base indica o inicio da area fisica do processo. Limite indica o tamanho maximo permitido. Para cada acesso, o hardware verifica se o endereco logico esta dentro do limite e soma a base para obter o endereco fisico.

Exemplo: base = 4000, limite = 1000.

- endereco logico 200 -> fisico 4200;
- endereco logico 1200 -> violacao, pois passa do limite.

## Carregamento dinamico e link dinamico

Carregamento dinamico: rotinas so entram na memoria quando chamadas. Bom para codigos raros, como tratamento de erro.

Link dinamico: ligacao com bibliotecas adiada para execucao. Um stub localiza a rotina real e a chamada e redirecionada. Economiza memoria quando varios processos compartilham bibliotecas.

## Swapping

Swapping tira temporariamente um processo da memoria para armazenamento de apoio e depois o traz de volta. Ajuda quando nao ha RAM suficiente, mas custa tempo de disco.

Ponto de prova: se ha E/S pendente usando buffer de memoria do processo, retirar esse processo pode ser perigoso. Solucoes: fazer E/S via buffers do kernel ou travar paginas envolvidas ate a E/S terminar.

## Alocacao contigua

A memoria de cada processo fica em um bloco continuo.

Vantagens:

- simples;
- facil usar base/limite;
- bom para sistemas pequenos.

Problemas:

- fragmentacao externa: buracos livres espalhados;
- compactacao pode ser cara;
- escolher buraco exige politica.

Politicas comuns:

- First-fit: primeiro buraco suficiente. Rapido e geralmente bom.
- Best-fit: menor buraco suficiente. Pode gerar muitos buracos pequenos.
- Worst-fit: maior buraco. Tenta deixar sobras grandes, mas nem sempre compensa.

## Fragmentacao

Fragmentacao interna: memoria nao usada dentro de uma unidade alocada. Exemplo: pagina de 4 KB com processo usando so 3,2 KB na ultima pagina.

Fragmentacao externa: memoria livre total existe, mas esta quebrada em buracos nao contiguos.

Resumo:

| Tecnica | Fragmentacao interna | Fragmentacao externa |
|---|---:|---:|
| Alocacao contigua variavel | baixa | alta |
| Paginacao | sim | nao |
| Segmentacao | baixa | sim |

## Paginacao

Paginacao divide o espaco logico em paginas e a memoria fisica em quadros do mesmo tamanho. Qualquer pagina pode ir para qualquer quadro.

Endereco logico:

```text
pagina p | deslocamento d
```

A tabela de paginas mapeia `p -> quadro f`. O endereco fisico vira:

```text
quadro f | deslocamento d
```

Exemplo com pagina de 1 KB:

- endereco logico = 2500;
- pagina = 2500 // 1024 = 2;
- deslocamento = 2500 % 1024 = 452;
- se tabela[2] = quadro 7;
- endereco fisico = 7 * 1024 + 452 = 7620.

## TLB

TLB e cache de traducoes recentes da tabela de paginas. Sem TLB, cada acesso a memoria pode exigir primeiro acessar a tabela e depois o dado, duplicando custo. Com hit na TLB, a traducao e quase imediata.

Tempo efetivo aproximado:

```text
EAT = hit_rate * tempo_hit + miss_rate * tempo_miss
```

Na explicacao, diga: TLB melhora desempenho porque explora localidade temporal e espacial das referencias de memoria.

## Protecao em paginacao

Entradas da tabela podem ter bits:

- valido/invalido;
- leitura/escrita/execucao;
- usuario/kernel;
- dirty/modificado;
- referenced/acessado.

Se o processo acessa pagina invalida ou sem permissao, ocorre trap para o SO.

## Paginacao hierarquica

Usada para evitar tabela de paginas gigante. Em vez de uma tabela plana, ha niveis. O endereco logico e quebrado em indices de tabelas e deslocamento.

Vantagem: so aloca tabelas para regioes realmente usadas.

Custo: mais acessos para caminhar nas tabelas, mitigado pela TLB.

## Segmentacao

Segmentacao enxerga o programa como segmentos logicos: codigo, dados, pilha, heap, bibliotecas. Cada segmento tem base e limite.

Endereco logico:

```text
segmento s | deslocamento d
```

O hardware consulta tabela de segmentos. Se `d < limite[s]`, fisico = `base[s] + d`.

Vantagens:

- combina com a visao do programador;
- facilita compartilhamento e protecao por modulo;
- segmentos podem ter tamanhos diferentes.

Desvantagens:

- fragmentacao externa;
- alocacao e compactacao mais complexas.

## Paginacao vs segmentacao

| Criterio | Paginacao | Segmentacao |
|---|---|---|
| Unidade | tamanho fixo | tamanho variavel |
| Visao | fisica/gerencial | logica/programador |
| Fragmentacao | interna | externa |
| Protecao | por pagina | por segmento |
| Compartilhamento | possivel | natural por modulo |

## Respostas prontas

Por que paginacao elimina fragmentacao externa?

> Porque paginas e quadros possuem tamanho fixo, entao qualquer pagina livre pode ocupar qualquer quadro livre. A memoria fisica nao precisa conter o processo em bloco continuo.

Por que ainda existe fragmentacao interna?

> Porque a ultima pagina de um processo raramente e preenchida exatamente ate o fim.

Por que TLB e importante?

> Porque sem ela a traducao de endereco exigiria consultar a tabela de paginas com muita frequencia. A TLB guarda traducoes recentes e reduz acessos extras a memoria.

## Proximo Artigo

[Ir para PO - sistema de arquivos](10-po-sistema-arquivos.md)
