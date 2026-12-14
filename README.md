# 🎯 Job Acceptance Prediction System

An HR Analytics and Machine Learning project developed using Python, MySQL, and Streamlit to analyze candidate performance and predict placement outcomes.

## 📌 Project Overview

This project focuses on identifying key factors influencing placement success through data cleaning, exploratory data analysis, feature engineering, and machine learning. Placement status is used as a proxy for job acceptance.

## 🛠️ Technologies Used

- **Programming:** Python
- **Data Analysis:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn, Plotly
- **Machine Learning:** Scikit-learn, Imbalanced-learn
- **Database:** MySQL, SQLAlchemy
- **Dashboard:** Streamlit
- **Development Platform:** Google Colab

## 📊 Dataset Overview

| Description | Value |
|---|---:|
| Total Candidates | 50,124 |
| Placed Candidates | 15,174 |
| Not Placed Candidates | 34,950 |
| Placement Rate | 30.27% |

## 🔄 Project Workflow

- Data Collection and Understanding
- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- MySQL Data Storage
- Machine Learning Modeling
- Model Evaluation and Comparison
- Streamlit Dashboard Development

## 🤖 Machine Learning Models

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

Class imbalance was handled using class weights and Random Under Sampling.

Models were evaluated using Accuracy, Precision, Recall, F1-score, and Confusion Matrix.

Random Forest was selected as the final model based on its recall and F1-score performance.

## 📈 Analyst Tasks

- Academic Scores vs Placement Outcome
- Skills Match vs Interview Performance
- Certification Impact on Job Acceptance
- Acceptance Rate by Company Tier
- Experience vs Placement Success
- Interview Score vs Placement Probability
- Employability Test Score Analysis

## 📊 Streamlit Dashboards

### Machine Learning Model Comparison Dashboard

Displays model performance metrics and comparison charts for the three classification models.

### HR Analytics Dashboard

Provides interactive visualizations and key performance indicators related to candidate placement, interview performance, skills match, work experience, and candidate risk distribution.

## 📄 Dashboard Report

[View Job Placement Analysis Dashboard (PDF)](Job_Placement_Analysis_Dashboard.pdf)

## 💡 Key Insights

- Candidates with greater work experience have higher placement rates.
- Higher interview scores are associated with better placement outcomes.
- Technical scores and skills match are important predictive features.
- Skill development and practical experience may improve placement opportunities.

## 🎯 Conclusion

This project demonstrates how data analytics and machine learning can support recruitment decisions, identify key placement factors, and provide meaningful insights for HR teams.
