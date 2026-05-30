# Part 1: Data Audit, EDA & Business Understanding

## Overview
This repository contains the full EDA and data audit for the D2C churn 
intelligence capstone project.

## Files
- `eda_audit.ipynb` — Full analysis notebook
- `data_quality_report.md` — Data quality issues and recommendations
- `business_memo.md` — Business-facing findings memo
- `charts/` — All saved charts
- `requirements.txt` — Python dependencies

## Setup
1. Install dependencies:
pip install -r requirements.txt

2. Place all dataset CSV files in a folder called `data/` 
one level above this folder:
churn_project/
├── data/
│   ├── customers.csv
│   ├── orders.csv
│   ├── support_tickets.csv
│   ├── web_events_snapshot.csv
│   ├── churn_labels.csv
│   ├── intervention_history.csv
│   └── rfm_modeling_snapshot.csv
└── part1_eda/
    └── eda_audit.ipynb

3. Open and run `eda_audit.ipynb` top to bottom

## Dataset
Source: Provided by course — D2C personal care brand customer data
Snapshot date: 2025-09-30
