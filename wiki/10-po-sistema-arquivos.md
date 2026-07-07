# Sistema de Arquivos

Fontes usadas na geracao: slide `09-sistema-arquivos` e livro Tanenbaum, capitulo 4.

## Ideia central

Sistema de arquivos oferece uma abstracao persistente sobre armazenamento secundario. Para o usuario, existem arquivos e diretorios; para o SO, existem blocos, metadados, alocacao, cache, permissao e consistencia.

## Arquivo

Arquivo e uma colecao nomeada de informacoes persistentes. Pode representar texto, binario, programa, imagem, banco de dados ou dados de aplicacao.

Atributos comuns:

- nome;
- identificador interno;
- tipo;
- localizacao;
- tamanho;
- permissao;
- dono/grupo;
- datas de criacao, acesso e modificacao.

Operacoes comuns:

- criar;
- abrir;
- ler;
- escrever;
- reposicionar ponteiro;
- truncar;
- fechar;
- remover.

## Estrutura de arquivo

O SO pode tratar arquivo como:

- sequencia de bytes: mais flexivel, comum em UNIX;
- sequencia de registros;
- estrutura complexa reconhecida pelo sistema.

Ponto de prova: quanto menos estrutura o SO impoe, mais liberdade para aplicacoes, mas mais responsabilidade fica na aplicacao.

## Metodos de acesso

Acesso sequencial: le do inicio ao fim, avancando ponteiro. Bom para logs e fitas.

Acesso direto: le/escreve blocos em posicoes arbitrarias. Bom para banco de dados e arquivos grandes.

Acesso indexado: usa indice para localizar registros/blocos rapidamente.

## Diretorios

Diretorio mapeia nomes para entradas de arquivos e metadados.

Operacoes:

- procurar arquivo;
- criar entrada;
- remover entrada;
- listar;
- renomear;
- percorrer hierarquia.

Estruturas:

| Estrutura | Vantagem | Problema |
|---|---|---|
| Um nivel | simples | conflito de nomes entre usuarios |
| Dois niveis | separa usuarios | compartilhamento limitado |
| Arvore | natural e escalavel | exige caminhos e navegacao |
| Grafo aciclico | permite compartilhamento | precisa controlar links |
| Grafo geral | flexivel | ciclos complicam busca/remocao |

```mermaid
flowchart TD
    Raiz["/"] --> Home["home"]
    Home --> Ana["ana"]
    Home --> Bob["bob"]
    Ana --> Rel["relatorio.txt"]
    Bob --> Link["link para relatorio"]
    Rel -. compartilhado .- Link
```

![Diretorios e compartilhamento](../assets/filesystem-tree.svg)

## Caminhos

Caminho absoluto: parte da raiz, como `/home/ana/a.txt`.

Caminho relativo: parte do diretorio atual, como `docs/a.txt`.

## Montagem

Montar e anexar um sistema de arquivos a um ponto da arvore de diretorios. Depois de montado, o usuario acessa os arquivos pelo caminho normal.

## Compartilhamento e protecao

Compartilhar arquivos exige controlar:

- quem pode ler;
- quem pode escrever;
- quem pode executar;
- quem e dono;
- como links e referencias sao contabilizados.

Permissoes estilo UNIX: usuario, grupo e outros; bits de leitura, escrita e execucao.

## Alocacao de arquivos em disco

Alocacao contigua:

- cada arquivo ocupa blocos consecutivos;
- excelente desempenho sequencial;
- sofre fragmentacao externa;
- crescer arquivo pode ser dificil.

Alocacao encadeada:

- cada bloco aponta para o proximo;
- cresce facil;
- ruim para acesso aleatorio;
- ponteiros podem causar overhead/confiabilidade menor.

Alocacao indexada:

- um bloco indice guarda ponteiros para blocos do arquivo;
- bom para acesso direto;
- pode gastar espaco de indice em arquivos pequenos;
- arquivos grandes exigem indices multinivel.

## Espaco livre

Formas comuns:

- bitmap: um bit por bloco, facil achar blocos livres contiguos;
- lista encadeada de blocos livres;
- agrupamento;
- contagem de extents livres.

## Cache e buffer de arquivos

Cache guarda dados acessados recentemente para evitar disco.

Buffer ajusta diferencas de velocidade/tamanho entre produtor e consumidor, ou acumula dados ate formar bloco eficiente.

Ponto de prova: cache acelera repeticao de leitura; buffering lida com transferencia e sincronizacao.

## Consistencia e journaling

Problema: atualizar arquivo pode exigir varias escritas: bloco de dados, bitmap, inode/FCB e diretorio. Se faltar energia no meio, o sistema fica inconsistente.

Journaling registra intencoes em um diario antes de aplicar mudancas. Na recuperacao, o SO reexecuta ou desfaz operacoes incompletas.

Resposta curta:

> Journaling melhora recuperacao porque transforma atualizacoes multiplas em transacoes registradas. Apos falha, o sistema consulta o diario e restaura um estado consistente.

## Camadas do sistema de arquivos

```mermaid
flowchart TD
    App["Aplicacao"] --> API["Chamadas open/read/write/close"]
    API --> VFS["Sistema de arquivos virtual"]
    VFS --> FS["Implementacao: ext, FAT, NFS..."]
    FS --> Cache["Cache/buffer de blocos"]
    Cache --> Driver["Driver de disco"]
    Driver --> Disk["Dispositivo"]
```

## Perguntas provaveis

Explique por que diretorios em arvore sao melhores que diretorio unico.

> Arvore reduz conflito de nomes, organiza arquivos por contexto, permite caminhos hierarquicos e escala melhor para muitos usuarios e projetos.

Compare alocacao contigua, encadeada e indexada.

> Contigua e rapida, mas fragmenta e cresce mal. Encadeada cresce bem, mas dificulta acesso aleatorio. Indexada equilibra crescimento e acesso direto usando blocos de indice.

Por que sistema de arquivos precisa de metadados?

> Porque dados brutos nao bastam; o SO precisa localizar blocos, validar permissoes, controlar tamanho, dono, datas e estado do arquivo.

## Proximo Artigo

[Ir para PO - sistemas de E/S](11-po-sistemas-es.md)
