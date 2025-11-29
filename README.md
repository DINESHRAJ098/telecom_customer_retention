# telecom_customer_retention

🌟 Project Title and Overview
Markdown

# 📞 Telecom Customer Churn Prediction

Predicting customer churn is a critical task for telecommunications companies to help them identify at-risk customers and implement targeted retention strategies. This project uses machine learning to build a classification model to predict whether a customer will churn ("Yes") or not ("No").

The dataset used is the publicly available IBM Sample Data Set for Telco Customer Churn.
🎯 Problem Statement
Markdown

## 🎯 Problem Statement

Customer churn, or the loss of customers, represents a significant cost to telecom businesses. The goal of this project is to develop an accurate predictive model that can classify customers as either **Churn (Yes)** or **Non-Churn (No)** based on their demographic information, account information, and service usage data.
📊 Data Overview
Markdown

## 📊 Data Overview

The dataset contains **7043** records and **21** features, including the target variable 'Churn'.

* **Total Records:** 7043
* **Total Features:** 21 (including the target)
* **Target Variable:** 'Churn'

### Feature Highlights:
* **Demographics:** Gender, SeniorCitizen, Partner, Dependents
* **Account Information:** Tenure, Contract, PaperlessBilling, PaymentMethod, MonthlyCharges, TotalCharges
* **Services:** PhoneService, MultipleLines, InternetService, OnlineSecurity, OnlineBackup, DeviceProtection, TechSupport, StreamingTV, StreamingMovies
🛠️ Methodology and Steps
Markdown

## 🛠️ Methodology and Steps

The project followed a standard Machine Learning workflow:

### 1. Data Loading and Initial Exploration
- Loaded the dataset using pandas.
- Inspected the shape: (7043, 21)
- Checked data types and confirmed no missing values using `df.info()` and `df.isnull().sum()`.

### 2. Handling Data Imbalance (Oversampling)
The initial target variable distribution showed a significant imbalance, which can bias a model:
- **Churn: No** - 5174
- **Churn: Yes** - 1869

To address this, the **RandomOverSampler (ROS)** technique from the `imblearn` library was used to balance the classes.
- **After Oversampling:**
    - **Churn: No** - 5174
    - **Churn: Yes** - 5174

### 3. Feature Engineering and Preprocessing
- Separated features (**x**) from the target variable (**y**).
- The categorical features were converted into numerical representations using **Ordinal Encoding** (`sklearn.preprocessing.OrdinalEncoder`).

### 4. Model Training and Evaluation
- The data was split into training and testing sets.
- A **Random Forest Classifier** was selected and trained on the resampled, encoded data.
- The model's performance was evaluated using a **Classification Report**.
📈 Results and Evaluation
Markdown

## 📈 Results and Evaluation

The Random Forest Classifier performed well on the balanced test set.

| Metric | Non-Churn (No) | Churn (Yes) | Macro Average | Weighted Average |
| :--- | :---: | :---: | :---: | :---: |
| **Precision** | 0.92 | 0.85 | 0.88 | 0.88 |
| **Recall** | 0.83 | 0.93 | 0.88 | 0.88 |
| **F1-Score** | 0.88 | 0.89 | 0.88 | 0.88 |
| **Accuracy** | | | **0.88** | |

The model achieved an **overall accuracy of 88%**. Crucially, the **Recall for Churn (Yes) is 0.93 (93%)**, meaning the model is highly effective at identifying the minority class (customers who *will* churn). This is a strong indicator of a successful churn prediction model.
⚙️ Technologies Used
Markdown

## ⚙️ Technologies Used

* **Python**
* **Pandas** (Data Manipulation)
* **Scikit-learn** (Machine Learning, Encoding, Splitting)
* **Imblearn (RandomOverSampler)** (Handling Imbalanced Data)
* **Jupyter Notebook** (Development Environment)
🚀 Getting Started
Markdown

## 🚀 Getting Started

To run this project locally, follow these steps:

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/YourUsername/Telecom-Customer-Retention-Prediction.git](https://github.com/YourUsername/Telecom-Customer-Retention-Prediction.git)
    cd Telecom-Customer-Retention-Prediction
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
    *(Note: You will need to create the `requirements.txt` file based on the libraries you used: `pandas`, `scikit-learn`, `imblearn`.)*

3.  **Run the notebook:**
    Open the `Telecom_Customer_Retention.ipynb` file in a Jupyter environment (e.g., JupyterLab, VS Code, or Google Colab) and execute the cells.
