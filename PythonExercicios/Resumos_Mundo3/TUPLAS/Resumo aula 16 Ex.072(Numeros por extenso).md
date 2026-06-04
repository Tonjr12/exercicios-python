# Exercício 72 — Número por Extenso
## Conceitos Aplicados: Tabelas de Mapeamento (Lookup) e Loops de Validação

Este exercício resolve um problema clássico de programação (converter números em palavras) eliminando a necessidade de criar estruturas gigantescas e repetitivas de `if/elif/else`.

---

## 1. O Conceito de Lookup Table (Tabela de Busca)
Em vez de testar o valor digitado contra 21 condições diferentes, usamos a própria propriedade estrutural da **Tupla** para mapear os dados:
* O índice da tupla funciona como a **chave** (o número inteiro).
* O elemento armazenado funciona como o **valor** (a string por extenso).

Ao digitar `5`, o interpretador do Python vai diretamente à posição `5` da memória da tupla (equivalente à sexta palavra, já que começamos do `0`) e extrai `'cinco'` de forma instantânea.

---

## 2. Validação Robusta de Dados
O uso do bloco `while True` garante que o programa crie um loop infinito seguro. O fluxo funciona assim:
1. **Entrada:** Solicita o número.
2. **Filtro (`if`):** Se estiver entre `0` e `20`, o programa exibe o resultado e aciona o `break` (que quebra o laço e finaliza o script).
3. **Tratamento de Erro (`else`):** Se o número for inválido (menor que 0 ou maior que 20), ele cai no `else`, exibe o aviso de erro e o loop reinicia automaticamente, protegendo o programa contra quebras.

---

## 3. Código Fonte Final

```python
# Inicialização da tupla imutável com os mapeamentos
numero = ('zero', 'um', 'dois', 'tres', 'quatro', 'cinco', 'seis', 'sete', 'oito', 'nove', 'dez',
          'onze', 'doze', 'treze', 'quatorze', 'quinze', 'dezesseis', 'dezessete', 'dezoito', 'dezenove', 'vinte')

while True:
    num = int(input('Digite um número entre 0 e 20: '))
    
    # Validação do intervalo permitido
    if num >= 0 and num <= 20:
        print(f'O número digitado foi {numero[num]}')
        break  # Interrupção do laço infinito
    else:
        print('Valor Inválido')