# Titanic Survival Prediction

## Project Overview
This project focuses on predicting the survival of passengers aboard the Titanic using Machine Learning. It uses the Titanic dataset to explore passenger information, perform data preprocessing, visualize patterns, and build a Logistic Regression classification model.

## Dataset
The dataset contains 891 passenger records and 12 original columns.

Some of the important features include:
- **Survived:** Survival status (0 = No, 1 = Yes)
- **Pclass:** Passenger class
- **Sex:** Passenger gender
- **Age:** Passenger age
- **SibSp:** Number of siblings/spouses aboard
- **Parch:** Number of parents/children aboard
- **Fare:** Ticket fare
- **Embarked:** Port of embarkation

## Technologies Used
- Python
- Google Colab
- Pandas
- Matplotlib
- Scikit-learn

## Project Workflow

### 1. Data Loading and Exploration
- Loaded the Titanic dataset using Pandas.
- Examined the first and last rows.
- Checked dataset dimensions, data types, statistical summaries, and missing values.

### 2. Data Preprocessing
- Handled missing Age values using the mean.
- Handled missing Fare values using the mean.
- Handled missing Embarked values using the mode.
- Converted categorical variables (Sex and Embarked) into numerical values.
- Removed unnecessary columns such as PassengerId, Name, Cabin, and Ticket.

### 3. Data Visualization
Created visualizations to understand:
- Age distribution in relation to survival.
- Fare distribution in relation to survival.
- Overall survival counts.

### 4. Splitting the Data
- Separated independent features (X) and the target variable (y).
- Split the dataset into training and testing sets.
- Used an 80:20 train-test split with stratification.

### 5. Model Building
- Implemented Logistic Regression.
- Trained the model using the training dataset.
- Predicted passenger survival on the test dataset.

### 6. Model Evaluation
Evaluated the model using:
- Accuracy Score
- Classification Report
- Confusion Matrix

## Results

**Logistic Regression Accuracy: 81.01%**

The model achieved an accuracy of 81.01% on the test dataset.

## Conclusion
This project demonstrates a basic Machine Learning classification workflow, including data exploration, preprocessing, visualization, model training, and evaluation. Logistic Regression was used to predict Titanic passenger survival based on the available passenger features.
