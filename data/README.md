# Data Directory

This repository does not include the original Kaggle dataset or generated processed data files.

## Required Raw Data

Download the dataset from Kaggle:

- Dataset: Credit Card Dataset for Clustering
- Kaggle slug: `arjunbhasin2013/ccdata`
- Expected raw file: `CC GENERAL.csv`

Place the downloaded CSV file here before running the analysis:

```text
data/raw/CC GENERAL.csv
```

## Expected Columns

The raw CSV is expected to contain the following columns:

```text
CUST_ID
BALANCE
BALANCE_FREQUENCY
PURCHASES
ONEOFF_PURCHASES
INSTALLMENTS_PURCHASES
CASH_ADVANCE
PURCHASES_FREQUENCY
ONEOFF_PURCHASES_FREQUENCY
PURCHASES_INSTALLMENTS_FREQUENCY
CASH_ADVANCE_FREQUENCY
CASH_ADVANCE_TRX
PURCHASES_TRX
CREDIT_LIMIT
PAYMENTS
MINIMUM_PAYMENTS
PRC_FULL_PAYMENT
TENURE
```

## Generated Data

The scripts create processed CSV files in `data/processed/`, including cleaned data, scaled data, PCA scores, and clustered customers. These files are reproducible outputs and are intentionally ignored by Git.

