# D2C Customer Churn Capstone – Part 1: Data Audit, EDA & Business Understanding

## Project Objective

The objective of this repository is to audit the raw customer datasets, evaluate data quality, perform exploratory data analysis (EDA), and identify customer churn-risk patterns before predictive modeling.

This analysis serves as the foundation for later stages of the churn intelligence project, including customer segmentation, churn prediction, and retention strategy development.

---

## Business Problem

A D2C personal-care company wants to reduce customer churn and improve retention effectiveness.

Before building predictive models or launching retention campaigns, it is necessary to:

- Understand customer behavior
- Assess data quality
- Identify churn-risk signals
- Validate available data sources
- Generate evidence-based business hypotheses

---

## Repository Structure

```text
.
├── data/
│   ├── customers.csv
│   ├── orders.csv
│   ├── support_tickets.csv
│   ├── web_events_snapshot.csv
│   ├── churn_labels.csv
│   ├── intervention_history.csv
│   └── rfm_modeling_snapshot.csv
│
├── charts/
│
├── eda_audit.ipynb
├── data_quality_report.md
├── business_memo.md
├── requirements.txt
└── README.md
```

---

## Datasets Used

The analysis uses the following datasets:

| Dataset | Description |
|----------|----------|
| customers.csv | Customer profile and acquisition information |
| orders.csv | Historical transaction data |
| support_tickets.csv | Customer support interactions |
| web_events_snapshot.csv | Website and app engagement metrics |
| churn_labels.csv | Customer churn labels and splits |
| intervention_history.csv | Campaign and retention history |
| rfm_modeling_snapshot.csv | Pre-engineered modeling dataset (reference only) |

---

## Data Quality Audit

The following quality checks were performed:

- Missing value analysis
- Duplicate-like record detection
- Outlier detection
- Join-key validation
- Date consistency checks
- Data leakage assessment

### Key Findings

- 1,386 missing values in `loyalty_tier`
- 401 missing values in `skin_type`
- 80 missing values in `rating`
- 12 duplicate-like order records (`_DUP`)
- Maximum order value: ₹24,789.38
- 1,872 post-snapshot orders identified and excluded from feature analysis
- No join integrity issues detected

---

## Exploratory Data Analysis

EDA was performed across:

- Customer demographics
- Acquisition channels
- Loyalty programs
- Purchase frequency
- Spending behavior
- Return behavior
- Customer ratings
- Delivery performance
- Support-ticket activity
- Website engagement
- Campaign history

More than 10 business-focused charts and supporting tables were created.

---

## Key Churn-Risk Findings

### 1. Low Purchase Frequency Increases Churn

- 1–3 orders → 52.18% churn
- 5–16 orders → 34.15% churn

### 2. Low-Spending Customers Churn More Frequently

- Lowest spending segment → 52–55% churn
- Highest spending segment → 35.17% churn

### 3. High Return Rates Strongly Predict Churn

- High return-rate customers → 75.00% churn

### 4. Very Slow Deliveries Increase Churn Risk

- Very slow delivery customers → 70.00% churn

### 5. Website Inactivity Is the Strongest Churn Signal

- 0–2 sessions → 64.45% churn
- 27–60 days since last visit → 85.30% churn

---

## Files Included

### eda_audit.ipynb

Contains:

- Data loading
- Schema inspection
- Data-quality checks
- EDA charts and tables
- Churn-risk analysis
- Business observations

### data_quality_report.md

Summarizes:

- Missing values
- Duplicate records
- Outliers
- Join issues
- Leakage risks
- Recommended treatments

### business_memo.md

Business-facing summary of:

- Key churn drivers
- Risk factors
- Recommended investigation areas
- Retention priorities

---

## How to Run

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Open Notebook

```bash
jupyter notebook eda_audit.ipynb
```

or open the notebook directly in VS Code.

### 3. Run All Cells

Execute the notebook from top to bottom to reproduce the analysis.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Author

Prakash Mishra

Data Science Specialization Project – Customer Churn Intelligence Capstone