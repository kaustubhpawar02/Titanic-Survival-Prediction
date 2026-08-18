# Titanic Survival Prediction using Machine Learning

## 📌 Project Overview

This project uses Machine Learning to predict whether a passenger survived the Titanic disaster based on passenger information.

The project uses **Logistic Regression**, a supervised machine learning classification algorithm.

The project contains two main programs:

1. `TitanicLogisticRegression.py` - Preprocesses the dataset, trains the model, evaluates it, and saves the trained model.
2. `TitanicPrediction.py` - Loads the saved model, takes passenger information from the user, and predicts whether the passenger survived or not.

---

## 🎯 Objective

The main objective of this project is to build a Machine Learning classification model that predicts Titanic passenger survival.

### Prediction

- `1` → Survived
- `0` → Did Not Survive

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Joblib
- Machine Learning
- Logistic Regression

---

## 📂 Project Structure

```text
Titanic-Survival-Prediction/
│
├── TitanicLogisticRegression.py
├── TitanicPrediction.py
├── MarvellousTitanicDataset.csv
├── MarvellousTitanic.pkl
├── requirements.txt
└── README.md

Titanic Dataset
       ↓
Data Loading
       ↓
Data Preprocessing
       ↓
Handling Missing Values
       ↓
Categorical Data Conversion
       ↓
Train-Test Split
       ↓
Logistic Regression
       ↓
Model Evaluation
       ↓
Save Trained Model
       ↓
User Input
       ↓
Prediction

🧹 Data Preprocessing

The following preprocessing operations are performed:

Removed unnecessary columns such as Passengerid, zero, and name.
Handled missing values in Age.
Handled missing values in Fare.
Handled missing values in Embarked.
Converted categorical Embarked values into numerical values using one-hot encoding.
Separated input features and target variable.
Split the dataset into training and testing data.

🤖 Machine Learning Algorithm
Logistic Regression

Logistic Regression is a supervised machine learning algorithm used for classification problems.

In this project, it is used to predict whether a passenger:

Survived
or
Did Not Survive

The model is trained using:

LogisticRegression(max_iter=1000)

📊 Model Evaluation

The model is evaluated using:

Accuracy Score
Confusion Matrix

Accuracy: [Your Accuracy]

Confusion Matrix:
[[TN FP]
 [FN TP]]