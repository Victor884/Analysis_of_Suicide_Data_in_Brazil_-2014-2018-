# Analise de Suicidios no Brasil (2014-2018)

Analise exploratoria e estatistica de dados publicos sobre suicidios no Brasil entre 2014 e 2018. O objetivo e identificar padroes demograficos, ocupacionais e temporais a partir de dados do DATASUS disponibilizados em dataset publico.

> Observacao: o tema e sensivel. A leitura dos resultados deve ser feita com cuidado, evitando conclusoes simplistas ou uso fora de contexto.

## Visao Geral

O projeto usa Python para tratar e analisar dados de ocorrencias, explorando idade, genero, ocupacao e periodo do ano. Alem de visualizacoes exploratorias, o notebook inclui um teste de hipotese para comparar ocorrencias em periodos festivos com os demais dias.

## Perguntas de Analise

- Qual e a distribuicao de idade das ocorrencias?
- Existe diferenca relevante por genero?
- Quais ocupacoes aparecem com maior frequencia nos registros?
- Ha concentracao temporal ou evidencias de aumento em periodos especificos?

## Principais Descobertas

- A idade media observada ficou em aproximadamente 42,6 anos.
- A maior parte dos casos registrados no dataset e do sexo masculino.
- Ocupacoes como aposentado/pensionista, estudante e dona de casa aparecem entre as mais frequentes.
- O teste U de Mann-Whitney indicou evidencia estatistica de diferenca no periodo festivo analisado.

## Metodologia

1. Carregamento e inspecao inicial do dataset.
2. Filtragem de registros relacionados a suicidio.
3. Tratamento de valores nulos e selecao de colunas relevantes.
4. Conversao de datas e criacao de variaveis temporais.
5. Analise exploratoria com graficos.
6. Teste de hipotese para comparacao temporal.

## Stack

- Python
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Statsmodels
- Jupyter Notebook

## Estrutura

```text
Analysis_of_Suicide_Data_in_Brazil_-2014-2018-/
├── README.md
└── indice_de_suicidio.ipynb
```

## Como Executar

1. Baixe o dataset original no Kaggle/DATASUS conforme indicado no notebook.
2. Abra `indice_de_suicidio.ipynb` no Jupyter Notebook, JupyterLab ou Google Colab.
3. Ajuste o caminho do arquivo CSV, se necessario.
4. Execute as celulas sequencialmente.

## Proximos Passos

- Renomear o repositorio para um nome mais limpo, como `brazil-suicide-data-analysis`.
- Adicionar imagens dos principais graficos ao README.
- Separar secoes do notebook em limpeza, EDA, estatistica e conclusoes.
- Adicionar `requirements.txt`.
