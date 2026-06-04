# Exercício 73 — Análise de Dados em Tuplas (Tabela do Brasileirão)
## Conceitos Práticos: Fatiamentos Avançados e Métodos de Busca

Neste desafio, manipulamos uma tupla com 20 elementos para extrair subconjuntos de dados específicos e descobrir posições de itens.

---

## 1. Técnicas de Fatiamento (Slicing) aplicado

O fatiamento (`[:]`) gera uma nova sub-coleção sem alterar a estrutura imutável original da tupla.

* **Fatiamento Inicial (`[:5]`)**: Omitir o primeiro valor indica início no índice `0`. O número final `5` é exclusivo, fazendo o Python coletar os índices `0, 1, 2, 3 e 4` (os 5 primeiros colocados).
* **Fatiamento Negativo (`[-4:]`)**: Indica ao interpretador que ele deve contar 4 posições de trás para frente (partindo do último elemento) e coletar tudo dali até o final da tupla (capturando perfeitamente a zona de rebaixamento).

---

## 2. Métodos e Funções de Coleções

### Ordenação sem mutabilidade: `sorted()`
Como as tuplas são imutáveis, métodos de ordenação interna que alteram o objeto original geram erros. A função global `sorted(tupla)` resolve isso gerando uma **nova lista** temporária com os elementos em ordem alfabética.

### Localização Dinâmica: `.index()`
O método `.index('Alvo')` faz uma varredura sequencial na memória buscando a string idêntica fornecida e retorna o **número exato do índice** onde ela reside.

* **Ajuste Humano de Índice (+1)**: Como tabelas esportivas são baseadas na contagem de 1 a 20, e a indexação do Python opera de 0 a 19, o retorno do método `.index()` precisa obrigatoriamente de uma adição matemática externa (`+ 1`) para exibir a colocação real ao usuário.

---

## 3. Cuidados de Sintaxe (Evitando Conflitos)
Ao usar expressões dinâmicas com métodos de texto dentro de uma f-string, as aspas internas do argumento do método devem ser **opostas** às aspas que abriram a string principal para evitar erros de compilação:
```python
print(f"A Chapecoense está no índice {times.index('Chapecoense')}")