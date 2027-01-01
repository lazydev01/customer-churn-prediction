# Dataset Information

## Dataset Name
IBM Telco Customer Churn Dataset

## Source
The dataset is obtained from IBM's public GitHub repository:

[IBM Telco Customer Churn Dataset](https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv)

## Dataset Description

The dataset contains telecommunications customer information, including demographic details, account information, subscribed services, contract types, and billing information.

It is used to predict whether a customer is likely to discontinue their services.

### Dataset Details

| Property | Details |
|---|---|
| Total Records | 7,043 |
| Total Columns | 21 |
| Target Variable | Churn |
| Numerical Features | 4 |
| Categorical Features | 15 |
| Identifier | customerID |

## Download Instructions

The dataset is loaded directly from its public GitHub URL using Pandas:

```python
import pandas as pd

url = "https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv"

df = pd.read_csv(url)
```

No manual download is required when running the notebook with an active internet connection.

## Repository Structure

The dataset is downloaded at runtime and is not required to be committed to this repository.

This keeps the repository lightweight and avoids unnecessarily storing external dataset files.