# Loan Approval Prediction Using Machine Learning

## 📌 Project Overview

This project uses Machine Learning classification algorithms to predict whether a loan application will be approved or rejected based on applicant information such as income, credit score, employment status, loan amount, and other financial details.

The objective is to explore the dataset, perform data preprocessing and feature engineering, train multiple classification models, and evaluate their performance.

## 🎯 Objectives

- Understand and preprocess loan application data.
- Handle missing numerical and categorical values.
- Convert categorical features into numerical form.
- Perform feature engineering.
- Train different Machine Learning classification models.
- Compare model performance using evaluation metrics.

## 📂 Dataset Information

The dataset contains applicant and financial information.

### Features

- Applicant_Income
- Coapplicant_Income
- Employment_Status
- Age
- Marital_Status
- Dependents
- Credit_Score
- Existing_Loans
- DTI_Ratio
- Savings
- Collateral_Value
- Loan_Amount
- Loan_Term
- Loan_Purpose
- Property_Area
- Education_Level
- Gender
- Employer_Category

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
- Checked for missing values.

### 2. Data Preprocessing

- Removed the unnecessary Applicant_ID column.
- Handled missing numerical values using SimpleImputer with mean strategy.
- Handled missing categorical values using the most frequent strategy.
- Applied One-Hot Encoding to categorical features.

### 3. Feature Engineering

Created additional features to help models learn patterns:

- Squared DTI Ratio: `DTI_Ratio_sq`
- Squared Credit Score: `Credit_Score_sq`
- Log-transformed Applicant Income: `Applicant_Income_log`

The original features were removed from the model input after creating their transformed versions.

### 4. Train-Test Split

Split the dataset into:

- 80% Training Data
- 20% Testing Data

### 5. Feature Scaling

Applied StandardScaler to standardize the features.

- Used `fit_transform()` on training data.
- Used `transform()` on testing data.

### 6. Model Training

Trained the following classification algorithms:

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

**Confusion Matrix**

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

Logistic Regression achieved better performance than KNN in the reported results.

## 🚀 How to Run This Project

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Loan-Approval-Prediction.git
```

### 2. Navigate to the Project Folder

```bash
cd Loan-Approval-Prediction
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Open Jupyter Notebook

```bash
jupyter notebook
```

Open `loan_approval.ipynb` and run the cells in order.

Make sure the dataset CSV file is available in the expected location.

## 📁 Project Structure

```text
Loan-Approval-Prediction/
│
├── loan_approval.ipynb
├── loan_approval_data (2).csv
├── README.md
└── requirements.txt
```

## 📚 Key Learnings

Through this project, I gained practical experience in:

- Data cleaning and preprocessing.
- Handling missing values.
- One-Hot Encoding.
- Feature engineering.
- Feature scaling.
- Training classification models.
- Understanding confusion matrices.
- Evaluating models using accuracy, precision, recall, and F1-score.

## 🔮 Future Improvements

- Perform hyperparameter tuning using GridSearchCV.
- Experiment with additional classification algorithms.
- Improve model performance through further feature engineering.
- Compare models using cross-validation.
- Explore techniques to handle class imbalance.
- Build a simple web application for loan approval predictions.

## 👨‍💻 Author

**Your Name**

Aspiring Machine Learning / Data Science Enthusiast

