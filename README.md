# Machine Learning Practice Notebooks

This repository is a collection of Jupyter notebooks for learning data analysis, NumPy, pandas, and core machine learning algorithms. The notebooks include guided IBM/Coursera-style exercises, examples, practice problems, and final projects.

## Repository structure

```text
Machine Learning 1/
├── pandas/      pandas practice and data-loading labs
├── numpy/       NumPy array and numerical-operation exercises
├── DA/          Data acquisition and data-analysis workflow notebooks
├── LAB ML/      Supervised, unsupervised, and applied machine-learning labs
└── README.md
```

## Folder and file details

### `pandas/` - pandas fundamentals

| File | Description |
|---|---|
| [`4_Pandas_Practice.ipynb`](pandas/4_Pandas_Practice.ipynb) | Practice lab for pandas Series and DataFrames, including selection and slicing with `loc()` and `iloc()`. |
| [`PY0101EN-3-5-Practice_lab.ipynb`](pandas/PY0101EN-3-5-Practice_lab.ipynb) | Text-analysis practice lab. Covers using Python and basic text-processing techniques in a guided scenario. |
| [`PY0101EN-4-3-LoadData.ipynb`](pandas/PY0101EN-4-3-LoadData.ipynb) | Introduction to pandas: importing the library, loading a dataset, and accessing or viewing DataFrame data. |

### `numpy/` - NumPy fundamentals

| File | Description |
|---|---|
| [`5.1Numpy1D.ipynb`](numpy/5.1Numpy1D.ipynb) | Covers 1D NumPy arrays: creation, types, indexing, slicing, assignment, attributes, and basic array operations. |
| [`5.2-Numpy2D.ipynb`](numpy/5.2-Numpy2D.ipynb) | Covers 2D NumPy arrays, element access, indexing, and basic matrix-style operations. |

### `DA/` - Data analysis

These notebooks follow a complete data-analysis and modeling workflow, beginning with data acquisition and ending with model evaluation.

| File | Description |
|---|---|
| [`1- week.ipynb`](DA/1-%20week.ipynb) | Introduces data acquisition and basic dataset exploration with pandas. Covers loading CSV data and obtaining initial insights from an automobile dataset. |
| [`2-Data-Wrangling.jupyterlite.ipynb`](DA/2-Data-Wrangling.jupyterlite.ipynb) | Covers missing-value detection and replacement, data-type correction, standardization, normalization, binning, and indicator variables. |
| [`3-Exploratory-Data-Analysis.jupyterlite (1).ipynb`](DA/3-Exploratory-Data-Analysis.jupyterlite%20(1).ipynb) | Performs exploratory data analysis on an automobile dataset using descriptive statistics, visualizations, grouping, correlation, and ANOVA. |
| [`4-Model-Development.jupyterlite.ipynb`](DA/4-Model-Development.jupyterlite.ipynb) | Demonstrates simple and multiple linear regression models and explains how to use features to predict an automobile's price. |
| [`5-Model-Evaluation-and-Refinement.jupyterlite.ipynb`](DA/5-Model-Evaluation-and-Refinement.jupyterlite.ipynb) | Explains model evaluation and selection, including overfitting, underfitting, cross-validation concepts, ridge regression, and grid search. |
| [`6-House_Sales_in_King_Count_USA.ipynb`](DA/6-House_Sales_in_King_Count_USA.ipynb) | Predictive-analysis project using house sales in King County, Washington. Explores the housing dataset and demonstrates model development and evaluation for estimating house prices. |
| [`IBMDeveloperSkillsNetwork-DA0101EN-SkillsNetwork_jupyterlite_files_DA0101EN-3-Review-Exploratory-Data-Analysis.jupyterlite.ipynb`](DA/IBMDeveloperSkillsNetwork-DA0101EN-SkillsNetwork_jupyterlite_files_DA0101EN-3-Review-Exploratory-Data-Analysis.jupyterlite.ipynb) | Review copy of the exploratory data-analysis lab covering feature distributions, visual analysis, grouping, correlation, and ANOVA. |

### `LAB ML/` - Machine-learning labs

This directory contains notebooks for regression, classification, clustering, and end-to-end model practice.

| File | Description |
|---|---|
| [`Clas-Logistic-Reg-churn.jupyterlite.ipynb`](LAB%20ML/Clas-Logistic-Reg-churn.jupyterlite.ipynb) | Builds a logistic regression model to predict customer churn in a telecommunications dataset. Includes preprocessing, training, and confusion-matrix evaluation. |
| [`Clus-K-Means-Customer-Seg.jupyterlite.ipynb`](LAB%20ML/Clus-K-Means-Customer-Seg.jupyterlite.ipynb) | Introduces K-means clustering and applies it to customer segmentation. |
| [`Decision-Trees-drug.jupyterlite.ipynb`](LAB%20ML/Decision-Trees-drug.jupyterlite.ipynb) | Builds a decision-tree classifier from patient data to predict which drug is appropriate for a patient. |
| [`K-Nearest-neighbors-CustCat.jupyterlite.ipynb`](LAB%20ML/K-Nearest-neighbors-CustCat.jupyterlite.ipynb) | Uses the K-nearest neighbors classifier to categorize customer records and explain the effect of choosing K. |
| [`ML0101EN_SkillUp_FinalAssignment.ipynb`](LAB%20ML/ML0101EN_SkillUp_FinalAssignment.ipynb) | Final classification project that compares Linear Regression, KNN, Decision Tree, Logistic Regression, and SVM on a supplied classification dataset. |
| [`Module 3_ML0101EN-Clas-SVM-cancer.jupyterlite.ipynb`](LAB%20ML/Module%203_ML0101EN-Clas-SVM-cancer.jupyterlite.ipynb) | Trains a support vector machine to classify cell records as benign or malignant. |
| [`Module 3_Regression_Trees.jupyterlite.ipynb`](LAB%20ML/Module%203_Regression_Trees.jupyterlite.ipynb) | Introduces scikit-learn regression trees, important parameters, training, and accuracy assessment. |
| [`Multi Linear Reg.ipynb`](LAB%20ML/Multi%20Linear%20Reg.ipynb) | Implements multiple linear regression with scikit-learn, including data loading, model training, prediction, and practice exercises. |
| [`Multi-class_Classification.jupyterlite.ipynb`](LAB%20ML/Multi-class_Classification.jupyterlite.ipynb) | Studies softmax/multinomial regression and multiclass strategies such as One-vs-All and One-vs-One. |
| [`Reg-Simple-Linear-Regression.ipynb`](LAB%20ML/Reg-Simple-Linear-Regression.ipynb) | Introduces simple linear regression and demonstrates model fitting and prediction with scikit-learn. |
| [`classification_tree_svm.ipynb`](LAB%20ML/classification_tree_svm.ipynb) | Applies Decision Tree and SVM models to credit-card fraud detection, comparing scikit-learn and Snap ML implementations. |
| [`regression_tree.ipynb`](LAB%20ML/regression_tree.ipynb) | Uses a Decision Tree regression model and Snap ML to predict taxi tip amounts from real transportation data. |

## Notebook naming convention

- Files ending in `.jupyterlite.ipynb` are designed for JupyterLite or browser-based notebook environments.
- Files without that suffix can also be opened in standard Jupyter Notebook or JupyterLab installations.
- Some notebooks download datasets from IBM Cloud Object Storage or other public sources. An internet connection may be required for those cells.

## Getting started

### 1. Create a Python environment

```bash
python -m venv .venv
```

Activate the environment:

**Windows**

```bash
.venv\Scripts\activate
```

**macOS/Linux**

```bash
source .venv/bin/activate
```

### 2. Install Jupyter and common libraries

```bash
python -m pip install --upgrade pip
python -m pip install jupyterlab notebook numpy pandas matplotlib seaborn scikit-learn scipy
```

Some notebooks may additionally require `scikitplot`, `statsmodels`, `requests`, or `snapml`. Install a missing package only when the notebook indicates it.

### 3. Launch Jupyter

```bash
jupyter lab
```

Open the folder, choose a notebook, select a Python kernel, and run the cells in order.

## Typical learning path

1. Start with [`numpy/`](numpy/) to learn array operations.
2. Continue with [`pandas/`](pandas/) to learn data structures and data loading.
3. Work through [`DA/`](DA/) for a complete data-analysis workflow.
4. Practice algorithms in [`LAB ML/`](LAB%20ML/), from linear regression through classification and clustering.

## Suggested notebooks by topic

| Topic | Recommended notebooks |
|---|---|
| NumPy | `numpy/5.1Numpy1D.ipynb`, `numpy/5.2-Numpy2D.ipynb` |
| pandas | `pandas/4_Pandas_Practice.ipynb`, `pandas/PY0101EN-4-3-LoadData.ipynb` |
| Data wrangling | `DA/2-Data-Wrangling.jupyterlite.ipynb` |
| Exploratory analysis | `DA/3-Exploratory-Data-Analysis.jupyterlite (1).ipynb` |
| Linear regression | `LAB ML/Reg-Simple-Linear-Regression.ipynb`, `LAB ML/Multi Linear Reg.ipynb` |
| Decision trees | `LAB ML/Decision-Trees-drug.jupyterlite.ipynb`, `LAB ML/Module 3_Regression_Trees.jupyterlite.ipynb` |
| Classification | `LAB ML/Clas-Logistic-Reg-churn.jupyterlite.ipynb`, `LAB ML/Module 3_ML0101EN-Clas-SVM-cancer.jupyterlite.ipynb`, `LAB ML/ML0101EN_SkillUp_FinalAssignment.ipynb` |
| Clustering | `LAB ML/Clus-K-Means-Customer-Seg.jupyterlite.ipynb` |

## Data and external resources

Several exercises retrieve datasets at runtime. Results can change if remote datasets or URLs become unavailable. The notebooks are intended for educational use and should be read alongside their comments and exercises rather than treated as a single production-ready application.
