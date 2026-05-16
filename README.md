# Motor Component Reliability Analysis

**Quantitative Regression and Survival Analysis** applied to motor component failure data.

This project demonstrates reliability modelling methods relevant to rotating machinery —
including wind turbines — using Python. It was developed as a practical example of working
with time-to-failure data, censored observations, and operational covariates.

---

## Methods Covered

| Method | Library | Purpose |
|---|---|---|
| Kaplan-Meier estimation | `lifelines` | Non-parametric survival curve S(t) |
| Log-rank test | `lifelines` | Compare survival between covariate groups |
| Cox Proportional Hazards | `lifelines` | Multivariate hazard ratios |
| Weibull AFT model | `lifelines` | Parametric lifetime prediction |
| Log-normal regression (OLS) | `scikit-learn` | Predict log(failure time) from covariates |
| 5-fold cross-validation | `scikit-learn` | Estimate out-of-sample performance |

---

## Dataset

Synthetic motor failure data (n = 300, 1000-day study period). Failure times follow a
**Weibull(shape=2)** distribution — the wear-out regime where failure rate increases over
time, consistent with mechanical fatigue. The scale parameter is a log-linear function of:

- `temp_c` — operating temperature (°C)
- `load_pct` — mechanical load as % of rated capacity
- `maint_per_year` — planned maintenance frequency

Motors still operating at the study end are **right-censored** (event = 0).
Synthetic data is used to allow verification that models correctly recover the known
ground-truth relationships.

---

## Project Structure

```
motor-reliability-analysis/
├── notebooks/
│   └── motor_reliability_analysis.ipynb   # Main analysis notebook
├── outputs/                               # Generated figures (auto-created on run)
└── requirements.txt
```

---

## Quickstart

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/motor-reliability-analysis.git
cd motor-reliability-analysis

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter lab notebooks/motor_reliability_analysis.ipynb
```

---

## Key Results

**Survival Analysis**
- Overall median survival ≈ 800 days
- High-temperature and high-load groups fail significantly earlier (log-rank p < 0.001)
- Cox PH: each +1°C increases hazard by ~2.5%; each +1% load increases hazard by ~1.8%
- Weibull AFT confirms wear-out regime (ρ > 1) and matches KM closely

**Regression (on observed failures)**
- Linear regression on log(failure time): 5-fold CV R² ≈ 0.65–0.70
- All three covariates statistically significant
- Residuals are approximately normally distributed (Q-Q plot)

---

## Background

During an underwater robotics project, I worked with motor control and PID tuning —
collecting operational sensor data (temperature, load, response curves) and analyzing
how different parameter settings affected system stability and performance.

The covariate structure here directly reflects that experience: operating temperature,
mechanical load, and maintenance schedule are the same physical parameters that drive
component wear-out in rotating machinery, from ROV thrusters to wind turbine drive trains.

The key insight from that work — that effective data analysis requires understanding the
*physical system* behind the data, not just fitting models — carries forward into this
reliability analysis context.

---

## Requirements

See `requirements.txt`. Main dependencies:

```
lifelines>=0.27
scikit-learn>=1.3
pandas>=2.0
numpy>=1.24
matplotlib>=3.7
seaborn>=0.12
scipy>=1.10
jupyter>=1.0
```
