# Exercício 79 — Valores Únicos em uma Lista
## Conceitos Práticos: Filtros de Inserção com Operadores de Associação (`in` / `not in`)

Este desafio apresenta a lógica de blindagem de coleções contra dados duplicados, utilizando variáveis de escopo temporário para validação antes da alteração do estado da lista.

---

## 1. Lógica de Homologação de Dados

O erro comum ao manipular listas dinâmicas é realizar o `.append()` antes da checagem. Para garantir a integridade de um conjunto de elementos únicos, o fluxo deve seguir três etapas rígidas:

1. **Captura em Escopo Isolado:** Armazenar a entrada do teclado em uma variável simples (`n`).
2. **Validação por Associação (`not in`):** O interpretador varre a lista buscando correspondência. Se não encontrar, a condição é verdadeira.
3. **Injeção Tardia:** O método `.append(n)` só é invocado após a homologação do passo anterior.

---

## 2. Ordenação por Mutabilidade Alternada: `.sort()`

Diferente da função global `sorted()`, que usamos nas tuplas para gerar uma nova estrutura simulada, o método `.sort()` trabalha diretamente na assinatura da lista, reorganizando seus ponteiros de memória de forma crescente e definitiva.