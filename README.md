# Análise de Suicídios no Brasil (2014-2018)

## Visão Geral do Projeto
Este projeto tem como objetivo realizar uma análise exploratória e estatística dos dados de suicídio no Brasil entre os anos de 2014 e 2018. Utilizando um dataset do DATASUS, buscamos identificar padrões, distribuições e potenciais fatores de risco relacionados a idade, gênero, ocupação e períodos do ano.

## Dados
O conjunto de dados utilizado, `datasus_suicidio_2014_2018.csv`, contém informações detalhadas sobre ocorrências de suicídio, incluindo:
- `estado`: Estado da ocorrência.
- `ano`: Ano da ocorrência.
- `CIRCOBITO`: Circunstância do óbito (filtrado para 'Suicídio').
- `DTOBITO`: Data do óbito.
- `DTNASC`: Data de nascimento.
- `SEXO`: Gênero da vítima.
- `RACACOR`: Raça/Cor da vítima.
- `ESTCIV`: Estado civil da vítima.
- `ESC`: Escolaridade da vítima.
- `OCUP`: Ocupação da vítima.
- `CODMUNRES`: Código do município de residência.
- `LOCOCOR`: Local da ocorrência.
- `ASSISTMED`: Assistência médica.
- `CAUSABAS`, `CAUSABAS_O`: Causa básica do óbito.
- `idade`: Idade da vítima.
- `mes`: Mês da ocorrência.

## Metodologia
1.  **Carregamento e Inspeção Inicial dos Dados**: O dataset foi carregado e inspecionado para entender sua estrutura e tipos de dados.
2.  **Limpeza e Preparação dos Dados**:
    *   Filtragem de registros para incluir apenas casos de 'Suicídio'.
    *   Seleção de colunas de interesse (`DTOBITO`, `SEXO`, `OCUP`, `idade`).
    *   Preenchimento de valores nulos na coluna `SEXO` como 'Desconhecido'.
    *   Remoção de registros com `idade` nula e filtragem para idades superiores a 5 anos.
    *   Renomeação de colunas para maior clareza (`Data Óbito`, `Sexo`, `Ocupação`, `Idade`).
    *   Conversão da coluna `Data Óbito` para o formato `datetime`.
3.  **Análise Exploratória de Dados (EDA)**:
    *   **Distribuição por Idade**: Análise estatística descritiva e visualização da distribuição das idades das vítimas (histograma).
    *   **Distribuição por Gênero**: Análise da proporção de ocorrências entre gêneros (gráfico de pizza).
    *   **Distribuição por Ocupação**: Identificação das ocupações mais frequentes, com foco nas que compõem 80% dos casos (gráfico de barras horizontais).
    *   **Análise Temporal**: Visualização do número de vítimas ao longo dos anos para identificar picos e tendências (gráfico de linha).
4.  **Análise Estatística e Teste de Hipóteses**:
    *   Cálculo da probabilidade de uma vítima ser um estudante do sexo masculino na população e em uma amostra.
    *   Cálculo de intervalo de confiança para a proporção amostral.
    *   **Teste de Hipóteses para Períodos Festivos**: Investigação formal se o número de suicídios aumenta durante as festividades de fim de ano (23 de dezembro a 2 de janeiro), utilizando o Teste U de Mann-Whitney.

## Principais Descobertas
*   **Idade Média**: A idade média das vítimas é de aproximadamente 42.6 anos, com maior concentração de casos entre 29 e 55 anos.
*   **Disparidade de Gênero**: Uma notável disparidade foi observada, com 78.7% dos casos registrados sendo do sexo masculino e 21.3% do sexo feminino.
*   **Ocupações Relevantes**: As ocupações de 'Aposentado/Pensionista', 'Estudante' e 'Dona de Casa' figuram entre as mais frequentes nos registros.
*   **Picos Temporais**: Foram identificados picos de ocorrências, especialmente em 1º de Janeiro de 2017 e 2015, sugerindo uma possível influência de períodos festivos.
*   **Influência de Festas de Fim de Ano**: O teste U de Mann-Whitney revelou que há evidências estatísticas significativas (p-valor < 0.05) para afirmar um aumento no número médio diário de eventos durante o período festivo de fim e início de ano em comparação com outros dias.

## Tecnologias Utilizadas
*   Python
*   Pandas (para manipulação e análise de dados)
*   Matplotlib (para visualização de dados)
*   Seaborn (para visualização estatística de dados)
*   SciPy (para testes estatísticos)
*   Statsmodels (para inferência estatística, como intervalo de confiança)

## Como Executar o Projeto
Este projeto é um notebook Jupyter (`.ipynb`) e pode ser executado em ambientes como Google Colab ou Jupyter Notebook. 
1. Faça o download do arquivo `.ipynb` e do dataset `datasus_suicidio_2014_2018.csv`, link: https://www.kaggle.com/datasets/psicodata/dados-de-suicdio-no-brasil-2014-a-2018.
2. Carregue o notebook em seu ambiente preferido.
3. Certifique-se de que o dataset está acessível no diretório especificado ou atualize o caminho no código (`diretorio = '/content/drive/MyDrive/datasus_suicidio_2014_2018.csv'`).
4. Execute as células sequencialmente para replicar a análise e as visualizações.
