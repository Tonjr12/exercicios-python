# Resumo: Menus Interativos com While

Menus são a base da interface de programas via terminal.

### 🔑 Conceitos Chave:

* **Menu Loop**: 
  O laço deve continuar enquanto a opção de "Sair" não for escolhida (`while opcao != 5`).[cite: 7]
* **Dynamic Update** (Atualização Dinâmica): 
  No caso da opção "Novos Números", as variáveis originais são sobrescritas 
  dentro do laço, e o `while` continua usando os novos valores.[cite: 7]
* **Clean Code (DRY)**: 
  Exibir o menu dentro do `while` evita ter que repetir o comando `print` 
  em cada condição do `if/elif`.[cite: 7]