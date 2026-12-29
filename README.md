# Telecom Customer Churn Analysis

Which customers of a phone and internet company are likely to leave, and what do they have in common? This project analyses 7,043 customer records and trains a random forest model to predict churn.

**Data:** IBM's public Telco Customer Churn sample dataset (7,043 customers, 21 columns). It is a sample dataset, not data from a real client.

---

## Summary

- **26.5%** of customers in the dataset left.
- Customers who left were newer, paid more each month, and were more often on fiber optic internet.
- The model reached **78.7% accuracy** on 2,113 customers it had not seen, and identified **48%** of those who left.

---

## Findings

| Factor | Customers who left | Customers who stayed |
|---|---|---|
| Average time as a customer | 18.0 months | 37.6 months |
| Average monthly charge | $74.44 | $61.27 |

| Group | Share who left |
|---|---|
| Fiber optic internet | 42% |
| DSL internet | 19% |
| No internet service | 7% |
| Internet customers without tech support | 42% |
| Internet customers with tech support | 15% |
| Internet customers without online security | 42% |
| Internet customers with online security | 15% |

![Churn patterns](results/visualizations/01_churn_patterns.png)

These are patterns, not proof of cause. For example, customers who buy tech support may already be more committed.

---

## Model

Random forest with 100 trees, 70/30 split that keeps the churn rate equal in both sets.

| Measure | Result | Meaning |
|---|---|---|
| Accuracy | 78.7% | Share of all predictions that were correct |
| Precision | 62.8% | Of the customers flagged as leaving, how many did |
| Recall | 48.1% | Of the customers who left, how many were flagged |

Predicting that nobody leaves would already be 73.4% accurate, so recall is the more useful measure here. The model misses about half of the customers who leave. Next steps would be to lower the decision threshold, weight the classes and compare with logistic regression.

![Feature importance](results/visualizations/02_feature_importance.png)
![Confusion matrix](results/visualizations/03_confusion_matrix.png)

---

## What a company could test

1. Find out why fiber optic customers leave more often: price, reliability or service.
2. Give new customers more support in their first 18 months.
3. Offer tech support or online security to new customers as a trial, and measure whether fewer leave.

---

## Run it

```bash
pip install -r requirements.txt
python download_data.py
cd notebooks && jupyter notebook
```

Notebooks: `01_data_exploration`, `02_data_cleaning`, `03_churn_modeling`

**Tools:** Python, Pandas, scikit-learn, Matplotlib, Seaborn
