# Análise da Telecom

> Parte do [ciencia-de-dados-lab](../../README.md). Etapa da trilha: problema de negócio.

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Análise de churn de clientes de uma operadora, com conclusões e ações de negócio. |
| **Tipo** | Exercício de curso |
| **Tecnologias** | Python, pandas, Plotly, Jupyter |
| **Período** | 11/2022 a 10/2023 |
| **Como rodar** | `pip install -r requirements.txt` e abra `notebooks/telecom.ipynb` no Jupyter. |
| **Créditos** | Dados: Kaggle (*telecom users dataset*). A apostila do curso fica só na cópia local e não é publicada. |
| **Decisão (revisão 2026)** | Reescrever no futuro como *churn starter kit*. |
<!-- ficha-fase0:fim -->

<!-- estrutura:inicio -->
## Estrutura

```text
Analises da telecom/
├── data/raw/            # telecom_users.csv (a apostila do curso fica fora do git)
├── notebooks/
│   └── telecom.ipynb    # análise de churn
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

O problema é que, analisando o histórico dos clientes dos últimos anos, percebeu - se que esta havendo um maior numero de casos de cancelamentos de planos da Telecom e com fiz uma analise de churn rate dos clientes para tomada de decisão

[Dataset](https://www.kaggle.com/radmirzosimov/telecom-users-dataset)

## Conclusões e Ações

- Clientes com contrato mensal tem MUITO mais chance de cancelar:
  - Podemos fazer promoções para o cliente ir para o contrato anual
- Famílias maiores tendem a cancelar menos do que famílias menores
  - Podemos fazer promoções pra pessoa pegar uma linha adicional de telefone
- MesesComoCliente baixos tem MUITO cancelamento. Clientes com pouco tempo como cliente tendem a cancelar muito
  - A primeira experiência do cliente na operadora pode ser ruim
  - Talvez a captação de clientes tá trazendo clientes desqualificados
  - Ideia: a gente pode criar incentivo pro cara ficar mais tempo como cliente
- QUanto mais serviços o cara tem, menos chance dele cancelar
  - podemos fazer promoções com mais serviços pro cliente
- Tem alguma coisa no nosso serviço de Fibra que tá fazendo os clientes cancelarem
  - Agir sobre a fibra
- Clientes no boleto tem MUITO mais chance de cancelar, então temos que fazer alguma ação para eles irem para as outras formas de pagamento
