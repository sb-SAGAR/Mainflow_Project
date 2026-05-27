# RetailPulse: E-Commerce Customer Analytics & Segmentation

RetailPulse is an exploratory data analysis and customer segmentation system for a UK-based online retailer. The first phase of this project (Task 1) focuses on auditing, cleaning, and preprocessing raw transactional registry logs.

## 1. Project Overview
Raw e-commerce transaction databases contain missing records, cancellations, adjustments, and double-logs. This project parses and filters this data to create a high-integrity, clean dataset ready for downstream customer analytics (such as Recency-Frequency-Monetary (RFM) segmentation).

---

## 2. Directory Structure

```
"DA Project/"
│
├── Data Analysis with Python Task - 1.pdf   # Internship Task Specification
├── README.md                                # Project Overview and Instructions
├── task1_data_cleaning.ipynb                # Fully Executed Jupyter Notebook
├── OnlineRetail_clean.csv                   # Cleaned and Preprocessed Dataset (CSV)
├── data_quality_report.md                   # Detailed Data Profiling and Audit Report
│
├── images/                                  # Generated Visualization Assets
│   ├── anomalies_breakdown.png              # Pie chart of filtered records
│   ├── hourly_transactions.png              # Bar chart of hourly order volume
│   ├── missing_values.png                   # Bar chart of raw missing values
│   └── monthly_sales.png                    # Line chart of monthly gross revenue
│
└── Online Retail.xlsx                       # Raw Excel Dataset (UCI Repository, git-ignored)
```

---

## 3. Data Cleaning Pipeline & Criteria

The following preprocessing sequence is implemented to clean the raw transactional entries:
1. **Drop Missing Customer IDs**: Rows missing `CustomerID` are removed since customer-level metrics are required for downstream RFM segmentation (removed 135,080 rows).
2. **Filter Cancellations**: Cancelled transactions (invoices prefixed with `'C'`) are filtered out (removed 8,905 rows).
3. **Filter Zero/Negative Entries**: Transactions where `Quantity <= 0` or `UnitPrice <= 0` are excluded (removed 1,336 rows).
4. **Remove Duplicates**: Exact duplicate rows are removed to avoid sales volume inflation (removed 5,268 rows).

### Engineered Features:
* `TotalPrice`: Gross line-item revenue (`Quantity * UnitPrice`).
* `Year`, `Month`, `Day`, `Hour`, `DayOfWeek`: Extracted temporal columns from `InvoiceDate` to facilitate seasonal, monthly, weekly, and hourly trend analysis.

---

## 4. Setup and Execution

To run the data cleaning workflow locally and regenerate the notebook and quality reports, follow these instructions:

### Prerequisites
Make sure Python 3 is installed.

### Dependencies
Install the required libraries:
```bash
pip install pandas openpyxl numpy matplotlib seaborn notebook nbformat
```

### Dataset Download
The dataset is downloaded from the official [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/machine-learning-databases/00352/Online%20Retail.xlsx).

### Running the Workflow
To execute the cleaning pipeline programmatically:
```bash
# Executing the cleaning script (generates cleaned CSV, images, and report.md)
python process_data.py
```

To run and view the interactive notebook:
```bash
jupyter notebook task1_data_cleaning.ipynb
```

---

## 5. Verification Results
The pipeline output is verified programmatically and satisfies the following criteria:
* **No missing values** in key columns (`CustomerID`, `Description`, etc.).
* **No cancelled invoices** are present.
* **All values** for `Quantity` and `UnitPrice` are strictly positive.
* **No duplicate records** remain in the dataset.
* **Calculated fields** are verified to be correct.
* **All code cells** in the deliverable notebook contain inline visualization and tabular outputs.

---
*Developed as part of the E-Commerce Analytics Internship Project.*
