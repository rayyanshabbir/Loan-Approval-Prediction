# 🏦 Loan Approval Prediction Using Machine Learning

## 📌 Project Overview

This project uses Machine Learning classification algorithms to predict whether a loan application will be **Approved or Rejected** based on applicant information such as income, credit score, employment status, loan amount, and other financial details.

The goal is to analyze applicant data, perform preprocessing and feature engineering, train multiple classification models, and evaluate their performance.

## 🎯 Objectives

- Understand and preprocess loan application data.
- Handle missing numerical and categorical values.
- Convert categorical features into numerical form.
- Perform feature engineering to improve model performance.
- Train different Machine Learning classification models.
- Compare models using accuracy, precision, recall, and F1-score.

## 📂 Dataset Information

The dataset contains applicant and financial information.

### Features Used

| Feature | Description |
|---|---|
| Applicant_Income | Applicant's income |
| Coapplicant_Income | Co-applicant's income |
| Employment_Status | Employment category |
| Age | Applicant's age |
| Marital_Status | Marital status |
| Dependents | Number of dependents |
| Credit_Score | Applicant's credit score |
| Existing_Loans | Number of existing loans |
| DTI_Ratio | Debt-to-income ratio |
| Savings | Applicant's savings |
| Collateral_Value | Value of collateral |
| Loan_Amount | Requested loan amount |
| Loan_Term | Loan repayment term |
| Loan_Purpose | Purpose of the loan |
| Property_Area | Area of the property |
| Education_Level | Education level |
| Gender | Applicant's gender |
| Employer_Category | Employer category |

**Target Variable:** `Loan_Approved`

- `Yes` – Loan Approved
- `No` – Loan Rejected

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## ⚙️ Project Workflow

### 1. Data Loading and Exploration

- Loaded the dataset using Pandas.
- Explored dataset shape, columns, and data types.
- Checked for missing values and understood the dataset.

### 2. Data Preprocessing

- Removed the unnecessary `Applicant_ID` column.
- Handled missing numerical values using `SimpleImputer` with mean strategy.
- Handled missing categorical values using most frequent strategy.
- Converted categorical variables into numerical values using One-Hot Encoding.

### 3. Feature Engineering

Created additional features to help the models learn patterns in the data:

- Squared DTI Ratio: `DTI_Ratio_sq`
- Squared Credit Score: `Credit_Score_sq`
- Log-transformed Applicant Income: `Applicant_Income_log`

The original DTI Ratio, Credit Score, and Applicant Income features were removed from the model input after creating their transformed versions.

### 4. Train-Test Split

Split the dataset into training and testing sets:

- 80% Training Data
- 20% Testing Data

### 5. Feature Scaling

Applied `StandardScaler` to standardize numerical features.

- Used `fit_transform()` on training data.
- Used `transform()` on testing data.

### 6. Model Training

Trained and evaluated the following classification algorithms:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Naive Bayes (GaussianNB)

### 7. Model Evaluation

Evaluated the models using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## 📊 Model Performance

### Logistic Regression

| Metric | Score |
|---|---:|
| Accuracy | 87% |
| Precision (Yes) | 78% |
| Recall (Yes) | 80% |
| F1-score (Yes) | 79% |

**Confusion Matrix:**

| | Predicted No | Predicted Yes |
|---|---:|---:|
| Actual No | 125 | 14 |
| Actual Yes | 12 | 49 |

### K-Nearest Neighbors (KNN)

| Metric | Score |
|---|---:|
| Accuracy | 76.5% |
| Precision (Yes) | 63% |
| Recall (Yes) | 56% |

*Note: KNN precision and recall are calculated from the displayed confusion matrix.*

Logistic Regression achieved 87% accuracy and performed better than KNN in the reported results.

## 🚀 How to Run This Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Loan-Approval-Prediction.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Loan-Approval-Prediction
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Step 4: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Notebook

Open `loan_approval.ipynb` and execute the cells in order.

Make sure the dataset CSV file is available in the expected location.

## 📁 Project Structure

```text
Loan-Approval-Prediction/
│
├── loan_approval.ipynb
├── loan_approval_data.csv
├── README.md
└── requirements.txt
```

## 📌 Key Learnings

Through this project, I gained practical experience in:

- Data cleaning and preprocessing.
- Handling missing values.
- One-Hot Encoding.
- Feature engineering and feature scaling.
- Training classification models