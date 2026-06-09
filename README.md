# Enigma-Hackathon-IIT BHU 2026
Enigma Hackathon – Profile Compatibility Prediction
Overview

This project was developed as part of the Enigma Hackathon and focuses on predicting compatibility scores between user profiles using machine learning.

The solution combines feature engineering techniques with a regression-based model to identify how well two profiles match based on their interests, objectives, demographics, and professional attributes.

Problem Statement

Given user profile information and historical compatibility scores, build a machine learning model capable of predicting compatibility between profile pairs.

The objective is to generate accurate compatibility scores that can be used for:

Professional networking
Business matchmaking
Collaboration recommendations
Community building platforms
Features
Data preprocessing and cleaning
Jaccard similarity computation for textual attributes
Demographic compatibility analysis
Professional profile matching
Feature engineering pipeline
Linear Regression model training
Compatibility score prediction
Automated submission file generation
Tech Stack
Python
Pandas
NumPy
Scikit-learn
Jupyter Notebook
Feature Engineering

The model generates meaningful compatibility features such as:

Similarity Features
Business Interests Similarity
Business Objectives Similarity
Constraints Similarity
Demographic Features
Age Difference
Gender Match
Professional Features
Role Match
Seniority Match
Company Match
Industry Match
Location Match
Company Size Difference
Similarity Metric

Jaccard Similarity is used for comparing text-based profile attributes:

J(A,B)=
∣A∪B∣
∣A∩B∣
	​

Machine Learning Model

The project uses:

Linear Regression (Positive Coefficients Constraint)

Why Linear Regression?

Compatibility score is a continuous value
Provides interpretable coefficients
Fast training and prediction
Suitable baseline for recommendation systems
Workflow
Load training and testing datasets
Merge source and destination profiles
Perform feature engineering
Train regression model
Generate compatibility predictions
Clip predictions between 0 and 1
Create submission file
Project Structure
Enigma-Hackathon/
│
├── enigma.ipynb
├── train.xlsx
├── test.xlsx
├── target.csv
├── submission.csv
└── README.md

The model predicts compatibility scores for every profile pair in the test dataset.

Special handling:

Self-profile pairs automatically receive a score of 1.0
Predictions are clipped to the range [0,1]
Future Improvements
Random Forest Regressor
XGBoost
LightGBM
Feature interaction engineering
Hyperparameter tuning
Embedding-based similarity techniques
Graph-based recommendation systems
