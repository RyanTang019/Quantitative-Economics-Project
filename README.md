# Quantitative Economics Project

**Ryan Tang Shi Jie**
Applied Economics | Econometrics | Data Analysis

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 📊 Projects Overview

### 1. [COE Demand Analysis: Singapore's Vehicle Quota System](./01-COE-Demand-Analysis/)
**Time-Series Econometrics | Policy Analysis | Supply-Constrained Markets**

Empirical analysis of demand elasticity in Singapore's Certificate of Entitlement (COE) market using quarterly data (2010-2025).

**Key Findings:**
- Estimated price elasticity: **-1.0 (Category A)**, **-0.5 (Category B)**
- Unemployment outperforms GDP as demand predictor (R² improvement: 32% → 41%)
- Supply expansions stimulate latent demand through expectation channels

**Methods:** OLS regression, ADF stationarity tests, VIF diagnostics, ACF analysis

**Tools:** `pandas`, `statsmodels`, `matplotlib`, `seaborn`

---

### 2. [Markov Chains & OLS Regression Analysis](./02-Markov-Chains-OLS-Regression/)
**Stochastic Processes | Econometrics | Monte Carlo Simulation**

Econometric modeling combining multiple OLS regression and Markov chain analysis of labor market dynamics.

**Key Highlights:**
- OLS regression using matrix algebra (β̂ = (X'X)⁻¹X'y)
- Markov chain modeling with **250,000 simulated paths**
- Stationary distribution calculation (analytical + simulation)
- Integration with `quantecon` library for professional-grade analysis

**Methods:** Matrix OLS, Markov chains, Monte Carlo simulation, eigenvalue decomposition

**Tools:** `numpy`, `quantecon`, `matplotlib`

---

### 3. [Firm-Level Risk Analysis via NLP](./03-Firm-Level-Risk-NLP/)
**Natural Language Processing | Text Mining | Financial Analysis**

Text analysis of earnings call transcripts to measure firm-level risk exposure using dictionary-based sentiment scoring.

**Key Techniques:**
- Text preprocessing and tokenization
- Dictionary-based risk keyword extraction
- Time-series risk metric construction
- Cross-sectional firm comparison

**Tools:** `nltk`, `pandas`, `regex`, `matplotlib`

---

### 4. [Production Functions & Object-Oriented Programming](./04-Production-Functions-OOP/)
**Microeconomics | OOP Design | 3D Visualization**

Implementation of Cobb-Douglas production functions using object-oriented design patterns, NumPy matrix operations, and advanced 3D visualization.

**Key Features:**
- Production function encapsulation in Python class
- NumPy vectorization for computational efficiency
- 3D surface plots with matplotlib
- Returns to scale analysis

**Methods:** OOP design, matrix operations, 3D plotting, production theory

**Tools:** `numpy`, `matplotlib` (mpl_toolkits.mplot3d)

---

### 5. [Macroeconomic Trend Decomposition](./05-Macroeconomic-Modeling/)
**Business Cycle Analysis | HP Filtering | Growth Modeling**

Decomposition of Singapore's GDP, consumption, and investment into trend and cyclical components using Hodrick-Prescott filtering.

**Key Analysis:**
- Quarterly GDP trend extraction (λ=1600)
- Solow growth model simulation with exogenous labor
- Output per worker convergence analysis

**Tools:** `statsmodels`, `numpy`, `matplotlib`

---

## 🛠️ Technical Skills Demonstrated

| Category | Skills |
|----------|--------|
| **Econometric Methods** | OLS regression (matrix algebra), time-series analysis, stationarity testing (ADF), diagnostics (VIF, Durbin-Watson, ACF) |
| **Stochastic Processes** | Markov chains, transition matrices, stationary distributions, Monte Carlo simulation (250k+ paths) |
| **Data Analysis** | Panel data handling, time-series decomposition, HP filtering, differencing, log transformations |
| **Programming** | Python (pandas, numpy, statsmodels, quantecon), Object-Oriented Programming, Jupyter notebooks, reproducible research |
| **NLP & Text Mining** | Tokenization, regex, dictionary-based sentiment analysis, text preprocessing |
| **Numerical Computing** | NumPy vectorization, matrix operations, eigenvalue decomposition, computational efficiency optimization |
| **Visualization** | matplotlib (2D/3D), seaborn, correlation heatmaps, time-series plots, residual diagnostics, 3D surface plots |
| **Domain Knowledge** | Microeconomics (demand elasticity, production theory), macroeconomics (business cycles, labor markets), financial analysis, policy evaluation |

---

## 📈 Highlighted Results

### COE Demand Elasticity by Category

| Category | Price Elasticity | Income Proxy | Best Model R² |
|----------|------------------|--------------|---------------|
| A (Small Cars) | -1.027*** | Unemployment | 0.407 |
| B (Large Cars) | -0.469** | Unemployment | 0.275 |

*Unemployment-based models consistently outperform GDP-based specifications*

---

## 📚 Course Context

**HE4045: Quantitative Methods in Economics**
Nanyang Technological University | AY2024-2025 Semester 1

Topics covered:
- Regression analysis and causal inference
- Time-series econometrics
- Applied microeconometrics
- Computational methods in economics

---

## 🚀 How to Use This Repository

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn statsmodels jupyter nltk quantecon
```

### Running the Notebooks
```bash
jupyter notebook
# Navigate to the project folder and open .ipynb files
```

### Data Sources
All data is publicly available from:
- [data.gov.sg](https://data.gov.sg/) (COE, GDP, unemployment)
- Course-provided datasets (firm-level risk analysis)

---

## 📧 Contact

**Ryan Tang Shi Jie**
GitHub: [@RyanTang019](https://github.com/RyanTang019)

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

*Note: This repository contains coursework completed for academic purposes. All analysis is original work.*
