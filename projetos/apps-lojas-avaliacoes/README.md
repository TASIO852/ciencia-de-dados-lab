# **Análise dos dados dos Apps**

> Parte do [ciencia-de-dados-lab](../../README.md). Etapa da trilha: eda.

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Análise exploratória das avaliações de apps da App Store e da Google Play. |
| **Tipo** | Estudo |
| **Tecnologias** | Python, pandas, seaborn, matplotlib, Jupyter |
| **Período** | 11/2022 a 10/2023 |
| **Como rodar** | `pip install -r requirements.txt` e abra `notebooks/appstore.ipynb` ou `notebooks/googleplay.ipynb` no Jupyter. |
| **Créditos** | Dados: Kaggle (*Mobile App Store* e *Google Play Store Apps*). |
| **Decisão (revisão 2026)** | Arquivar: dataset de curso. |
<!-- ficha-fase0:fim -->

<!-- estrutura:inicio -->
## Estrutura

```text
Apps Analise/
├── data/raw/            # AppleStore.csv e googleplaystore.csv
├── notebooks/
│   ├── appstore.ipynb
│   └── googleplay.ipynb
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

## **Objetivo**

Os dados dos aplicativos da App Store têm um enorme potencial para levar as empresas que desenvolvem essas aplicações ao sucesso.O objetivo deste projeto é analisar esses dados com o intuito de ajudar os desenvolvedores a entender que tipo de aplicativo provavelmente atrairá mais usuários.

## **O que é classificar um app?**

Classificar um app significa deixar a sua nota de avaliação na página de dowloand do aplicativo com ou sem comentário, a base não possui uma coluna com os comentários.

Não é obrigatório deixar uma classificação para o app mas isso ajuda e motiva os desenvolvedores.

## **Como essa classificação é feita?**

Basta clicar nas estrelas que você pretende deixar.

## ★☆☆☆☆ – Avaliação muito fraca
O usuário não gostou da aplicação, contêm um número exagerado de propagandas e a aplicação não foi bem desenvolvida.

## ★★☆☆☆ – Avaliação fraca
Ainda que seja uma avaliação fraca, o usuário pode ter gostado de alguma funcionalidade do app.

## ★★★☆☆ – Avaliação razoável
O usuário considera que esse aplicativo cumpriu com a sua finalidade, mas precisa melhorar em alguns aspectos, como no desing por exemplo.

## ★★★★☆ – Avaliação boa
Um app com 4 estrelas já é considerado muito bom, cumpre o que promete e foi bem desenvolvido.

## ★★★★★ – Avaliação ótima
O usuário considera que esse app foi bem desenvolvido, tem um bom design, ótima navegação e suas funcionalidades são boas.
