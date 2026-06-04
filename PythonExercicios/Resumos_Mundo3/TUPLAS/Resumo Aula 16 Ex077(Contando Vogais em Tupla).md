# Exercício 77 — Contando Vogais em Tupla
## Conceitos Práticos: Iteração em Cadeias de Caracteres (Strings) e Laços Aninhados

Este desafio demonstra a capacidade do Python de tratar strings como sequências iteráveis (listas de caracteres), permitindo análises internas profundas sem a necessidade de conversão de tipos.

---

## 1. Strings como Iteráveis

No Python, uma palavra (string) é, na verdade, uma coleção ordenada de caracteres. Isso significa que podemos aplicar o laço `for` diretamente em uma palavra para extrair suas letras de forma isolada:

```python
palavra = "python"
for letra in palavra:
    print(letra) # Imprime: p, y, t, h, o, n (um por linha)
2. Lógica de Laços Aninhados (Nested Loops)
Para analisar subelementos (letras) dentro de elementos (palavras) de uma coleção (tupla), estruturamos a lógica em camadas:

Laço Externo: Extrai a string inteira de dentro da tupla.

Laço Interno: Desmembra essa string específica e avalia cada caractere contra a máscara de validação (in 'aeiou').

O Filtro de Associação (in)
Em vez de testar if letra == 'a' or letra == 'e'..., usamos o operador in contra uma string estática contendo todas as vogais. Se o caractere testado residir na máscara, a condição é verdadeira.