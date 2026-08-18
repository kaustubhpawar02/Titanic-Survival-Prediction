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

Accuracy: [0.84]

Confusion Matrix:
[[177 12]
 [29 44]]

📦 Model Saving

After training, the model is saved using Joblib:

joblib.dump(model, "MarvellousTitanic.pkl")

The saved model can later be loaded without training the model again.

⚙️ Installation
1. Clone the repository
git clone https://github.com/kaustubhpawar02/Titanic-Survival-Prediction.git
2. Open the project directory
cd Titanic-Survival-Prediction
3. Install the required libraries
pip install -r requirements.txt

▶️ How to Run
Step 1: Train the Model

Run:

python TitanicLogisticRegression.py

This will:

Load the Titanic dataset
Preprocess the data
Split the dataset
Train the Logistic Regression model
Evaluate the model
Generate MarvellousTitanic.pkl
Step 2: Make Predictions

Run:

python TitanicPrediction.py

The program will ask the user to enter passenger information and will display the predicted result.

📁 Dataset

The project uses a Titanic passenger dataset containing information about passengers and their survival status.

Important features include:

Passenger Class
Age
Sex
SibSp
Parch
Fare
Embarked

Target variable:

Survived

👨‍💻 Author

Kaustubh Anil Pawar

B.E. Computer Engineering

