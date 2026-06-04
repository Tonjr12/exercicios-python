# Resumo Aula 14 (Ex 57): Validação de Dados com `while`

Nesta aula, aprendemos a usar o `while` para forçar o usuário a digitar um dado correto.

### 🔑 Conceitos Chave:

* **Persistence** (Persistência): 
  O programa não deixa o usuário passar enquanto ele não digitar 
  exatamente o que foi pedido.
* **Condition** (Condição): 
  Usamos `while sexo not in 'MF':`. Isso significa: "Enquanto 
  o valor da variável não estiver dentro da string 'MF', repita".
* **Data Slicing** (Fatiamento): 
  O uso de `[0]` no final do input serve para pegar apenas a 
  **primeira letra**, evitando erros se o usuário digitar "Masculino".
* **Refinement** (Refinamento): 
  O uso de `.strip().upper()` garante que espaços e letras 
  minúsculas não quebrem a lógica.