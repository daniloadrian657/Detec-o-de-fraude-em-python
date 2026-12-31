# Detecção de fraude em cartão de crédito

## O problema
Só cerca de 0,17% das transações da base são fraude. Um modelo que responde sempre "normal" acerta mais de 99% e não detecta nenhuma fraude. Por isso os modelos são avaliados por recall, precisão e F1 da classe de fraude.

- **Recall:** das fraudes reais, quantas o modelo encontrou.
- **Precisão:** das transações marcadas como fraude, quantas eram mesmo fraude.
- **F1:** equilíbrio entre recall e precisão.

Base: https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv (lida direto pelo notebook).

## Preparação dos dados
- `log1p` no valor da transação
- Variáveis de tempo: hora aproximada, segundos desde a transação anterior e transações nos últimos 60 segundos
- Divisão estratificada em treino e teste, com parte do treino usada como validação
- Padronização com `StandardScaler` dentro do Pipeline, para evitar vazamento de dados

## Comparação dos modelos
Foram comparados Regressão Logística, Random Forest e XGBoost, com class weight, undersampling e SMOTE.

PREENCHER: colar a tabela de comparação (recall, precisão e F1).

## Limiar de decisão
Foram testados os limiares 0,5, 0,4, 0,3, 0,2 e 0,1. O critério foi o maior recall com precisão de pelo menos 50% na validação.

PREENCHER: modelo escolhido, limiar e resultado no teste.

## O que o SHAP mostrou
PREENCHER: variáveis que mais pesaram. As variáveis V1 a V28 passaram por PCA, então não é possível saber o que representam.

## O que mudei em relação à aula
- Validação separada para escolher modelo e limiar
- Comparação de formas de tratar o desbalanceamento
- Novas variáveis de tempo
- Busca de hiperparâmetros com mais opções

## Como rodar
Abra `deteccao_fraude.ipynb` no VS Code ou no Google Colab e execute todas as células.

Abra deteccao_fraude.ipynb no VS Code ou no Google Colab e execute todas as células.
