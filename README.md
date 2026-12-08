# Python Data Analysis Notes

My hands-on notes and practice notebooks for the core Python data libraries, written while learning data science. Each notebook has short explanations in comments next to working code.

**Tools:** Python, NumPy, Pandas, Matplotlib, Seaborn, Plotly, Jupyter / Google Colab

## Notebooks

| Notebook | Library | Topics covered |
|---|---|---|
| [Numpy.ipynb](Numpy.ipynb) | NumPy | Arrays vs lists, dimensions, `arange` / `linspace` / `zeros` / `ones` / `eye`, random module, reshape, boolean indexing and slicing, broadcasting, matrix multiplication, `flatten` / `expand_dims` / `repeat` / `roll`, maths and statistics functions, sorting and searching, linear algebra (`det`, `inv`, `solve`) |
| [Pandas.ipynb](Pandas.ipynb) | Pandas | Series and DataFrames; reading CSV (`header`, `skiprows`, `usecols`), Excel, JSON and HTML; `head` / `info` / `describe`; selecting and filtering; missing values (`isnull`, `dropna`, `fillna`); duplicates; `groupby`; `merge` and `concat`; `set_index` / `reset_index`; data types and categoricals; saving to CSV |
| [Visualization_Libraries.ipynb](Visualization_Libraries.ipynb) | Matplotlib, Seaborn, Plotly | Line, bar, histogram, pie, box, stack and subplots (Matplotlib); count, bar, box, violin, heatmap, pair, joint, cat, rel and lm plots (Seaborn); interactive bar, scatter, histogram, 3D scatter and density plots (Plotly) |

## Data files

| File | Used in | What it shows |
|---|---|---|
| `services.csv` | Pandas | Reading a CSV with options such as `header=None`, `skiprows` and `usecols` |
| `LUSID Excel - Setting up your market data.xlsx` | Pandas | Reading an Excel file with `read_excel` |
| `taxonomy.csv` | Pandas | Exploring, filtering and grouping a real dataset |
| `Bank_churn.csv` | Visualization | Scatter and other plots of customer age and balance |

Some cells also read data straight from the web (the Titanic dataset, the GitHub issues API and a basketball statistics table), and Seaborn's built-in `tips` and `fmri` datasets are loaded with `sns.load_dataset`, so those need an internet connection.

## How to run

1. Clone the repo and install the libraries: `pip install numpy pandas matplotlib seaborn plotly openpyxl lxml`
2. Keep the data files in the same folder as the notebooks.
3. Open a notebook in Jupyter or Google Colab and run the cells in order.

For applied analysis using these libraries, see [eda-practice-projects](https://github.com/Mmerchant-2094/eda-practice-projects).

## Author

**Mariyam Merchant** · [LinkedIn](https://linkedin.com/in/mariyam-merchant-417722250) · [GitHub](https://github.com/Mmerchant-2094)
