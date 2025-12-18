# startups_profit_linear_regression.py
This project implements Linear Regression to predict startup profits based on business spending factors such as R&amp;D Spend, Administration, and Marketing Spend.The project is ideal for beginners learning regression analysis and end-to-end ML workflows in Python.
# 📈 Startup Profit Prediction using Linear Regression

This project predicts the **profit of startups** using **Linear Regression** based on key business expenditures such as **R&D Spend, Administration, and Marketing Spend**.

---

## 📌 Project Overview

Linear Regression is a supervised learning algorithm used to model the relationship between a dependent variable and one or more independent variables.  
In this project, we analyze startup data, perform EDA, build a regression model, and evaluate its performance.

---

## 📂 Project File

startups_profit_linear_regression.py


---

## 🔍 Workflow Covered

### 1️⃣ Data Loading
- Loaded startup dataset using Pandas
- Checked shape, data types, missing values, and duplicates

### 2️⃣ Exploratory Data Analysis (EDA)
- Scatter plots between spends and profit
- Correlation matrix & heatmap
- Boxplots to detect outliers
- Distribution analysis (histogram)
- Pair plots for feature relationships

### 3️⃣ Data Preparation
- Removed categorical feature (`State`)
- Split data into features (X) and target (y)
- Train-test split (70% train, 30% test)

### 4️⃣ Model Training
- Trained a **Linear Regression** model
- Generated predictions on test data

### 5️⃣ Model Evaluation
- Training & Testing score
- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

### 6️⃣ Results Comparison
- Compared predicted vs actual profits
- Calculated differences for analysis

---

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

---

## 🚀 How to Run the Project

1. Install required libraries:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn
2. Run the script:
   ```bash
   python startups_profit_linear_regression.py

---

## 📊 Output
- Visualizations for EDA
- Model performance metrics
- Predicted vs Actual profit comparison table

---

## Concepts Learned
- Linear Regression
- Exploratory Data Analysis (EDA)
- Feature selection
- Train-test split
- Regression evaluation metrics
- Outlier detection
