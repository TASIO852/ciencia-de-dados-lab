# Analise de dados da Black Friday 🐱‍👤

> Parte do [ciencia-de-dados-lab](../../README.md). Etapa da trilha: regressão.

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Estatística descritiva e modelo de previsão de compras na Black Friday. |
| **Tipo** | Estudo |
| **Tecnologias** | Python, pandas, scikit-learn, XGBoost, seaborn, Jupyter |
| **Período** | 11/2022 a 10/2023 |
| **Como rodar** | `pip install -r requirements.txt` e abra os notebooks de `notebooks/` no Jupyter, na ordem do README. |
| **Créditos** | Dados: Kaggle (*Black Friday*). |
| **Decisão (revisão 2026)** | Arquivar: dataset de curso. |
<!-- ficha-fase0:fim -->

<!-- estrutura:inicio -->
## Sobre o projeto

Desafio *Black Friday Sales Prediction* (Analytics Vidhya): prever o valor de compra de cada cliente em cada produto, a partir do perfil do cliente (sexo, idade, ocupação, cidade, tempo na cidade, estado civil) e da categoria do produto.

## Notebooks, na ordem

| Notebook | O que faz |
| --- | --- |
| `notebooks/estatistica-descritiva.ipynb` | Resumo estatístico e EDA guiada por perguntas: quem compra mais (sexo, idade, ocupação), qual cidade tem mais clientes e maior ticket médio, influência do tempo na cidade e do estado civil |
| `notebooks/modelo.ipynb` | Prepara treino e teste, compara regressão linear, árvore de decisão, Random Forest e XGBoost com validação cruzada, treina o XGBoost final e gera o arquivo de submissão |

## Dados

| Arquivo | Conteúdo |
| --- | --- |
| `data/raw/train.csv` (cerca de 25 MB) | Compras com o valor (`Purchase`) |
| `data/raw/test.csv` (cerca de 10 MB) | Compras sem o valor, para a submissão |
| `data/processed/sample_submission_LMg97w5.csv` | Gerado pelo notebook de modelo |

## Estrutura

```text
Black-Friday/
├── data/
│   ├── raw/            # train.csv e test.csv do desafio
│   └── processed/      # submissão gerada
├── notebooks/          # EDA e modelo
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

Arquivado na revisão de 2026 (dataset de curso).
<!-- estrutura:fim -->
