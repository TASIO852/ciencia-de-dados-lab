# Dados do Censo

> Parte do [ciencia-de-dados-lab](../../README.md). Etapa da trilha: classificação.

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Classificação de renda com o dataset *Adult* (censo dos EUA). |
| **Tipo** | Estudo |
| **Tecnologias** | Python, pandas, scikit-learn, seaborn, Jupyter |
| **Período** | 11/2022 a 10/2023 |
| **Como rodar** | `pip install -r requirements.txt` e abra `notebooks/dados-do-censo.ipynb` no Jupyter. A versão em script roda com `python src/dados_do_censo.py` a partir da raiz. |
| **Créditos** | Dados: UCI Machine Learning Repository (*Adult*). |
| **Decisão (revisão 2026)** | Fundir como `dim_municipio` do IBGE no projeto modelo. O dataset atual será descartado. |
<!-- ficha-fase0:fim -->

<!-- estrutura:inicio -->
## Estrutura

```text
Dados do censo/
├── data/raw/            # adult.csv (UCI Adult)
├── models/              # modelo.sav e model_final.sav (pickle do scikit-learn)
├── notebooks/
│   └── dados-do-censo.ipynb
├── src/
│   └── dados_do_censo.py   # mesma análise em script
├── doc/                 # insumos para agentes e skills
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
<!-- estrutura:fim -->

---

O conjunto de dados para este projeto é originário do Repositório de Aprendizado de Máquina da UCI :
[Dataset](https://archive.ics.uci.edu/ml/datasets/Adult)

## Descrição das principais Features

- age: Idade.
- workclass: Classe trabalhadora. Se a pessoa é funcionário público, autônomo, empresário etc.
- education: Níveis de Escolaridade.
- education-num: Código do Nível de Escolaridade.
- marital-status: Estado Civil.
- occupation: Ocupação (Suporte técnico, Conserto de arte, Outros serviços, Vendas, Exec-managerial,
  Prof-specialty, Manipuladores de limpeza, Machine-op-inspct, Adm-clerical, Pesca agropecuária,
  Transport-moving, Priv-house-serv, Serviço de Proteção, Forças Armadas)
- relationship: Relacionamento (Esposa, Filha Própria, Marido, Não-familiar, Outro-parente, Solteira.)
- race: Raça (Preto, branco, asiático-Pac-Islander, Amer-Indian-Eskimo, Outro.)
- sex: Sexo(Feminino, Masculino).
- capital-gain: Ganho de Capital.
- capital-loss: Perda de Capital.
- hours-per-week: Horas de trabalho por Semana.
- native-country: País Nativo (Estados Unidos, Camboja, Inglaterra, Porto Rico, Canadá, Alemanha, EUA (Guam-USVI-etc), Índia, México, Portugal etc)
