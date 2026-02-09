# Customer Churn Prediction 📊

## 📌 Project Overview
Customer churn prediction is a machine learning project that identifies customers who are likely to stop using a company’s services. Retaining existing customers is more cost-effective than acquiring new ones, so predicting churn helps businesses take proactive actions.

This project uses customer demographic, service usage, and account information to predict whether a customer will churn.

## 🎯 Objectives
- Analyze customer behavior and patterns
- Identify key factors influencing customer churn
- Build a machine learning model to predict churn
- Predict churn probability for individual customers

## 🧠 Machine Learning Approach
- **Problem Type:** Binary Classification  
- **Target Variable:** `Churn` (Yes / No)
- **Model Used:** Random Forest Classifier

## 🗂 Dataset Description
The dataset contains customer-related information such as:
- Demographics (gender, senior citizen, partner, dependents)
- Account details (tenure, contract type, payment method)
- Services used (internet service, online security, tech support)
- Billing information (monthly charges, total charges)

## ⚙️ Technologies Used
- **Programming Language:** Python  
- **Libraries & Tools:**
  - NumPy
  - Pandas
  - Matplotlib
  - Seaborn
  - Scikit-learn
- **Development Environment:** Jupyter Notebook / VS Code

## 🛠️ Project Workflow
1. Data Cleaning & Preprocessing
2. Exploratory Data Analysis (EDA)
3. Feature Encoding
4. Train-Test Split
5. Model Training using Random Forest
6. Model Evaluation
7. Customer Churn Prediction

## 🤖 Model Implemented
### Random Forest Classifier
- Handles non-linear relationships effectively
- Reduces overfitting using ensemble learning
- Provides robust performance on structured data

## 📈 Model Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## 🔍Sample Prediction Output
For a given customer input, the trained Random Forest model produced the following result:

Prediction: Churn
Prediction Probability: [[0.83, 0.17]]


### Interpretation:
- **83% probability** → Customer will **NOT churn**
- **17% probability** → Customer **may churn**
- **Final Prediction:** Customer is **likely to stay**

---

## 📊 Key Insights
- Contract type and tenure strongly influence churn
- Customers with short tenure have higher churn risk
- Monthly charges play a significant role in prediction

---

## 🚀 How to Run the Project
1. Clone the repository:
   git clone https://github.com/InbavathiMurugan/customer-churn-prediction.git

2. Navigate to the project directory:
    cd customer-churn-prediction

3. Install required libraries:

4. Run the Jupyter Notebook or Python script