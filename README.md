# Titanic Survival Prediction

## Project Overview

This project explores the Titanic passenger dataset and builds a Machine Learning classification model to predict passenger survival.

The target column is `Survived`:

- `0` — Did not survive
- `1` — Survived

## Dataset

The notebook loads the dataset from:

`train.csv`

Place this CSV file in the notebook's working directory before running the notebook.

The dataset contains 891 passenger records and 12 columns, including passenger class, sex, age, number of siblings or spouses aboard, number of parents or children aboard, fare, and embarkation port.

## Technologies and Libraries

- Python
- NumPy
- Pandas
- Seaborn
- Matplotlib
- Scikit-learn

## Project Workflow

1. Import the required Python libraries.
2. Load `train.csv` into a Pandas DataFrame.
3. Inspect the dataset using its first and last records, shape, descriptive statistics, data types, and missing-value counts.
4. Fill missing values in the `Age` and `Fare` columns using their respective means.
5. Fill missing values in the `Embarked` column using its most frequent value (mode).
6. Encode the `Embarked` and `Sex` columns into numerical values.
7. Convert `Age` and `Fare` to integer values.
8. Remove the `PassengerId`, `Name`, `Cabin`, and `Ticket` columns during preprocessing.
9. Visualize survival patterns using age and fare histograms and a survival-count bar chart.
10. Separate the input features and target variable, and split the data into training and testing sets.
11. Train a Logistic Regression model and evaluate its performance.

## Model

The notebook uses Logistic Regression for the survival classification task.

Other classification algorithms are imported in the notebook, but the model-building section trains and evaluates Logistic Regression.

## Installation

Install the required libraries:

```bash
pip install numpy pandas seaborn matplotlib scikit-learn jupyter
```

## How to Run

1. Clone or download this repository.
2. Place `train.csv` in the notebook's working directory.
3. Install the required libraries.
4. Start Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `titanic_survival_prediction_Task_3_Machine_Learning.ipynb`.
6. Run the notebook cells in order.

## Output

The notebook displays dataset exploration and visualizations, trains a Logistic Regression classifier, and prints the following evaluation results:

- Accuracy: **78.77%**
- Classification Report
- Confusion Matrix

## Conclusion

This project demonstrates a basic Machine Learning classification workflow using Titanic passenger data, including data inspection, missing-value treatment, categorical encoding, visualization, train-test splitting, and Logistic Regression.
