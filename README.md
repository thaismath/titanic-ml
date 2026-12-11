# Titanic: Previsão de Sobrevivência

Projeto da competição [Titanic - Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic) do Kaggle.

## Objetivo
Prever quais passageiros sobreviveram ao naufrágio usando aprendizado de máquina.

## Resultado
- Validação cruzada (5 partes): **82,83%**
- Score no Kaggle: **78,47%** 

## O que foi feito
- Análise exploratória e tratamento de valores ausentes 
- Engenharia de atributos
- Modelos: Regressão Logística e Random Forest (com ajuste contra overfitting)
- Interpretação

## Principais conclusões
- Sexo/título e classe/tarifa foram os fatores mais relevantes.
- O modelo identifica bem quem morreu, mas deixa passar parte dos sobreviventes.

## Tecnologias
Python, Pandas, NumPy, Scikit-learn, Matplotlib

## Como reproduzir
1. Baixe os dados em https://www.kaggle.com/competitions/titanic/data
2. Coloque `train.csv` e `test.csv` na mesma pasta do notebook
3. Execute `titanic_classificacao.ipynb`

## Autora
Thais dos Santos Amorim · [LinkedIn](https://www.linkedin.com/in/thaisdsamorim/)
