# 📈 Previsão da Inflação (IPCA) com Machine Learning e Deep Learning

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

## 📌 Sobre o Projeto
Este projeto foi desenvolvido como avaliação prática do módulo de **Aprendizagem de Máquinas em Séries Temporais** da Pós-graduação em Inteligência Artificial pelo **iCEV**. 

O objetivo principal é prever a variação mensal da inflação oficial do Brasil — o **Índice Nacional de Preços ao Consumidor Amplo (IPCA)** — aplicando uma esteira completa de algoritmos preditivos, desde a estatística clássica até as redes neurais profundas.

A modelagem lidou com o desafio prático de analisar a série de forma estritamente univariada, tentando extrair padrões em um cenário macroeconómico volátil, sujeito a quebras de tendência e choques externos.

## 🗄️ Fonte dos Dados
Os dados são reais e foram consumidos diretamente de forma automatizada via API do Governo Federal:
* **Fonte:** Sistema Gerenciador de Séries Temporais (SGS) - Banco Central do Brasil.
* **Série:** Código 433 (IPCA - Variação % mensal).
* **Horizonte temporal:** Janeiro de 2010 a Março de 2026.

## ⚙️ Pipeline Metodológico
A resolução do problema seguiu um rigoroso *pipeline* de dados temporais:
1. **Extração e Limpeza:** Tratamento de valores nulos, ajuste de indexação cronológica (`DatetimeIndex`) e conversão monetária.
2. **Análise Exploratória:** Validação da hipótese de raiz unitária através do **Teste de Dickey-Fuller Aumentado (ADF)**, comprovando a estacionariedade da série (d=0).
3. **Engenharia de Features:** Construção de matrizes de defasagem temporal (*Lags* de 1 a 12 meses) para alimentar os algoritmos supervisionados e adequação tridimensional (*reshape*) de tensores para *Deep Learning*.
4. **Validação:** Divisão cronológica rígida (sem vazamento de dados/*data leakage*) entre conjuntos de treino histórico e o horizonte final de teste.

## 🤖 Modelos Avaliados
Foram colocados à prova 6 algoritmos de naturezas distintas:
- **ARIMA** (Estatística Clássica Autorregressiva)
- **Decision Tree Regressor** (Árvore de Decisão Simples)
- **Random Forest** (Ensemble de Bagging)
- **XGBoost** (Ensemble de Gradient Boosting)
- **MLP - Multi-Layer Perceptron** (Rede Neural Feed-Forward)
- **LSTM - Long Short-Term Memory** (Rede Neural Recorrente)

## 📊 Resultados e Conclusão
No horizonte de teste final (representando o cenário económico mais recente), a inércia inflacionária sofreu oscilações que penalizaram fortemente os algoritmos de regressão linear e as árvores tradicionais (frequentemente vitimadas por *overfitting* ou incapacidade de extrapolação paramétrica).

A rede neural **LSTM foi a grande vencedora da avaliação**, sendo a única arquitetura a obter um Coeficiente de Determinação ($R^2$) positivo, além de apresentar os menores índices de erro absoluto e quadrático, provando a sua eficácia em reter o contexto histórico não linear.

| Modelo | MAE | RMSE | MAPE (%) | R² |
| :--- | :--- | :--- | :--- | :--- |
| **LSTM** 🏆 | **0.1962** | **0.2657** | **118.86** | **0.0234** |
| **XGBoost** | 0.2579 | 0.3669 | 119.14 | -0.2200 |
| **Random Forest** | 0.2624 | 0.3237 | 149.53 | -0.4498 |
| **ARIMA** | 0.2812 | 0.3874 | 129.61 | -0.3604 |
| **MLP** | 0.2957 | 0.3807 | 177.63 | -1.0054 |
| **Decision Tree** | 0.4038 | 0.5073 | 215.25 | -2.5615 |

## 🚀 Como Executar
1. Clone o repositório:
   ```bash
   git clone [https://github.com/seu-usuario/seu-repositorio.git](https://github.com/seu-usuario/seu-repositorio.git)
