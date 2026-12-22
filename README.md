# telecom-analysis

Análise de dados — ConnectaTel
1. Objetivo do projeto
Este projeto tem como objetivo analisar o uso dos serviços de uma empresa de telecomunicações chamada ConnectaTel, que atua no México e na Colômbia.

A análise busca entender como os clientes utilizam chamadas e mensagens, observar diferenças entre os planos Básico e Premium e identificar possíveis valores fora do padrão. Com essas informações, a empresa pode conhecer melhor seus clientes e pensar em melhorias nos planos e nos serviços oferecidos.
2. Datasets utilizados
Foram utilizados três arquivos CSV:
- plans.csv: contém informações sobre os planos oferecidos, como preço, minutos e internet incluídos e custos por uso adicional.
- users_latam.csv: reúne informações dos clientes, como idade, cidade, data de cadastro, plano contratado e data de cancelamento.
- usage.csv: apresenta os registros de uso dos serviços, incluindo chamadas, duração das chamadas e mensagens.
Os arquivos foram relacionados principalmente pelo identificador do usuário (user_id), permitindo juntar as informações dos clientes com seus registros de uso.
3. Etapas realizadas
O trabalho foi desenvolvido em um Jupyter Notebook, seguindo estas etapas:
1. Carregamento e exploração dos dados: importação das bibliotecas e dos três arquivos CSV. Foram verificadas as primeiras linhas, a quantidade de registros, as colunas e os tipos de dados.
2. Verificação da qualidade dos dados: identificação de valores ausentes, possíveis valores inválidos e datas que precisavam ser verificadas.
3. Limpeza dos dados: tratamento do valor -999 na coluna de idade, substituição de ? por valor ausente na coluna de cidade e conversão das colunas de data. Também foram avaliados os valores ausentes nas colunas de duração e comprimento dos registros de uso. Como esses valores dependem do tipo de registro (chamada ou mensagem), foram mantidos quando não se aplicavam àquele tipo de uso.
4. Resumo do uso por cliente: agrupamento dos registros para calcular a quantidade de mensagens, a quantidade de chamadas e o total de minutos em chamadas por usuário. Depois, essas informações foram combinadas com os dados dos clientes.
5. Análise estatística e visualização: cálculo de medidas estatísticas e criação de histogramas para observar a distribuição das idades e do uso, com comparação entre os planos.
6. Identificação de valores atípicos: uso de boxplots e do método IQR para observar possíveis outliers nas variáveis de idade, mensagens, chamadas e minutos de chamadas. A decisão sobre manter ou investigar esses valores foi feita considerando cada variável.
7. Segmentação dos clientes: criação de grupos de uso (baixo, médio e alto) e grupos de idade (jovem, adulto e adulto maior), além de gráficos para visualizar a quantidade de clientes em cada grupo.
8. Conclusões e recomendações: registro dos principais pontos observados e de sugestões iniciais para a empresa, como investigar valores atípicos e avaliar oportunidades relacionadas aos planos e aos grupos de clientes.
4. Ferramentas utilizadas
- Python
- Jupyter Notebook / Google Colab
- pandas
- seaborn
- matplotlib
5. Como executar o notebook
O notebook pode ser aberto pelo Google Colab ou em um ambiente Jupyter local.
Pelo Google Colab
1. Baixe o arquivo S7 Version-Estudiante-Project-ConnectaTel.ipynb deste repositório.
2. Acesse o Google Colab.
3. Clique em Arquivo > Fazer upload de notebook e selecione o arquivo.
4. Disponibilize os três arquivos CSV no ambiente do Colab.
5. Confira os caminhos usados nas células de carregamento. O notebook espera encontrar os arquivos em /datasets/:
   - /datasets/plans.csv
   - /datasets/users_latam.csv
   - /datasets/usage.csv
6. Se os arquivos forem enviados para outra pasta, altere os caminhos no pd.read_csv() para apontar para o local correto.
7. Execute as células em ordem, de cima para baixo.
Em um ambiente local
1. Instale o Python e o Jupyter Notebook, caso ainda não estejam instalados.
2. Instale as bibliotecas utilizadas:
   pip install pandas seaborn matplotlib jupyter
3. Organize o notebook e os arquivos CSV em pastas de fácil acesso.
4. Ajuste os caminhos dos arquivos no notebook, se necessário.
5. Abra o notebook com Jupyter e execute as células em ordem.
6. Guia rápido para reproduzir a análise
Para reproduzir o trabalho, é importante ter os três datasets originais e manter seus nomes de arquivo. Depois de abrir o notebook:
1. Carregue os arquivos plans.csv, users_latam.csv e usage.csv.
2. Execute as etapas de exploração e limpeza.
3. Gere a tabela de uso agregado por cliente.
4. Execute os cálculos estatísticos e os gráficos.
5. Verifique os outliers e as segmentações.
6. Leia as observações e conclusões registradas ao longo do notebook.
Os resultados dependem dos arquivos CSV utilizados. Caso os dados sejam alterados, os números, gráficos e conclusões também poderão mudar.
Observação: este projeto foi desenvolvido como exercício prático de análise de dados. As conclusões e recomendações são baseadas nas verificações e visualizações realizadas no notebook e podem ser aprofundadas com novas análises.
