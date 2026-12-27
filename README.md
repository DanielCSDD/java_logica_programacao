## 1. Introdução à Lógica e Algoritmos

Antes de escrever qualquer instrução na linguagem Java ou interagir com a Máquina Virtual Java (JVM), é indispensável compreender os fundamentos que sustentam a construção de qualquer programa de computador: o raciocínio lógico e a formalização de algoritmos.

### 1.1 Noções de Lógica e Lógica de Programação

No uso cotidiano, a lógica associa-se à coerência e à racionalidade (FORBELLONE; EBERSPÄCHER, 2005, p. 1). Do ponto de vista conceitual, ela se ocupa da "correção do pensamento", investigando as leis do raciocínio para determinar quais operações são válidas e quais não são, sendo frequentemente descrita como a "arte de bem pensar" ou a "ordem da razão" (FORBELLONE; EBERSPÄCHER, 2005, p. 1). Na Matemática, a lógica constitui a área dedicada a investigar a veracidade das proposições (SOUZA et al., 2011 *apud* DAURICIO, 2015, p. 17).

Na Lógica Proposicional, um exemplo clássico de encadeamento racional é o **silogismo**, argumento formado por duas premissas das quais se extrai uma conclusão logicamente implicada (FORBELLONE; EBERSPÄCHER, 2005, p. 2; GIL, 2019 *apud* FRAINER, 2020, p. 76). Contudo, a linguagem natural está sujeita a argumentos informais e ambiguidades; por isso, a lógica busca estabelecer representações formais que permitam verificar a validade de um raciocínio (FORBELLONE; EBERSPÄCHER, 2005, p. 2).

Quando esses princípios são aplicados à computação, origina-se a **Lógica de Programação**:

> Significa o uso correto das leis do pensamento, da 'ordem da razão' e de processos de raciocínio e simbolização formais na programação de computadores, objetivando a racionalidade e o desenvolvimento de técnicas que cooperem para a produção de soluções logicamente válidas e coerentes, que resolvam com qualidade os problemas que se deseja programar (FORBELLONE; EBERSPÄCHER, 2005, p. 2).

Um aspecto essencial desse estudo é que o raciocínio lógico independe da linguagem escolhida para expressá-lo. Assim como uma mesma ideia pode ser comunicada em diferentes idiomas humanos, uma mesma solução lógica pode ser implementada em distintas linguagens de programação (FORBELLONE; EBERSPÄCHER, 2005, p. 2-3). Para expressar esse raciocínio sem depender imediatamente das particularidades técnicas de uma linguagem específica, utilizam-se os **algoritmos** (FORBELLONE; EBERSPÄCHER, 2005, p. 3).

---

### 1.2 Definição e Propriedades dos Algoritmos

Um **algoritmo** pode ser definido como "uma seqüência de passos que visam a atingir um objetivo bem definido" (FORBELLONE; EBERSPÄCHER, 2005, p. 3) ou, de forma complementar, como "um conjunto de processos ou ações, que seguem uma sequência lógica, para executar uma tarefa" (DAURICIO, 2015, p. 8). Sob a perspectiva da Ciência da Computação, trata-se de qualquer procedimento computacional bem definido que recebe um valor ou conjunto de valores como entrada e produz um valor ou conjunto de valores como saída (CORMEN, 2002 *apud* ASCENCIO; ARAÚJO, 2010, p. 1).

Diferentemente de um ser humano, que resolve situações imprevistas com base em experiência prévia, um computador tradicional não possui conhecimento prévio nem aprende espontaneamente com a execução; portanto, o programador — enquanto construtor de algoritmos — deve especificar cada ação com clareza e precisão, prevendo obstáculos e garantindo que, a partir de um estado inicial e sob as mesmas condições, o algoritmo atinja um estado final previsível em tempo finito (FORBELLONE; EBERSPÄCHER, 2005, p. 3, 9).

De acordo com Knuth (1973 *apud* PIVA JR., 2012 *apud* DAURICIO, 2015, p. 13-14), todo algoritmo é caracterizado por cinco propriedades fundamentais:

* **Finitude:** o algoritmo deve encerrar sua execução após um número finito de passos (DAURICIO, 2015, p. 13).
* **Definição:** cada instrução deve ser precisa, evitando definições que gerem ambiguidade (DAURICIO, 2015, p. 13).
* **Entrada:** atribuição de valores iniciais ao algoritmo, por meio de variáveis ou especificações fornecidas antes ou durante o processamento (DAURICIO, 2015, p. 13).
* **Saída:** valores ou resultados produzidos após o processamento das ações previstas (DAURICIO, 2015, p. 14).
* **Eficácia:** todas as operações devem ser básicas e executáveis em um limite de tempo finito, mesmo sem o auxílio de um computador (DAURICIO, 2015, p. 14).

Esse funcionamento resume-se no fluxo clássico **Entrada → Processamento → Saída**, no qual dados brutos são recebidos, transformados pelas instruções do algoritmo e devolvidos como informação útil (DAURICIO, 2015, p. 14; SILVEIRA, 2018, p. 131).

![Figura 1 - Mecanismo de funcionamento de um algoritmo](../java_logica_programacao_ilustracoes/cap01/fig01-entrada-processamento-saida.png)
*Figura 1 — Mecanismo de funcionamento de um algoritmo. Fonte: Adaptado de Piva Jr. (2012, p. 7 apud DAURICIO, 2015, p. 14).*

Ao projetar um algoritmo, dois critérios ganham destaque: a **corretude**, que verifica se o algoritmo devolve a saída correta para o problema proposto (SILVEIRA, 2018, p. 131), e o **desempenho**, uma vez que toda execução consome recursos computacionais de **tempo** (processamento) e **espaço** (memória) (ASCENCIO; ARAÚJO, 2010, p. 1; DAURICIO, 2015, p. 14). Esse comportamento reflete diretamente a organização básica de um computador, composto por quatro unidades fundamentais: unidade de entrada, unidade de processamento central (CPU), memória e unidade de saída (DAURICIO, 2015, p. 12).

Além disso, conforme demonstrado na literatura de programação estruturada, qualquer algoritmo implementável em computador pode ser construído pela combinação de apenas três estruturas primitivas de controle de fluxo (FORBELLONE; EBERSPÄCHER, 2005, p. 8-9; BÖHM; JACOPINI, 1966 *apud* SOUZA, 2013 *apud* DAURICIO, 2015, p. 69-70):

1. **Estrutura sequencial:** execução linear das instruções, uma após a outra, de cima para baixo (FORBELLONE; EBERSPÄCHER, 2005, p. 4, 8).
2. **Estrutura de decisão (ou seleção):** avaliação de uma condição lógica que determina se um bloco de ações será ou não executado (FORBELLONE; EBERSPÄCHER, 2005, p. 5, 9).
3. **Estrutura de repetição (laços):** reexecução controlada de um trecho de instruções enquanto ou até que uma condição de parada seja satisfeita (FORBELLONE; EBERSPÄCHER, 2005, p. 6-9).

---

### 1.3 Formas de Representação: Linguagem Natural, Fluxograma e Pseudocódigo

Por ser uma linha de raciocínio, um algoritmo pode ser descrito de maneira gráfica ou textual (FORBELLONE; EBERSPÄCHER, 2005, p. 9). Dauricio (2015, p. 45) organiza essas representações em três formas principais: **linguagem natural** (algoritmo não computacional), **fluxograma** e **pseudocódigo** (algoritmo computacional, também chamado de português estruturado).

#### 1.3.1 Linguagem Natural

Consiste em descrever o passo a passo utilizando o idioma cotidiano (DAURICIO, 2015, p. 11, 45). Embora seja intuitiva para o ser humano, a linguagem natural apresenta um obstáculo crítico para a computação: a **ambiguidade** (FORBELLONE; EBERSPÄCHER, 2005, p. 11). Uma frase como *"O pregador foi grampeado durante o conserto"* pode assumir múltiplos sentidos conforme o contexto algo que o computador, desprovido de capacidade interpretativa própria, não consegue resolver (FORBELLONE; EBERSPÄCHER, 2005, p. 11).

**Exemplo — Cálculo da área de um triângulo em linguagem natural** (DAURICIO, 2015, p. 17-18):

```text
Início
  1. Solicitar ao usuário que digite os valores da base (b) e da altura (h).
  2. Calcular a área (A) com a fórmula: A = (b * h) / 2.
  3. Exibir o valor da área (A).
Fim
```

#### 1.3.2 Fluxograma (Diagrama de Blocos)

O fluxograma é uma representação gráfica que substitui extensos blocos de texto por símbolos padronizados interligados por setas, evidenciando visualmente o fluxo de execução do algoritmo (FORBELLONE; EBERSPÄCHER, 2005, p. 9-10; DAURICIO, 2015, p. 44).

| Símbolo | Nome | Função |
| :--- | :--- | :--- |
| Retângulo com cantos arredondados | **Terminal (Terminador)** | Indica o início ou o fim do algoritmo. |
| Seta | **Fluxo** | Indica o sentido e a ordem de execução dos passos. |
| Paralelogramo (ou trapézio/bandeira) | **Entrada / Saída** | Representa a leitura de dados de entrada ou a exibição de resultados. |
| Retângulo | **Processo** | Indica operações, cálculos ou atribuições de valores. |
| Losango | **Decisão** | Avalia uma condição lógica, desviando o fluxo conforme o resultado (verdadeiro ou falso). |

*Quadro 1 — Principais símbolos utilizados em fluxogramas. Fonte: Adaptado de Dauricio (2015, p. 18, 44, 75) e Forbellone e Eberspächer (2005, p. 10).*

Apesar de oferecer clareza visual sobre o fluxo de controle, o fluxograma torna-se trabalhoso para desenhar e manter à medida que o algoritmo cresce, razão pela qual os métodos textuais estruturados são preferidos na prática diária de construção de algoritmos (FORBELLONE; EBERSPÄCHER, 2005, p. 9).

![Figura 2 - Fluxograma do cálculo da área de um triângulo](../java_logica_programacao_ilustracoes/cap01/fig02-fluxograma-area-triangulo.png)
*Figura 2 — Fluxograma para cálculo da área de um triângulo. Fonte: Adaptado de Dauricio (2015, p. 18).*

#### 1.3.3 Pseudocódigo (Português Estruturado)

Para eliminar a ambiguidade da linguagem natural sem exigir o domínio imediato de uma linguagem de programação comercial, adota-se o **pseudocódigo** (ou **português estruturado**), que restringe o idioma a um conjunto fixo de palavras-chave e regras sintáticas próximas às de linguagens reais (FORBELLONE; EBERSPÄCHER, 2005, p. 11; DAURICIO, 2015, p. 16, 45).

Nesse processo, dois conceitos tornam-se centrais e acompanharão todo o aprendizado em Java:
* **Sintaxe:** conjunto de regras que define a ordem e a forma correta de escrever os comandos para que sejam interpretados (DAURICIO, 2015, p. 16, 20).
* **Semântica:** refere-se ao significado lógico das instruções; um algoritmo pode estar sintaticamente correto e, ainda assim, apresentar um erro semântico caso produza um resultado lógico incorreto (DAURICIO, 2015, p. 16, 97).

**Exemplo — Cálculo da área de um triângulo em pseudocódigo** (adaptado de DAURICIO, 2015, p. 18):

```text
Início
  leia (b, h);
  A <- (b * h) / 2;
  escreva (A);
Fim
```

Uma vez concebido e validado o algoritmo — verificando sua lógica por meio de simulação manual com dados reais (SOUZA et al., 2011 *apud* DAURICIO, 2015, p. 20) —, realiza-se a etapa de **codificação**, que consiste na tradução dessa solução algorítmica para uma linguagem de programação como o Java (FORBELLONE; EBERSPÄCHER, 2005, p. 3; DAURICIO, 2015, p. 11-12).

---

### 1.4 Exercícios de Fixação (Raciocínio Lógico)

Antes de avançar para o ecossistema Java, recomenda-se resolver os desafios abaixo em papel ou editor de texto simples, seguindo os quatro passos para resolução de problemas: identificar o problema, imaginar soluções, escolher a mais viável e reavaliá-la (DAURICIO, 2015, p. 45):

1. **Travessia do rio:** um homem precisa atravessar um rio com um barco que comporta apenas ele e mais uma de suas três cargas: um lobo, um bode e um maço de alfafa. O lobo não pode ficar sozinho com o bode, e o bode não pode ficar sozinho com a alfafa. Escreva um algoritmo em linguagem natural com todos os passos para realizar a travessia com segurança (FORBELLONE; EBERSPÄCHER, 2005, p. 12).
2. **Troca de pneu com refinamentos:** escreva três versões progressivas de um algoritmo em linguagem natural para trocar um pneu furado: (a) apenas a sequência linear de troca; (b) incluindo uma verificação condicional se o estepe está em condições de uso; (c) verificando qual pneu está furado antes de iniciar a troca (FORBELLONE; EBERSPÄCHER, 2005, p. 13).
3. **Torre de Hanói (3 discos):** dadas três hastes (`A`, `B` e `C`) e três discos de diâmetros distintos empilhados na haste `A` (o menor sobre o maior), escreva o algoritmo em linguagem natural para transferir todos os discos da haste `A` para a haste `B`, movendo um disco por vez e sem nunca colocar um disco maior sobre um menor (FORBELLONE; EBERSPÄCHER, 2005, p. 12; DAURICIO, 2015, p. 15).
4. **Cálculo de área com validação:** elabore o algoritmo em pseudocódigo para calcular a área de um triângulo (`A <- (b * h) / 2`), acrescentando uma verificação lógica que impeça o cálculo caso a base ou a altura informada seja menor ou igual a zero (adaptado de DAURICIO, 2015, p. 18-19).

