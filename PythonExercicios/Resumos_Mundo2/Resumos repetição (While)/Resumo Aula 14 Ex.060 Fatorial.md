# Resumo: Fatorial e Acumuladores Progressivos

Diferente da soma (+=), o fatorial usa a multiplicação acumulada (*=).

### 🔑 Conceitos Chave:

* **Starting Point**: O acumulador de multiplicação (`f`) deve sempre 
  começar em **1**. Se começar em 0, o resultado será sempre 0[cite: 8].
* **Step Control (`-1`)**: No `for`, o terceiro parâmetro do `range` 
  indica que estamos contando de trás para frente[cite: 9].
* **Inline Conditionals**: O uso do `if/else` dentro do `print` (ternário) 
  serve para trocar o "x" pelo "=" apenas na última volta do laço[cite: 8].