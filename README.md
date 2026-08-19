# E-Commerce Customer Data Cleaning & Visualization

## 📌 Project Overview

This project focuses on cleaning, preprocessing, exploring, and visualizing an e-commerce customer dataset using Python. The objective is to transform raw customer data into a clean and useful dataset that can be used for analysis and business decision-making.

The project uses **Pandas, NumPy, Matplotlib, and Seaborn** for data processing and visualization.

## 📊 Dataset

The dataset contains **2,000 customer records** and the following 9 original attributes:

* Customer_ID
* Age
* Gender
* Annual_Income
* Spending_Score
* Membership_Years
* Online_Purchases
* Discount_Usage
* Churn

The dataset contains information about customer demographics, income, spending behavior, online purchases, membership duration, discount usage, and churn status.

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

## 🔍 Data Cleaning Process

The following preprocessing steps were performed:

1. Loaded the dataset using Pandas.
2. Examined the first and last records.
3. Checked the dataset shape and column names.
4. Examined data types and dataset information.
5. Generated descriptive statistics.
6. Checked for missing values.
7. Checked for duplicate records.
8. Identified age outliers using the **IQR (Interquartile Range)** method.
9. Capped age values outside the calculated IQR limits.
10. Applied a logarithmic transformation to the Age column.
11. Created an `age_group` feature.
12. Created an age distribution visualization.
13. Exported the processed data as `cleaned_dataset.csv`.

The dataset had **no missing values** and **no duplicate records** in the checks performed in the notebook.

## 📈 Exploratory Data Analysis

The project performs basic exploratory data analysis using:

* Descriptive statistics
* Age distribution
* Customer demographic information
* Income and spending information
* Online purchasing behavior
* Discount usage
* Customer churn

The visualizations help identify patterns and understand customer behavior.

## 📊 Dashboard

A dashboard was also created to provide a visual summary of the cleaned customer data.

The dashboard can be used to understand important customer-related metrics and patterns, including:

* Customer demographics
* Income distribution
* Spending behavior
* Online purchases
* Discount usage
* Churn
* Age groups

## 💡 Key Observations

From the dataset:

* There are **2,000 customer records**.
* The average customer age is approximately **43.81 years**.
* The average annual income is approximately **84,089**.
* The average spending score is approximately **50.45**.
* The average membership duration is approximately **5.25 years**.
* The average number of online purchases is approximately **97.98**.
* The average discount usage value is approximately **0.49**.
* The recorded churn rate is approximately **31.05%**.

These statistics provide an overall understanding of the customer base and its purchasing behavior.

## 📁 Project Structure

```text
E-Commerce-Customer-Data-Analysis/
│
├── ecommerce_customer_data.csv
├── cleaned_dataset.csv
├── Untitled-1.ipynb
├── dashboard
└── README.md
```

## ▶️ How to Run

### 1. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn
```

### 2. Open the Jupyter Notebook

```bash
jupyter notebook
```

### 3. Open

```text
Untitled-1.ipynb
```

### 4. Make sure the dataset is available

Keep:

```text
ecommerce_customer_data.csv
```

in the same folder as the notebook.

### 5. Run the cells

Execute the notebook cells from top to bottom.

The cleaned dataset will be generated as:

```text
cleaned_dataset.csv
```

## 🎯 Project Objectives

The main objectives of this project are:

* To understand the structure of customer data.
* To identify and handle data quality issues.
* To detect and treat outliers.
* To perform exploratory data analysis.
* To create meaningful visualizations.
* To identify customer behavior patterns.
* To prepare a cleaned dataset for further analysis.
* To present insights through a dashboard.

## 🚀 Future Improvements

The project can be extended by:

* Adding more visualizations.
* Performing correlation analysis.
* Creating customer segmentation.
* Building a churn prediction model.
* Adding interactive dashboard filters.
* Performing statistical analysis.
* Developing machine-learning models for customer churn prediction.

## 👩‍💻 Project

**E-Commerce Customer Data Cleaning & Visualization**

Developed using Python for data preprocessing, exploratory data analysis, visualization, and dashboard-based insights.
