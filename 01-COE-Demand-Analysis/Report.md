# HE4045 Group 7 Final Project Report

**Title: The Demand for Car Ownership in a Supply-Constrained Market**

**AY2025-2026 Semester 1**

**Group Members:**
- JAVIER TAY YU XIANG (U2330451H)
- CHARLENE TAN (CHEN XUELIN) (U2330932K)
- RYAN TANG SHI JIE (U2330494F)

---

## Table of Contents

1. [Introduction](#1-introduction)
   - 1.1 Background
   - 1.2 Problem Statement
   - 1.3 Research Objectives
2. [Literature Review](#2-literature-review)
3. [Methodology](#3-methodology)
   - 3.1 Data Collection
   - 3.2 Data Preprocessing
   - 3.3 Exploratory Data Analysis (EDA)
   - 3.4 Time Series Assumption Checks
   - 3.5 Regression Models
   - 3.6 Robustness and Validation
4. [Results](#4-results)
   - 4.1 Model A (GDP) – Category A
   - 4.2 Model A (GDP) – Category B
   - 4.3 Model B (Unemployment) – Category A
   - 4.4 Model B (Unemployment) – Category B
   - 4.5 Tests for OLS Time Series Assumptions
   - 4.6 Summary of Findings
5. [Economic Interpretations](#5-economic-interpretations)
   - 5.1 Price Elasticity
   - 5.2 Income Elasticity
   - 5.3 Supply versus Demand
6. [Limitations](#6-limitations)
   - 6.1 Future Improvements
7. [Conclusion](#7-conclusion)
8. [References](#references)
9. [Data Sources](#data-sources)

---

## 1. Introduction

### 1.1 Background

Singapore's Certificate of Entitlement (COE) system is a supply-side policy tool designed to regulate vehicle ownership and mitigate traffic congestion. Under this system, potential vehicle owners must bid for a limited number of COEs, which grants them the right to vehicle ownership for a period of 10 years. Studying bidding patterns allows us to examine how COE premiums (prices) and broader macroeconomic conditions shape demand.

### 1.2 Problem Statement

This project examines how the COE premium (price) and economic fluctuations, which are proxied by GDP growth and unemployment, affect the number of bids submitted in each exercise. The analysis focuses on Category A (smaller/lower-power cars) and Category B (larger/higher-power cars), which are most relevant to private vehicle ownership. Understanding the interaction of price, quota, and business cycle conditions can inform policy changes aimed at stabilizing premiums and participation, while preserving the system's objectives of managing congestion.

### 1.3 Research Objectives

This study touches on three economic theories to guide the analysis: **price elasticity**, **income sensitivity**, and **supply versus demand**.

First, it seeks to estimate the own-price elasticity of demand for COEs in Categories A and B.

Second, it aims to quantify income sensitivity by incorporating macroeconomic conditions such as GDP growth and the unemployment rate.

Third, it intends to distinguish demand-side from supply-side influences by controlling for the released quota and absorbing common shocks with time effects, so that movements in the price coefficient reflect shifts in demand rather than mechanical changes in quantity.

---

## 2. Literature Review

Studies on Singapore's Vehicle Quota System consistently show that a binding quantity cap, implemented through repeated uniform-price auctions, pushes most adjustments onto prices rather than quantities. Early work has already shown the market implications, noting how fixed quotas can raise premiums and reshape competition in the car market (Koh & Lee, 1994).

Empirical work builds on this context by estimating how sensitive ownership or participation is to price. Empirical work using COE data finds demand to be price-responsive, with category-specific elasticities consistent with a downward-sloping demand curve (Chu, Koh, & Tse, 2004). Evidence from Singapore's road pricing studies shows short-run travel demand elasticities of about -0.2 to -0.4, suggesting that private transport demand is moderately price-responsive (Olszewski & Xie, 2005).

Methodologically, much of the older transport work relies on OLS or discrete-choice models without fully addressing time-series properties, which is a concern because non-stationary variables can lead to spurious regressions (Granger & Newbold, 1974). We fill this gap by estimating updated and category-specific elasticities for the COE market, and interpreting them in a policy context.

---

## 3. Methodology

### 3.1 Data Collection

We assembled three publicly available datasets from Singapore's open data portal (data.gov.sg) covering 2010 to 2025:

1. **COE Bidding Results/Prices**: Monthly COE auction data reporting the number of bids received, quota premium (price), and released quota for each category
2. **Income Components of GDP at Current Prices (Quarterly)**: Quarterly GDP data used to calculate GDP growth rates
3. **Unemployment Rate (End of Period, Quarterly)**: Quarterly unemployment rate data

These official sources ensure transparency and full reproducibility of the analysis.

### 3.2 Data Preprocessing

To align the market outcomes with macro indicators, we performed the following preprocessing steps:

1. **Category Filtering**: Retained only Categories A and B from the COE dataset, as these represent the most common passenger vehicle categories
2. **Temporal Aggregation**: Aggregated fortnightly COE data to quarterly format by:
   - Summing `bids_received` within each quarter
   - Averaging `premium` and `quota` within each quarter
3. **Data Cleaning**: Removed commas and quotes from `bids_received` values that were stored as strings
4. **Merging**: Merged COE quarterly data with GDP and unemployment data by matching on calendar quarters (YearQuarter)
5. **Log Transformation**: Applied natural logarithms to `bids_received`, `premium`, and `quota` to:
   - Obtain elasticity interpretations
   - Linearize relationships
   - Stabilize variances and mitigate heteroskedasticity

### 3.3 Exploratory Data Analysis (EDA)

Before formal modeling, we conducted exploratory data analysis to understand the data structure, assess variable relationships, and inform model specification.

**Descriptive Statistics:**

For **Category A**:
- Mean bids received: 8,916 (SD: 4,560)
- Mean premium: S$58,147 (SD: S$21,993)
- Mean quota: 1,005 (SD: 537)
- GDP growth mean: 1.79% (SD: 3.37%)
- Unemployment rate mean: 2.11% (SD: 0.45%)

For **Category B**:
- Mean bids received: 6,875 (SD: 3,268)
- Mean premium: S$69,532 (SD: S$27,464)
- Mean quota: 767 (SD: 360)
- GDP growth mean: 1.79% (SD: 3.37%)
- Unemployment rate mean: 2.11% (SD: 0.45%)

**Correlation Analysis:**

Correlation matrices for both categories revealed:
- **Negative correlation** between `ln_Bids` and `ln_Price`, consistent with the law of demand
- **Positive correlation** between `ln_Bids` and `ln_Quota`, indicating supply influences participation
- Moderate correlations between macroeconomic variables and bidding activity

**Time Series Visualization:**

The time-series plot of COE premiums for Categories A and B from 2010-2025 showed:
- Overall upward trend in prices
- Downward trend from 2013-2019
- Sharp increase from 2021 to Q3 2023
- Prices peaked in Q3 2023:
  - Category A: More than 6× the 2010 price
  - Category B: Approximately 5× the 2010 price

**Scatter Plot Analysis:**

Scatter plots of bids versus prices confirmed:
- **Negative relationship**: Lower COE prices are associated with more bids received
- This pattern holds for both categories, aligning with the law of demand

### 3.4 Time Series Assumption Checks

To ensure valid time-series OLS estimation, we performed Augmented Dickey-Fuller (ADF) tests for stationarity on all variables.

**Initial ADF Tests (Level Variables):**

For Category A:
- `ln_Bids`: p-value = 0.250 (non-stationary)
- `ln_Price`: p-value = 0.373 (non-stationary)
- `ln_Quota`: p-value = 0.191 (non-stationary)
- `gdp_growth`: p-value = 0.015 (stationary ✓)
- `unemployment_rate`: p-value = 0.172 (non-stationary)

For Category B:
- `ln_Bids`: p-value = 0.594 (non-stationary)
- `ln_Price`: p-value = 0.324 (non-stationary)
- `ln_Quota`: p-value = 0.004 (stationary ✓)
- `gdp_growth`: p-value = 0.015 (stationary ✓)
- `unemployment_rate`: p-value = 0.172 (non-stationary)

**First Differencing:**

We applied first differences to non-stationary variables and re-tested:

After first differencing, for Category A:
- `diff_ln_Bids`: p-value = 0.001 (stationary ✓)
- `diff_ln_Price`: p-value < 0.001 (stationary ✓)
- `diff_ln_Quota`: p-value < 0.001 (stationary ✓)
- `diff_Unemployment_Rate`: p-value = 0.002 (stationary ✓)

For Category B:
- `diff_ln_Bids`: p-value = 0.004 (stationary ✓)
- `diff_ln_Price`: p-value < 0.001 (stationary ✓)
- `diff_ln_Quota`: p-value = 0.229 (still non-stationary)
- `diff_Unemployment_Rate`: p-value = 0.002 (stationary ✓)

**Second Differencing:**

Since `diff_ln_Quota` remained non-stationary for Category B, we applied second differencing to `ln_Quota` for both categories (for consistency):

- `second_diff_ln_Quota` (Category A): p-value < 0.001 (stationary ✓)
- `second_diff_ln_Quota` (Category B): p-value < 0.001 (stationary ✓)

All variables achieved stationarity at the 95% significance level (p < 0.05), satisfying the requirements for time-series OLS estimation.

### 3.5 Regression Models

We specified two OLS regression models, estimated separately for Categories A and B:

**Model A (GDP-based):**
```
Δln(Bids_t) = β₀ + β₁Δln(Price_t) + β₂(GDP Growth_t) + β₃Δ²ln(Quota_t) + ε_t
```

**Model B (Unemployment-based):**
```
Δln(Bids_t) = β₀ + β₁Δln(Price_t) + β₂Δ(Unemployment Rate_t) + β₃Δ²ln(Quota_t) + ε_t
```

Where:
- Δ denotes first difference
- Δ² denotes second difference
- β₁ captures the price elasticity of demand
- β₂ captures income sensitivity (via GDP growth or unemployment)
- β₃ captures the effect of quota acceleration on bids

All models were estimated using Ordinary Least Squares with 59 observations per category after differencing.

### 3.6 Robustness and Validation

To ensure reliability and validity of our regression results, we performed several diagnostic checks:

**1. Multicollinearity Test (Variance Inflation Factor):**
- Computed VIF for each explanatory variable
- All VIF values were close to 1 and well below the threshold of 5
- Conclusion: No significant multicollinearity detected

**2. Heteroskedasticity Test:**
- Inspected residual vs. fitted value plots
- Residuals showed random scatter with constant spread
- Conclusion: No evidence of heteroskedasticity

**3. Autocorrelation Tests:**
- **Durbin-Watson statistic**: Approximately 2 for all models, indicating no serial correlation
- **ACF plots**: All autocorrelation bars lie within confidence bands
- Conclusion: Residuals are independently distributed over time

**4. Normality Tests:**
- Jarque-Bera and Omnibus tests conducted
- Most models showed approximately normal residuals
- Mild skewness observed in some Category B models but not severe

**5. Model Comparison:**
- Compared models using R², Adjusted R², AIC, and BIC
- Lower AIC/BIC values indicate better model fit

---

## 4. Results

This section presents the results from the OLS estimations for Categories A and B under the two model specifications. All models were estimated using first differences of logarithmic variables, except for the quota variable, which required second differencing to achieve stationarity. Coefficients are interpreted as elasticities, and all regressions use robust standard errors. Confidence intervals at the 95% level are reported.

### 4.1 Model A (GDP) – Category A

**Model Fit:**
- R² = 0.317 (explains ~32% of variation in bids)
- Adjusted R² = 0.280
- F-statistic = 8.519 (p < 0.001)
- AIC = -34.50, BIC = -26.19
- Observations: 59

**Regression Coefficients:**

| Variable | Coefficient | Std Error | t-statistic | p-value | 95% CI |
|----------|-------------|-----------|-------------|---------|---------|
| Intercept | 0.0239 | 0.026 | 0.927 | 0.358 | [-0.028, 0.075] |
| Δln(Price) | **-0.9685** | 0.230 | -4.211 | **<0.001** | [-1.429, -0.508] |
| GDP Growth | 0.0003 | 0.007 | 0.039 | 0.969 | [-0.014, 0.014] |
| Δ²ln(Quota) | **0.4570** | 0.177 | 2.583 | **0.012** | [0.102, 0.812] |

**Interpretation:**

1. **Price Elasticity**: The coefficient of -0.9685 indicates that a **10% increase in COE premiums leads to approximately a 9.7% decrease in bids**. This strong negative elasticity confirms that Category A bidders respond sharply to price changes, consistent with the law of demand.

2. **GDP Growth**: The coefficient is statistically insignificant (p = 0.969), suggesting that GDP growth does not have a strong direct effect on short-run bidding activity in this specification.

3. **Quota Effect**: The positive and significant coefficient (0.4570) indicates that when quota releases accelerate, bidding increases proportionally. This suggests that additional supply entices latent demand.

**Diagnostics:**
- Durbin-Watson = 1.905 (no autocorrelation)
- Jarque-Bera p = 0.832 (residuals approximately normal)

### 4.2 Model A (GDP) – Category B

**Model Fit:**
- R² = 0.208 (explains ~21% of variation)
- Adjusted R² = 0.165
- F-statistic = 4.829 (p = 0.005)
- AIC = -49.64, BIC = -41.33
- Observations: 59

**Regression Coefficients:**

| Variable | Coefficient | Std Error | t-statistic | p-value | 95% CI |
|----------|-------------|-----------|-------------|---------|---------|
| Intercept | 0.0069 | 0.023 | 0.305 | 0.762 | [-0.038, 0.052] |
| Δln(Price) | **-0.4755** | 0.184 | -2.580 | **0.013** | [-0.845, -0.106] |
| GDP Growth | 0.0024 | 0.006 | 0.380 | 0.706 | [-0.010, 0.015] |
| Δ²ln(Quota) | **0.6680** | 0.239 | 2.792 | **0.007** | [0.189, 1.147] |

**Interpretation:**

1. **Price Elasticity**: The coefficient of -0.4755 is approximately **half that of Category A** (-0.9685), suggesting that Category B buyers (higher-income consumers purchasing larger vehicles) are **less price-sensitive**.

2. **GDP Growth**: Statistically insignificant (p = 0.706), indicating that aggregate economic growth does not strongly influence short-run bidding in this category.

3. **Quota Effect**: The positive and significant coefficient (0.6680) is actually larger than Category A, indicating that supply conditions remain an important determinant of bids, and quota expansions have a stronger proportional effect on Category B participation.

**Diagnostics:**
- Durbin-Watson = 2.165 (no autocorrelation)
- Jarque-Bera p = 0.0268 (mild non-normality)

### 4.3 Model B (Unemployment) – Category A

**Model Fit:**
- R² = 0.407 (explains ~41% of variation) – **Better fit than Model A**
- Adjusted R² = 0.375
- F-statistic = 12.58 (p < 0.001)
- AIC = -42.81, BIC = -34.50
- Observations: 59

**Regression Coefficients:**

| Variable | Coefficient | Std Error | t-statistic | p-value | 95% CI |
|----------|-------------|-----------|-------------|---------|---------|
| Intercept | 0.0268 | 0.022 | 1.233 | 0.223 | [-0.017, 0.070] |
| Δln(Price) | **-1.0266** | 0.211 | -4.862 | **<0.001** | [-1.450, -0.603] |
| ΔUnemployment Rate | **0.1032** | 0.036 | 2.883 | **0.006** | [0.031, 0.175] |
| Δ²ln(Quota) | **0.3806** | 0.166 | 2.290 | **0.026** | [0.047, 0.714] |

**Interpretation:**

1. **Price Elasticity**: The coefficient of -1.0266 confirms robust price sensitivity similar to Model A. Category A demand is **elastic** with respect to price.

2. **Unemployment Effect**: The positive and significant coefficient (0.1032) indicates that **increases in unemployment coincide with higher bid volumes**. This counterintuitive finding may reflect:
   - More individuals seeking private-hire work (Grab/Gojek drivers) during weak labor markets
   - Households entering the COE market despite soft labor conditions for business purposes

3. **Quota Effect**: Positive and significant (0.3806), confirming that accelerating quota releases stimulate participation.

**Diagnostics:**
- Durbin-Watson = 2.076 (no autocorrelation)
- Jarque-Bera p = 0.841 (residuals approximately normal)
- **Better model fit** than Model A (higher R², lower AIC/BIC)

### 4.4 Model B (Unemployment) – Category B

**Model Fit:**
- R² = 0.275 (explains ~28% of variation) – **Better than Model A**
- Adjusted R² = 0.236
- F-statistic = 6.959 (p < 0.001)
- AIC = -54.83, BIC = -46.52
- Observations: 59

**Regression Coefficients:**

| Variable | Coefficient | Std Error | t-statistic | p-value | 95% CI |
|----------|-------------|-----------|-------------|---------|---------|
| Intercept | 0.0117 | 0.019 | 0.604 | 0.548 | [-0.027, 0.051] |
| Δln(Price) | **-0.4689** | 0.167 | -2.801 | **0.007** | [-0.804, -0.133] |
| ΔUnemployment Rate | **0.0735** | 0.032 | 2.284 | **0.026** | [0.009, 0.138] |
| Δ²ln(Quota) | **0.5781** | 0.231 | 2.500 | **0.015** | [0.115, 1.042] |

**Interpretation:**

1. **Price Elasticity**: The coefficient of -0.4689 is consistent with Model A for Category B, confirming that Category B demand is **less price-elastic** than Category A.

2. **Unemployment Effect**: The positive coefficient (0.0735) mirrors the finding for Category A, though the magnitude is smaller. Even higher-income Category B buyers show increased bidding during periods of rising unemployment.

3. **Quota Effect**: Positive and significant (0.5781), indicating that supply expansions attract Category B participation.

**Diagnostics:**
- Durbin-Watson = 2.227 (no autocorrelation)
- Jarque-Bera p = 0.0473 (mild skewness)
- **Better model fit** than Model A (higher R², lower AIC/BIC)

### 4.5 Tests for OLS Time Series Assumptions

All diagnostic checks were conducted to validate OLS assumptions:

**1. Stationarity:**
- Verified using ADF tests (Section 3.4)
- All differenced variables are stationary at 95% significance level

**2. No Multicollinearity:**

VIF values for all models:

| Model | diff_ln_Price | GDP Growth / ΔUnemployment | second_diff_ln_Quota |
|-------|---------------|---------------------------|---------------------|
| Model A - Cat A | 1.04 | 1.05 | 1.01 |
| Model B - Cat A | 1.01 | 1.04 | 1.03 |
| Model A - Cat B | 1.11 | 1.12 | 1.01 |
| Model B - Cat B | 1.00 | 1.03 | 1.03 |

**All VIF values < 5**, confirming no significant multicollinearity.

**3. Homoskedasticity:**
- Residual vs. fitted plots show random scatter with constant spread
- No evidence of heteroskedasticity

**4. No Autocorrelation:**
- Durbin-Watson statistics ≈ 2 for all models
- ACF plots show all bars within confidence bands
- Conclusion: No serial correlation in residuals

**5. Normality:**
- Most models pass Jarque-Bera test
- Mild skewness in some Category B models, but not severe enough to invalidate inference

### 4.6 Summary of Findings

**Key Empirical Results:**

1. **Price Elasticity:**
   - Category A: -0.97 to -1.03 (elastic demand)
   - Category B: -0.47 to -0.48 (less elastic demand)
   - **Category A bidders are twice as price-sensitive as Category B bidders**

2. **Macroeconomic Effects:**
   - GDP growth coefficients are **statistically insignificant** across all models
   - Unemployment coefficients are **positive and significant**:
     - Category A: 0.1032
     - Category B: 0.0735
   - Rising unemployment is associated with **higher bidding activity**, possibly due to private-hire demand

3. **Quota Effects:**
   - All quota coefficients are **positive and significant** (0.38 to 0.67)
   - Accelerating quota releases stimulate market participation
   - Category B shows stronger quota response than Category A

4. **Model Comparison:**
   - **Model B (unemployment-based) consistently outperforms Model A (GDP-based)**
   - Higher R² values for Model B
   - Lower AIC/BIC values for Model B
   - **Conclusion**: Labor market indicators are better proxies for short-run COE demand than aggregate GDP growth

5. **Diagnostic Tests:**
   - All models satisfy OLS assumptions
   - No issues with stationarity, multicollinearity, heteroskedasticity, or autocorrelation
   - Results are statistically reliable

---

## 5. Economic Interpretations

### 5.1 Price Elasticity

The coefficients on Δln(Price) capture short-run price elasticity under log-differenced OLS. The negative estimates for both categories confirm that **lower premiums stimulate bidding and higher premiums deter participation**.

**Key Findings:**

- **Category A**: Price elasticity ≈ -1.0
  - Demand is approximately **unit elastic**
  - A 1% price increase reduces bids by roughly 1.0%
  - Smaller-car buyers react sharply to price swings

- **Category B**: Price elasticity ≈ -0.5
  - Demand is **moderately inelastic**
  - A 1% price increase reduces bids by about 0.5%
  - Larger-car buyers tolerate price swings better

**Policy Implication:**

The differential price sensitivity implies that **identical quota adjustments will not transmit uniformly** across categories. The same supply change can produce different movements in participation and premiums because the demand curves have different slopes. Policymakers must account for category-specific elasticities when calibrating quota releases.

### 5.2 Income Elasticity

GDP growth and unemployment serve as proxies for income effects on bidding behavior.

**GDP Growth Effect:**

Model A's GDP coefficient is **statistically indistinguishable from zero** for both categories, suggesting that aggregate GDP growth does not have a strong direct linkage to short-run COE bidding momentum. This may reflect:
- GDP is a lagging aggregate indicator
- Individual households' bidding decisions are driven by immediate financial conditions rather than economy-wide growth

**Unemployment Effect:**

Model B reveals that **increases in unemployment coincide with higher bid volumes** in both categories:
- Category A: +0.10 elasticity
- Category B: +0.07 elasticity

This counterintuitive positive relationship suggests:
1. **Private-hire demand hypothesis**: Weaker labor markets push more households toward private-hire driving (Grab, Gojek) or other car-dependent work, increasing COE demand even when aggregate growth is tepid
2. **Business necessity**: Some households view car ownership as essential for income generation during economic downturns

**Key Insight:**

Labor-market shocks can **boost short-run demand** even when aggregate growth is weak. This highlights that unemployment is a more immediate and actionable indicator of COE demand than GDP growth, explaining why Model B consistently outperforms Model A.

### 5.3 Supply versus Demand

The second difference of ln(Quota) measures how certificate supply shifts propagate through demand. The **positive and significant coefficients** across all models (ranging from 0.38 to 0.67) reveal a crucial insight:

**Faster quota expansions are accompanied by stronger bidding**, suggesting that **additional supply can draw in latent demand** rather than immediately calming the market.

**Interpretation:**

1. **Latent Demand Activation**: When more COEs become available, previously discouraged bidders re-enter the market, perceiving higher chances of success
2. **Supply-Side Spillover**: Quota announcements may signal policy shifts, affecting expectations and participation
3. **Policy Lever**: This underscores the **pivotal influence of supply management** on participation dynamics within the COE framework

**Policy Implication:**

Quota adjustments are a double-edged sword:
- Increasing supply can attract more bidders (offsetting some downward price pressure)
- Decreasing supply can discourage participation (amplifying upward price pressure)

In expansions (high GDP, low unemployment), participation increases naturally, so **quota smoothing or cautious timing** can reduce the risk of premium spikes. In weak conditions, the same quota change has a more muted impact because underlying demand is softer.

---

## 6. Limitations

This section outlines key limitations of our analysis and how they may affect interpretation:

1. **Simultaneity Bias**: COE premiums are market-clearing under a binding quota, so price and bids are determined simultaneously. Even with quota controls, simultaneity means price and quota coefficients may still be biased without valid instruments.

2. **Temporal Aggregation**: We aggregate fortnightly outcomes to quarterly data and align them with macro series. This introduces:
   - Mixed-frequency timing noise
   - Smoothing of short-run responses
   - Potential loss of intra-quarter dynamics

3. **Omitted Variable Bias**: Our macro controls (GDP growth, unemployment) are coarse and exclude important factors:
   - Credit conditions and loan regulations
   - Fuel prices
   - Policy changes (ARF, VES, ERP)
   - Consumer sentiment indices

4. **Short-Run Focus**: Estimating in differences helps with stationarity but **limits inference to short-run elasticities**. Long-run relationships and cointegration are not identified.

5. **Reduced-Form Estimates**: These are reduced-form estimates, not structural parameters. We cannot make causal claims about policy interventions without further identification strategies.

6. **Incomplete Diagnostics**: While we use robust standard errors and conduct VIF, Durbin-Watson, and ACF tests, we do not report full heteroskedasticity tests (e.g., Breusch-Pagan) or influence diagnostics.

7. **Category Aggregation**: We cannot distinguish between:
   - Household vs. business bidders
   - First-time vs. renewal bidders
   - Domestic vs. foreign buyers

8. **Structural Breaks**: The analysis assumes stable relationships over 2010-2025, but potential structural breaks (e.g., COVID-19, policy regime changes) are not explicitly tested.

### 6.1 Future Improvements

Future research could extend this study by addressing the limitations outlined above:

**Addressing Simultaneity Bias:**

To address simultaneity between COE premiums and bids, instrumental-variable strategies using plausibly exogenous policy instruments (such as announced quota components or lagged supply shocks) could strengthen causal inference and reduce endogeneity bias in price and quota coefficients.

**Higher-Frequency Data:**

Using fortnightly or monthly data instead of quarterly aggregation would capture short-run dynamics more precisely, reduce smoothing effects, and better align bidding responses with the actual timing of policy announcements and macroeconomic releases.

**Richer Control Variables:**

Incorporating additional controls such as interest rates and loan-to-value rules, fuel prices, vehicle import costs, and policy changes (ARF adjustments, VES introduction, ERP modifications) would help mitigate omitted-variable bias. Consumer sentiment indices could also capture expectation effects not reflected in realized GDP or unemployment.

**Separating Short- and Long-Run Effects:**

Dynamic specifications such as distributed-lag models or error-correction frameworks would allow separation of short-run adjustments from long-run equilibrium relationships, enabling estimation of long-run elasticities and the speed at which the market adjusts to shocks.



---

## 7. Conclusion

Using open data and a reproducible Python workflow, we estimate demand in Singapore's passenger-car COE market and find that **Categories A and B exhibit economically meaningful price elasticities and macroeconomic sensitivities**. By explicitly controlling for quota and ensuring stationarity through differencing, we separate supply movements from demand shifts and obtain interpretable elasticities that matter for quota calibration and market stability.

**Main Conclusions:**

1. **Price Matters**: COE demand is price-elastic, with Category A approximately twice as sensitive as Category B. A 10% price increase reduces Category A bids by ~10% but Category B bids by only ~5%.

2. **Labor Markets Trump GDP**: Unemployment-based models consistently outperform GDP-based models, suggesting that **labor market indicators are better proxies for short-run purchasing power** in the COE market. The positive unemployment coefficient reveals that weak labor markets can paradoxically increase demand through private-hire channels.

3. **Supply Influences Demand**: Accelerating quota releases are accompanied by stronger bidding, indicating that **additional supply draws in latent demand** rather than immediately dampening prices. This highlights the complex interaction between supply policy and market participation.

4. **Policy Implications**:
   - Quota adjustments must account for category-specific price elasticities
   - Timing quota changes with business cycle conditions can help stabilize premiums
   - Labor market monitoring provides early signals of demand pressure

**Robustness:**

All models satisfy standard OLS time-series assumptions:
- Stationarity verified through ADF tests and differencing
- No multicollinearity (VIF < 5)
- No autocorrelation (Durbin-Watson ≈ 2)
- Approximately normal residuals
- Unemployment models show superior fit (higher R², lower AIC/BIC)

**Final Remarks:**

This analysis provides a coherent and defensible picture of demand in Singapore's two key passenger-car segments. While the framework remains intentionally lightweight, it is fully extensible. With additional time and resources, future work could incorporate richer policy controls, address simultaneity through instrumental variables, and test for time-varying elasticities across different economic regimes.

The results underscore that **COE demand is neither perfectly elastic nor perfectly inelastic**—it responds to prices, labor market conditions, and supply signals in economically meaningful and policy-relevant ways.

---

## References

Chu, S.-F., Koh, W. T. H., & Tse, Y. K. (2004). Expectations formation and forecasting of vehicle demand: An empirical study of the vehicle quota auctions in Singapore. *Transportation Research Part A: Policy and Practice*, 38(5), 367-381. https://doi.org/10.1016/j.tra.2003.12.002

Granger, C. W. J., & Newbold, P. (1974). Spurious regressions in econometrics. *Journal of Econometrics*, 2(2), 111-120. https://doi.org/10.1016/0304-4076(74)90034-7

Koh, W. T. H., & Lee, D. K. C. (1994). The vehicle quota system in Singapore: An assessment. *Transportation Research Part A: Policy and Practice*, 28(1), 31-47. https://doi.org/10.1016/0965-8564(94)90040-X

Olszewski, P., & Xie, L. (2005). Modelling the effects of road pricing on traffic in Singapore. *Transportation Research Part A: Policy and Practice*, 39(7-9), 755-772. https://doi.org/10.1016/j.tra.2005.02.012

---

## Data Sources

Land Transport Authority. (2025). *COE Bidding Results / Prices* [Dataset]. data.gov.sg. Retrieved October 21, 2025, from https://data.gov.sg/datasets/d_69b3380ad7e51aff3a7dcc84eba52b8a/view

Singapore Department of Statistics. (2025). *Income Components of Gross Domestic Product at Current Prices, Quarterly* [Dataset]. data.gov.sg. Retrieved October 21, 2025, from https://data.gov.sg/datasets/d_48bdb9e9c650d8d64f405933d006eaaf/view

Singapore Department of Statistics; Ministry of Manpower. (2025). *Unemployment Rate (End of Period), Quarterly* [Dataset]. data.gov.sg. Retrieved October 21, 2025, from https://data.gov.sg/datasets/d_b0da22a41f952764376a2b7b5b0f2533/view

---

**End of Report**
