NÃO FINALIZADO
PROXIMOS PASSOS: 
- Fazer as conclusões do achados no eda
- gerar requirements.txt
- talvez valha criar yaml para criar env 

# Student Depression Risk Prediction

Projeto de análise exploratória e modelagem preditiva para investigar fatores associados à depressão em estudantes e avaliar modelos capazes de identificar padrões relacionados à variável-alvo `Depression`.

O projeto está organizado em três notebooks, que cobrem desde a exploração dos dados até a avaliação e interpretação de um modelo registrado no MLflow.

## Estrutura do projeto

```text
.
├── eda.ipynb
├── model_mlflow.ipynb
├── model_mlflow_analise.ipynb
└── README.md
```

## Notebooks

### 1. `eda.ipynb` — Análise exploratória dos dados

Etapa de exploração e compreensão da base de estudantes.

Principais atividades:
- Inspeção da estrutura e dos tipos das variáveis;
- Verificação da qualidade dos dados e de valores ausentes;
- Estatísticas descritivas;
- Análise das distribuições das variáveis;
- Comparação de características entre estudantes com e sem depressão;
- Testes estatísticos, incluindo qui-quadrado e teste t de Welch;
- Análise de relações entre variáveis numéricas.

### 2. `model_mlflow.ipynb` — Treinamento e rastreamento dos modelos

Etapa de preparação dos dados, treinamento, avaliação e registro dos experimentos.

Principais atividades:
- Pré-processamento das variáveis;
- Separação dos dados em conjuntos de treino e teste;
- Treinamento e comparação de modelos:
  - Dummy Classifier;
  - Decision Tree;
  - Random Forest;
  - XGBoost;
  - LightGBM;
- Ajuste de hiperparâmetros com `RandomizedSearchCV`;
- Avaliação dos modelos por métricas de classificação;
- Rastreamento de parâmetros, métricas e artefatos com MLflow;
- Registro de modelos no MLflow Model Registry.

### 3. `model_mlflow_analise.ipynb` — Análise e interpretação do modelo

Etapa dedicada à avaliação mais detalhada do modelo registrado no MLflow.

Principais atividades:
- Carregamento do modelo registrado no MLflow;
- Análise da curva ROC e da métrica AUC;
- Seleção de limiar de classificação utilizando o índice de Youden;
- Avaliação por matriz de confusão e relatório de classificação;
- Interpretação das previsões com SHAP;
- Análise da importância global das variáveis e de suas contribuições para as previsões.

## Tecnologias utilizadas

- **Python** — linguagem de programação;
- **Pandas e NumPy** — manipulação e preparação dos dados;
- **Matplotlib e Seaborn** — visualização de dados;
- **Scikit-learn** — pré-processamento, treinamento e avaliação;
- **XGBoost e LightGBM** — algoritmos de machine learning;
- **MLflow** — rastreamento de experimentos e registro de modelos;
- **SHAP** — interpretação das previsões.

## Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/guisakuda/git_depression_risk_prediction.git
   ```

2. Acesse a pasta do projeto:
   ```bash
   cd git_depression_risk_prediction
   ```

3. Instale as dependências utilizadas nos notebooks. Caso exista um arquivo `requirements.txt`, execute:
   ```bash
   pip install -r requirements.txt
   ```

4. Abra os notebooks em Jupyter Notebook, JupyterLab ou VS Code e execute as etapas na sequência:
   1. `eda.ipynb`
   2. `model_mlflow.ipynb`
   3. `model_mlflow_analise.ipynb`

> **Observação:** a execução dos notebooks depende da disponibilidade da base de dados e da configuração do ambiente Python. Os caminhos dos arquivos de dados e do MLflow podem precisar ser ajustados conforme o ambiente.

## MLflow e arquivos locais

O MLflow pode gerar arquivos e diretórios locais, como `mlruns/` e `mlflow.db`, utilizados para armazenar informações de experimentos e rastreamento.

Esses arquivos são artefatos de execução e, em geral, não precisam ser versionados no Git. Para mantê-los fora do repositório, inclua no `.gitignore`:

```gitignore
mlruns/
mlflow.db
mlflow.db-wal
mlflow.db-shm
```

Se for necessário preservar o histórico de experimentos, faça backup desses arquivos separadamente.

## Observação sobre o uso dos resultados

Este projeto tem finalidade analítica e educacional. Os padrões identificados na base não estabelecem relações causais e as previsões dos modelos não devem ser utilizadas como diagnóstico clínico ou substituto de avaliação profissional.
