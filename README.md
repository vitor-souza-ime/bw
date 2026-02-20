# 🧱 Blocks World – Soar Production System

Este repositório implementa o clássico problema **Blocks World** utilizando o sistema cognitivo **Soar**, por meio de regras de produção (productions) que modelam proposição, avaliação, aplicação de operadores e monitoramento do estado.

🔗 Repositório: [https://github.com/vitor-souza-ime/bw](https://github.com/vitor-souza-ime/bw)

---

## 📌 Descrição do Problema

O cenário inicial contém três blocos:

* A
* B
* C

Todos estão posicionados diretamente sobre a mesa (table) e não suportam nenhum outro bloco.

### 🎯 Objetivo

Organizar os blocos de forma que:

```
A
B
C
table
```

Ou seja:

* A deve estar sobre B
* B deve estar sobre C
* C deve estar sobre a mesa

Representação final esperada:

```
C B A
Goal Achieved (three blocks).
```

---

## 🧠 Modelagem no Soar

O sistema é estruturado com regras do tipo:

```
sp {nome-da-producao
   condições
-->
   ações
}
```

A arquitetura segue o ciclo padrão do Soar:

1. **Inicialização do estado**
2. **Elaborações**
3. **Proposição de operadores**
4. **Avaliação de operadores**
5. **Aplicação do operador**
6. **Monitoramento**
7. **Verificação de meta (halt)**

---

## ⚙️ Estrutura das Produções

### 🔹 Inicialização

* `blocks-world*propose*initialize-blocks-world`
* `blocks-world*apply*initialize`

Define:

* Objetos (A, B, C, table)
* Relações `ontop`
* Estado desejado
* Mensagens iniciais

---

### 🔹 Elaborações

Produções responsáveis por derivar conhecimento implícito:

* `P1*elaborate*block*clear`
  Determina quais blocos estão livres (clear)

* `P2*elaborate*table*clear`
  A mesa é sempre considerada livre

* `P3*elaborate*object-on-table`
  Marca objetos posicionados corretamente

* `P4*elaborate*object-on-inplace`
  Identifica blocos que já estão na posição desejada

---

### 🔹 Proposição de Operadores

* `P5*propose*move-block`

Propõe operador `move-block` se:

* O bloco está livre
* O destino está livre
* O movimento ainda não existe

---

### 🔹 Avaliação de Operadores

* `P6*evaluate*move-block*best*move-block-to-table`
* `P7*evaluate*move-block*better*move-to-goal`

Critérios heurísticos:

* Preferência por movimentos que levem ao estado desejado
* Penalização de movimentos desnecessários

---

### 🔹 Aplicação

* `P10*apply*move-block*internal`
* `P10*apply*move-block*internal*done`

Atualiza a relação `ontop` e ativa o monitoramento de impressão.

---

### 🔹 Monitoramento

* `P12*monitor*move-block`
* `P13*monitor*move-block*print-1stack`
* `P13*monitor*move-block*print-2stack`
* `P13*monitor*move-block*print-3stack`

Exibe o estado intermediário da pilha após cada movimento.

---

### 🔹 Condição de Parada

* `P11*halt*all-blocks-in-desired-position*three-blocks`

Quando:

* A está no lugar correto
* B está no lugar correto
* C está no lugar correto

O sistema imprime:

```
C B A
Goal Achieved (three blocks).
```

E executa `halt`.

---

## ▶️ Como Executar

1. Instale o **Soar**.
2. Carregue o arquivo `.soar` no interpretador.
3. Execute:

```
run
```

O sistema executará automaticamente até atingir o estado meta.

---

## 🏗 Conceitos Envolvidos

* Representação simbólica de estados
* Sistemas baseados em regras
* Planejamento em espaço de estados
* Heurísticas de avaliação
* Arquitetura cognitiva Soar
* Manipulação simbólica de estruturas hierárquicas

---

## 📚 Aplicações Didáticas

Este projeto é ideal para:

* Ensino de Inteligência Artificial simbólica
* Introdução ao Soar
* Demonstração de sistemas baseados em produção
* Discussão sobre planejamento e busca heurística
* Modelagem de problemas clássicos de IA

---

## 🧩 Possíveis Extensões

* Aumento do número de blocos
* Estratégias alternativas de avaliação
* Comparação com algoritmos clássicos de busca (BFS, DFS, A*)
* Inclusão de métricas de custo
* Geração automática de estados iniciais

---

## 👨‍🏫 Autor

Vitor Amadeu Souza
Professor e Pesquisador em Computação


