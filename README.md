**# Churn_Prediction_System**
This project builds an end-to-end Customer Churn Prediction System using machine learning techniques on the Telco Customer Churn dataset. It includes data preprocessing, EDA, model training, evaluation, SMOTE for imbalance handling, and deployment-ready prediction using saved pickle models.

# Overview of the system
Customer churn is a key challenge for telecom companies. This project predicts whether a customer will churn (leave the service) based on demographic and usage data.
The pipeline includes:
1. Data Cleaning & Preprocessing
2. Handling missing values & incorrect data types
3. Exploratory Data Analysis (EDA)
4. Label Encoding of categorical variables
5. SMOTE oversampling for class imbalance
6. Model Training using:
   Decision Tree
   Random Forest
   XGBoost
7. Model Evaluation
8. Saving & Loading Models
9. Running predictions on new customer data

# Dependencies
Install required libraries before running the project:
"pip install numpy pandas matplotlib seaborn scikit-learn imbalanced-learn xgboost pickle-mixin"

# Steps to implement the system
1. Import all the dependencies that all required machine learning, visualization, preprocessing and model-saving libraries.
2. After that We load the dataset and understand it. Dataset we are using is Telco Customer churn dataset from Kaggle. Load the data using Pandas, inspect the data using the "df.head", "df.shape", "df.info" etc. commands, drop the unnecessary columns, handle missing data and clean the dataset.
3. Now in next step we will do **Exploratory Data Analysis (EDA)**, it helps in investigating datasets to uncover patterns, spot anomalies and test assumptions using statistics and visualization. Histogram plots for numerical features, Correlation heatmap, Count plots for categorical variables and much more.
4. Next we will do Data preprocessing,   
