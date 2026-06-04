Markdown
# Exercício 75 — Análise de Dados em uma Tupla
## Conceitos Práticos: Inicialização Composta por Empacotamento, Métodos de Busca e Proteção contra Exceções

Este desafio consolida a captura dinâmica de múltiplos dados diretamente para estruturas imutáveis e reforça o tratamento preventivo de erros ao buscar elementos no Python.

---

## 1. Estrutura de Leitura Avançada (*Tuple Packing*)

Para ler dados vindos do teclado sem a necessidade de poluir a memória criando variáveis temporárias individuais (`n1`, `n2`, `n3`, `n4`), usamos os parênteses externos como delimitadores de uma única coleção de expressões:

```python
num = (
    int(input('Digite um número: ')),  # Item do índice 0
    int(input('Digite outro número: ')),  # Item do índice 1
    int(input('Digite mais um número: ')),  # Item do índice 2
    int(input('Digite o último número: '))  # Item do índice 3
) # Fechamento da estrutura da tupla
💡 Por que a sintaxe funciona assim?
O primeiro parênteses antes de tudo ( abre o "embrulho" da tupla. Cada comando int(input()) opera com seus próprios parênteses internos regulamentares. As vírgulas atuam separando os elementos na memória, e o último parênteses ) sela o pacote como uma Tupla imutável.

2. Métodos e Lógica de Análise
A) Contagem de Ocorrências com .count()
O método .count(valor) vasculha a tupla de ponta a ponta e retorna um número inteiro indicando a quantidade de vezes que aquele elemento aparece. Protegemos a exibição usando o operador de associação in:

Python
if 9 in num:
    print(f'O número 9 apareceu {num.count(9)} vezes')
else:
    print('O número 9 não foi digitado')
B) Localização e o Ajuste Humano com .index() + 1
O método .index(valor) retorna a posição em que o elemento foi encontrado pela primeira vez.

Indexação Computacional: O Python começa a contar as "gavetas" da memória a partir do zero (0).

Contagem Humana: Nós contamos de forma ordinal (1ª posição, 2ª posição...).

Para que a resposta na tela faça sentido para o usuário, aplicamos uma adição matemática externa (+ 1) fora dos parênteses do método para corrigir a diferença de contagem:

Python
if 3 in num:
    print(f'O número 3 apareceu na {num.index(3) + 1}ª posição')
else:
    print('O número 3 não foi digitado')
⚠️ Atenção: O uso do if 3 in num: é obrigatório aqui. Se tentarmos usar o .index(3) num conjunto onde o 3 não existe, o Python interrompe a execução com um erro crítico de ValueError.

C) Filtragem de Elementos Pares com for
Para analisar e mostrar apenas valores específicos de dentro da tupla, iteramos sobre cada item (n) aplicando o operador modular % 2 == 0 (resto da divisão por 2 igual a zero):

Python
print('Os valores pares digitados foram: ', end='')
for n in num:
    if n % 2 == 0:
        print(f'{n} ', end='')
3. Código Fonte Completo e Protegido
Python
# Entrada de dados em formato de empacotamento
num = (int(input('Digite um número: ')),
       int(input('Digite outro número: ')),
       int(input('Digite mais um número: ')),
       int(input('Digite o último número: ')))

print(f'\nOs valores digitados foram: {num}')

# A) Verificação do número 9
if 9 in num:
    print(f'O número 9 apareceu {num.count(9)} vezes')
else:
    print('O número 9 não foi digitado')

# B) Verificação da posição do número 3
if 3 in num:
    print(f'O número 3 apareceu na {num.index(3) + 1}ª posição')
else:
    print('O número 3 não foi digitado')

# C) Listagem dos números pares
print('Os valores pares digitados foram: ', end='')
for n in num:
    if n % 2 == 0:
        print(f'{n} ', end='')