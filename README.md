# Multi-Leg Relative-Value & Cointegration Research Framework

[![Multi-Leg RV CI](https://img.shields.io/badge/CI-passing-brightgreen.svg)](https://github.com/stefan931025-sys/Multi-Leg-Statistical-Arbitrage-Terminal/actions)
[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

A multi-asset relative-value research and spread-analytics framework in Python using Johansen cointegration tests and Vector Error Correction Models (VECM) to study equilibrium relationships and mean-reversion dynamics across multi-leg baskets.

---

## Methodology & Architecture

* **Johansen Cointegration Framework:** Evaluates multiple asset series jointly to identify long-run cointegrating relationships beyond standard two-leg pairs.
* **Vector Error Correction Model (VECM):** Captures both short-term dynamics and error-correction adjustment toward long-run equilibrium across multi-asset baskets.
* **Vectorized Analytics (`core/analytics.py` & `src/basket_cointegration.py`):** Uses NumPy matrix operations for basket spread computation, error-correction diagnostics, and z-score normalization.
* **Automated Testing & Governance:** Includes `pytest` test coverage (`tests/test_analytics.py`) in GitHub Actions alongside static AST auditing (`repo_auditor.py`).

---

## Mathematical Specifications

### 1. Vector Error Correction Model (VECM)

$$\Delta Y_t = \Pi Y_{t-1} + \sum_{i=1}^{k-1} \Gamma_i \Delta Y_{t-i} + \varepsilon_t$$

Where $\Pi = \alpha \beta^T$, with $\beta$ representing the matrix of cointegrating vectors and $\alpha$ capturing the adjustment speed back toward long-run equilibrium.

### 2. Multi-Leg Spread Calculation

$$S_t = \beta^T Y_t = \beta_1 Y_{1,t} + \beta_2 Y_{2,t} + \dots + \beta_N Y_{N,t}$$

---

## Repository Structure

```text
Multi-Leg-Statistical-Arbitrage-Terminal/
├── .devcontainer/                    # Devcontainer configuration for Codespaces
├── .github/
│   └── workflows/
│       └── ci.yml                    # GitHub Actions automated test workflow
├── core/
│   └── analytics.py                  # Vectorized spread & z-score analytics
├── src/
│   └── basket_cointegration.py       # Johansen cointegration & VECM logic
├── tests/
│   └── test_analytics.py             # Automated pytest suite
├── .gitignore
├── LICENSE
├── main.py                           # Main research pipeline script
├── README.md                         # Framework documentation
├── repo_auditor.py                   # Static AST analysis governance tool
└── requirements.txt                  # Python dependencies
