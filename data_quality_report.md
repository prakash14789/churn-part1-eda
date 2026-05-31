# Data Quality Report

## Overview

A comprehensive data-quality audit was performed on all raw datasets prior to exploratory analysis. The audit focused on missing values, duplicate-like records, outliers, join integrity, date consistency, and potential data leakage risks that could affect downstream analysis and predictive modeling.

---

## Missing Values

### customers.csv

| Column       | Missing Values | Missing % |
| ------------ | -------------- | --------- |
| loyalty_tier | 1,386          | 57.75%    |
| skin_type    | 401            | 16.71%    |

#### Observation

The `loyalty_tier` column contains a substantial number of missing values, affecting more than half of all customers. This likely represents customers who never enrolled in the loyalty program rather than a true data-quality failure.

The `skin_type` column contains moderate missingness and appears to reflect customers who chose not to provide this information.

#### Recommendation

* Preserve missing `loyalty_tier` values as a meaningful business signal.
* Create a separate "Not Provided" category for `skin_type` if required during modeling.

---

### orders.csv

| Column | Missing Values | Missing % |
| ------ | -------------- | --------- |
| rating | 80             | 0.80%     |

#### Observation

Only a small proportion of orders lack customer ratings.

#### Recommendation

* Calculate average ratings using available observations only.
* Missing ratings do not represent a significant data-quality concern.

---

## Duplicate-Like Records

The orders dataset contains intentionally duplicate-like records identified by order IDs ending with the `_DUP` suffix.

#### Findings

| Metric                | Value |
| --------------------- | ----- |
| Duplicate-like Orders | 12    |

#### Observation

The number of duplicate-like records is small relative to the total order volume of 10,009 records.

#### Recommendation

* Investigate whether these records represent true duplicates or business-specific scenarios before feature engineering.
* Document any removal or retention decision.

---

## Outlier Analysis

Order values were analyzed using the Interquartile Range (IQR) method.

#### Findings

| Metric                  | Value      |
| ----------------------- | ---------- |
| Q1                      | ₹431.83    |
| Q3                      | ₹922.91    |
| IQR                     | ₹491.08    |
| Upper Outlier Threshold | ₹1,659.53  |
| Maximum Order Value     | ₹24,789.38 |

#### Observation

The largest order value is approximately 15 times greater than the calculated outlier threshold, indicating the presence of extreme spending behavior.

These observations may distort averages and monetary-based customer metrics.

#### Recommendation

* Consider log transformation or winsorization when building predictive models.
* Retain the records during EDA because they may represent genuine high-value customers.

---

## Join Integrity Validation

All datasets were validated using `customer_id` as the primary key.

#### Findings

| Dataset              | Missing Customer IDs |
| -------------------- | -------------------- |
| orders               | 0                    |
| support_tickets      | 0                    |
| web_events_snapshot  | 0                    |
| churn_labels         | 0                    |
| intervention_history | 0                    |

#### Observation

No join mismatches were identified.

#### Recommendation

* Customer-level integration can be performed safely using left joins from the customer table.

---

## Date Consistency and Leakage Checks

Snapshot Date:

**2025-09-30**

A critical audit was performed to identify records that occur after the snapshot date.

#### Findings

| Metric               | Value  |
| -------------------- | ------ |
| Total Orders         | 10,009 |
| Pre-Snapshot Orders  | 8,137  |
| Post-Snapshot Orders | 1,872  |

#### Observation

Approximately 18.7% of all order records occur after the snapshot date.

These records were used to construct churn labels and therefore contain future information that would not have been available at prediction time.

#### Recommendation

* Restrict all feature engineering to the 8,137 pre-snapshot orders.
* Exclude all post-snapshot transactions from modeling inputs to prevent target leakage.

---

## Overall Assessment

The datasets are generally clean, well-structured, and suitable for analysis.

The most important data-quality considerations identified during the audit are:

1. High missingness in loyalty-tier information (57.75%).
2. Twelve duplicate-like order records requiring review.
3. Extreme order-value outliers (maximum value ₹24,789.38).
4. A substantial volume of post-snapshot orders (1,872 records) that must be excluded from feature creation.

No join-integrity issues were detected, and all datasets can be reliably linked through `customer_id`.

Overall, the data is suitable for exploratory analysis and predictive modeling once the identified risks are appropriately handled.
