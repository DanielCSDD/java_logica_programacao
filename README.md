# Java 01 — Lógica e Técnica de Programação

Material didático e repositório de códigos-fonte voltado ao ensino de **Lógica e Técnica de Programação** utilizando a linguagem **Java clássica**, com foco na construção de algoritmos, domínio da sintaxe fundamental e manipulação direta da **Máquina Virtual Java (JVM)** via linha de comando.

## Sobre o Projeto

Este repositório constitui a base de uma trilha progressiva de estudos em Java (precedendo módulos futuros como Programação Orientada a Objetos, Estruturas de Dados e Java Web). Por essa razão, conceitos avançados de Orientação a Objetos não são aprofundados neste volume.

### Metodologia de Ensino
* **Sem IDEs:** Todo o desenvolvimento é realizado em editores de texto simples (como Bloco de Notas, Notepad++ ou editor de terminal), estimulando a atenção à sintaxe, à leitura de mensagens de erro do compilador e ao raciocínio lógico.
* **Execução no Console:** O aluno compila, executa e inspeciona seus programas diretamente no prompt de comando/terminal, compreendendo o papel real do JDK, do JRE e da JVM.
* **Rigor Bibliográfico:** A fundamentação teórica segue as normas da Associação Brasileira de Normas Técnicas (ABNT), com indicação de autoria, ano e página das obras de referência.
* **Ilustrações:** Os fluxogramas, diagramas de memória e esquemas arquiteturais estão hospedados no repositório complementar [`java-01-logica-programacao-ilustracoes`](../java-01-logica-programacao-ilustracoes).

---

## Sumário

1. [Introdução à Lógica e Algoritmos](#1-introdução-à-lógica-e-algoritmos)
   * 1.1 Noções de Lógica e Lógica de Programação
   * 1.2 Definição e Propriedades dos Algoritmos
   * 1.3 Formas de Representação: Linguagem Natural, Fluxograma e Pseudocódigo
2. [O Ecossistema Java e a Arquitetura da JVM](#2-o-ecossistema-java-e-a-arquitetura-da-jvm)
   * 2.1 Breve Histórico e Plataformas Java (SE, EE, ME)
   * 2.2 Portabilidade e o Conceito de Bytecode
   * 2.3 Arquitetura Interna da JVM: Class Loader, Áreas de Memória e Execution Engine
   * 2.4 Desempenho: Compilação Just-In-Time (JIT) e HotSpot
3. [Ambiente de Desenvolvimento e Comandos da JVM](#3-ambiente-de-desenvolvimento-e-comandos-da-jvm)
   * 3.1 JDK, JRE e JVM: Instalação e Variáveis de Ambiente (`JAVA_HOME`, `PATH`, `CLASSPATH`)
   * 3.2 Fluxo de Trabalho no Console: Editando, Compilando (`javac`) e Executando (`java`)
   * 3.3 Inspecionando Bytecodes (`javap`), Empacotamento (`jar`) e Diagnóstico (`jcmd`)
   * 3.4 Erros Comuns de Compilação e Execução no Terminal
4. [Fundamentos do Java Clássico: Variáveis, Tipos e Entrada/Saída](#4-fundamentos-do-java-clássico-variáveis-tipos-e-entradasaída)
   * 4.1 Estrutura Mínima de um Programa Java (`main`), Comentários e Sequências de Escape
   * 4.2 Palavras Reservadas, Identificadores e Convenções de Código
   * 4.3 Tipos Primitivos, Constantes, Casting e Promoção Aritmética
   * 4.4 Expressões e Operadores (Aritméticos, Atribuição, Relacionais e Lógicos)
   * 4.5 Manipulação Básica de Textos (`String`) e Entrada/Saída no Console (`System.out` e `Scanner`)
5. [Estruturas de Decisão e Seleção](#5-estruturas-de-decisão-e-seleção)
   * 5.1 Fluxo Sequencial e Blocos Lógicos
   * 5.2 Condicional Simples (`if`) e Composta (`if/else`)
   * 5.3 Condicional Encadeada (`else if`) e Escopo de Variáveis
   * 5.4 Operador Ternário e Estrutura de Múltipla Escolha (`switch/case`)
6. [Estruturas de Repetição (Laços)](#6-estruturas-de-repetição-laços)
   * 6.1 Repetição com Teste no Início (`while`), Contadores e Acumuladores
   * 6.2 Repetição com Teste no Final (`do/while`)
   * 6.3 Repetição Controlada por Variável (`for`) e Operadores de Incremento/Decremento
   * 6.4 Laços Aninhados e Controle de Fluxo (`break` e `continue`)
7. [Estruturas de Dados Homogêneas: Vetores e Matrizes](#7-estruturas-de-dados-homogêneas-vetores-e-matrizes)
   * 7.1 Vetores (Arrays Unidimensionais): Declaração, Alocação e Iteração
   * 7.2 Matrizes (Arrays Multidimensionais): Declaração e Percorrimento
   * 7.3 Parâmetros da Linha de Comando (`String[] args`)
   * 7.4 Aplicações Clássicas em Vetores: Busca Linear, Menor Valor e Introdução à Ordenação
8. [Modularização Procedural (Métodos Estáticos)](#8-modularização-procedural-métodos-estáticos)
   * 8.1 Decomposição de Problemas (*Top-Down*) e Subalgoritmos
   * 8.2 Métodos Estáticos (`static`): Contexto de Ação (`void`) e Contexto de Resultado (`return`)
   * 8.3 Passagem de Parâmetros e Escopo Local versus Escopo de Classe
* [Referências](#referências)

---

## 1. Introdução à Lógica e Algoritmos

> *Conteúdo em desenvolvimento na branch `docs/cap-01-logica-algoritmos`.*

---

## 2. O Ecossistema Java e a Arquitetura da JVM

> *Conteúdo em desenvolvimento na branch `docs/cap-02-ecossistema-jvm`.*

---

## 3. Ambiente de Desenvolvimento e Comandos da JVM

> *Conteúdo em desenvolvimento na branch `docs/cap-03-ambiente-comandos-jvm`.*

---

## 4. Fundamentos do Java Clássico: Variáveis, Tipos e Entrada/Saída

> *Conteúdo em desenvolvimento na branch `docs/cap-04-fundamentos-java`.*

---

## 5. Estruturas de Decisão e Seleção

> *Conteúdo em desenvolvimento na branch `docs/cap-05-estruturas-decisao`.*

---

## 6. Estruturas de Repetição (Laços)

> *Conteúdo em desenvolvimento na branch `docs/cap-06-estruturas-repeticao`.*

---

## 7. Estruturas de Dados Homogêneas: Vetores e Matrizes

> *Conteúdo em desenvolvimento na branch `docs/cap-07-vetores-matrizes`.*

---

## 8. Modularização Procedural (Métodos Estáticos)

> *Conteúdo em desenvolvimento na branch `docs/cap-08-modularizacao-procedural`.*

---

## Referências

ASCENCIO, Ana Fernanda Gomes; ARAÚJO, Graziela Santos de. **Estruturas de dados**: algoritmos, análise da complexidade e implementações em JAVA e C/C++. São Paulo: Pearson Prentice Hall, 2010.

CAELUM. **Java e orientação a objetos**: apostila do curso FJ-11. [S. l.]: Caelum; Alura, [s.d.].

DAURICIO, Juliana Schiavetto. **Algoritmos e lógica de programação**. Londrina: Editora e Distribuidora Educacional S.A., 2015.

FARIA, Thiago; NORMANDES JUNIOR. **Java e orientação a objetos**. 1. ed. [S. l.]: AlgaWorks, 2015.

FORBELLONE, André Luiz Villar; EBERSPÄCHER, Henri Frederico. **Lógica de programação**: a construção de algoritmos e estruturas de dados. 3. ed. São Paulo: Prentice Hall, 2005.

FRAINER, Juliana. **Metodologia científica**. 2. ed. Indaial: UNIASSELVI, 2020.

ORACLE. **Java Platform, Standard Edition**: Java Virtual Machine Guide, Release 21. [S. l.]: Oracle, out. 2025.

SILVEIRA, Guilherme. **Algoritmos em Java**: busca, ordenação e análise. São Paulo: Casa do Código, 2018.

SILVEIRA, Paulo; TURINI, Rodrigo. **Java 8 prático**: lambdas, streams e os novos recursos da linguagem. São Paulo: Casa do Código, [2014].

SOUZA, James de. **Arquitetura da Máquina Virtual Java**. Campinas: Instituto de Computação, Universidade Estadual de Campinas, [s.d.].
