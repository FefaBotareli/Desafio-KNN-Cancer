# 🧠 Breast Cancer Classification with KNN

Projeto acadêmico de Machine Learning supervisionado para classificação de tumores de mama em **benigno (0)** ou **maligno (1)** utilizando o algoritmo **K-Nearest Neighbors (KNN)**.

O foco do projeto foi aplicar um pipeline completo de análise de dados, desde a exploração até a validação do modelo.

## 🎯 Objetivo

Construir e avaliar um modelo de classificação binária a partir de dados numéricos, aplicando:

- Análise exploratória de dados (EDA)
- Seleção de variáveis
- Validação cruzada
- Otimização de hiperparâmetro

## 🛠 Tecnologias Utilizadas

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

## 🔎 Etapas do Projeto

### 1️ -  Exploração e Tratamento

- Leitura e estruturação do dataset  
- Conversão da variável alvo (B → 0 | M → 1)  
- Estatísticas descritivas  
- Visualização de distribuições e correlações  

### 2️ - Seleção de Features

Seleção de variáveis com maior capacidade discriminatória com base em:

- Correlação estatística  
- Análise visual (boxplots e KDE)  

**Features utilizadas no modelo:**
- `raio_medio`
- `textura_media`
- `concavidade_media`
- `pontos_concavos_medios`
- `simetria_media`
- `dimensao_fractal_media`

### 3️ - Modelagem

- Divisão treino/teste (80/20) com estratificação  
- Validação cruzada (StratifiedKFold – 5 folds)  
- Busca do melhor valor de **K (1–19)**  
- Treinamento com `KNeighborsClassifier`

### 4️ - Avaliação

- Métrica principal: **Acurácia**
- Validação em conjunto de teste
- Simulação de previsão com nova amostra

## 📊 Resultados

O modelo apresentou boa capacidade de separação entre classes, demonstrando aplicação prática de:

- Pipeline básico de Machine Learning
- Seleção orientada por análise exploratória
- Validação cruzada
- Ajuste de hiperparâmetro

## ⚠️ Observação

Projeto desenvolvido para fins acadêmicos utilizando dados públicos.
Não deve ser utilizado para diagnósticos médicos reais.
