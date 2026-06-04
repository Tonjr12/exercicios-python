# Exercício 78 — Maior e Menor Valores na Lista
## Conceitos Práticos: Varredura por Magnitude Dinâmica e Mapeamento Cíclico com `enumerate()`

Este desafio exercita a técnica de monitoramento e atualização de limites estatísticos (máximos e mínimos) em estruturas mutáveis, associada à varredura de índices múltiplos por meio de desempacotamento de tuplas iteráveis.

---

## 1. Monitoramento de Extremos Dinâmicos

A inicialização de flags de controle com dados reais (extraídos no índice `c == 0`) evita o vício de escopo gerado por números estáticos (como assumir que o maior começa em zero). 

Nas iterações subsequentes, os limites mudam apenas quando as regras estruturais de magnitude são satisfeitas:
* `if numeros[c] > maior: maior = numeros[c]`
* `if numeros[c] < menor: menor = numeros[c]`

---

## 2. Desempacotamento de Chave e Valor com `enumerate()`

Métodos básicos de localização (como o `.index()`) realizam buscas lineares que são interrompidas na primeira ocorrência encontrada na estrutura. Para listar todas as ocorrências de um número repetido, recorre-se ao desempacotamento dinâmico via `enumerate()`.

O laço avalia e entrega simultaneamente o índice (`c`) e o valor contido (`v`) de cada posição. O ajuste humano ordinal (`c + 1`) converte o índice de base computacional (0 a 4) para a contagem visual esperada pelo usuário (1º ao 5º).