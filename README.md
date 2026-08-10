# Análise de Consumidores — Clustering (RFM)

Projeto pessoal de análise exploratória e segmentação de clientes usando o modelo **RFM (Recency, Frequency, Monetary Value)**, com base no dataset público [Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) (UCI Machine Learning Repository).

## Objetivo

Explorar e limpar uma base de transações de e-commerce, construir as features RFM por cliente e, a partir delas, aplicar técnicas de clustering para identificar perfis de consumidores.

## Estrutura do projeto

```
.
├── data/
│   └── online_retail_II.xlsx   # dataset bruto (UCI)
├── notebooks/
│   └── data-exploration.ipynb  # exploração, limpeza e feature engineering (RFM)
├── main.py
├── pyproject.toml
└── uv.lock
```

## Etapas do notebook

1. **Exploração dos dados** — entendimento das colunas e padrões do dataset.
2. **Limpeza dos dados** — padronização de `Invoice` e `StockCode`, remoção de cancelamentos, quantidades/preços inválidos e clientes sem `Customer ID`.
3. **Feature Engineering** — criação de `TotalPrice` e construção do dataset agregado por cliente com as métricas de **Recency**, **Frequency** e **Monetary Value**.
4. **Detecção de outliers** e preparação para clustering.

## Como rodar

O projeto usa [uv](https://docs.astral.sh/uv/) para gerenciamento de dependências (Python >= 3.14).

```bash
uv sync
uv run jupyter notebook notebooks/data-exploration.ipynb
```

## Status

🚧 Em desenvolvimento — próximos passos incluem a aplicação dos algoritmos de clustering sobre as features RFM.
