# Salários de Programadores

> Parte do [ciencia-de-dados-lab](../../README.md). Etapa da trilha: eda.

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Análise de salários de programadores com a pesquisa do Código Fonte TV e um dataset sintético. |
| **Tipo** | Estudo |
| **Tecnologias** | Python, pandas, Jupyter |
| **Período** | 11/2022 a 03/2023 |
| **Como rodar** | `pip install -r requirements.txt` e abra `notebooks/salarios-programadores.ipynb` no Jupyter. |
| **Créditos** | Dados: pesquisa do Código Fonte TV (2022). |
| **Decisão (revisão 2026)** | Reescrever no futuro como observatório de salários com CAGED e RAIS. |
<!-- ficha-fase0:fim -->

<!-- estrutura:inicio -->
## Estrutura

```text
Salario dos programadores/
├── data/raw/            # CodigoFonteTV.json (pesquisa) e funcionarios.json (sintético)
├── notebooks/
│   └── salarios-programadores.ipynb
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

- Foram feitos dois Scripts com duas fontes de dados uma e da pesquisa do codigo fonte TV

[Site Codigo fonte TV](https://pesquisa.codigofonte.com.br/2022)

- E outra de um dataset com dados aleatorios

Os dois foram feitos analises com formatos diferentes mas o tipo de arquivo do dado eo mesmo que e **_JSON_**
