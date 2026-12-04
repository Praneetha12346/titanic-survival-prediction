# Titanic Survival Prediction

## Project Overview
This project predicts whether a passenger survived the Titanic disaster using passenger information and a Logistic Regression classification model.

## Objectives
- Explore passenger information and survival patterns.
- Handle missing values and prepare categorical features.
- Train a Logistic Regression model for binary classification.
- Evaluate the model using accuracy, a classification report, and a confusion matrix.

## Technologies Used
- Python
- Google Colab / Jupyter Notebook
- NumPy
- Pandas
- Seaborn
- Matplotlib
- Scikit-learn

## Dataset
The notebook reads the Titanic training dataset from:

`train.csv`

Place `train.csv` in the notebook's working directory. In Google Colab, upload it to `/content/` or adjust the file path in the data-loading cell.

The dataset contains passenger details such as passenger class, sex, age, number of siblings/spouses aboard, number of parents/children aboard, fare, and embarkation port. The target column is `Survived`:
- `0` — did not survive.
- `1` — survived.

## Workflow
1. Load and inspect the dataset.
2. Examine dataset dimensions, descriptive statistics, data types, and missing values.
3. Fill missing `Age` and `Fare` values with their means.
4. Fill missing `Embarked` values with the mode.
5. Encode `Sex` and `Embarked` as numerical values.
6. Convert `Age` to integer format and retain `Fare` as a floating-point value.
7. Visualize age, fare, and survival distributions.
8. Remove `PassengerId`, `Name`, `Ticket`, and `Cabin` from the model input.
9. Separate the input features and `Survived` target, then create an 80:20 train-test split using stratification.
10. Train a Logistic Regression classifier and evaluate its predictions.

## Model
**Logistic Regression** is used to classify passengers into two classes: survived or did not survive.

## Results
The saved notebook output reports:

- **Accuracy: 81.01%**

The notebook also displays a classification report and confusion matrix.

Confusion matrix:

```text
[[98 12]
 [22 47]]
```

## How to Run
1. Open `Titanic_Survival_Prediction_Task_3.ipynb` in Google Colab.
2. Upload `train.csv` to the Colab working directory.
3. Run the notebook cells from top to bottom.
4. Review the accuracy, classification report, and confusion matrix displayed at the end.

## Notes
- The reported accuracy is from the notebook's saved 80:20 stratified test split.
- This notebook trains and evaluates a model using the provided training dataset; it does not create a separate competition submission file.
