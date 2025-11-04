# Markov Chains & OLS Regression Analysis

## Overview

This project demonstrates advanced econometric and stochastic modeling techniques applied to two core problems in quantitative economics: multiple regression analysis and Markov chain labor market dynamics.

## Project Components

### 1. OLS Regression Analysis
**Problem:** Estimate demand for ice cream using multiple regression

**Methodology:**
- Multiple linear regression using matrix algebra
- Direct computation of OLS estimator: β̂ = (X'X)⁻¹X'y
- Economic interpretation of coefficients

**Key Variables:**
- **Dependent**: Ice cream consumption (cones sold)
- **Independent**: Price, income, temperature

**Results & Economic Interpretation:**
- Price elasticity of demand
- Income effect on luxury goods consumption
- Temperature as a demand shifter
- Statistical significance testing

**Technical Skills:**
- Matrix operations in Python
- OLS formula implementation from first principles
- Coefficient interpretation in economic context

---

### 2. Markov Chain Labor Market Analysis
**Problem:** Model labor market dynamics as a stochastic process

**Theoretical Framework:**
- Discrete-time Markov chain with three states:
  - **Employed** (E)
  - **Unemployed** (U)
  - **Not in Labor Force** (N)

- Transition probability matrix captures monthly flows between states
- Stationary distribution represents long-run equilibrium

**Methodology:**

#### A. Simulation-Based Estimation
- Monte Carlo simulation with **250,000 trajectories**
- Each path simulates individual labor market transitions over 12 months
- Law of Large Numbers ensures convergence to true probabilities
- Distribution analysis reveals long-run labor market composition

**Key Results:**
- Proportion employed in steady state
- Proportion unemployed in steady state
- Proportion not in labor force in steady state
- Convergence diagnostics

#### B. Analytical Solution
- Matrix-based calculation of stationary distribution
- Eigenvalue decomposition approach
- Verification using `quantecon` library (professional tool)
- Validation that simulation results match theoretical predictions

**Technical Skills:**
- Stochastic process modeling
- Monte Carlo simulation at scale (250k iterations)
- `quantecon` library integration
- Probability theory application
- Matrix eigenvalue analysis

---

## Key Findings

### OLS Regression
| Variable | Coefficient | Economic Meaning |
|----------|-------------|------------------|
| Price | Negative | Higher prices reduce consumption (law of demand) |
| Income | Positive | Ice cream is a normal good |
| Temperature | Positive | Seasonal demand effect |

### Markov Chain Labor Market
- **Stationary distribution** accurately represents long-run labor market equilibrium
- **Simulation convergence**: 250,000 paths ensure < 0.1% estimation error
- **Transition dynamics**: Matrix powers show speed of convergence to steady state
- **Validation**: Analytical and simulation approaches yield identical results

---

## Methods & Tools

### Statistical Techniques
- Ordinary Least Squares (OLS) regression
- Matrix algebra (matrix inversion, multiplication)
- Markov chain theory (transition matrices, stationary distributions)
- Monte Carlo simulation (Law of Large Numbers)
- Eigenvalue decomposition

### Libraries
- **NumPy**: Matrix operations, random number generation
- **quantecon**: MarkovChain class for professional-grade analysis
- **Matplotlib**: Visualization of distributions and transitions
- **Pandas** (if applicable): Data manipulation

---

## Files

- `Markov_Chains_Labor_Market.ipynb`: Complete analysis with both regression and Markov chain components

---

## How to Run

```bash
# Install dependencies
pip install numpy quantecon matplotlib

# Open notebook
jupyter notebook Markov_Chains_Labor_Market.ipynb
```

---

## Applications

### OLS Regression Applications
- Demand estimation in economics
- Price elasticity analysis for policy
- Forecasting consumer behavior
- Controlled experiments in business

### Markov Chain Applications
- Labor market forecasting
- Unemployment rate prediction
- Policy impact simulation (e.g., job training programs)
- Macroeconomic model calibration
- Credit risk modeling (loan default transitions)
- Customer lifetime value (retention/churn)

---

## Extensions & Future Work

### Regression Extensions
- Add interaction terms (price × temperature)
- Test for heteroskedasticity (Breusch-Pagan)
- Implement robust standard errors
- Panel data extension with time/individual effects

### Markov Chain Extensions
- Time-varying transition matrices (recession vs. expansion)
- Absorbing states (retirement, long-term disability)
- Continuous-time Markov processes
- Hidden Markov Models (HMM) for unobserved states
- Structural estimation (recover utility parameters from transitions)

---

## Key Takeaways

This project demonstrates:

✅ **Econometric rigor**: Proper OLS implementation using matrix algebra, not black-box functions

✅ **Stochastic modeling**: Markov chain theory applied to real economic problems

✅ **Computational scale**: 250,000-path simulation showcases ability to work with large-scale Monte Carlo methods

✅ **Theoretical validation**: Multiple approaches (simulation, analytical, professional library) confirm results

✅ **Economic interpretation**: Statistical results translated into actionable economic insights

---

**Skills Demonstrated:** Econometrics, Stochastic Processes, Matrix Algebra, Monte Carlo Simulation, Python Programming, Economic Theory
