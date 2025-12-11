<p align="center">
  <img src="https://img.shields.io/badge/Project-India%20VIX%20Forecasting-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Models-GARCH%20%7C%20EGARCH%20%7C%20LSTM-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Python-3.10+-yellow?style=for-the-badge&logo=python" />
  <img src="https://img.shields.io/badge/Notebook-Jupyter-orange?style=for-the-badge&logo=jupyter" />
</p>


---

# 📈 **India VIX Forecasting Using GARCH Variants & LSTMs**

This repository contains the complete implementation and report for a project focused on **forecasting India VIX**, India’s implied volatility index, using both **traditional econometric models** and **modern deep learning architectures**.

The goal of this project is to compare:

- Classical time-series models (ARIMA, GARCH family)
- Asymmetric volatility models (GJR-GARCH, EGARCH)
- Hybrid models with exogenous regressors (EGARCH-X)
- Neural networks (Univariate & Multivariate LSTM)

to determine which methodology best predicts short-term movements in India VIX.

---

# 📄 **Contents of This Repository**

### **1. `Time_Series_Project.ipynb`**
A fully executed Jupyter Notebook covering:

- Data loading & preprocessing  
- Exploratory time series analysis  
- ARIMA model selection  
- GARCH(1,1), GJR-GARCH, and EGARCH modeling  
- EGARCH-X with NIFTY, S&P 500, CBOE VIX  
- LSTM univariate and multivariate forecasting  
- Error metrics, visualization, and comparison  
- Out-of-sample performance evaluation  

---

### **2. `Volatility_Forecasting.pdf`**
A complete academic report including:

- Literature review  
- Statistical testing & diagnostic analysis  
- Detailed methodology  
- Model estimation & performance tables  
- Interpretation of results  
- Volatility spillover analysis  
- Limitations and future scope  

---

# 🧠 **Project Overview**

Volatility indices such as **India VIX** reflect market uncertainty and drive:

- Option pricing  
- Portfolio risk management  
- Trading strategies  
- Stress testing & capital allocation  

Financial volatility exhibits:

- **Clustering** (periods of high/low volatility persist)  
- **Asymmetry** (negative shocks increase volatility more)  
- **Heavy tails & non-normality**  
- **Global spillovers** (e.g., from CBOE VIX or S&P 500)  

This project models these properties through:

### ✔ GARCH  
### ✔ GJR-GARCH  
### ✔ EGARCH  
### ✔ EGARCH-X  
### ✔ LSTM Neural Networks  

---

# 📊 **Key Results**

### ⭐ **Statistical Models**
| Model | In-Sample MSE | OOS MSE | Notes |
|-------|----------------|---------|-------|
| GARCH(1,1) | 20.58 | 20.10 | Good baseline model |
| GJR-GARCH | 20.49 | 19.95 | Captures inverse leverage effect |
| **EGARCH** | **19.90** | **18.68** | Best among GARCH family |
| EGARCH-X | 23.67 | 19.50 | Higher R² but underestimates spikes |

**EGARCH(1,1)** performed the best among traditional models.

---

### ⭐ **Deep Learning Models**

#### **Univariate LSTM**
- RMSE: **0.98**  
- MAPE: **4.59%**  
- Closely tracks VIX dynamics

#### **Multivariate LSTM**
- RMSE: **1.89**  
- MAPE: **11.47%**  
- Uses NIFTY, VIX, S&P 500 — but tends to overfit noise

🔎 **Conclusion:**  
➡ **Univariate LSTM produces the best forecasting accuracy overall**, outperforming all GARCH variants.

---


