Introducao_Listas_Parte2.md
Crie este arquivo Markdown na sua pasta do PyCharm para mapear a transição estrutural antes de abrir os novos exercícios:

Markdown
# Listas em Python (Parte 2) — Estruturas Compostas e Aninhamento
## Conceitos Práticos: Matrizes, Cópia de Estruturas e Indexação Dupla

As listas compostas permitem armazenar coleções dentro de outras coleções, criando matrizes multidimensionais de dados relacionados.

---

## 1. A Rastreabilidade por Indexação Dupla

Para acessar dados em uma lista aninhada, utilizamos dois colchetes seguidos:
* O **primeiro colchete** identifica a "gaveta principal" (a sublista).
* O **segundo colchete** identifica o elemento específico dentro daquela sublista.

```python
# Uma lista com sublistas de [Nome, Idade]
pessoas = [['Pedro', 25], ['Maria', 19], ['João', 32]]

print(pessoas[0])      # Retorna a sublista inteira: ['Pedro', 25]
print(pessoas[0][0])   # Retorna apenas o nome: 'Pedro'
print(pessoas[1][1])   # Retorna apenas a idade da Maria: 19
2. A Regra de Ouro: O Perigo da Ligação de Memória
No Python, se você tentar jogar uma lista dentro de outra usando atribuição direta (povo.append(dados)), as duas listas ficam ligadas para sempre na memória. Se você limpar a lista dados, a lista povo também será apagada por tabela!

Para evitar esse bug destruidor de códigos, usamos o fatiamento completo [:], que extrai uma cópia limpa dos dados:
Python
dados = ['Pedro', 25]
povo = []

# DO JEITO CERTO: Tirando uma cópia com [:]
povo.append(dados[:])

---

O seu passaporte para as listas compostas está carimbado! Você venceu a parte mais burocrática de algoritmos manuais com o exercício 80 e está com uma base de lógica fortíssima.

Podemos avançar para o **Exercício 084 (Lista composta e análise de dados)** ou quer tirar alguma dúvida sobre a lógica de empilhamento do 083? Me dê o seu comando! 🚀