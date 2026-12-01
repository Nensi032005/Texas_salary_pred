# Texas Employee Salary Prediction

## Project Overview

This project focuses on analyzing employee salary data from the Texas State Government and developing a Machine Learning model to predict annual employee salaries.

The project uses employee information from different government agencies to understand salary patterns, identify salary outliers, analyze compensation differences, and evaluate multiple regression algorithms.

The main objective is to support payroll analysis, salary estimation, workforce planning, and data-driven decision-making.

## Problem Statement

The project aims to:

- Prepare a complete data analysis report using Texas government employee salary data.
- Develop a predictive model to estimate annual employee salaries.
- Identify salary outliers and understand salary distributions.
- Analyze salary differences across agencies, genders, ethnicities, employment statuses, and job roles.
- Study employee hiring trends and salary-related patterns.
- Compare multiple Machine Learning models and select the best-performing model.
- Identify challenges during data preprocessing and model development.

## Dataset Information

The dataset contains salary information for positions across **113 Texas State Government agencies**. The Texas Tribune obtained the records from the state comptroller through a public information request.

- **Dataset:** Texas Government Employee Salary Dataset
- **Initial Records:** 149,481
- **Initial Columns:** 21
- **Target Variable:** `ANNUAL`
- **Problem Type:** Supervised Machine Learning – Regression

**Dataset Download:** [Download Texas Salary Dataset](https://d3ilbtxij3aepc.cloudfront.net/projects/CDS-Capstone-Projects/salary.zip)

## Technologies and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

The project follows an end-to-end Data Analysis and Machine Learning workflow:

1. Problem Understanding
2. Data Collection and Loading
3. Data Understanding
4. Data Quality Checks
5. Data Cleaning
6. Missing Value Analysis
7. Feature Engineering
8. Exploratory Data Analysis (EDA)
9. Outlier Detection
10. Feature Selection
11. Categorical Encoding
12. Train-Test Split
13. Feature Scaling
14. Model Building
15. Model Evaluation
16. Hyperparameter Tuning
17. Cross Validation
18. Feature Importance Analysis
19. Business Insights
20. Challenges and Conclusion

## Data Cleaning and Preprocessing

The following preprocessing techniques were applied:

- Checked dataset dimensions, data types, statistical summaries, missing values, and duplicate records.
- Identified five columns with more than 99% missing values and removed them:
  - `duplicated`
  - `multiple_full_time_jobs`
  - `combined_multiple_jobs`
  - `summed_annual_salary`
  - `hide_from_search`
- Removed personal identifier columns such as employee first name, last name, middle initial, and state number.
- Converted `EMPLOY DATE` into datetime format.
- Checked data quality after cleaning.

## Feature Engineering

New features were created from the employment date:

- **EMPLOY YEAR:** Extracted the employee joining year.
- **EMPLOY MONTH:** Extracted the employee joining month.
- **EXPERIENCE:** Calculated employee experience using the employment year.

The original employment date column was removed after extracting the required information.

## Exploratory Data Analysis (EDA)

EDA was performed to understand employee salary patterns and relationships between different variables.

### Numerical Analysis

- Annual salary distribution
- Monthly salary distribution
- Hourly rate distribution
- Weekly working hours
- Employee experience distribution
- Salary correlation analysis

### Categorical Analysis

- Employee distribution by gender
- Average annual salary by gender
- Employee distribution by ethnicity
- Average salary by ethnicity
- Employment status analysis
- Top 10 agencies by employee count
- Top 10 highest-paying agencies
- Most common job titles
- Highest-paying job titles

### Relationship Analysis

- Annual salary vs. employee experience
- Annual salary vs. weekly working hours
- Hiring trends by employment year
- Average salary across experience groups
- Correlation between numerical features

### Outlier Detection

The Interquartile Range (IQR) method was used to identify unusually high or low annual salary values.

## Machine Learning Models

Four regression algorithms were implemented and evaluated:

1. **Linear Regression** – Used as a baseline model to understand the relationship between employee attributes and annual salary.
2. **Decision Tree Regressor** – Used to capture non-linear relationships in the dataset.
3. **Random Forest Regressor** – Used as an ensemble model to improve prediction performance.
4. **Gradient Boosting Regressor** – Used to improve predictions by learning from previous model errors.

## Model Evaluation

The models were evaluated using the following metrics:

- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted salaries.
- **MSE (Mean Squared Error):** Measures the average squared prediction error.
- **RMSE (Root Mean Squared Error):** Measures prediction error in the same unit as salary.
- **R² Score:** Measures how much variation in annual salary is explained by the model.

### Model Performance Comparison

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 14,383.57 | 22,324.68 | 0.2241 |
| Decision Tree Regressor | 5,533.16 | 10,761.31 | 0.8197 |
| Random Forest Regressor | **3,261.11** | **7,242.81** | **0.9183** |
| Gradient Boosting Regressor | 5,134.91 | 9,412.39 | 0.8621 |

## Best Model Selection

**Selected Model: Random Forest Regressor**

The Random Forest Regressor achieved the best performance among the four models in the main test-set comparison.

Its performance:

- **MAE:** 3,261.11
- **RMSE:** 7,242.81
- **R² Score:** 0.9183

The model explains approximately **91.83% of the variation** in annual employee salaries on the test dataset.

### Hyperparameter Tuning

RandomizedSearchCV was used to explore different Random Forest hyperparameter combinations.

Best parameters identified:

- `n_estimators`: 200
- `max_depth`: 20
- `min_samples_split`: 5
- `min_samples_leaf`: 1
- `max_features`: log2

The tuned model was evaluated separately on the test dataset.

### Cross Validation

5-Fold Cross Validation was performed on the main Random Forest model to check consistency across different training and validation splits.

- **Mean Cross Validation R² Score:** 0.9333
- **Standard Deviation:** 0.0024

The results show consistent performance across the five validation folds.

## Feature Importance Analysis

Random Forest Feature Importance was used to identify the most influential variables for annual salary prediction.

The top features included:

| Feature | Importance |
|---|---:|
| CLASS CODE | 0.5577 |
| CLASS TITLE | 0.2555 |
| AGENCY NAME | 0.0655 |
| AGENCY | 0.0542 |
| HRS PER WK | 0.0196 |
| STATUS | 0.0157 |
| EMPLOY YEAR | 0.0131 |
| EXPERIENCE | 0.0102 |

The analysis indicates that job classification and job title are among the most influential features in salary prediction.

## Business Insights

The project provides useful insights for government payroll and workforce analysis:

- Employee salaries vary across government agencies and job classifications.
- Employment status is an important factor when comparing compensation structures.
- Job classification and job title have a strong influence on salary predictions.
- Working hours and employee experience provide additional information for salary estimation.
- Salary outlier analysis helps identify unusually high or low salary records.
- Predictive salary estimation can support payroll budgeting and workforce planning.

## Challenges Faced and Solutions

### 1. Extremely High Missing Values

**Challenge:** Five columns contained more than 99% missing values.

**Solution:** Removed columns that had insufficient information for meaningful analysis.

### 2. High Cardinality Categorical Features

**Challenge:** Features such as agency names, class codes, and class titles contained many unique categories.

**Solution:** Used Label Encoding to convert categorical values into numerical representations.

### 3. Memory Constraints

**Challenge:** Working with approximately 149,000 employee records and categorical features created memory-related difficulties.

**Solution:** Applied feature selection and efficient preprocessing techniques to manage memory usage.

### 4. Model Selection

**Challenge:** Different regression algorithms produced different prediction results.

**Solution:** Compared four regression models using MAE, RMSE, and R² Score to identify the best-performing model.

### 5. Model Performance Optimization

**Challenge:** Default model parameters may not provide the best performance.

**Solution:** Applied RandomizedSearchCV to explore different hyperparameter combinations.

### 6. Model Interpretability

**Challenge:** Understanding which employee attributes influenced salary predictions was important.

**Solution:** Used Random Forest Feature Importance to identify the most influential features.

## Conclusion

This project demonstrates an end-to-end Machine Learning approach to analyzing Texas State Government employee salary data and predicting annual salaries.

Through data cleaning, feature engineering, exploratory data analysis, model development, and evaluation, multiple regression algorithms were compared.

The Random Forest Regressor achieved the best performance with an R² Score of **0.9183**, making it the selected model in the main model comparison.

The project highlights how Data Analysis and Machine Learning can support salary estimation, payroll management, workforce planning, and data-driven decision-making.

## Future Scope

- Develop an interactive salary analysis dashboard using Power BI.
- Perform deeper salary comparisons between managerial and non-managerial roles.
- Analyze salary and total compensation changes over time.
- Study employee headcount trends across agencies and job classifications.
- Deploy the selected model through a web application or API.

**Project ID:** PRCP-1024  
**Domain:** Data Analysis and Machine Learning  
**Problem Type:** Regression
