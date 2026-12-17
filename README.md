# Customer_Churn_prediction_using_ML


##  Project Overview

Customer Churn Prediction is a Machine Learning project that predicts whether a customer will leave a company or continue using its services.

This project uses the Telco Customer Churn dataset and Logistic Regression algorithm to predict customer churn based on customer details, subscription information, and service usage.

##  Objectives

- Predict whether a customer is likely to leave the company.
- Identify important factors that influence customer churn.
- Apply Machine Learning techniques to customer data.
- Evaluate the model using performance metrics.
- Help businesses improve customer retention.

##  Technologies Used

- Python
- Jupyter Notebook
- Machine Learning
- Logistic Regression

##  Libraries Used

- Pandas
- NumPy
- Scikit-learn

##  Dataset Description

**Dataset Name:** Telco Customer Churn

- Total Records: 7,043
- Total Columns: 21

The dataset contains customer information, service details, contract information, monthly charges, total charges, and churn status.

##  Selected Features

The following 13 features are used for prediction:

| Feature | Description |
|---|---|
| tenure | Number of months the customer has stayed |
| MonthlyCharges | Monthly charges paid by the customer |
| TotalCharges | Total amount charged |
| SeniorCitizen | Whether the customer is a senior citizen |
| Contract | Type of customer contract |
| InternetService | Type of internet service |
| TechSupport | Technical support availability |
| PaymentMethod | Customer payment method |
| Partner | Whether the customer has a partner |
| Dependents | Whether the customer has dependents |
| PhoneService | Phone service availability |
| OnlineSecurity | Online security service |
| PaperlessBilling | Paperless billing availability |

### Target Variable

`Churn`

- Yes – Customer leaves the company.
- No – Customer continues using the service.

##  Project Workflow

1. Import required Python libraries.
2. Load the Telco Customer Churn dataset.
3. Explore and understand the dataset.
4. Select the required features.
5. Separate input features (X) and target variable (y).
6. Convert TotalCharges into numeric format.
7. Identify numerical and categorical features.
8. Handle missing values using SimpleImputer.
9. Apply StandardScaler to numerical features.
10. Apply OneHotEncoder to categorical features.
11. Combine preprocessing using ColumnTransformer.
12. Split the dataset into training and testing data.
13. Build a Machine Learning pipeline.
14. Train the Logistic Regression model.
15. Predict customer churn.
16. Evaluate the model performance.

##  Algorithm Used

### Logistic Regression

Logistic Regression is a supervised Machine Learning classification algorithm used to predict the probability of an outcome.

In this project, it predicts whether a customer will leave the company (Yes) or continue using the service (No).

##  Model Evaluation

The model is evaluated using the following metrics:

- Accuracy Score
- Confusion Matrix
- Classification Report
- Precision
- Recall
- F1-Score

### Model Accuracy

**Accuracy: 79.98%**

The Logistic Regression model achieved approximately 79.98% accuracy on the testing dataset.

### Confusion Matrix

| | Predicted No | Predicted Yes |
|---|---:|---:|
| Actual No | 923 | 112 |
| Actual Yes | 170 | 204 |

### Classification Report

| Class | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| No | 0.84 | 0.89 | 0.87 |
| Yes | 0.65 | 0.55 | 0.59 |

##  Project Structure

```text
Customer-Churn-Prediction-using-ML/
│
├── Customer_churn.ipynb
│
├── Telco-Customer-Churn.csv
│
└── README.md
```

##  How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/Hemalatha217/Customer_Churn_prediction_using_ML.git
```

### Step 2: Open the Project Folder

```bash
cd Customer-Churn-Prediction-using-ML
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy scikit-learn jupyter
```

### Step 4: Start Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Notebook

Open `Customer_churn.ipynb` and execute the cells one by one.

##  Applications

- Customer retention management.
- Identifying customers who may leave a company.
- Improving customer satisfaction.
- Supporting business decision-making.
- Developing customer retention strategies.

##  Future Enhancements

- Try other Machine Learning algorithms.
- Improve model accuracy.
- Perform feature importance analysis.
- Develop a web application for customer churn prediction.
- Provide predictions for new customer records.

##  Conclusion

This project demonstrates how Machine Learning can be used to predict customer churn using customer data.

The Logistic Regression model achieved approximately 79.98% accuracy on the testing dataset. This model can help businesses identify customers who may leave and take suitable steps to improve customer retention.

---

##  Project Information

- **Project Name:** Customer Churn Prediction Using Machine Learning
- **Project Category:** Machine Learning
- **Algorithm:** Logistic Regression
- **Dataset:** Telco Customer Churn
- **Programming Language:** Python
- **Development Environment:** Jupyter Notebook

---

**GitHub Repository:**
https://github.com/Hemalatha217/Customer_Churn_prediction_using_ML.git
