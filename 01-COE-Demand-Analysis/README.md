# COE Demand Analysis: Singapore's Vehicle Quota System

## Project Overview

This project investigates demand elasticity in Singapore's Certificate of Entitlement (COE) market—a unique supply-constrained auction system that rations vehicle ownership. Using quarterly data from 2010-2025, we estimate how price, macroeconomic conditions, and quota releases affect bidding behavior.

## Research Question

**How do COE premiums, GDP growth, unemployment, and quota adjustments influence demand for vehicle ownership in Singapore's Categories A and B?**

## Key Findings

1. **Price Elasticity Differs by Category**
   - Category A (smaller cars): -1.0 → Mass-market buyers are price-sensitive
   - Category B (larger cars): -0.5 → Premium buyers tolerate price swings

2. **Labor Markets Matter More Than GDP**
   - Unemployment-based models achieve 41% R² vs. 32% for GDP models
   - Rising unemployment → Higher bids (private-hire sector hypothesis)

3. **Supply Stimulates Latent Demand**
   - Accelerating quota releases → Increased bidding (not decreased prices)
   - Policy implication: Supply management creates complex feedback loops

## Methodology

### Data Sources
- COE Bidding Results ([data.gov.sg](https://data.gov.sg/datasets/d_69b3380ad7e51aff3a7dcc84eba52b8a/view))
- GDP Components Quarterly ([data.gov.sg](https://data.gov.sg/datasets/d_48bdb9e9c650d8d64f405933d006eaaf/view))
- Unemployment Rate Quarterly ([data.gov.sg](https://data.gov.sg/datasets/d_b0da22a41f952764376a2b7b5b0f2533/view))

### Statistical Approach
1. **Stationarity Testing**: ADF tests with first/second differencing
2. **Model Specification**:
   - Model A: Δln(Bids) ~ Δln(Price) + GDP Growth + Δ²ln(Quota)
   - Model B: Δln(Bids) ~ Δln(Price) + ΔUnemployment + Δ²ln(Quota)
3. **Diagnostics**: VIF (multicollinearity), Durbin-Watson (autocorrelation), Jarque-Bera (normality)

### Key Results Table

| Model | Category | Price Elasticity | Income Coef | Quota Coef | R² | AIC |
|-------|----------|------------------|-------------|------------|-----|-----|
| Model B | A | -1.027*** | 0.103** (Unemp) | 0.381* | 0.407 | -42.81 |
| Model B | B | -0.469** | 0.074* (Unemp) | 0.578* | 0.275 | -54.83 |

*p<0.05, **p<0.01, ***p<0.001

## Files

- `COE_Demand_Analysis.ipynb`: Full analysis with code, visualizations, and diagnostics
- `Report.md`: Comprehensive written report (20 pages)

## How to Run

```bash
# Install dependencies
pip install pandas numpy matplotlib seaborn statsmodels

# Open notebook
jupyter notebook COE_Demand_Analysis.ipynb
```

## Tools & Libraries

- **Data Processing**: pandas, numpy
- **Econometrics**: statsmodels (OLS, ADF tests)
- **Visualization**: matplotlib, seaborn
- **Statistical Tests**: scipy

## Future Improvements

- Instrumental variable approach to address simultaneity
- Monthly data for higher-frequency analysis
- Structural break testing (COVID-19, policy changes)
- Error-correction models for long-run elasticities

## References

Chu, S.-F., Koh, W. T. H., & Tse, Y. K. (2004). Expectations formation and forecasting of vehicle demand: An empirical study of the vehicle quota auctions in Singapore. *Transportation Research Part A*, 38(5), 367-381.

Koh, W. T. H., & Lee, D. K. C. (1994). The vehicle quota system in Singapore: An assessment. *Transportation Research Part A*, 28(1), 31-47.

---

**Author**: Ryan Tang Shi Jie
**Course**: HE4045 Quantitative Methods in Economics
**Institution**: Nanyang Technological University
