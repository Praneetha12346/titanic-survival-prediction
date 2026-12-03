# Titanic Survival Prediction

## About the Project

This project focuses on predicting whether a passenger survived the Titanic disaster using machine learning. It uses passenger information such as age, gender, passenger class, and fare to build a classification model.

## Dataset

The project uses the `tested.csv` dataset, which contains passenger details and the survival status.

The target variable is `Survived`:
- 0 – Did not survive
- 1 – Survived

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Project Steps

- Loaded and explored the Titanic dataset.
- Checked the dataset structure and missing values.
- Handled missing values in the Age and Fare columns.
- Converted categorical columns such as Sex and Embarked into numerical values.
- Removed unnecessary columns during preprocessing.
- Visualized survival patterns using different graphs.
- Split the dataset into training and testing sets.
- Trained a Logistic Regression classification model.
- Evaluated the model using accuracy.

## Model Used

Logistic Regression

## Results

The model was trained to predict passenger survival based on the available passenger information. Its accuracy is calculated in the notebook.

## Conclusion

This project helped me understand how machine learning classification can be used with real-world datasets. It also provided practical experience in data cleaning, handling missing values, visualization, and model training.
