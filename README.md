# Wireless Signal Strength Prediction
### ML vs Traditional FSPL Model for RSSI Prediction

---

## Overview

This project predicts wireless signal strength (RSSI in dBm) using Machine Learning, and benchmarks ML models against the classical **Free Space Path Loss (FSPL)** formula. A synthetic dataset of 500 samples is generated using FSPL physics with added real-world noise (environment type, random variation), then used to train and compare multiple regression models.

---

## Problem Statement

Traditional signal propagation models like FSPL assume ideal free-space conditions:

```
FSPL (dB) = 20·log(d) + 20·log(f) + 32.44
```

In practice, signals are affected by environment (urban clutter, indoor walls), multi-path fading, and interference — factors FSPL ignores. ML models can learn these patterns from data and generalize better.

---

## Dataset

Synthetically generated (500 samples):

| Feature | Description |
|---------|-------------|
| `Distance_m` | Transmitter-receiver distance (10–1000 m) |
| `Frequency_MHz` | Signal frequency (900–2600 MHz) |
| `Environment` | 0 = Free Space, 1 = Urban, 2 = Indoor |
| `FSPL_dB` | Theoretical path loss (formula-derived) |
| `RSSI_dBm` | Target — signal strength with noise applied |

---

## Models Compared

| Model | Type |
|-------|------|
| FSPL Formula | Physics-based baseline |
| Linear Regression | ML baseline |
| Random Forest | Ensemble (non-linear) |
| XGBoost | Gradient boosting |
| KNN (k=5) | Instance-based |
| SVR (RBF kernel) | Support Vector Regression |

---

## Results Summary

Random Forest and XGBoost significantly outperform the FSPL formula, especially across varying environments.

| Method | R² Score (approx.) |
|--------|-------------------|
| FSPL (Formula) | ~0.96 |
| Linear Regression | ~0.97 |
| Random Forest | ~0.99 |
| XGBoost | ~0.99 |

---

## Project Structure

```
wireless-signal-strength-prediction/
│
├── main.ipynb          # Full project notebook (EDA → Training → Evaluation)
├── requirements.txt    # Python dependencies
└── README.md
```

---

## Setup & Usage

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/wireless-signal-strength-prediction.git
cd wireless-signal-strength-prediction
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the notebook
```bash
jupyter notebook main.ipynb
```

---

## Notebook Walkthrough

| Step | Description |
|------|-------------|
| 1 | Import libraries |
| 2 | Generate synthetic dataset (FSPL + noise) |
| 3 | EDA — Distance vs RSSI, RSSI distribution |
| 4 | Train/test split (80/20) |
| 5 | Train Linear Regression + Random Forest |
| 6 | Evaluate with MSE and R² |
| 7 | Actual vs Predicted scatter plots |
| 8 | FSPL formula vs ML comparison |
| 9 | Live signal strength predictor function |
| 10–13 | Phase 2 — XGBoost, KNN, SVR, full comparison, feature importance |

---

## Dependencies

- Python 3.8+
- `numpy`
- `pandas`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `xgboost`
- `jupyter`

---

## Key Takeaway

ML-based propagation modeling handles real-world noise and environment variation that classical formulas cannot, making it more reliable for practical wireless network analysis.
