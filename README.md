# Bank Customer Churn Prediction

A machine learning project to predict bank customer churn using KNIME Analytics Platform. The goal is to identify customers most likely to leave so that proactive retention strategies can be applied.

---

## Problem Statement

Customer churn — when customers close accounts or switch to a competitor — is a major driver of revenue loss in banking. Acquiring new customers costs significantly more than retaining existing ones. This project builds a classification model to flag at-risk customers before they leave.

---

## Dataset

- **Source:** [Bank Customer Churn Dataset (Kaggle)](https://www.kaggle.com/datasets/gauravtopre/bank-customer-churn-dataset)
- **Size:** 10,000 records | 12 features

| Category | Features |
|---|---|
| Demographics | `country`, `gender`, `age` |
| Financial | `credit_score`, `balance`, `estimated_salary` |
| Behavioral | `tenure`, `products_number`, `credit_card`, `active_member` |
| Target | `churn` (1 = Exited, 0 = Stayed) |

---

## Workflow

Built entirely in **KNIME Analytics Platform** (no-code/low-code ML pipeline).

![KNIME Workflow](knime_workflow.png)

### Steps
1. **Data Loading** — CSV Reader node
2. **EDA** — Statistics, distribution plots, correlation analysis
3. **Preprocessing**
   - Dropped non-predictive column (`customer_id`)
   - Normalized numerical features (Min-Max scaling)
   - One-hot encoded categorical features (`country`, `gender`)
   - Applied **SMOTE** to handle class imbalance (~80/20 split)
4. **Train/Test Split** — 80% training, 20% testing
5. **Model Training** — Four classifiers trained and compared
6. **Evaluation** — Accuracy, confusion matrix, ROC curve

---

## Key EDA Insights

![EDA](eda.png)

- **Churn Rate:** 20.4% — roughly 1 in 5 customers exits
- **Age:** Churners average ~45 yrs vs. ~38 yrs overall — older customers churn more
- **Geography:** Germany has ~40% churn rate, nearly double France and Spain
- **Activity:** Inactive members churn at a significantly higher rate
- **Products:** Customers with 3–4 products churn far more than those with 1–2
- **Balance:** Many churners hold zero-balance accounts

---

## Models & Results

| Model | Accuracy |
|---|---|
| **Random Forest** | **84.5%** ✅ |
| Decision Tree | 82.1% |
| K-Nearest Neighbors | 75.4% |
| Logistic Regression | 70.5% |

**Random Forest** was the best-performing model, benefiting from ensemble learning and robustness to noisy features.

---

## Key Takeaways

**High-risk customer profile:**
- Age 45+
- Located in Germany
- Inactive account holder
- Owns only one product
- Zero account balance

**Retention strategies based on findings:**
- Target older and German customers with loyalty programs
- Incentivize digital banking engagement for inactive members
- Cross-sell product bundles to single-product customers
- Re-engage zero-balance accounts with personalized offers

---

## Tech Stack

- [KNIME Analytics Platform](https://www.knime.com/) — ML pipeline and workflow
- SMOTE (via KNIME Extension) — class imbalance handling
- Random Forest, Decision Tree, KNN, Logistic Regression classifiers

---

## Files

```
├── data/
│   └── Bank Customer Churn Prediction.csv   # Raw dataset
├── bank_churn.knwf                           # KNIME workflow file
├── knime_workflow.png                        # Workflow screenshot
└── eda.png                                   # EDA visualization
```

> To open the workflow: Import `bank_churn.knwf` into KNIME Analytics Platform via **File → Import KNIME Workflow**.
