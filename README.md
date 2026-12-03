# PRCP-1009-CellphonePrice – Mobile Price Range Prediction

## Project Overview

The main objective of this project is to analyse mobile phone specifications and develop a Machine Learning classification model to predict the price range of mobile phones.

In this project, a mobile company wants to compete with leading mobile brands such as Apple and Samsung. The company aims to understand how different mobile specifications influence price categories and use Machine Learning to predict the appropriate price range.

## Dataset Information

The dataset contains mobile phone specifications such as:

- Battery Power
- RAM
- Internal Memory
- Mobile Weight
- Screen Dimensions
- Pixel Height and Pixel Width
- Front Camera and Primary Camera
- Bluetooth
- Wi-Fi
- 3G and 4G Connectivity
- Processor Cores

**Target Variable:** `price_range`

The target variable contains four categories:
- 0 – Low Cost
- 1 – Medium Cost
- 2 – High Cost
- 3 – Very High Cost

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. Importing Required Libraries
2. Loading the Dataset
3. Data Understanding
4. Data Cleaning
5. Exploratory Data Analysis (EDA)
6. Data Visualization
7. Feature Engineering (Pixel Count)
8. Data Preprocessing
9. Machine Learning Model Building
10. Model Evaluation and Comparison
11. Feature Importance Analysis
12. Business Analysis and Recommendations
13. New Mobile Price Range Prediction
14. Model Saving

## Machine Learning Algorithms

The following classification algorithms were implemented:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree Classifier
- Random Forest Classifier
- Support Vector Machine (SVM)
- Gradient Boosting Classifier

## Model Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

## Feature Engineering

A new feature called `pixel_count` was created using pixel height and pixel width to represent the total screen resolution.

## Business Recommendations

- Identify the mobile specifications that influence price categories.
- Focus on important features when developing new mobile phones.
- Use Machine Learning predictions to support pricing strategies.
- Understand customer-oriented mobile price segments.

## Project Conclusion

This project demonstrates how Machine Learning classification algorithms can be used to predict mobile phone price categories based on technical specifications.

It provides practical experience in data analysis, data preprocessing, feature engineering, model building, model evaluation, and business decision-making.

---

**Project ID:** PRCP-1009-CellphonePrice  
**Project Category:** Data Science – Machine Learning Classification  
**Developed Using:** Python and Jupyter Notebook
