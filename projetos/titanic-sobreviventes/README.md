# Analise do titanic 🛥️

> Parte do [ciencia-de-dados-lab](../../README.md). Etapa da trilha: classificação.

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Análise exploratória e modelo de classificação dos sobreviventes do Titanic. |
| **Tipo** | Estudo |
| **Tecnologias** | Python, pandas, scikit-learn, XGBoost, seaborn, Jupyter |
| **Período** | 11/2022 a 10/2023 |
| **Como rodar** | `pip install -r requirements.txt` e abra `notebooks/titanic.ipynb` no Jupyter. |
| **Créditos** | Dados: competição *Titanic* do Kaggle. |
| **Decisão (revisão 2026)** | Arquivar: dataset saturado. |
<!-- ficha-fase0:fim -->

<!-- estrutura:inicio -->
## Sobre o projeto

Competição introdutória do Kaggle, *Titanic: Machine Learning from Disaster*. O objetivo é prever quem sobreviveu ao naufrágio a partir dos dados de cada passageiro: classe, sexo, idade, parentes a bordo, tarifa e porto de embarque.

## O que o notebook faz

1. Carrega `train.csv` (891 passageiros, com a resposta) e `test.csv` (418 passageiros, sem a resposta).
2. Analisa a sobrevivência por sexo, classe, idade e tamanho da família. As mulheres e as crianças sobreviveram mais, como manda a ordem de evacuação da época.
3. Trata dados ausentes, transforma variáveis categóricas, remove outliers e seleciona as features.
4. Compara regressão logística, árvore de decisão, KNN, SVM, Random Forest e XGBoost com validação cruzada e matriz de confusão.
5. Gera `data/processed/submission.csv` no formato de envio do Kaggle.

## Estrutura

```text
Analise do Titanic/
├── data/
│   ├── raw/            # train.csv e test.csv do Kaggle (originais, não editar)
│   └── processed/      # submission.csv gerado pelo notebook e a submissão anterior
├── notebooks/
│   └── titanic.ipynb   # EDA, tratamento, features e modelos
├── doc/                # insumos para agentes e skills
├── requirements.txt
└── README.md
```

## Como rodar

```bash
python -m venv .venv
.venv\Scripts\activate          # no Linux ou macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab notebooks/
```

## Situação

Arquivado na revisão de 2026: o dataset é muito usado e não diferencia o portfólio. Serve como referência de um fluxo completo de classificação.
<!-- estrutura:fim -->
