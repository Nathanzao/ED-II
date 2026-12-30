# Estrutura de Dados II

Este repositório reúne exercícios e simulações sobre estruturas avançadas de dados em C. A maior parte do conteúdo trabalha com Árvores B e Árvores Digitais.

## Áreas incluídas

### Árvore B

`Arvore B/Arvore B.c` contém uma implementação principal relacionada à estrutura. O código demonstra inserções e operações sobre nós em grau mínimo definido pelo exercício.

### Árvore B com diretório de arquivos

`Árvore B Diretório/` separa a implementação em arquivos e implementa uma árvore B usada para representar arquivos binários. Os componentes incluem:

- `AB-ArquivoBinario.h`: tipos e protótipos;
- `AB-ArquivoBinario.c`: operações da árvore e manipulação dos arquivos;
- `AB-Main.c`: criação da estrutura, inserção, remoção e soma dos valores armazenados;
- arquivos `.bin` para simulação.

### Árvores Digitais

Os diretórios `Árvores Digitais/Trie`, `Árvores Digitais/Patricia` e `Árvores Digitais/Árvore Digital Básica` contêm implementações dos respectivos modelos.

## Tecnologias

- C;
- arquivos binários;
- alocação dinâmica;
- estruturas de dados por ponteiros;
- GCC ou outro compilador C.

## Estrutura

```text
Arvore B/
Árvore B Diretório/
Árvores Digitais/
├── Patricia/
├── Trie/
└── Árvore Digital Básica/
```

## Compilação de exemplo

A implementação da árvore B com diretório pode ser compilada assim:

```bash
cd "Árvore B Diretório"
gcc AB-Main.c -o arvore-b
./arvore-b
```

O programa solicita o tamanho mínimo `T` da árvore e executa as operações configuradas em `main`.
