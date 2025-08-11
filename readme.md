# Credit Classification Project

This project focuses on building and evaluating models to classify creditworthiness based on the German Credit Data dataset.

## Project Goal

The objective of this project is to predict the credit status (good or bad) of individuals based on various features in the dataset.

## Data Source

The dataset used in this project is the "German Credit Data.csv". It contains information about loan applicants, including their checking account status, loan duration, credit history, loan amount, savings account status, employment history, installment rate, personal status, residency duration, age, installment plans, number of existing credits, job type, and credit status.

## Methods Used

The project explores two classification methods:

1.  **Logistic Regression:** A statistical model used to predict the probability of a binary outcome.
2.  **Decision Trees:** A non-parametric supervised learning method used for classification and regression.

## Project Steps

The notebook follows these steps:

1.  **Data Loading and Exploration:** Load the dataset and perform initial data exploration to understand the features and target variable.
2.  **Encoding Categorical Features:** Convert categorical features into a numerical format suitable for model training using one-hot encoding.
3.  **Splitting into Train and Validation Sets:** Divide the dataset into training and testing sets to train and evaluate the models.
4.  **Building and Evaluating Logistic Regression Model:**
    *   Build a logistic regression model using `statsmodels`.
    *   Identify significant features based on p-values.
    *   Build a final logistic regression model using significant features.
    *   Predict on the test set and evaluate the model using a confusion matrix and classification report.
    *   Analyze the ROC curve and AUC score.
    *   Find the optimal cutoff point using Youden's index and a cost-based approach.
5.  **Building and Evaluating Decision Tree Model:**
    *   Build decision tree classifiers using both Gini impurity and Entropy criteria with a maximum depth of 3.
    *   Evaluate the models using the ROC AUC score.
    *   Visualize the decision trees.
6.  **Comparison of Models:** Compare the performance of the logistic regression and decision tree models.

## Results

The notebook presents the results of both models, including confusion matrices, classification reports, and ROC curves, allowing for a comparison of their effectiveness in classifying creditworthiness.