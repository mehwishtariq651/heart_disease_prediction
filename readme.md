❤️ Heart Disease Prediction Using KNN

📌 Project Overview

This project implements a K-Nearest Neighbors (KNN) machine learning algorithm to predict whether a person has heart disease based on medical attributes.

The project uses Python and Scikit-learn to preprocess the dataset, train the KNN model, evaluate its accuracy, and compare different K values to identify the best-performing model.

🎯 Objectives

Understand and implement the KNN classification algorithm.

Perform data preprocessing and feature encoding.

Split the dataset into training and testing sets.

Apply feature scaling using StandardScaler.

Train and evaluate the KNN model.

Compare different K values to find the best accuracy.

📊 Dataset Information

Total Records: 918

Total Original Features: 11

Target Variable: HeartDisease

Problem Type: Binary Classification

Input Features

Age

Sex

ChestPainType

RestingBP

Cholesterol

FastingBS

RestingECG

MaxHR

ExerciseAngina

Oldpeak

ST_Slope

Target Variable

HeartDisease

0 = No Heart Disease

1 = Heart Disease

🛠️ Technologies & Libraries

Python

Pandas

NumPy

Scikit-learn

Jupyter Notebook

⚙️ Project Workflow

Import required Python libraries.

Load the heart disease dataset.

Display the first five rows.

Check dataset dimensions and information.

Identify input features and target variable.

Check missing values.

Perform categorical encoding using pd.get_dummies().

Separate input features (X) and target (y).

Split data into 70% training and 30% testing.

Apply feature scaling using StandardScaler.

Train the KNN classifier with K = 5.

Evaluate model accuracy.

Compare different K values (3, 5, 7, 9).

Identify the best-performing K value.

📈 Model Results

The model was evaluated using different K values.

K Value

Accuracy

3

89.13%

5

88.77%

7

90.22%

9

88.41%

Best Model

Best K Value: 7

Best Accuracy: 90.22%

The KNN model achieved its highest accuracy with K = 7 among the tested values.

🧠 What I Learned

Implementation of the KNN classification algorithm.

Data preprocessing and categorical encoding.

Importance of feature scaling in distance-based algorithms.

Training and testing machine learning models.

Comparing model performance using accuracy.

Understanding how different K values affect predictions.

🚀 How to Run the Project

Clone this repository:

git clone YOUR_REPOSITORY_URL

Install the required libraries:

pip install pandas numpy scikit-learn jupyter

Open the Jupyter Notebook:

jupyter notebook

Open heart_disesae pred.ipynb and run all cells.

Note: Make sure the dataset CSV file is available and update its file path in the notebook before running.

📁 Project Structure

Heart-Disease-Prediction/


├── heart_disesae pred.ipynb

├── heart pred.csv

└── README.md

👨‍💻 Author

Developed as a Machine Learning Lab Task to implement and understand the K-Nearest Neighbors (KNN) classification algorithm.
