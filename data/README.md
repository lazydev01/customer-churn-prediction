# Dataset Information

## Dataset Name

IBM Telco Customer Churn Dataset

## Source

The dataset is obtained from IBM's public GitHub repository:

[IBM Telco Customer Churn Dataset](https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv)

## Dataset Description

The dataset contains telecommunications customer information, including demographic details, account information, subscribed services, contract types, and billing information.

It is used to build a binary classification model that predicts whether a customer is likely to discontinue their services.

### Dataset Details

| Property | Details |
|---|---|
| Total Records | 7,043 |
| Total Columns | 21 |
| Target Variable | Churn |
| Numerical Features | 4 |
| Categorical Features | 15 |
| Identifier | customerID |
| Churn Rate | 26.53% |
| Non-churn Rate | 73.47% |

## Download Instructions

The dataset is loaded directly from its public GitHub URL using Pandas:

```python
import pandas as pd

url = "https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv"

df = pd.read_csv(url)
```

No manual download is required when running the notebook with an active internet connection.

## Repository Structure

The dataset is downloaded directly from its source at runtime and is not stored in this repository.

This keeps the repository lightweight and avoids unnecessarily committing external dataset files.

The dataset source is retained here for transparency and reproducibility.