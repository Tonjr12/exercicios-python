# Exercício 74 — Maior e Menor Valores em Tupla
## Conceitos Práticos: Geração Numérica Aleatória e Funções de Agregação (`max` e `min`)

Este desafio demonstra como gerar conjuntos numéricos diretamente em coleções imutáveis e como extrair extremos estatísticos sem a necessidade de laços condicionais complexos.

---

## 1. Inicialização Aleatória de Estruturas Imutáveis

Como as tuplas não aceitam mutações ou adições tardias de elementos após sua criação, a geração de múltiplos dados aleatórios deve ocorrer diretamente no ato da declaração do objeto.

Utilizamos o método `randint(início, fim)` importado do módulo nativo `random`:
```python
from random import randint

# Os 5 sorteios ocorrem simultaneamente na criação da tupla
numeros = (randint(1, 10), randint(1, 10), randint(1, 10), randint(1, 10), randint(1, 10))

# Exercício 74 — Maior e Menor Valores em Tupla
## Conceitos Práticos: Geração Numérica Aleatória e Funções de Agregação (`max` e `min`)

Este desafio demonstra como gerar conjuntos numéricos diretamente em coleções imutáveis e como extrair extremos estatísticos sem a necessidade de laços condicionais complexos.

---

## 1. Inicialização Aleatória de Estruturas Imutáveis

Como as tuplas são imutáveis e não aceitam adições tardias de elementos (como o método `.append()` das listas), a geração de múltiplos dados aleatórios deve ocorrer diretamente no ato da declaração do objeto.

Utilizamos o método `randint(início, fim)` importado do módulo nativo `random`:
```python
from random import randint

# Os 5 sorteios ocorrem simultaneamente na criação da tupla
numeros = (randint(1, 10), randint(1, 10), randint(1, 10), randint(1, 10), randint(1, 10))