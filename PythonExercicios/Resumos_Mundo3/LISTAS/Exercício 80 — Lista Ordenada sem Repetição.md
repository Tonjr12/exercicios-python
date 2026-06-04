# Exercício 80 — Lista Ordenada sem Repetição
## Conceitos Práticos: Algoritmos de Inserção Direta (*Insertion Sort* Manual) e Controle de Ponteiros

Este desafio simula os bastidores de um algoritmo de ordenação, exigindo a análise posicional de magnitudes numéricas e o uso do método `.insert()` para organizar dados dinamicamente.

---

## 1. A Lógica dos Três Cenários de Inserção

Sem o botão automatizado `.sort()`, sua mente precisa avaliar três condições distintas para cada número digitado:

### Cenário A: É o primeiro elemento ou o maior de todos?
Se a lista estiver vazia (`len(lista) == 0`) ou se o número digitado for maior ou igual ao último elemento que já está lá dentro (`n >= lista[-1]`), não há segredo: o número vai direto para o final usando o nosso conhecido `.append(n)`.

### Cenário B: Ele deve entrar no meio ou no início?
Se o número não for o maior, precisamos varrer a lista desde a posição zero até o final. Usamos um laço de verificação para testar: *"O número que digitei é menor ou igual ao número que está nessa gaveta atual?"*
* Se for **verdadeiro**, descobrimos o lugar dele! Invocamos o método `.insert(posição, n)` e quebramos o laço de busca (`break`).

---

## 2. Estrutura Visual do Algoritmo

```python
lista = []

for c in range(0, 5):
    n = int(input('Digite um valor: '))
    
    # Cenário A: Início ou Final da lista
    if c == 0 or n > lista[-1]:
        lista.append(n)
        print('Adicionado ao final da lista...')
    else:
        # Cenário B: Varredura interna para descobrir a posição
        pos = 0
        while pos < len(lista):
            if n <= lista[pos]:
                lista.insert(pos, n)
                print(f'Adicionado na posição {pos} da lista...')
                break
            pos += 1

print('-=' * 30)
print(f'Os valores digitados em ordem foram: {lista}')