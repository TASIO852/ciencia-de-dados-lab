# Data Cleaning

> Parte do [ciencia-de-dados-lab](../../README.md). Etapa da trilha: limpeza de dados.

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Limpeza e análise de metadados de filmes e de sinopses da Wikipédia, com correspondência aproximada de títulos. |
| **Tipo** | Estudo |
| **Tecnologias** | Python, pandas, NLTK, fuzzywuzzy, Jupyter |
| **Período** | 11/2022 a 10/2023 |
| **Como rodar** | `pip install -r requirements.txt` e abra `notebooks/movies.ipynb` no Jupyter. |
| **Créditos** | Dados: Kaggle (*movie-metadata* e *Wikipedia Movie Plots*). |
| **Decisão (revisão 2026)** | Arquivar: dataset de curso. |
<!-- ficha-fase0:fim -->

<!-- estrutura:inicio -->
## Sobre o projeto

Exercício de limpeza de texto: a coluna de gênero da base de sinopses da Wikipédia vem escrita de muitas formas diferentes ("sci-fi", "science fiction", "comedy, drama"). O notebook padroniza esses valores usando como referência os gêneros já limpos de outra base de filmes.

## Dados

| Arquivo | Origem | Uso |
| --- | --- | --- |
| `data/raw/wiki_movie_plots_deduped.csv` (cerca de 80 MB) | Wikipedia Movie Plots (Kaggle) | Base principal: título, gênero e sinopse |
| `data/raw/movie_metadata.csv` | [IMDB 5000 Movie Dataset (Kaggle)](https://www.kaggle.com/karrrimba/movie-metadatacsv) | Lista de gêneros padronizados |

## O que o notebook faz

1. Carrega só as colunas necessárias das duas bases.
2. Compara a quantidade de gêneros únicos nas duas bases.
3. Remove pontuação e o valor "unknown" da coluna de gênero.
4. Usa a `fuzzywuzzy` (`token_sort_ratio`, com 80% de semelhança mínima) para trocar cada variação pelo gênero padronizado mais próximo.
5. Mostra a redução no número de gêneros únicos depois da limpeza.

## Estrutura

```text
Analise dos filmes/
├── data/raw/           # as duas bases originais
├── notebooks/
│   └── movies.ipynb    # limpeza e padronização dos gêneros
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
Na primeira execução o notebook baixa os pacotes `punkt`, `stopwords` e `wordnet` do NLTK.

## Situação

Arquivado na revisão de 2026 (dataset de curso). A técnica de correspondência aproximada pode ser reaproveitada para padronizar cadastros.
<!-- estrutura:fim -->

---

[Dataset](https://www.kaggle.com/karrrimba/movie-metadatacsv)
