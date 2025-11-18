# Housing Price Linear Regression

This repository contains a Jupyter Notebook that demonstrates a simple linear regression workflow on a housing dataset (`Housing.csv`). The notebook (Linear_Regression.ipynb) covers data loading, exploration, preprocessing, training a linear regression model, evaluation, and visualization.

## Contents

- `Housing.csv` - dataset used for the analysis (features + target variable).
- `Linear_Regression.ipynb` - Jupyter Notebook with the full analysis and model pipeline.
- `README.md` - this file.

## Objective

Predict housing prices using a linear regression model and demonstrate a reproducible ML workflow including data exploration, preprocessing, model training, evaluation, and visualization.

## Dataset

The dataset `Housing.csv` should be placed in the repository root (it already exists in this workspace). Typical columns in housing datasets include features such as:

- Numeric features: size (sqft), number of bedrooms, number of bathrooms, age, lot size, etc.
- Categorical features: neighborhood, style, condition, etc.
- Target column: typically `Price` or similar (the notebook will indicate the exact column used).

If you plan to publish this repository, please ensure the dataset does not contain private or sensitive information.

## Notebook overview

Open `Linear_Regression.ipynb` to see the step-by-step analysis. Key steps covered in the notebook:

1. Load the dataset with pandas
2. Quick exploratory data analysis (summary stats, missing values, pair plots)
3. Simple preprocessing (e.g., handle missing values, encode categoricals, scale features if necessary)
4. Split data into train and test sets
5. Train a Linear Regression model using scikit-learn
6. Evaluate using metrics such as Mean Squared Error (MSE), Root MSE, and R^2
7. Visualize prediction results and residuals

## Requirements

Recommended Python version: 3.8+.

Common Python packages used in the notebook:

- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- jupyter or jupyterlab

You can install these with pip. Example (PowerShell):

```powershell
python -m pip install --upgrade pip; 
python -m pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

If you prefer, create a `requirements.txt` file with pinned versions and run:

```powershell
python -m pip install -r requirements.txt
```

## How to run the notebook

1. Start Jupyter Notebook or JupyterLab from the repository root (PowerShell example):

```powershell
jupyter notebook
# or
jupyter lab
```

2. In the browser, open `Linear_Regression.ipynb` and run the cells sequentially.

Alternative: convert the notebook to a script or HTML for non-interactive use:

```powershell
jupyter nbconvert --to html Linear_Regression.ipynb
jupyter nbconvert --to script Linear_Regression.ipynb
```

## Reproducible run (example)

To reproduce the notebook steps programmatically, you can export key code cells into a Python script and run it, or use the following pattern:

1. Create a virtual environment (optional but recommended):

```powershell
python -m venv .venv; 
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
python -m pip install -r requirements.txt
```

3. Run a converted script or open the notebook in Jupyter.

## Results

The notebook will show model performance metrics (MSE, RMSE, R^2) and visualizations (predicted vs actual scatter plots, residual plots). Depending on the dataset and preprocessing choices, metrics will vary.

