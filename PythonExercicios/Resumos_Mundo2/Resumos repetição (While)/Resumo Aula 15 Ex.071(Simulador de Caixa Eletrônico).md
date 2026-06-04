Resumo: Desafio 071 – Algoritmo de Decomposição de Valores
Um simulador de saque que utiliza lógica de subtração progressiva para determinar a 
menor quantidade de cédulas possível.

🔑 Conceitos Chave:
Greedy Algorithm (Algoritmo Ambicioso): O sistema tenta sempre entregar a maior cédula
disponível primeiro para reduzir o montante rapidamente.

State Switching (Troca de Estado): A variável ced (cédula atual) muda de valor
(50 → 20 → 10 → 1) toda vez que o montante restante é menor que a cédula em uso.

Counter Reset: O contador de notas (totced) deve ser zerado toda vez que o programa começa
a processar uma nova nota de valor diferente.

Infinite Loop with Break: O laço while True é interrompido apenas quando o valor total a 
ser pago chega exatamente a zero.

💡 Dica de Arquiteto para não se "atrapalhar":
No código, a parte mais "traiçoeira" é o else dentro do while.

O if retira o dinheiro.

O else só roda quando parou de caber aquela nota. É ali que você dá o print do resultado
daquela nota e prepara a próxima.