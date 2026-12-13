# Laboratório de ciência de dados

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Laboratório de ciência de dados com nove projetos de análise e machine learning em datasets públicos, fundamentos de ML e um guia de estudos, organizados como trilha da análise exploratória ao problema de negócio. |
| **Tipo** | Acervo de estudos e projetos |
| **Tecnologias** | Python, pandas, NumPy, scikit-learn, XGBoost, seaborn, matplotlib, Plotly, NLTK, Jupyter |
| **Como rodar** | Cada projeto tem o próprio `requirements.txt`: `pip install -r projetos/<projeto>/requirements.txt` e `jupyter lab projetos/<projeto>/notebooks/`. |
| **Segurança** | Só datasets públicos. Arquivos de curso em PDF ficam fora do git. |
| **Créditos** | Datasets do Kaggle, da UCI e da Analytics Vidhya. Notebooks de `guia-data-science/Python/DataScienceAcademy/` são do curso da Data Science Academy. |
| **Decisão (revisão 2026)** | Unificado em dez/2026 a partir de 11 repositórios de estudo que usavam as mesmas ferramentas e o mesmo fluxo de trabalho. |
<!-- ficha-fase0:fim -->

Os projetos eram repositórios separados, mas seguiam o mesmo caminho: carregar um dataset público, explorar, limpar, modelar e tirar conclusões. Juntos, viram uma trilha que mostra a evolução de cada etapa.

## Trilha

| Etapa | Projeto | O que pratica |
| --- | --- | --- |
| 0. Fundamentos | [`fundamentos-ml`](fundamentos-ml) | Conceitos, classificação (Iris, Wine, German Credit) e regressão, em notebooks e scripts |
| EDA | [`fifa-jogadores`](projetos/fifa-jogadores) | Atributos, nacionalidade e potencial dos jogadores do FIFA 19 com pandas e tabelas dinâmicas |
| EDA | [`apps-lojas-avaliacoes`](projetos/apps-lojas-avaliacoes) | Avaliações, preços e categorias de apps da App Store e da Google Play |
| EDA | [`salarios-programadores`](projetos/salarios-programadores) | Salários de programadores na pesquisa do Código Fonte TV |
| Limpeza de dados | [`filmes-generos-fuzzy`](projetos/filmes-generos-fuzzy) | Padronização de gêneros de filmes com correspondência aproximada (fuzzywuzzy) |
| Classificação | [`titanic-sobreviventes`](projetos/titanic-sobreviventes) | Quem sobreviveu ao Titanic: EDA, features e seis modelos comparados |
| Classificação | [`censo-renda-adult`](projetos/censo-renda-adult) | Renda acima de 50 mil dólares no censo dos EUA (UCI Adult), com modelo salvo |
| Regressão | [`previsao-vendas-midia`](projetos/previsao-vendas-midia) | Vendas a partir do investimento em TV, rádio e jornal |
| Regressão | [`black-friday-compras`](projetos/black-friday-compras) | Valor de compra na Black Friday com XGBoost (desafio da Analytics Vidhya) |
| Problema de negócio | [`churn-telecom`](projetos/churn-telecom) | Churn de clientes de telecom, com conclusões e ações para o negócio |
| Guia | [`guia-data-science`](guia-data-science) | Fases de um projeto de dados, cargos, SQL, visualização e os notebooks do curso da Data Science Academy |

## Padrão de cada projeto

Todo projeto segue a mesma estrutura, então dá para ir de um para outro sem reaprender o layout:

```text
projetos/<projeto>/
├── data/raw/         # dados originais, nunca editados
├── data/processed/   # saídas geradas pelos notebooks
├── notebooks/        # a análise, na ordem de leitura
├── models/           # modelos treinados (quando há)
├── reports/figures/  # gráficos
├── requirements.txt
└── README.md         # contexto, dados, passos e situação
```

## Estrutura

```text
ciencia-de-dados-lab/
├── fundamentos-ml/        # conceitos e exemplos de classificação e regressão
├── projetos/              # os nove projetos da trilha
├── guia-data-science/     # guia de estudos e notebooks de curso
├── doc/                   # insumos para agentes e skills
├── .claude/               # agentes e skills do laboratório
└── README.md
```

## Como rodar

```bash
python -m venv .venv
.venv\Scripts\activate            # no Linux ou macOS: source .venv/bin/activate
pip install -r projetos/titanic-sobreviventes/requirements.txt
jupyter lab projetos/titanic-sobreviventes/notebooks/
```

Os notebooks usam caminhos relativos à própria pasta (`../data/raw/...`), então funcionam de qualquer lugar do repositório.

## Origem

| Pasta | Repositório de origem |
| --- | --- |
| `fundamentos-ml` | Machine-Learn |
| `projetos/fifa-jogadores` | Fifa-jogadores |
| `projetos/apps-lojas-avaliacoes` | Apps Analise |
| `projetos/salarios-programadores` | Salario dos programadores |
| `projetos/filmes-generos-fuzzy` | Analise dos filmes |
| `projetos/titanic-sobreviventes` | Analise do Titanic |
| `projetos/censo-renda-adult` | Dados do censo |
| `projetos/previsao-vendas-midia` | Previsao-de-vendas |
| `projetos/black-friday-compras` | Black-Friday |
| `projetos/churn-telecom` | Analises da telecom |
| `guia-data-science` | Data-Science (a cópia da galeria de dashboards ficou só no [galeria-dashboards](https://github.com/TASIO852/galeria-dashboards)) |

## Próximos passos

- `churn-telecom` pode virar um *churn starter kit* reutilizável.
- `salarios-programadores` pode ser refeito com dados oficiais (CAGED e RAIS) como observatório de salários.
