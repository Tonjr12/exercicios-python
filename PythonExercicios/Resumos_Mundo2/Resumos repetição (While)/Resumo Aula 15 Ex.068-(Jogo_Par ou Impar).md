# Resumo: Lógica de Jogos e Interrupções Precisas

Um jogo funcional exige que a saída de dados seja sincronizada com o estado (vitória/derrota).

### 🔑 Conceitos Chave:

* **Expression Validation**: Condições em f-strings ou prints não devem 
  usar chavetas `{}` fora de strings formatadas, para evitar erros de tipo.
* **Final Block Indentation**: Mensagens de encerramento ("GAME OVER") 
  devem residir fora do laço `while` para garantir que só rodem no fim.
* **Immediate Break**: O comando `break` deve ser o resultado direto da 
  condição de derrota, impedindo execuções residuais de vitória.