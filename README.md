# Análise de Consumidores — Clustering (RFM)

Projeto pessoal de análise exploratória e segmentação de clientes usando o modelo **RFM (Recency, Frequency, Monetary Value)**, com base no dataset público [Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii).

## Objetivo

Explorar e limpar uma base de transações de e-commerce, construir as features RFM por cliente e, a partir delas, aplicar técnicas de clustering para identificar perfis de consumidores.

## Estrutura do projeto

```
.
├── data/
│   └── online_retail_II.xlsx
├── notebooks/
│   └── data-exploration.ipynb
├── pyproject.toml
└── uv.lock
```

## Como rodar

O projeto usa [uv](https://docs.astral.sh/uv/) para gerenciamento de dependências (Python >= 3.14).

```bash
uv sync
uv run jupyter notebook notebooks/data-exploration.ipynb
```

---

O projeto ainda está sendo finalizado e as futuras melhorias serão:

- Refatorar a estrutura do projeto 
    - Modularizar
    - Melhorar distribuição dos notebooks
    - Melhorar visualização final dos dados 
- Aprimorar conclusão técnica e storytelling 
