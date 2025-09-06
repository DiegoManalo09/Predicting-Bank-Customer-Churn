# Predicting-Bank-Customer-Churn

This project predicts whether a bank customer is likely to **churn (leave the bank)** using a real-world Kaggle dataset.
I combined **SQL for data exploration**, **Python for data cleaning & visualization**, and **Machine Learning models** to identify key churn drivers.

The goal: help financial institutions proactively retain customers by understanding who is most at risk.

---

## Dataset

* **Source**: [Kaggle – Bank Customer Churn Dataset](https://www.kaggle.com/datasets/mathchi/churn-for-bank-customers)
* **Rows**: 10,000 customers
* **Key Features**:

  * CreditScore, Geography, Gender, Age, Tenure, Balance, NumOfProducts, HasCrCard, IsActiveMember, EstimatedSalary
  * Target variable: Exited (1 = churned, 0 = stayed)

---

## Workflow

1. **Data Import & Cleaning**

   * Removed duplicates, handled missing values, fixed inconsistent categories.
   * Scaled numeric features (CreditScore, Balance, Age, etc.) for ML.

2. **Exploratory Data Analysis (EDA)**

   * Used **SQL queries** to generate aggregated churn insights.
   * Visualized churn patterns with Python (matplotlib, seaborn).

   Key Findings:
   
   * **Germany** has the highest churn rate among geographies.
   * Customers with **lower credit scores** churn more.
   * **Older customers** are more likely to churn.
   * Customers with **4 products bought** churn significantly more.

4. **Machine Learning Models**

   * Trained multiple models:

     * Logistic Regression
     * Random Forest
     * XGBoost
   * Evaluated with Accuracy, Precision, Recall, F1-score, and ROC-AUC.
   * **Random Forest performed best** with the highest predictive power.

5. **Model Evaluation & Visualization**

   * Confusion matrix for misclassification analysis.
   * ROC curve comparison across models.
   * Feature importance plots from XGBoost (showing which features drive churn).

---

## Results

* **Random Forest achieved the best churn prediction** with high recall (capturing most churners).
* Top Features Influencing Churn:

  1. Age
  2. Estimated Salary
  3. Number of Products

---

## Tech Stack

* **Languages**: Python, SQL
* **Libraries**: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost, SQLAlchemy
* **Tools**: Jupyter Notebooks, MySQL

---

## Repository Structure

```
Predicting-Bank-Customer-Churn/
├── churn.csv            # dataset
├── Notebook.ipynb       # main project notebook
├── requirements.txt     # all dependencies
└── README.md            # project documentation
```

---

## How to Run

1. Clone the repository

   ```bash
   git clone https://github.com/DiegoManalo09/Predicting-Bank-Customer-Churn.git
   cd Predicting-Bank-Customer-Churn
   ```

2. Create a database (e.g., churn_db) in MySQL.

   ``` CREATE DATABASE churn_db;
   ```

3. Use said database
   
   ```USE churn_db;
   ```

4. Create a table customers with the appropriate schema.

   ``` CREATE TABLE customers (
    CustomerId INT PRIMARY KEY,
    Surname VARCHAR(50),
    CreditScore INT,
    Geography VARCHAR(50),
    Gender VARCHAR(10),
    Age INT,
    Tenure INT,
    Balance DECIMAL(15,2),
    NumOfProducts INT,
    HasCrCard TINYINT(1),
    IsActiveMember TINYINT(1),
    EstimatedSalary DECIMAL(15,2),
    Exited TINYINT(1)
   );
   ```

5. Download the dataset and open MySQL Workbench and use Table Data Import Wizard to upload dataset to customers table. 

6. Install dependencies

   ```bash
   pip install -r requirements.txt
   ```
7. Open Jupyter Notebook

   ```bash
   jupyter notebook
   ```
8. Run the notebook `Notebook.ipynb`

---

## Business Value

By predicting churn, banks can:

* Proactively **target high-risk customers** with retention campaigns.
* Reduce **customer acquisition costs** by improving retention.
* Increase **long-term customer value**.

