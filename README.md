# Naive Bayes — Classificação de Diabetes

Classificador Naive Bayes Gaussiano aplicado a um dataset com 995 registros de pacientes, usando apenas duas features: **glicemia** e **pressão arterial**.

## Dataset

`dataset/diabetes.csv` — 995 linhas, 3 colunas:

| Coluna             | Descrição                      |
|--------------------|--------------------------------|
| `glicemia`         | Nível de glicose no sangue     |
| `pressao_arterial` | Pressão arterial               |
| `diabetes`         | Diagnóstico (0 = não, 1 = sim) |

## Estrutura

```
.
├── model.ipynb          # Notebook com EDA e treino do modelo
├── dataset/
│   └── diabetes.csv     # Dados
├── pyproject.toml       # Dependências (uv)
└── README.md
```

## Como executar

```bash
uv sync
uv run jupyter notebook model.ipynb
```

## Dependências

- Python >= 3.13
- pandas, scikit-learn
- matplotlib, plotly, sweetviz
- optuna, statsmodels
