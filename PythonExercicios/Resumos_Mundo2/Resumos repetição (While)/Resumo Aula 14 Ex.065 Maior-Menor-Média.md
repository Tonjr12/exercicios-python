Resumo: Desafio 065 – Maior, Menor e MédiasUm sistema de análise estatística que processa 
uma sequência de dados de tamanho variável definida pelo usuário. 
🔑 Conceitos Chave:Initial Reference (Referência Inicial): Definir o primeiro número lido 
como o "maior" e o "menor" provisório é a técnica mais segura para iniciar comparações de 
extremos.  Arithmetic Accumulation (Média): A média depende da sincronia perfeita entre o 
somatório dos valores (soma) e o contador de entradas válidas (c).  
Input Normalization: O uso de .upper().strip()[0] garante que o sistema seja resiliente, 
aceitando variações como "sim", "S" ou espaços extras.  Loop Control (Interrupção): O 
controle de continuidade via [S/N] permite que o usuário decida o volume da amostra de 
dados em tempo real.  