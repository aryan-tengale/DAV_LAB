# Data Analytics and Visualization Lab

This repository contains the Python/Jupyter Notebook programs for the **Data Analytics and Visualization (1BETC306)** laboratory at The National Institute of Engineering, Mysuru.

## Experiments

| No. | File | Experiment |
|---:|---|---|
| 1 | [Program-1.ipynb](Program-1.ipynb) | Python for Data Analytics: NumPy and Pandas basics |
| 2 | [Program-2.ipynb](Program-2.ipynb) | Exploratory Data Analysis: descriptive statistics, missing values, duplicates |
| 3 | [Program-3.ipynb](Program-3.ipynb) | Data Visualization using Matplotlib and Seaborn |
| 4 | [Program-4.ipynb](Program-4.ipynb) | Data Preprocessing: imputation and categorical encoding |
| 5 | [Program-5.ipynb](Program-5.ipynb) | Outlier Detection and Treatment: IQR and Z-score |
| 6 | [Program-6.ipynb](Program-6.ipynb) | Feature Engineering: normalization, standardization, and PCA |
| 7 | [Program-7.ipynb](Program-7.ipynb) | Simple and Multiple Linear Regression |
| 8 | [Program-8.ipynb](Program-8.ipynb) | Logistic Regression for Binary Classification |
| 9 | [Program-9.ipynb](Program-9.ipynb) | Decision Tree Classifier |
| 10 | [Program-10.ipynb](Program-10.ipynb) | K-Means Clustering and Elbow Method |
| 11 | [Program-11.ipynb](Program-11.ipynb) | Hierarchical / Agglomerative Clustering |
| 12 | [Program-12.ipynb](Program-12.ipynb) | Mini Project: Student Academic Performance Analytics |

## Setup

Use Python 3.10 or later. From the repository directory, install the dependencies:

```bash
python -m pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter notebook
```

Open the required `Program-N.ipynb` notebook and run its cells from top to bottom.

## Datasets

- `employees.csv` is used by the existing EDA and visualization experiments.
- Experiments 6–11 use datasets bundled with scikit-learn or reproducible synthetic data generated in the notebooks.
- `student_performance.csv` is the supporting illustrative dataset for Experiment 12. It contains a few missing feature values to demonstrate preprocessing.

**Note:** The student performance dataset is synthetic and is not actual student or institutional data.
