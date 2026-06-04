# Exercício 76 — Lista de Preços com Tabulação
## Conceitos Práticos: Varredura por Índices Cíclicos e Formatação Avançada de Strings (*String Alignment*)

Este desafio demonstra como extrair dados tabulares de uma tupla linear utilizando lógica posicional e aplicando formatação estética diretamente nos placeholders `{}` das f-strings.

---

## 1. Lógica Posicional (Pares e Ímpares)

Em uma tupla onde os dados alternam o seu tipo de forma cíclica (Produto ➡️ Preço ➡️ Produto ➡️ Preço), o controle de exibição é feito avaliando o resto da divisão do índice atual (`pos`):

* **`pos % 2 == 0` (Par)**: Indica que o elemento atual é uma string contendo o nome do produto.
* **`pos % 2 != 0` (Ímpar)**: Indica que o elemento atual é um valor numérico representando o preço.

---

## 2. Máscaras de Alinhamento e Formatação

O Python permite controlar o espaçamento e preenchimento de strings usando símbolos específicos dentro das chaves:

| Sintaxe | Significado Prático |
| :--- | :--- |
| `{:.<30}` | Alinha à esquerda (`<`), reserva 30 espaços e preenche o vazio com pontos (`.`). |
| `{:^40}` | Centraliza o texto (`^`) em um bloco fixo de 40 espaços. |
| `{:>6.2f}` | Alinha à direita (`>`), reserva 6 espaços e força 2 casas decimais de ponto flutuante (`.2f`). |

### O segredo do fluxo: `end=''`
Para que o produto (gerado no bloco `if`) e o preço (gerado no bloco `else`) fiquem na mesma linha do terminal, quebramos o comportamento padrão do `print()` usando o argumento `end=''`, mantendo o cursor na mesma linha para receber a próxima impressão.