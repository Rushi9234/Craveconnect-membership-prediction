# 🍔 CraveConnect — Customer Membership Upgrade Prediction

> **Submitted to Insightfy 6.0: Analytics Case Competition — IIM Lucknow**
> **Round 2 (Case Study Round) · Team Maharudra · 🥈 Rank 2 Nationally · Advanced to Final Presentation**

An end-to-end machine learning pipeline that predicts which food delivery app users
are most likely to upgrade their membership tier — built to enable precision-targeted
marketing campaigns and drive measurable revenue uplift.

---

## 🏆 Competition Context

| Field | Detail |
|---|---|
| Competition | Insightfy 6.0: Analytics Case Competition |
| Organised by | Indian Institute of Management (IIM), Lucknow |
| Event | Inflection Point 6.0 |
| Platform | Unstop |
| Round | Round 2 — Case Study Round |
| Team | Maharudra — Rushikesh Kedar, Akash Bhuyan, Rahul Atkare |
| Result | 🥈 **Rank 2 Nationally** — Shortlisted & Advanced to Grand Finale |

This project was developed as a competitive case study submission. The problem statement
required us to analyse a multi-dimensional dataset of food app customers and build a
machine learning model to forecast membership upgrade behaviour, converting outputs into
actionable business interventions.

---

## 🧭 Problem Statement

Food delivery apps invest heavily in acquiring users, but converting free-tier users into
paid members remains a costly challenge. The task was to:

- Find the **"DNA" of a high-tier subscriber** through deep EDA
- Build a **machine learning forecasting model** for upgrade probability
- Convert model output into **actionable business interventions** for revenue and loyalty growth
- Present findings in a concise business-ready format (5 slides max)

---

## 📁 Repository Structure
```
Craveconnect-membership-prediction/
│
├── food_app_customer_data.csv                   # Raw dataset (1000+ customers, 18 features)
├── predictive_analytics_customer_tiers.ipynb    # Full end-to-end ML notebook
├── scored_customers.csv                         # Output: propensity scores + tier labels
└── README.md
```

---

## 📦 Dataset

| Property | Detail |
|---|---|
| Records | 1000+ food app customers |
| Features | 18 — demographics, spending behaviour, cuisine preferences, app engagement |
| Target | `Membership_Upgrade` (binary: 0 = No, 1 = Yes) |

**Key Features Used:**

| Feature | Description |
|---|---|
| `Annual_Income` | Customer's annual income |
| `Spending_Score` | App-assigned spending score |
| `Purchase_Frequency` | Orders per month |
| `App_Rating` | Customer's rating of the app |
| `Avg_Order_Value` | Average spend per order (₹) |
| `Discount_Usage_Freq` | Frequency of discount usage |

---

## 🔬 Methodology
```
Raw Data
   ↓
Exploratory Data Analysis — Finding the "DNA" of a high-tier subscriber
   ↓
Feature Engineering
   ↓
SMOTE — Class imbalance handling
   ↓
Model Training (XGBoost — AUC-ROC: 0.7969)
   ↓
SHAP — Model explainability
   ↓
Propensity Scoring → Tier Bucketing → Business Interventions
```

### Models Evaluated
- Logistic Regression (baseline)
- Random Forest
- **XGBoost** ✅ Final model — AUC-ROC: **0.7969**

### Class Imbalance
Applied **SMOTE** (Synthetic Minority Over-sampling Technique) before training.

### Explainability
Used **SHAP** to identify which features drive upgrade probability per customer.

---

## 📊 Output & Business Impact

Each customer receives:
- `upgrade_proba` — probability score (0.0 to 1.0)
- `Propensity_Bucket` — actionable marketing tier

| Bucket | Score Range | Marketing Action |
|---|---|---|
| ❄️ Cold | 0.00 – 0.25 | No immediate action |
| 🌤️ Warm | 0.25 – 0.50 | Awareness campaigns |
| 🔥 Hot | 0.50 – 0.75 | Targeted upgrade offers |
| 🚀 Very Hot | 0.75 – 1.00 | Priority conversion push |

> 💰 **Estimated Revenue Uplift: ₹33,000 annually** via bucket-based targeted strategy

---

## ⚙️ Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core language |
| Pandas | Data manipulation |
| Scikit-learn | ML pipeline, SMOTE |
| XGBoost | Final classification model |
| SHAP | Model explainability |
| Matplotlib / Seaborn | Visualisations |
| Jupyter Notebook | Development environment |

---

## 🚀 How to Run
```bash
git clone https://github.com/Rushi9234/Craveconnect-membership-prediction.git
cd Craveconnect-membership-prediction
pip install pandas scikit-learn xgboost shap matplotlib seaborn jupyter imbalanced-learn
jupyter notebook predictive_analytics_customer_tiers.ipynb
```

---

## 👥 Team — Maharudra

| Name | Role |
|---|---|
| Rushikesh Kedar | ML pipeline, SHAP analysis, propensity scoring, business framing |
| Akash Bhuyan | Feature engineering, EDA |
| Rahul Atkare | Data preprocessing, visualisations |

---

## 🏅 Achievement

> 🥈 **Rank 2 Nationally** — Insightfy 6.0 Analytics Case Competition, IIM Lucknow
> Advanced to the **Grand Finale (Round 3)** — Final Presentation to panel of judges
> Certificate of Participation issued via Unstop

---

## 👤 Author

**Rushikesh Baban Kedar**
B.Tech Computer Science Engineering | MIT Academy of Engineering, Pune (2023–2027)
GitHub: [Rushi9234](https://github.com/Rushi9234)
LinkedIn: [rushikesh-kedar](https://linkedin.com/in/rushikesh-kedar-87106b373)

---

## 📄 License

For academic and portfolio purposes only.
