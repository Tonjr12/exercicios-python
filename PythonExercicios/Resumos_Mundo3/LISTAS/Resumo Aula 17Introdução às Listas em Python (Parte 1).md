# Introdução às Listas em Python (Parte 1)
## Conceitos Práticos: Mutabilidade, Métodos de Inserção e Exclusão

Diferente das tuplas, as listas são coleções dinâmicas e mutáveis. Elas utilizam colchetes `[]` como delimitadores de sintaxe.

---

## 1. Comandos de Inserção Dinâmica

Nas listas, podemos injetar novos elementos a qualquer momento usando dois métodos principais:

* **`.append(valor)`**: Adiciona o elemento automaticamente no **final** da lista.
* **`.insert(posição, valor)`**: Insere o elemento em uma **posição específica**, empurrando os elementos seguintes para a direita, sem apagar nenhum dado.

---

## 2. Comandos de Exclusão

Para remover itens de uma lista, o Python oferece três ferramentas para cenários diferentes:

* **`del lista[índice]`**: Remove o item baseado na posição informada.
* **`.pop(índice)`**: Remove o item da posição informada (se deixar vazio, remove o último) e "retorna" esse valor caso você queira guardá-lo em uma variável.
* **`.remove(valor)`**: Remove o item baseado no **conteúdo** (o nome/número), e não pela posição. Se houver valores duplicados, ele elimina apenas a primeira ocorrência.

---

## 3. Criação de Listas por Iteração

Podemos criar listas vazias e preenchê-las dinamicamente usando laços `for` combinados com entradas de teclado:

```python
valores = list() # Ou valores = []
for cont in range(0, 5):
    valores.append(int(input('Digite um valor: ')))

##########################################################################################

# Introdução às Listas — Estruturas Mutáveis e Métodos Dinâmicos
## Conceitos Práticos: Manipulação Baseada em Métodos Dedicados (`append`, `sort`, `insert`)

Diferente das tuplas, que são imutáveis e estáticas, as listas em Python são coleções altamente dinâmicas que permitem a alteração de seu estado em tempo de execução.

---

## 1. Anatomia dos Novos Métodos Utilizados

O Python disponibiliza "botões internos" (métodos) específicos para cada tipo de coleção. No tratamento de Listas, três se destacam para controle de fluxo básico:

* **`.append(objeto)`**: Pega o valor coletado (neste caso, as strings digitadas no `input`) e injeta automaticamente na última posição disponível da memória da lista, expandindo seu tamanho.
* **`.sort()`**: Executa um algoritmo interno de ordenação que altera o arranjo original dos elementos. No caso de strings, reorganiza o conjunto de forma alfabética direta (A-Z).
* **`.insert(índice, objeto)`**: Realiza uma inserção indexada. Ao definir a posição `0`, o método aloca o novo elemento na primeira gaveta da estrutura e desloca automaticamente os índices de todos os elementos subsequentes uma posição para a direita (+1), preservando os dados sem sobrescrever nada.

---

## 2. Código Fonte Consolidado e Higienizado

```python
# Inicialização da estrutura mutável vazia
amigos = []

# Laço iterativo para alimentação dinâmica da lista
for c in range(1, 4):
    amigos.append(str(input('Digite um amigo: ')))

# Ordenação alfabética em tempo de execução
amigos.sort()
print(f'Lista ordenada: {amigos}')

# Inserção indexada na posição inicial (Gaveta 0)
amigos.insert(0, 'Amigo')
print(f'Lista com inserção na posição 0: {amigos}')