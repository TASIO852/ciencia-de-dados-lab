# Previsao-de-vendas

> Parte do [ciencia-de-dados-lab](../../README.md). Etapa da trilha: regressão.

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Previsão de vendas a partir do investimento em TV, jornal e rádio, com regressão linear e árvore de decisão. |
| **Tipo** | Exercício de curso |
| **Tecnologias** | Python, scikit-learn, pandas, seaborn, Jupyter |
| **Período** | 06/2022 a 03/2023 |
| **Como rodar** | `pip install -r requirements.txt` e abra `notebooks/previsao-de-vendas.ipynb` no Jupyter. |
| **Decisão (revisão 2026)** | Arquivar. |
<!-- ficha-fase0:fim -->

<!-- estrutura:inicio -->
## Estrutura

```text
Previsao-de-vendas/
├── data/raw/            # advertising.csv (histórico) e novos.csv (investimentos a prever)
├── notebooks/
│   └── previsao-de-vendas.ipynb
├── reports/figures/     # output.png, usado neste README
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

Previsao de vendas com os modelos de machine learn de regressao linear e arvore de decisao

- Desafio é conseguir prever as vendas que vamos ter em determinado período com base nos gastos em anúncios nas 3 grandes redes que a empresa Hashtag investe: TV, Jornal e Rádio
- TV, Jornal e Rádio estão em milhares de reais
- Vendas estão em milhões

- [Dataset](https://drive.google.com/drive/folders/1o2lpxoi9heyQV1hIlsHXWSfDkBPtze-V?usp=sharing)

## Passo a Passo ✔

- Passo 1: Entendimento do Desafio
- Passo 2: Entendimento da Área/Empresa
- Passo 3: Extração/Obtenção de Dados
- Passo 4: Ajuste de Dados
- Passo 5: Análise Exploratória
- Passo 6: Modelagem + Algoritmos
- Passo 7: Interpretação de Resultados

### Modelos que foram usados

- Arvore de decisão
- Regressao LinearSVC

![Finanças](reports/figures/output.png)
