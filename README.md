# CDPO — Data Science and Operations Research

Course notebooks from ICMC/USP (São Carlos) on statistics for data science and mathematical optimization. The notebooks are written in Portuguese, as provided by the course.

## Structure

```
CDPO/
├── Q1/                         # First fortnight
│   ├── ECD/                    # Statistics for Data Science (Prof. Cibele Russo)
│   │   ├── ECD 1 - AED.ipynb                       # Exploratory data analysis
│   │   ├── ECD 2 - Probabilidade Parte 1.ipynb     # Probability: concepts and properties (part 1)
│   │   ├── ECD 3 - Probabilidade Parte 2.ipynb     # Probability: concepts and properties (part 2)
│   │   └── Prática 1 - ECD Quinzena 1.ipynb        # Hands-on exercises for the fortnight
│   └── OPO/                    # Optimization and Operations Research (Prof. Elias Helou)
│       ├── OPO_0.ipynb         # Jupyter, notebooks and the Python language
│       ├── OPO_1.ipynb         # Mathematical optimization
│       ├── OPO_2.ipynb         # Linear optimization
│       ├── OPO_3.ipynb         # Operations research application: the feed-mix (diet) problem
│       ├── OPO_4.ipynb         # Network flow problems: graphs and the shortest-path problem
│       └── aula 4 video 1-3.ipynb  # Shortest path, solving it, and the maximum-flow problem
├── pyproject.toml              # Dependencies (uv)
└── uv.lock
```

## How to run

Requirement: [uv](https://docs.astral.sh/uv/) (Python 3.12).

```bash
uv sync
uv run jupyter lab
```

Main libraries: `numpy`, `pandas`, `scipy`, `statsmodels`, `matplotlib`, `seaborn`, `plotly`, `mip` (linear/integer programming), `networkx` and `geopy`.
