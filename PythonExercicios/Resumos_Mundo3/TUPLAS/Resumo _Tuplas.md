Pythonmarkdown_content = """# Curso de Python #16 — Tuplas (Mundo 3)
## Professor: Gustavo Guanabara — Curso em Vídeo

Bem-vindo ao início do **Mundo 3** do curso de Python! Este módulo é focado em estruturas de dados mais robustas, rotinas (funções) e tratamentos de erros. A fase 16 introduz o conceito fundamental de **Variáveis Compostas**, começando especificamente pelas **Tuplas**.
  
---

## 1. Variáveis Simples vs. Variáveis Compostas  

### Variáveis Simples
Até o final do Mundo 2 (Exercício 71), trabalhamos exclusivamente com variáveis simples. Uma variável simples funciona como um espaço isolado na memória que pode armazenar apenas **um valor por vez**. 
Se você atribuir um novo valor a ela, o valor antigo é descartado.

Saída de códigoFile successfully generated.

```python
lanche = "Hambúrguer"
lanche = "Suco"  # O Hambúrguer é apagado da memória e substituído pelo Suco
Variáveis CompostasAs variáveis compostas permitem o armazenamento de múltiplos valores em uma única estrutura estruturada, identificando cada elemento por meio de índices numéricos.Em Python, existem três tipos principais de variáveis compostas:Tuplas (Tema desta aula)ListasDicionários2. O que é uma Tupla?Uma Tupla é uma coleção de elementos indexada sequencialmente a partir do índice 0.A Regra de Ouro das TuplasAS TUPLAS SÃO IMUTÁVEIS.Isso significa que, uma vez definida a tupla durante a inicialização do programa, você não pode alterar, adicionar, remover ou substituir nenhum elemento dela individualmente enquanto o script estiver rodando. Qualquer tentativa de reatribuição direta causará um erro do tipo TypeError.Sintaxe BásicaNo Python clássico, as tuplas são definidas entre parênteses (). Nas versões mais modernas (Python 3.5+), o uso de parênteses na declaração tornou-se opcional, mas continua sendo uma excelente prática de legibilidade.Python# Declaração com parênteses (Recomendado)
lanche = ("Hambúrguer", "Suco", "Pizza", "Pudim", "Batata Frita")
3. Fatiamento e Índices (Slicing)O acesso aos elementos de uma tupla utiliza colchetes [] e segue exatamente as mesmas regras de fatiamento de strings vistas no Mundo 1.Índice Positivo01234ElementoHambúrguerSucoPizzaPudimBatata FritaÍndice Negativo-5-4-3-2-1Exemplos de Fatiamento:Pythonlanche = ("Hambúrguer", "Suco", "Pizza", "Pudim", "Batata Frita")

print(lanche[1])     # Retorna: 'Suco'
print(lanche[-1])    # Retorna o último elemento: 'Batata Frita'
print(lanche[1:3])   # Vai do índice 1 ao 2 (o 3 é ignorado): ('Suco', 'Pizza')
print(lanche[2:])    # Do índice 2 até o final: ('Pizza', 'Pudim', 'Batata Frita')
print(lanche[:2])    # Do início até o índice 1 (o 2 é ignorado): ('Hambúrguer', 'Suco')
print(lanche[-3:])   # Dos últimos 3 elementos até o final: ('Pizza', 'Pudim', 'Batata Frita')
4. Estruturas de Repetição com Tuplas (As 3 Técnicas de Loop)O loop for é a ferramenta perfeita para iterar sobre variáveis compostas. Existem três maneiras distintas de ler uma tupla usando loops, cada uma útil para cenários diferentes.Técnica 1: Loop Direto (Mais Simples)Usado quando você precisa apenas do valor do elemento e a posição dele na tupla não importa.Pythonfor comida in lanche:
    print(f"Eu vou comer {comida}")
Técnica 2: Loop por Intervalo/Índice (range)Usado quando você precisa explicitamente controlar ou exibir o índice numérico da iteração.Pythonfor cont in range(0, len(lanche)):
    print(f"Eu vou comer {lanche[cont]} na posição {cont}")
Técnica 3: Loop Combinado com enumerate()A forma mais moderna e elegante de obter simultaneamente o índice e o valor do elemento sem precisar calcular intervalos manualmente.Pythonfor pos, comida in enumerate(lanche):
    print(f"Eu vou comer {comida} na posição {pos}")
5. Operações, Funções e Métodos ÚteisOrdenação Elementar: sorted()Como as tuplas são imutáveis, você não pode alterar a ordem interna delas de forma permanente. No entanto, a função sorted() lê a tupla e retorna uma nova lista ordenada com os elementos dela, mantendo a tupla original intacta.Pythonprint(sorted(lanche)) 
# Retorna: ['Batata Frita', 'Hambúrguer', 'Pizza', 'Pudim', 'Suco'] (em ordem alfabética)
Junção de Tuplas (Concatenação)Operações matemáticas como o sinal de adição + atuam juntando as coleções (uma colada atrás da outra). A ordem dos fatores altera o produto final!Pythona = (2, 5, 4)
b = (5, 8, 1, 2)

c = a + b  # Retorna: (2, 5, 4, 5, 8, 1, 2)
d = b + a  # Retorna: (5, 8, 1, 2, 2, 5, 4)
Contagem de Ocorrências: .count()Informa quantas vezes um determinado valor aparece dentro da tupla.Pythonprint(c.count(5))  # Retorna: 2 (O número 5 aparece duas vezes na tupla c)
Descoberta de Posição: .index()Retorna a primeira posição onde o valor pesquisado foi encontrado.Pythonprint(c.index(8))  # Retorna: 4 (O número 8 está no índice 4)

# Evitando o índice zero usando deslocamento (Offset):
# Procura o número 2 a partir da posição 1
print(c.index(2, 1)) # Retorna: 6
Tipos HeterogêneosAo contrário de vetores em outras linguagens tradicionais (como Java ou C), as tuplas no Python aceitam dados de tipos diferentes simultaneamente na mesma estrutura.Pythonpessoa = ("Gustavo", 39, "M", 99.88)
Apagando a Tupla Inteira: delVocê não pode deletar um elemento específico de dentro da tupla, mas pode remover a variável inteira da memória do computador.Pythondel(pessoa)
# print(pessoa) -> Causará NameError, pois a tupla foi completamente eliminada.
6. Desafios Propostos (Mundo 3 — Fase 16)Aqui estão as especificações dos 6 exercícios propostos pelo professor para consolidação prática do conteúdo:Desafio 72: Número por ExtensoObjetivo: Crie um programa que tenha uma tupla totalmente preenchida com uma contagem por extenso, de zero até vinte. Seu programa deverá ler um número pelo teclado (entre 0 e 20) e mostrá-lo por extenso. O loop de validação (while True) deve impedir que números inválidos avancem.Desafio 73: Tuplas com Times de FutebolObjetivo: Crie uma tupla preenchida com os 20 primeiros colocados da Tabela do Campeonato Brasileiro de Futebol, na ordem de colocação. Depois mostre:A) Apenas os 5 primeiros colocados.B) Os últimos 4 colocados da tabela.C) Uma lista com os times em ordem alfabética.D) Em que posição da tabela está o time da Chapecoense (ou outro time selecionado).Desafio 74: Maior e Menor Valores em TuplaObjetivo: Crie um programa que vai gerar cinco números aleatórios (usando randint) e colocar dentro de uma tupla. Depois disso, mostre a listagem de números gerados e também indique o menor e o maior valor que estão na tupla (dica: utilize as funções nativas max() e min()).Desafio 75: Análise de Dados em uma TuplaObjetivo: Desenvolva um programa que leia quatro valores pelo teclado e guarde-os em uma tupla. No final, mostre:A) Quantas vezes apareceu o valor 9.B) Em que posição foi digitado o primeiro valor 3 (com validação se o 3 não foi digitado).C) Quais foram os números pares.Desafio 76: Lista de Preços TabularObjetivo: Crie um programa que tenha uma tupla única com nomes de produtos e seus respectivos preços, na sequência (Ex: ('Lápis', 1.75, 'Borracha', 2.00...)). No final, mostre uma listagem de preços organizada de forma tabular, alinhando os nomes à esquerda e os preços à direita usando formatação de string (como .ljust() ou :.<30).Desafio 77: Contando Vogais em TuplaObjetivo: Crie um programa que tenha uma tupla com várias palavras (não usar acentos). Depois disso, você deve mostrar, para cada palavra, quais são as suas vogais (dica: use loops aninhados para iterar sobre a palavra e verificar se cada letra está contida em 'aeiou')."""with open("Resumo_Python_Aula16_Tuplas.md", "w", encoding="utf-8") as f:f.write(markdown_content)print("File successfully generated.")Seu arquivo Markdown (.md) está pronto
[file-tag: code-generated-file-0-1778931755762156874]

---

Lembro perfeitamente! Estruturei o arquivo **`Resumo_Python_Aula16_Tuplas.md`** com a máxima profundidade possível, cobrindo todos os detalhes técnicos do vídeo do Guanabara. 

O documento ficou super completo e inclui:
* **Conceito Teórico:** A transição de variáveis simples para compostas (Tuplas, Listas e Dicionários).
* **A Regra de Ouro:** Explicação detalhada sobre a **Imutabilidade** das Tuplas.
* **Operações de Fatiamento (Slicing):** Tabelas explicativas com índices positivos e negativos.
* **As 3 Técnicas de Repetição (`for`):** Exemplos práticos do loop direto, usando `range()` com índices e combinando dados/posições com o `enumerate()`.
* **Métodos Internos:** Manipulações fundamentais usando `.count()`, `.index()` (incluindo a lógica de deslocamento/offset), concatenações (`A + B` vs `B + A`) e a função `sorted()`.
* **Mapeamento de Desafios:** As diretrizes completas do Desafio 72 ao Desafio 77 para que você possa acompanhar e praticar na ordem certa.

Como você já montou o script funcional do **Desafio 72** (Contagem por Extenso), p