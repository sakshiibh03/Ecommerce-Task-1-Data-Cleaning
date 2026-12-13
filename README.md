# Ecommerce-Task-1-Data-Cleaning
# E-Commerce Data Cleaning

## Project Overview

This repository contains the data inspection and cleaning work completed as part of the Week 1 Data Science Internship assignment.

The project focuses on preparing a raw e-commerce dataset for reliable analysis. The dataset was examined for missing values, duplicate records, inconsistent entries, invalid values and calculation mismatches. Cleaning decisions were made carefully to improve data quality while retaining records that required further review.

## Objectives

- Inspect the raw dataset and understand its structure.
- Identify missing values and duplicate records.
- Detect inconsistent categories, payment modes and delivery statuses.
- Validate quantities, unit prices, total amounts and order dates.
- Correct values where reliable information was available.
- Retain unresolved records with appropriate flags instead of deleting them without sufficient evidence.
- Save a cleaned dataset for further analysis.

## Dataset Overview

The original dataset contained **583 rows and 11 columns**.

The dataset included information about:

- Order ID
- Customer ID
- Product Name
- Category
- Quantity
- Unit Price
- Total Amount
- Order Date
- Payment Mode
- Delivery Status
- City or Region

After cleaning and removing exact duplicate records, the final dataset contained **579 rows and 23 columns**.

## Data Cleaning Process

The following operations were performed:

1. **Duplicate removal:** Removed 4 exact duplicate rows. Repeated Order IDs were investigated separately because an order could contain multiple transaction lines.

2. **Missing value handling:** Examined missing values in order IDs, customer IDs, product names, categories and dates. Values were recovered where reliable information was available. Unresolved values were retained and flagged.

3. **Category standardisation:** Corrected inconsistent category labels and recovered 4 missing categories using product mapping. One category remained unidentified.

4. **Payment and delivery status correction:** Standardised inconsistent labels and used `Unknown` where missing information could not be recovered.

5. **City information:** Recovered location values where repeated order information supported the correction. Unresolved values were marked as `Unknown`.

6. **Quantity and price validation:** Calculated missing quantities and unit prices where the available transaction values supported the calculation. Three zero unit prices were also recovered and checked against the product's recorded price pattern.

7. **Total amount validation:** Calculated missing total amounts where possible. Identified 12 amount mismatches. Six records were associated with invalid quantities, while six records with valid quantities were retained for review because the differences could have involved discounts, taxes or other adjustments.

8. **Date validation:** Converted dates into a consistent datetime format. Six dates were missing and three date values were invalid.

9. **Quality flags:** Added separate columns to identify missing values, invalid records, calculated values, recovered prices and amount mismatches.

## Final Data Quality Summary

| Measure | Result |
|---|---:|
| Original rows | 583 |
| Exact duplicates removed | 4 |
| Final rows | 579 |
| Final columns | 23 |
| Duplicate rows remaining | 0 |
| Missing Order IDs | 3 |
| Missing Customer IDs | 7 |
| Missing Product Names | 4 |
| Missing Categories | 1 |
| Missing or invalid Order Dates | 9 |

## Tools and Technologies

- **Python** – Main programming language
- **Pandas** – Data inspection, cleaning and manipulation
- **NumPy** – Numerical operations and conditional logic
- **Jupyter Notebook** – Interactive development and documentation

## Files Included

- `week1_analysis.ipynb` – Notebook containing the data inspection and cleaning process.
- `ecommerce_cleaned.csv` – Final cleaned dataset.

## Key Outcome

The cleaning process produced a structured dataset with 579 records and 23 columns, ready for further sales analysis and visualisation.

An important part of the process was preserving data that could not be corrected with certainty. Instead of making unsupported assumptions, unresolved issues were recorded through quality flags so they could be reviewed during later analysis.

## Note

The cleaned dataset is intended for analytical use. Some records still contain missing identifiers, invalid dates or unresolved amount mismatches. These limitations should be considered when using the dataset for further calculations.
