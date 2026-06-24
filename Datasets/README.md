# Datasets

This folder contains CSV files used by the notebooks in the parent `Python Lib/` folder.

## Files

| File | Used in notebooks | Notes |
| --- | --- | --- |
| `iris.csv` | `Matplot_&_SeaBorn.ipynb` | Iris flower dataset used for visualization examples |
| `breast-cancer.csv` | `Pandas.ipynb` | Breast cancer dataset used for Pandas exploration and preprocessing examples |
| `BostonHousing.csv` | `Pandas.ipynb` | Housing dataset used for descriptive statistics examples |
| `diabetes.csv` | `Pandas.ipynb` | Diabetes dataset used for data inspection examples |
| `credit_data.csv` | Optional for `Pandas.ipynb` | Excluded from Git because it is larger than GitHub normal file limits |
| `data.csv` | Not currently referenced | Available for additional practice |
| `heart.csv` | Not currently referenced | Available for additional practice |
| `housing.csv` | Not currently referenced | Available for additional practice |
| `iris_data.csv` | Not currently referenced | Alternate Iris dataset |
| `Placement_Dataset.csv` | Not currently referenced | Available for additional practice |
| `salary_data.csv` | Not currently referenced | Available for regression practice |
| `train.csv` | Not currently referenced | Excluded from Git because of its large size |

## Path Convention

Use paths relative to the notebook folder:

```python
import pandas as pd

df = pd.read_csv("Datasets/iris.csv")
```

Do not use Google Colab paths like `/content/...` unless you are running the notebooks inside Colab and have uploaded the datasets there.