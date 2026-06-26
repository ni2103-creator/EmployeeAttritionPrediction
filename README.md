# Employee Attrition Prediction

## Project Overview

Employee attrition is a major challenge for organizations as it affects productivity, increases recruitment costs, and impacts overall business performance. This project aims to analyze employee attrition patterns and build machine learning models capable of predicting whether an employee is likely to leave the company.

The project uses the IBM HR Analytics Employee Attrition dataset and applies data preprocessing, exploratory data analysis, machine learning modeling, and performance evaluation to identify the key factors influencing employee turnover.

---

## Dataset Information

* Dataset: IBM HR Analytics Employee Attrition Dataset
* Total Records: 1,470 employees
* Total Features: 35
* Target Variable: Attrition (Yes / No)

### Attrition Distribution

* Employees Stayed: 1,233
* Employees Left: 237
* Attrition Rate: 16.12%

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## Project Workflow

### Task 1: Data Loading & Exploration

* Loaded the employee attrition dataset
* Examined dataset structure and feature types
* Analyzed attrition distribution

### Task 2: Data Cleaning & Preprocessing

* Checked missing values
* Removed irrelevant columns
* Converted target variable to binary format
* Applied One-Hot Encoding
* Standardized numerical features

### Task 3: Exploratory Data Analysis

* Attrition by Department
* Attrition by Job Role
* Monthly Income vs Attrition
* Work-Life Balance vs Attrition
* Years at Company vs Attrition

### Task 4: Model Building

Three classification models were developed:

1. Logistic Regression
2. Random Forest Classifier
3. Gradient Boosting Classifier

### Task 5: Model Evaluation

Models were evaluated using:

* Precision
* Recall
* F1 Score
* ROC-AUC Score
* Confusion Matrix

### Task 6: Visualizations

Generated multiple visualizations to understand attrition patterns and model performance.

### Task 7: HR Recommendations

Provided business-oriented recommendations to help reduce employee attrition.

---

## Model Performance

| Model               | Precision | Recall | F1 Score | ROC-AUC |
| ------------------- | --------- | ------ | -------- | ------- |
| Logistic Regression | 0.341     | 0.617  | 0.439    | 0.799   |
| Random Forest       | 0.500     | 0.064  | 0.113    | 0.775   |
| Gradient Boosting   | 0.611     | 0.234  | 0.338    | 0.794   |

### Best Model

**Logistic Regression**

* ROC-AUC Score: 0.799
* Recall: 0.617
* F1 Score: 0.439

This model demonstrated the best overall ability to identify employees at risk of leaving the organization.

---

## Key Insights

* Sales department recorded the highest attrition rate.
* Sales Representatives experienced the highest employee turnover.
* Employees who left the company generally had lower monthly incomes.
* Poor work-life balance was associated with increased attrition.
* Employee attrition was highest during the early years of employment.
* Overtime emerged as one of the strongest predictors of employee attrition.

---

## Feature Importance

The most influential factors associated with employee attrition include:

* Job Role (Laboratory Technician)
* Overtime
* Business Travel Frequency
* Job Level
* Total Working Years
* Sales Representative Role
* Years Since Last Promotion
* Department (Sales)

---

## HR Recommendations

* Strengthen retention programs within Sales and Human Resources departments.
* Monitor employees working excessive overtime.
* Improve work-life balance initiatives.
* Review compensation strategies for lower-income employees.
* Provide stronger onboarding and mentoring support for new employees.
* Offer additional support to employees who travel frequently for business.

---

## Project Structure

EmployeeAttritionPrediction/

├── analysis.ipynb

├── HR_Attrition.csv

├── summary.docx

├── README.md

└── charts/

    ├── attrition_department_jobrole.png

    ├── income_vs_attrition.png

    ├── confusion_matrix.png

    ├── feature_importance.png

    ├── roc_curve_comparison.png

    └── additional charts

---

## Conclusion

This project successfully analyzed employee attrition patterns and developed predictive machine learning models to identify employees at risk of leaving the organization. Logistic Regression achieved the best overall performance and can be used as a decision-support tool for Human Resources teams to improve retention strategies and reduce employee turnover.
