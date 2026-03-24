# loom_ecomm Customer Analytics

A complete end-to-end customer analytics project on an e-commerce 
dataset, covering segmentation, behavioural analysis, churn 
prediction, and a rule-based business recommendation engine.

---

## Project Objective

Analyse customer behaviour to identify retention problems, segment 
customers meaningfully, and generate data-driven business 
recommendations — structured as a complete decision system.

---

## Dashboard Preview

### RFM Analysis
![RFM Dashboard](assets\dashboard_behavioural.png)

### Behavioural & Spending Consistency
![Behavioural Dashboard](assets/dashboard_behavioural.png)

### Final Recommendations
![Recommendations Dashboard](assets/dashboard_recommendations.png)

---

## Key Findings

- **50–55%** of customers are Hibernating/Lost or About to Sleep
- **94.5%** of customers are one-time buyers
- **89%** of customers purchase from only 1–2 product categories
- **95%** have a small basket size (1–3 items per order)
- Champions + Loyal customers combined = only **~3%** of the base
- The business does not face a traditional churn problem —
  it faces a **first-to-second purchase conversion failure**
- Converting even 10% of one-time buyers to repeat customers
  would be the single largest revenue growth lever available

---

## Project Structure
```
loom_ecomm_customer_analytics/
│
├── notebooks/
│   ├── the-look-ecomm-cleaned.ipynb        
│   └── the-look-ecomm-analysis.ipynb   
│
├── outputs/
│   ├── loom_ecomm_combined.csv       
│   └── loom_ecomm_suggestions.csv    
│
├── assets/
│   ├── dashboard_rfm.png
│   ├── dashboard_behavioural.png
│   └── dashboard_recommendations.png
│
├── Findings_and_Insights.docx
└── README.md
```

---

## Methodology

| Stage                |                  Description |
|-------               |-------------                 |
| Data Cleaning        | Null handling, dtype correction, obvious error checks |
| RFM Segmentation     | Rule-based scoring into 7 customer segments |
| Behavioural Feature Engineering | avg_order_break, basket size, category mix, order frequency labels |
| Spending Consistency | Coefficient of variation (std/avg) per customer |
| Churn Prediction     | Logistic Regression + Random Forest — ROC-AUC ~0.51 confirmed insufficient feature separation due to one-time buyer dominance |
| Recommendation Engine| 5-dimension rule system generating action_type, investment_level, action_detail per customer |

---
## Data
[The_look_ecomm](https://www.kaggle.com/datasets/daichiuchigashima/thelook-ecommerce)

## Notebooks

- [Data Cleaning](thelook-ecomm-cleaned.ipynb)
- [Analysis & Modelling](thelook-ecomm-analysis.ipynb)

---

## Dataset

Raw data sourced from Kaggle.  
Download and place in `data folder before running notebooks.

---

## Tech Stack

- Python (pandas, numpy, scikit-learn, matplotlib, seaborn)
- Power BI (interactive dashboard)
- Jupyter Notebooks (Kaggle)
- Git & GitHub

---

## Author

**Sri Charan**
B.Tech Data Science — Auroras Technological and Research Institute  
Hyderabad, Telangana | 2022–2026