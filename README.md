# Customer Churn Prediction using Machine Learning

This project focuses on predicting customer churn in the telecommunications industry using machine learning.

The report covers:

1. Problem statement and objective
2. Dataset source and feature descriptions
3. Data cleaning and exploratory analysis
4. Train, validation, and test strategy
5. Baseline and candidate models
6. Model comparison and threshold selection
7. Final test results
8. Error analysis and limitations
9. Reproducibility instructions

---

## Section 1: Problem Statement and Objective

### Project Title
Customer Churn Prediction

### Problem Statement

Customer churn occurs when customers discontinue their services or switch to another provider. High customer churn can negatively affect a company's revenue and long-term customer relationships.

The objective of this project is to develop a machine learning classification model that predicts whether a telecommunications customer is likely to churn based on their demographic information, account details, subscribed services, contract type, and billing information.

### Project Objectives

- Identify patterns and factors associated with customer churn.
- Build a baseline model and compare multiple machine learning models.
- Evaluate model performance using precision, recall, F1-score, and accuracy.
- Prioritize identifying customers who are likely to churn while keeping false predictions under consideration.
- Analyze model limitations and its potential usefulness in customer retention.

### Problem Type
Supervised Learning — Binary Classification.

### Target Variable
`Churn`

- `0` — Customer stays.
- `1` — Customer churns.

---

## Section 2: Dataset Source and Feature Descriptions

Our dataset is the IBM Telco Customer Churn dataset.

| Property | Details |
|---|---|
| Source | IBM Telco Customer Churn |
| Total records | 7,043 |
| Total columns | 21 |
| Target | Churn |
| Numerical features | 4 |
| Categorical features | 15 |
| Identifier | `customerID` |
| Churn rate | 26.53% |
| Non-churn rate | 73.47% |

We excluded `customerID` because it is an identifier rather than a meaningful predictive feature.

---

## Section 3: Data Cleaning and Exploratory Analysis

The following data cleaning steps were performed to ensure data consistency and prepare the dataset for model training:

| Issue | Action Taken |
|---|---|
| `TotalCharges` stored as an object | Converted to a numeric data type using `pd.to_numeric()`. |
| 11 missing `TotalCharges` values | Replaced with `0` since all 11 corresponding customers had a tenure of `0` months. |
| Duplicate records | Checked for duplicate records; none were found. |
| `customerID` | Excluded from model features as it is a unique identifier and does not provide meaningful predictive information. |
| `Churn` | Converted into binary values (`No = 0`, `Yes = 1`) for classification. |
| `tenure_group` | Retained for Exploratory Data Analysis (EDA) only and excluded from model features. |

**Outcome:** The dataset was cleaned, relevant columns were transformed, and non-predictive or EDA-specific columns were excluded to prepare it for further analysis and model development.

---

## Section 4: Train, Validation, and Test Strategy

We split the dataset into three subsets using **stratified sampling** to ensure a reliable model development and evaluation process.

| Dataset | Records | Percentage |
|---|---:|---:|
| Training | 4,507 | 64% |
| Validation | 1,127 | 16% |
| Test | 1,409 | 20% |
| **Total** | **7,043** | **100%** |

### Why Three Separate Splits?

- **Training Set (64%):** Used to train the machine learning models and learn patterns from the data.
- **Validation Set (16%):** Used to compare different models, evaluate their performance, and select an appropriate classification threshold.
- **Test Set (20%):** Kept completely separate during model development and used for the final evaluation of the selected model.

### Why Stratified Sampling?

We used `stratify=y` while splitting the dataset to preserve the original proportion of churn and non-churn customers across all three subsets.

This is particularly important because our dataset is imbalanced, with approximately **26.5% churned customers and 73.5% non-churned customers**.

Maintaining these proportions ensures that each subset represents the original dataset fairly and provides a more reliable evaluation.

**Outcome:** We obtained three representative datasets while keeping the test set isolated from model selection and threshold tuning to ensure an unbiased final evaluation.

---

## Section 5: Baseline and Candidate Models

We evaluated three models:

| Model | Purpose |
|---|---|
| Dummy Classifier | Establish a baseline |
| Logistic Regression | First candidate model |
| Random Forest | Second candidate model |

Our baseline used:

`DummyClassifier(strategy="most_frequent")`

### Baseline Results

- Accuracy: 73.46%
- Confusion matrix: `[[1035, 0], [374, 0]]`
- Churn recall: 0%

The baseline predicted every customer as someone who would stay. Although its accuracy was reasonably high, it completely failed to identify churners.

We then built two candidate pipelines:

- **Logistic Regression:** StandardScaler for numerical features and OneHotEncoder for categorical features.
- **Random Forest:** Numerical features passed through unchanged and categorical features one-hot encoded.

Both pipelines were fitted only on the training data during model comparison.

---

## Section 6: Model Comparison and Threshold Selection

We compared Logistic Regression and Random Forest on the same validation set.

Our preferred threshold was **0.35**, because identifying more potential churners was important.

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 78.62% | 76.49% |
| Churn precision | 58% | 55% |
| Churn recall | 71% | 68% |
| Churn F1-score | 64% | 60% |
| False positives | 154 | 168 |
| False negatives | 87 | 97 |

### Model Selection

**Selected Model:** Logistic Regression

**Selected Threshold:** 0.35

The model was selected because it performed better across the displayed metrics, including identifying more actual churners while producing fewer false positives.

A threshold of 0.35 means that customers with a predicted churn probability of at least 35% are classified as potential churners.

---

## Section 7: Final Test Results

After selecting Logistic Regression and threshold 0.35, we retrained the model using the complete 80% training portion and evaluated it on the untouched 20% test set.

### Final Performance

| Metric | Result |
|---|---:|
| Accuracy | 76.44% |
| Churn precision | 54% |
| Churn recall | 71% |
| Churn F1-score | 61% |

### Confusion Matrix

```text
[[813 222]
 [110 264]]
```

### Interpretation

- **True Negatives (813):** Customers correctly predicted to stay.
- **False Positives (222):** Customers predicted to churn who actually stayed.
- **False Negatives (110):** Customers who actually churned but were not identified.
- **True Positives (264):** Customers correctly predicted to churn.

---

## Section 8: Error Analysis and Limitations

We've identified the following limitations:

1. **Limited Features:** The dataset may not contain important information such as customer complaints, service quality, or satisfaction.
2. **Data Drift:** Future customer behaviour may differ from the historical patterns in our dataset.
3. **False Positives:** 222 customers were incorrectly classified as potential churners, which could lead to unnecessary retention campaign costs.
4. **False Negatives:** 110 actual churners were missed by the model.
5. **No Intervention-Effect Prediction:** The model predicts churn risk, not whether a retention campaign will prevent churn.

---

## Section 9: Reproducibility Instructions

### Project Structure

```text
customer-churn-prediction/
│
├── data/
│   └── README.md
│
├── notebooks/
│   └── customer_churn_prediction.ipynb
│
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

### What Each File Contains

- `notebooks/`: Complete data cleaning, EDA, preprocessing, training, evaluation, and error analysis.
- `data/README.md`: Dataset source and instructions to obtain it. Avoid committing the dataset unless its redistribution terms permit it.
- `requirements.txt`: Python dependencies and versions.
- `README.md`: Project overview, objectives, setup instructions, methodology, and final results.
- `.gitignore`: Excludes unnecessary files and local environments.
- `LICENSE`: MIT License governing the project's original code and documentation.

### Setup and Execution

#### 1. Clone the Repository

```bash
git clone https://github.com/lazydev01/customer-churn-prediction.git
cd customer-churn-prediction
```

#### 2. Install Dependencies

Make sure Python is installed, then run:

```bash
pip install -r requirements.txt
```

#### 3. Run the Notebook

Open the notebook using Google Colab or Jupyter Notebook:

`notebooks/customer_churn_prediction.ipynb`

#### 4. Load the Dataset

The notebook downloads the IBM Telco Customer Churn dataset from its configured public source.

Run the notebook cells sequentially to reproduce the data cleaning, exploratory analysis, model training, validation, and final evaluation.