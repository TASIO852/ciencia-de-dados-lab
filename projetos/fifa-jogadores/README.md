# Fifa-jogadores

> Parte do [ciencia-de-dados-lab](../../README.md). Etapa da trilha: eda.

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Análises descritivas dos jogadores do FIFA 19: atributos, nacionalidade, potencial e tabelas dinâmicas. |
| **Tipo** | Estudo |
| **Tecnologias** | Python, pandas, NumPy, Jupyter |
| **Período** | 06/2022 a 03/2023 |
| **Como rodar** | `pip install -r requirements.txt` e abra os notebooks de `notebooks/` no Jupyter. |
| **Créditos** | Dados: Kaggle (*FIFA 19 complete player dataset*). |
| **Decisão (revisão 2026)** | Arquivar. |
<!-- ficha-fase0:fim -->

<!-- estrutura:inicio -->
## Estrutura

```text
Fifa-jogadores/
├── data/
│   ├── raw/             # fifa19.csv
│   └── processed/       # fifa19_example.csv e pivot_table.csv, gerados pelos notebooks
├── notebooks/
│   ├── fifa-jogadores.ipynb
│   ├── atributos-jogadores.ipynb       # gera fifa19_example.csv
│   ├── nacionalidade-e-potencial.ipynb
│   └── tabela-dinamica.ipynb           # gera pivot_table.csv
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

Dados dos jogadores da fifa com seus atributos feito totalmente com pandas,numpy e pandasSQL
FIFA, também conhecido como FIFA Football ou FIFA Soccer, é uma série de videojogos de futebol, lançados anualmente pela Electronic Arts sobre a chancela EA Sports

`Fifa jogadores`

Foi feita uma analise basica sobre os jogaores em questão

`Nacionalidade e Potencial`

Foi feita uma analise descritiva sobre o potencial atingido por cada um e sua nacionalidade

`Atributos Jogadores`

analise estatistica sobre os jogaores e seus atributos para comparaçao de qual eo melhor dentre eles

`Tabela dinamica`

analise dos atributos dos jogadores com um formato dinamico mesclando pandas e numpy economizado linhas de codigo
