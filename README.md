# 🔍Inmate Processing Time Prediction

> A machine learning regression project that predicts how many days an inmate will be held in jail before release — using only information available at the time of booking.

---

## Project Overview

Jail administrators face daily challenges around resource allocation, staffing, and capacity planning. A reliable model that can estimate an inmate's length of stay at booking time enables proactive decision-making.

This project builds and compares four regression models on a dataset of 200 booking records from four Kentucky counties (2024). The goal is to predict `release_days` — the number of days between booking and release.

---

## Repository Structure

```
inmate-processing-prediction/
│
├── inmate_processing_prediction.ipynb   # Full ML pipeline notebook
├── inmate_dashboard.xlsx                # Raw dataset (200 records)
└── README.md                            # This file
```

---

## Dataset

| Field | Description |
|---|---|
| `booking_time` | Date the inmate was booked |
| `court_delay_days` | Days of court scheduling delay (0–9) |
| `charge_type` | Misdemeanor or Felony |
| `county` | Boone, Fayette, Jefferson, or Kenton |
| `holds` | Whether the inmate has an active detainer hold (0/1) |
| `release_days` | **Target** — days until release (1–18) |

**200 records** | **4 counties** | **2024 booking dates** | **No missing values**

---

## Methodology

### 1. Exploratory Data Analysis (EDA)
- Distribution analysis of release days (target variable)
- County-level comparison of average processing times
- Boxplots by charge type and hold status
- Scatter plot of court delay vs. release days with trend line
- Monthly booking volume trend
- Correlation heatmap

### 2. Feature Engineering
- Label encoding of `charge_type` and `county`
- Standard scaling applied to linear models
- Final feature set: `court_delay_days`, `holds`, `charge_type_enc`, `county_enc`

### 3. Models Trained

| Model | Type |
|---|---|
| Linear Regression | Baseline linear model |
| Ridge Regression | Regularized linear model (α=1.0) |
| Random Forest | Ensemble of 200 decision trees |
| XGBoost | Gradient boosting (200 estimators, lr=0.05) |

### 4. Evaluation
- 80/20 train-test split
- Metrics: MAE, RMSE, R²
- 5-fold cross-validation on the training set
- Residual analysis and actual vs. predicted plots

---

## 📈 Key Findings

- **Court delay days** and **hold status** are the strongest predictors of release duration across both tree-based models.
- **Boone County** has the longest average release time among the four counties (~10.5 days).
- Inmates with active **holds** stay an average of ~1–2 days longer than those without.
- **Felony** bookings result in longer stays than misdemeanors on average.
- Tree-based models (Random Forest, XGBoost) outperform linear models given the non-linear relationships in the data.

---

##Tech Stack

- **Python 3.10+**
- **pandas** — data manipulation
- **numpy** — numerical operations
- **matplotlib / seaborn** — visualization
- **scikit-learn** — ML models, preprocessing, evaluation
- **XGBoost** — gradient boosting
- **openpyxl** — Excel file reading
- **Jupyter Notebook** — interactive development environment

---

## 📋 Limitations & Future Work

- **Small dataset (200 records)** — model performance would improve significantly with more data.
- **Missing features** — bail amount, prior record, attorney status, and case type could add predictive power.
- **Classification variant** — binning release days into Short / Medium / Long stay categories for a classification approach.
- **Time-series extension** — forecasting county-level jail population over time.
- **Deployment** — wrapping the best model in a simple Streamlit app for real-time predictions.

