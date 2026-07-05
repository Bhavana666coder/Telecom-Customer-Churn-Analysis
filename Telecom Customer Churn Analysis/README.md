# Telecom Customer Churn Analysis & Business Proposal

A machine learning project analyzing customer churn for a telecom company. Includes exploratory data analysis, predictive modeling, and a data-driven business proposal.

## Overview

This project was completed as a final assignment for the GCI World 2026 program (Matsuo-Iwasawa Lab, University of Tokyo). The dataset comes from an anonymous telecom provider (Company A) and contains ~100,000 customer records across two tables.

The core business problem: **why do customers churn, can we predict it, and what should the company do about it?**

## Dataset

Two CSV files linked by `Customer_ID`:

- **Client.csv** — 100,000 rows × 50 columns. Customer demographics, household info, handset details, and lifetime billing history.
- **Record.csv** — 100,000 rows × 51 columns. Monthly usage stats: call minutes, revenue, dropped calls, roaming, overage, customer care interactions, and the target variable `churn`.

> Dataset is not included in this repo due to data protection constraints.

## Project Structure

```
.
├── notebook.ipynb          # Full analysis: EDA → feature engineering → modeling
├── slides.pdf              # Business proposal presentation (≤15 slides)
├── Client.csv              # (not included)
├── Record.csv              # (not included)
└── README.md
```

## Workflow

1. **EDA** — Merged both tables, explored churn rate, visualized key drivers (dropped calls, customer care calls, revenue trends, months of service)
2. **Feature Engineering** — Handled missing values, encoded categoricals, created derived features
3. **Modeling** — Built classification model(s) to predict churn; reported model name, evaluation metric, and score explicitly
4. **Business Proposal** — Translated model findings into a concrete retention strategy with quantified impact

## How to Run

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn

# Add your CSV files to the root directory, then open the notebook
jupyter notebook notebook.ipynb
```

## Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

## Key Findings

*(Fill this in after completing your analysis)*

- Churn rate: ~X%
- Top predictors: ...
- Model: ... | Metric: ... | Score: ...
- Estimated revenue impact of proposed retention strategy: ...

## License

For academic purposes only. Dataset belongs to the original data provider.
