Predição de Depressão em Estudantes

Sobre o projeto

Este projeto utiliza técnicas de Ciência de Dados e Machine Learning para analisar fatores associados à depressão em estudantes e desenvolver modelos capazes de identificar padrões relacionados à variável Depression.

O desenvolvimento foi dividido em três notebooks, contemplando desde a análise exploratória até a avaliação e interpretação dos modelos treinados.

Estrutura do projeto

1. Análise Exploratória — eda.ipynb

Etapa dedicada à exploração e compreensão do conjunto de dados.

Principais atividades:

Inspeção da estrutura e qualidade dos dados;

Análise de valores ausentes;

Estatísticas descritivas;

Análise da distribuição das variáveis categóricas, numéricas e binárias;

Comparação das variáveis em relação à ocorrência de depressão;

Aplicação de testes estatísticos, incluindo Qui-quadrado e teste t de Welch;

Análise das relações entre variáveis numéricas.

2. Modelagem e MLflow — model_mlflow.ipynb

Etapa de desenvolvimento, treinamento e comparação dos algoritmos de Machine Learning.

Principais atividades:

Preparação e transformação das variáveis;

Tratamento de valores ausentes;

Separação dos conjuntos de treino e teste;

Treinamento e comparação de diferentes classificadores:

Dummy Classifier;

Decision Tree;

Random Forest;

XGBoost;

LightGBM.

Otimização de hiperparâmetros com RandomizedSearchCV;

Avaliação dos modelos por meio de métricas de classificação;

Registro de parâmetros, métricas e artefatos no MLflow;

Registro dos modelos no Model Registry.

3. Avaliação e interpretação — model_mlflow_analise.ipynb

Etapa dedicada à avaliação detalhada do modelo selecionado e à interpretação de suas previsões.

Principais atividades:

Recuperação do modelo registrado no MLflow;

Geração de probabilidades de classificação;

Análise da curva ROC e da métrica AUC;

Seleção do limiar de classificação pelo índice de Youden;

Avaliação no conjunto de teste por meio da matriz de confusão e métricas de classificação;

Interpretação das variáveis utilizando SHAP;

Análise da importância global e da contribuição das variáveis nas previsões.

Tecnologias utilizadas

Python: linguagem principal do projeto.

Pandas e NumPy: manipulação e análise dos dados.

Matplotlib e Seaborn: visualização de dados.

Scikit-learn: pré-processamento, treinamento, otimização e avaliação dos modelos.

XGBoost e LightGBM: algoritmos de classificação.

MLflow: rastreamento de experimentos, registro e gerenciamento de modelos.

SHAP: interpretação das previsões do modelo.

Fluxo de desenvolvimento

Exploração e compreensão dos dados.

Preparação das variáveis e definição da estratégia de modelagem.

Treinamento e comparação dos algoritmos.

Registro dos experimentos e modelos no MLflow.

Seleção e recuperação do modelo para avaliação detalhada.

Interpretação dos resultados com SHAP.

Observação

O projeto possui finalidade analítica e educacional. Os resultados representam padrões identificados no conjunto de dados e não devem ser interpretados como diagnóstico clínico ou evidência de causalidade.