# EDA (Exploratory Data Analysis) Steps — Notebook Template

**A reusable skeleton notebook that lays out the standard steps of an exploratory data analysis, ready to be filled in for any tabular dataset.**

[Project page](https://meligy45002.github.io/EDA-Exploratory-Data-Analysis-Steps/) · [Notebook](EDA%20%28Exploratory%20Data%20Analysis%29%20Steps.ipynb)

> **Heads-up:** this is a **template**, not a completed analysis. It contains headings and a few starter cells; the notebook has no saved outputs and `path = None` in the loading cell must be set to your CSV file.

## The structure it lays out

| Step | Section in the notebook | What to do |
| --- | --- | --- |
| 1 | Imports | `numpy`, `pandas`, `matplotlib.pyplot`, `seaborn` |
| 2 | Read the dataset | `pd.read_csv(path)` → set `path` — then `df.head()` |
| 3 | Dataset information | `df.info()`, `df.describe()`, `df.describe(include='o')` |
| 4 | Data cleaning | Drop unnecessary columns, handle missing values, remove duplicates, investigate outliers |
| 5 | Univariate analysis | Numeric distributions (histograms / box plots) and categorical counts |
| 6 | Bivariate analysis | Feature vs feature and feature vs target relationships |
| 7 | Multivariate analysis | `groupby`, `pivot`, correlation heatmap, pair plots |
| 8 | Feature engineering | Encode categoricals, scale or create derived features |
| 9 | Conclusion & insights | Summarise findings and next steps |

## How to use it

```bash
pip install -r requirements.txt
jupyter notebook "EDA (Exploratory Data Analysis) Steps.ipynb"
```

Set `path` in the "Read the dataset" cell to your own CSV file and work down the sections, filling each one in.

## Status

- The notebook is intentionally minimal (around 19 cells, mostly headings and library imports).
- No dataset is bundled and no analysis results are claimed.
- The repository is licensed under MIT so the template can be copied freely.

## License

[MIT](LICENSE)
