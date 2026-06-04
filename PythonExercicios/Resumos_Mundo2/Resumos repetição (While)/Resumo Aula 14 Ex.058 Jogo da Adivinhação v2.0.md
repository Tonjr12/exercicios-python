# Resumo Aula 14 (Ex 58): Jogo da Adivinhação v2.0

Evolução da lógica de repetição com controle booleano.

### 🔑 Conceitos Chave:

* **Boolean Toggle** (Alternância Booleana):
  Usamos `acertou = False` para iniciar o laço. O `while` 
  continua rodando "enquanto NÃO acertou".
* **Increment Counter** (Contador de Palpites):
  A variável `palpite += 1` registra cada tentativa do 
  usuário dentro do laço.
* **Hints Logic** (Lógica de Dicas):
  O uso de `if/elif` dentro do laço ajuda o jogador, 
  indicando se o número secreto é **maior** ou **menor**.
* **Random Module**:
  O `randint(0, 10)` garante que o computador escolha um 
  número aleatório a cada nova execução[cite: 18].