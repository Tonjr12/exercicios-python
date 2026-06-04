'''Resumo: Lógica de Carregamento Progressivo (Super PA)

Sistemas modernos raramente entregam tudo de uma vez; eles perguntam se o usuário quer mais.

### 🔑 Conceitos Chave:

* **Variable Injection**: Iniciar o sistema com uma variável (`mais = quantidade`) 
  em vez de um número fixo torna o software adaptável.
* **Accumulator Logic**: `total = total + mais` é o que define o novo 
  "horizonte" que o laço interno deve alcançar.
* **Persistent State**: Variáveis como `termo` e `cont` mantêm seus valores 
  entre as execuções do laço interno, garantindo a sequência lógica.'''