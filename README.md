# Desafio-03-O-Mist-rio-do-Festival-Ilha-do-Som

1- Squad: 
Ciência de Dados: Israel de Menezes, Robert Araújo dos Santos, Wildney Luis Tavares Nunes Junior, Yan Souza Melo.
Automação com IA: João Gabriel Froes Cruz.

2- Ferramenta usada: Google Sheets.

3- Link da planilha do squad:
https://docs.google.com/spreadsheets/d/1ocoLW89g6XG3Kj-kszoKsV808L7HH-VsoZ0DnS9DI4Y/edit?usp=drivesdk

4- Como foi feito:
Os relatos foram reunidos na aba relatos da planilha do squad por meio de uma automação que extrai os dados html da página de feedbacks, enviando para o gemini que em seguida estrutura os dados em linhas e colunas que por fim foram enviadas para o Google spreedsheet.

O tratamento consistiu na padronização dos formatos dos elementos e exclusão das linhas repetidas na tabela de vendas através das ferramentas disponíveis no google sheets além da criação da coluna valor_numero com o valor da coluna valor_vendido sem a sigla da moeda.

Antes de realizar o cruzamento da tabela relatos com a tabela de vendas, foram criadas as colunas hora e faixa horária, definidas por fórmulas de extrair parte dos valores e de condições aplicadas na coluna data_hora na tabela de relatos.

Com a faixa horária e local como colunas em comum entre as duas tabelas foi possível combinar em linhas da tabela cruzamento as 4 faixas horárias de cada um dos 4 locais, como colunas ficaram o valor vendido, transações recusadas, relatos de problema e média de estrelas todas definidas por fórmulas do google sheets como somas, contagem de valores e média sob condições.

Os mapas de calor foram elaborados em mais duas abas separadas na planilha do squad usando o google sheets ambos aplicando o recurso de formatação condicional em escala de cores em uma tabela dinâmica que foi inserida, possuindo os setores como linhas e as faixas horárias como colunas, mas as células do mapa de calor de vendas sendo o total vendido em R$ e do mapa de relatos a quantidade de críticas. Com isso, as células dessas tabelas com os maiores valores passam a ter tons de cores mais fortes.

5- Mapas de calor:  (como imagem dentro do README: Mapa de vendas).

6- Respostas às perguntas: 
1- Em qual horário e setor houve mais reclamação?
Horário com mais reclamações: faixa de 20h - 22h, concentrando 22 reclamações (53,7% do total).
Já o setor com mais reclamações é o Bar Central, com 12 reclamações (29,3% do total).

2- Qual foi o principal motivo das reclamações em cada local?
No festival inteiro, o motivo mais frequente foi Fila (14 reclamações), seguido de Pagamento (13), Estoque (12) e Outro (2).

3- Onde e quando as reclamações coincidem com a queda nas vendas, ou seja, que problema mais fez o festival perder dinheiro?
Embora a fila seja a reclamação mais comum no geral, ela ocorre principalmente enquanto as vendas ainda estão subindo, o ponto crítico é a Praça de Alimentação entre 20h e 22h, tendo o estoque zerado como o problema que mais fez o festival perder dinheiro.

7- Resumo: 
os 5 campos do contrato de saída, iguais aos da aba Resumo.

8- Recomendações para a diretoria:
1- Replanejar o estoque e a logística de reposição para o horário de pico (a partir das 20h)
2- Reforçar a infraestrutura de pagamento e contingência antes dos shows principais
3- Dimensionar caixas e separar fluxos de compra e retirada nos horários de pico
