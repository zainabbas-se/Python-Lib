# Python Lib

A Jupyter notebook collection for practicing core Python and common data science libraries. The notebooks cover Python fundamentals, NumPy, Pandas, Matplotlib, and Seaborn using local CSV datasets stored in the `Datasets/` folder.

## Contents

| Notebook | Topic |
| --- | --- |
| `PythonPrac.ipynb` | Python basics: variables, data types, strings, booleans, lists, tuples, mutability, and simple practice examples |
| `Numpy.ipynb` | NumPy basics: arrays, dimensions, indexing, slicing, iteration, concatenation, and array operations |
| `Pandas.ipynb` | Pandas data analysis: CSV loading, previewing data, dataset shape, null checks, value counts, descriptive statistics, and preprocessing examples |
| `Matplot_&_SeaBorn.ipynb` | Data visualization with Matplotlib and Seaborn: line plots, markers, labels, grids, scatter plots, histograms, pie charts, count plots, bar plots, and distribution plots |

## Folder Structure

```text
Python Lib/
|-- Datasets/
|   |-- BostonHousing.csv
|   |-- breast-cancer.csv
|   |-- data.csv
|   |-- diabetes.csv
|   |-- heart.csv
|   |-- housing.csv
|   |-- iris.csv
|   |-- iris_data.csv
|   |-- Placement_Dataset.csv
|   |-- salary_data.csv
|   `-- README.md
|-- Matplot_&_SeaBorn.ipynb
|-- Numpy.ipynb
|-- Pandas.ipynb
|-- PythonPrac.ipynb
|-- README.md
`-- requirements.txt
```

## Requirements

- Python 3.10 or newer
- Jupyter Notebook or JupyterLab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- scikit-learn

All Python dependencies are listed in `requirements.txt`.

## Setup

Open a terminal in this folder:

```bash
cd "C:\Users\T14\Desktop\Python Lib"
```

Optional but recommended: create a virtual environment.

```bash
python -m venv .venv
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## How to Run

Start Jupyter Notebook:

```bash
jupyter notebook
```

Or start JupyterLab:

```bash
jupyter lab
```

Then open any `.ipynb` file from the browser interface.

## Dataset Paths

The notebooks use relative dataset paths such as:

```python
pd.read_csv("Datasets/iris.csv")
```

Keep the `Datasets/` folder beside the notebooks so these paths continue to work.

## Notebook Dataset Usage

| Notebook | Dataset files used |
| --- | --- |
| `Matplot_&_SeaBorn.ipynb` | `Datasets/iris.csv` |
| `Pandas.ipynb` | `Datasets/breast-cancer.csv`, `Datasets/BostonHousing.csv`, `Datasets/diabetes.csv` |
| `Numpy.ipynb` | No CSV dataset required |
| `PythonPrac.ipynb` | No CSV dataset required |

## Notes

- Some notebooks were originally created in Google Colab, but CSV paths have been updated to use the local `Datasets/` folder.
- Notebook outputs may already be saved inside the files. You can clear outputs and rerun cells if you want fresh results.
- Large datasets such as `credit_data.csv` and `train.csv` are excluded from the repository. Add them to `Datasets/` manually if you want to run examples that require them.