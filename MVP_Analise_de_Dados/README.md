# MVP — Análise de Dados e Boas Práticas

## Análise Exploratória e Pré-processamento de Indicadores de Saúde Associados ao Diabetes — BRFSS 2015

**Aluno:** João Paulo do Espírito Santo Queiroz  
**Matrícula:** 4052026000865  
**Instituição:** PUC-Rio  
**Data:** 20/12/2026  
**Versão:** 1.0

## Objetivo

Realizar a análise exploratória e o pré-processamento de indicadores de saúde associados ao diabetes, dando continuidade aos trabalhos desenvolvidos anteriormente nas disciplinas de Machine Learning e Engenharia de Dados.

## Dataset

- CDC Diabetes Health Indicators — BRFSS 2015.
- 253.680 registros.
- 22 variáveis.
- Arquivo: diabetes_012_health_indicators_BRFSS2015.csv.

A base utilizada é a mesma dos MVPs anteriores e está disponível neste repositório.

[ Acessar dataset](../MVP01/dataset/diabetes_012_health_indicators_BRFSS2015.csv)

## Etapas desenvolvidas

- Definição do problema e das perguntas de pesquisa.
- Análise exploratória dos dados.
- Verificações de qualidade.
- Estatísticas descritivas.
- Visualização e comparação dos indicadores.
- Pré-processamento e documentação das decisões.
- Validação da integridade dos dados.

## Resultado do pré-processamento

| Indicador | Base original | Base preparada |
|---|---:|---:|
| Registros | 253.680 | 253.680 |
| Variáveis | 22 | 22 |
| Valores ausentes | 0 | 0 |
| Memória utilizada | 42,58 MiB | 5,32 MiB |

A conversão dos tipos de dados resultou em uma redução de 87,5% no consumo de memória, preservando os valores originais.

## Tecnologias utilizadas

- Python 3.13.18
- Pandas 2.2.3
- NumPy 2.4.6
- Matplotlib 3.10.0
- Seaborn 0.13.2
- Google Colab
- GitHub

## Como executar

1. Abra o notebook no Google Colab.
2. Conecte-se ao ambiente de execução.
3. Execute todas as células na ordem apresentada.
4. O dataset será carregado diretamente do GitHub.

Não é necessário realizar o download manual dos dados.

## Acesso ao trabalho

- [Notebook no GitHub](MVP_Analise_de_Dados_BRFSS_2015.ipynb)
- [Notebook no Google Colab](https://colab.research.google.com/drive/1hc9aJ5ieqc2OVXJqPTbc70twuUqXlFCG?usp=sharing)

## Referências

- [CDC — BRFSS 2015](https://www.cdc.gov/brfss/annual_data/annual_2015.html)
- [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/891/cdc+diabetes+health+indicators)
- [Diabetes Health Indicators Dataset — Kaggle](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset)
