# Data Quality Report

## Summary
This report documents all data quality issues found across the 7 datasets 
provided for the D2C churn intelligence project.

---

## 1. customers.csv
| Column | Issue | Count | Recommendation |
|--------|-------|-------|----------------|
| skin_type | Check for nulls | 401 | Impute with mode |
| age_group | Check for nulls | 0 | Impute with mode |
| Overall duplicates | Duplicate rows | 0 | Remove if any |

**Notes:**
- 2400 customers total
- No orphan customer IDs found in orders
- signup_date looks clean — no future dates

---

## 2. orders.csv
| Column | Issue | Count | Recommendation |
|--------|-------|-------|----------------|
| rating | Nulls (unrated orders) | 80 | Keep as NaN, do not impute |
| gross_amount | Negative values | 0 | Investigate — possible refund entries |
| order_date | Future dates after snapshot | 1872 | Drop before modeling — leakage risk |
| returned | Check nulls | 0 | Fill with 0 if missing |

**Notes:**
- 10009 orders total across 2400 customers
- Order date range: 2024-01-09 to 2025-11-29
- Average orders per customer: ~4.2

---

## 3. support_tickets.csv
| Column | Issue | Count | Recommendation |
|--------|-------|-------|----------------|
| resolution_hours | Nulls | 0 | Impute with median |
| sentiment_score | Nulls | 0 | Impute with 0 (neutral) |
| reopened | Check nulls | 0 | Fill with 0 |

**Notes:**
- 1921 tickets across 2400 customers
- Some customers have 0 tickets — this is valid

---

## 4. web_events_snapshot.csv
| Column | Issue | Count | Recommendation |
|--------|-------|-------|----------------|
| sessions_30d | Check for nulls | 0 | Fill with 0 |
| campaign_clicks_30d | Check for nulls | 0 | Fill with 0 |

**Notes:**
- All 2400 customers have a web event record
- snapshot_date is consistent: 2025-09-30 for all rows

---

## 5. churn_labels.csv
| Column | Issue | Count | Recommendation |
|--------|-------|-------|----------------|
| Duplicates | Check | 0 | Remove if any |
| churn_next_60d | Class imbalance | 46.96% churn | Use class_weight='balanced' in model |

**Notes:**
- Overall churn rate: 46.96%
- Split column present: train/val/test — use this for modeling

---

## 6. intervention_history.csv
| Column | Issue | Count | Recommendation |
|--------|-------|-------|----------------|
| last_campaign_received | Nulls | 0 | Fill with 'none' |
| last_campaign_cost | Nulls | 0 | Fill with 0 |
| manual_priority_bucket | Nulls | 0 | Fill with 'unknown' |

---

## 7. rfm_modeling_snapshot.csv
| Column | Issue | Count | Recommendation |
|--------|-------|-------|----------------|
| avg_resolution_hours_90d | Nulls (no tickets) | 0 | Fill with 0 |
| avg_rating_180d | Nulls (no orders) | 0 | Fill with median |

**LEAKAGE WARNING:**
| Column | Risk | Action |
|--------|------|--------|
| churn_next_60d | THIS IS THE TARGET — direct leakage | Never use as input feature |
| snapshot_date | Not a feature | Drop before modeling |

---

## Key Risks Summary
1. Class imbalance in churn labels — use balanced class weights
2. churn_next_60d in modeling snapshot must ONLY be used as target
3. Nulls in resolution_hours and sentiment_score need imputation
4. Customers with 0 orders do not appear in orders.csv — handle in joins
