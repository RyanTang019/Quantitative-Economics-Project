# Macroeconomic Trend Decomposition

## Overview

Business cycle analysis of Singapore's macroeconomic indicators using Hodrick-Prescott (HP) filtering to separate trend from cyclical components, plus simulation of the Solow growth model.

## Analysis Components

### 1. HP Filtering
Decompose Singapore's quarterly macroeconomic data into trend and cycle:
- **GDP**: Total output and long-run growth path
- **Consumption**: Household spending patterns
- **Investment**: Capital formation dynamics
- **Government Expenditure**: Public sector contribution
- **Net Exports**: Trade balance trends

**Technical Details:**
- Smoothing parameter λ = 1600 (standard for quarterly data)
- Separates long-run trend from business cycle fluctuations
- Identifies cyclical peaks and troughs

### 2. Solow Growth Model Simulation
Classical growth model with:
- Exogenous labor growth (population dynamics)
- Capital accumulation via savings and investment
- Depreciation and diminishing returns
- Convergence to steady-state analysis

**Key Questions:**
- Does output per worker converge to a steady state?
- How does capital accumulation drive growth?
- What is the role of savings rate in long-run prosperity?

## Key Findings

### HP Filter Results
- GDP trend accurately captures Singapore's long-run growth trajectory
- Cyclical components reveal business cycle fluctuations (2008 crisis, COVID-19)
- Investment shows highest volatility among components
- Consumption smoothing evident in cyclical component

### Solow Model Results
- Capital per worker converges to steady state
- Output per worker shows diminishing returns to capital
- Long-run growth requires technological progress (not modeled here)

## Methodology

### Data
- Source: Singapore Department of Statistics via [data.gov.sg](https://data.gov.sg/)
- Frequency: Quarterly (2010-2025)
- Variables: GDP, Consumption, Investment, Government Spending, Net Exports

### Tools
- `statsmodels.tsa.filters.hp_filter` for HP decomposition
- `numpy` for Solow model simulation
- `matplotlib` for visualization

## Files

- `Macroeconomic_Trend_Analysis.ipynb`: Complete analysis notebook
- `data/singapore_data.csv`: Quarterly macroeconomic data

## How to Run

```bash
# Install dependencies
pip install pandas numpy matplotlib statsmodels

# Open notebook
jupyter notebook Macroeconomic_Trend_Analysis.ipynb
```

## Key Visualizations

1. **GDP Actual vs. Trend**: Shows long-run growth path
2. **Cyclical Components**: Business cycle fluctuations
3. **Solow Model Convergence**: Capital and output per worker dynamics

## Applications

- Business cycle dating
- Forecasting with trend-cycle decomposition
- Understanding sources of economic growth
- Policy analysis (fiscal stimulus timing)

---

**Skills Demonstrated**: Time-Series Analysis, Growth Modeling, Business Cycle Decomposition, Python
