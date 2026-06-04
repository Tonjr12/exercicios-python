Resumo: Desafio 069 – Análise de Dados do Grupo
Desenvolvimento de um sistema de cadastro demográfico capaz de processar múltiplas 
métricas estatísticas simultaneamente através de filtros condicionais.

🔑 Conceitos Chave:
Multi-Counter Strategy: Utilização de variáveis independentes (cont_pessoas, cont_homens,
cont_mulheres, m_velha) para registrar diferentes perfis populacionais em uma única 
varredura.

Demographic Filtering: Aplicação de operadores lógicos para isolar dados específicos, 
como a contagem de homens ou faixas etárias femininas.

Infinite Loop Control: Emprego da estrutura while True com interrupção por break,
permitindo que o volume de dados seja decidido dinamicamente pelo usuário.

Data Normalization: Uso de .strip().upper()[0] nas entradas de texto para garantir 
que o sistema processe corretamente as escolhas de sexo e continuidade, independentemente 
da formatação do usuário.