# Titanic Survival Prediction using Machine Learning

## Project Overview

The project predicts whether a passenger survived the Titanic disaster using machine learning.

Main goal of this project is to demonstrate a complete machine learning workflow, along with:-

* Data cleaning
* Feature engineering
* Model training
* Model evaluation
* Model saving
* Version control using Git and GitHub

This project was built as part of my learning journey in Artificial Intelligence and Machine Learning.

## Dataset

The dataset used is the **Titanic dataset** from Kaggle.

It contains information about passengers such as:

* Age
* Gender
* Passenger class
* Fare
* Family members
* Survival status

## Features Used in the Model

The model uses the following features:

* Pclass
* Sex
* Age
* Fare
* SibSp
* Parch
* Embarked
* FamilySize (engineered feature)
* IsAlone (engineered feature)

## Feature Engineering

Two new features were created to improve model performance:

### FamilySize

FamilySize = SibSp + Parch + 1

This represents how many family members traveled together.

### IsAlone

IsAlone = 1 if passenger traveled alone
IsAlone = 0 otherwise

These features improved the model accuracy significantly.

## Model Used

The machine learning model used:

Random Forest Classifier

The model was trained using:

* scikit-learn
* pandas
* numpy

## Model Performance

Final Model Accuracy:

0.82 (82%)

This means the model correctly predicted survival for approximately 82% of passengers in the test dataset.

## Technologies Used

* Python
* pandas
* numpy
* scikit-learn
* matplotlib
* seaborn
* joblib
* Git
* GitHub
* VS Code
* Anaconda

## How to Run This Project

1. Clone the repository

git clone https://github.com/YOUR_USERNAME/titanic-ml-project.git

2. Install dependencies

pip install -r requirements.txt

3. Run the notebook

Open:

titanic_analysis.ipynb

## Project Structure

titanic_project/

* titanic_analysis.ipynb
* titanic_model.pkl
* train.csv
* requirements.txt
* README.md

## What I Learned

Through this project, I learned:

* Data preprocessing
* Handling missing values
* Feature engineering
* Training machine learning models
* Evaluating model performance
* Using Git and GitHub
* Building a complete ML pipeline

## Future Improvements

* Hyperparameter tuning
* Model comparison
* Deployment using FastAPI
* Model monitoring
