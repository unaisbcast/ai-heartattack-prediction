# Premature CAD Prediction Using Machine Learning

## About the Project

This project focuses on predicting Coronary Heart Disease (CHD) using machine learning algorithms.

The main aim is to understand how different clinical and demographic factors are related to CHD outcomes and to explore how machine learning models can be used for prediction.

As part of this project, I have performed data analysis, preprocessing, model training and evaluation using different machine learning algorithms.

## Dataset

The dataset contains 4,240 records with 15 input features.

The target variable is `TenYearCHD`, which indicates whether a person experienced a CHD outcome within ten years.

The dataset includes information related to:

- Age and gender
- Smoking habits
- Blood pressure
- Cholesterol
- Diabetes
- Medical history
- BMI, heart rate and glucose

## Work Done

- Explored the dataset and understood the features.
- Performed Exploratory Data Analysis (EDA).
- Identified missing values and potential outliers.
- Analysed feature distributions and correlations.
- Prepared the data for model training.
- Implemented and evaluated different machine learning models.
- Explored class imbalance and probability threshold selection.
- Implemented an additional neural network using PyTorch.

## Models Implemented

- Logistic Regression
- Random Forest
- XGBoost
- MLP using Scikit-learn
- MLP using PyTorch

## Initial Model Results

The following results were obtained during the cross-validation experiments:

**Logistic Regression (Normal)**
- ROC-AUC: 0.731
- PR-AUC: 0.362

**Logistic Regression (Balanced)**
- ROC-AUC: 0.731
- PR-AUC: 0.353

**Random Forest**
- ROC-AUC: 0.715
- PR-AUC: 0.336

**XGBoost (Normal)**
- ROC-AUC: 0.713
- PR-AUC: 0.340

**XGBoost (Balanced)**
- ROC-AUC: 0.703
- PR-AUC: 0.332

**Scikit-learn MLP**
- ROC-AUC: 0.627
- PR-AUC: 0.246

Based on the current results, Logistic Regression showed the best overall performance among the models included in the cross-validation comparison.

### PyTorch MLP

I also implemented an MLP model using PyTorch as an additional experiment.

Validation results:

- ROC-AUC: 0.699
- PR-AUC: 0.313

The model was evaluated separately using its own training and validation process, so these results are not directly comparable with the cross-validation results above.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- PyTorch
- Jupyter Notebook

## Project Structure

```text
Premature-CAD-Prediction/
├── data/
├── models/
├── notebooks/
├── reports/
├── .gitignore
├── README.md
└── requirements.txt
```

## How to Run

1. Clone the repository.
2. Open the project folder in VS Code.
3. Create and activate a Python virtual environment.
4. Install the required packages:

```bash
pip install -r requirements.txt
```

5. Open the notebooks folder and run the notebooks to explore the experiments.

## Current Status

The project is currently in the research and experimentation stage.

Further work will focus on improving model evaluation, comparing all models using a consistent procedure, analysing feature importance and testing the models on independent datasets.

## Note

This project is being developed for academic research and learning purposes. The models are experimental and are not intended for medical diagnosis.