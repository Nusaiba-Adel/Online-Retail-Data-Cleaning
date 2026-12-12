# Online Retail Data Cleaning

## Project Overview
A Business Intelligence academic project focused on data preprocessing, cleaning, and quality validation using two different tools.

## Tools Used
- Microsoft Power BI
- Power Query
- Python Pandas
- Jupyter Notebook
- Visual Studio Code

## Dataset
Online Retail Dataset.

Selected countries:
- Japan
- Israel
- RSA

## Data Cleaning Steps
1. Data inspection and profiling.
2. Correcting data types.
3. Removing duplicate records.
4. Removing extra spaces.
5. Normalizing internal spaces.
6. Standardizing product descriptions.
7. Handling missing customer IDs.
8. Classifying transaction types.
9. Identifying outliers using IQR.
10. Flagging zero-price transactions.
11. Performing final quality validation.

## Cleaning Results

| Indicator | Result |
|---|---:|
| Original rows | 713 |
| Cleaned rows | 710 |
| Removed duplicates | 3 |
| Remaining duplicates | 0 |
| Missing customer IDs handled | 47 |
| Inconsistent stock codes corrected | 4 |
| Quantity outliers flagged | 28 |
| Price outliers flagged | 45 |
| Zero-price records flagged | 1 |
| Final columns | 12 |

## Cleaning Decisions
Missing customer IDs were replaced with "Unknown".

Outliers, returns, and manual transactions were retained and classified to preserve relevant business information.

## Project Files
- Power BI project (.pbix)
- Data_Cleaning.ipynb

The notebook requires the original Online Retail.xlsx dataset to run.

## Final Conclusion
Data cleaning was successfully implemented using Power Query and Pandas. Both implementations produced matching key cleaning results, with 710 rows and 12 columns.

All implemented final quality validation tests passed.

The dataset is prepared for future business analysis.
