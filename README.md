# 🛒 Retail Sales Prediction Using Machine Learning

A complete end-to-end Machine Learning project developed during the **Thiranex Data Science Internship**. This project predicts retail sales using customer demographics and purchase information while demonstrating the complete data science workflow from data preprocessing to model evaluation.

---

## 📌 Project Overview

The objective of this project is to build a machine learning model capable of predicting retail sales using historical transaction data.

The workflow includes:

- Data Cleaning
- Missing Value Handling
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Data Visualization
- Machine Learning Model Training
- Model Evaluation
- Business Insights

---

## 📂 Project Structure

```
Retail-Sales-Analysis/
│
├── data/
│   └── retail_sales.csv
│
├── images/
│   ├── age_distribution.png
│   ├── category_sales.png
│   ├── correlation_heatmap.png
│   ├── feature_importance.png
│   ├── gender_sales.png
│   ├── monthly_sales.png
│   └── prediction_plot.png
│
├── notebook/
│   └── retail_sales_prediction.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 📊 Dataset Information

The dataset contains retail transaction details including:

- Transaction ID
- Sale Date
- Sale Time
- Customer ID
- Gender
- Age
- Product Category
- Quantity Purchased
- Price per Unit
- Cost of Goods Sold (COGS)
- Total Sale

---

## ⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📈 Exploratory Data Analysis

The project includes multiple visualizations:

- Correlation Heatmap
- Monthly Sales Trend
- Average Sales by Category
- Average Sales by Gender
- Customer Age Distribution
- Feature Importance
- Actual vs Predicted Sales

All generated plots are stored inside the **images/** folder.

---

## 🤖 Machine Learning Model

Model Used:

- Random Forest Regressor

Workflow:

1. Data Cleaning
2. Feature Engineering
3. Label Encoding
4. Train-Test Split
5. Model Training
6. Prediction
7. Evaluation

---

## 📊 Evaluation Metrics

The model was evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## 📌 Key Business Insights

- Price per Unit is the strongest predictor of sales.
- Quantity purchased significantly impacts revenue.
- Monthly sales show seasonal variations.
- Product category influences overall sales.
- Customer demographics contribute moderately to purchasing behavior.

---

## 🚀 Future Improvements

- Hyperparameter tuning
- Cross-validation
- XGBoost implementation
- Deployment using Streamlit or Flask
- Real-time sales prediction API

---

## 👨‍💻 Author

**Thananjai S**

B.Tech Computer Science Engineering

Thiranex Data Science Internship

GitHub: https://github.com/CodingMaster2024

LinkedIn: https://linkedin.com/in/thananjai12