# Firm-Level Risk Analysis via NLP

## Overview

Natural language processing analysis of corporate earnings call transcripts to extract firm-specific risk measures using dictionary-based text mining.

## Objective

Quantify firm-level risk exposure by analyzing management discussion language during earnings calls, identifying risk-related keywords and constructing time-series risk metrics.

## Methodology

### 1. Text Preprocessing
- Tokenization and normalization
- Stop word removal
- Regex-based cleaning
- Case normalization

### 2. Risk Dictionary
- **Financial risk keywords**: volatility, uncertainty, exposure, fluctuation
- **Operational risk terms**: disruption, challenge, constraint, difficulty
- **Market risk indicators**: competition, pressure, downturn, adverse

### 3. Risk Metric Construction
- Frequency-based scoring
- Normalized by document length
- Aggregated by time period
- Cross-sectional comparison across firms

## Key Techniques

- `nltk` for text tokenization and preprocessing
- Regular expressions for pattern matching
- Pandas for time-series aggregation
- Matplotlib for visualization of risk trends

## Results

Analysis reveals:
- **Temporal patterns** in risk disclosure across time periods
- **Cross-sectional variation** in risk exposure between firms
- **Correlation** between risk metrics and market events

## Files

- `code/Earnings_Call_Risk_Analysis.ipynb`: Main analysis notebook

## How to Run

```bash
# Install dependencies
pip install pandas numpy matplotlib nltk

# Download NLTK data
python -m nltk.downloader punkt stopwords

# Open notebook
jupyter notebook code/Earnings_Call_Risk_Analysis.ipynb
```

## Tools & Libraries

- **NLP**: nltk, regex
- **Data Processing**: pandas, numpy
- **Visualization**: matplotlib

## Applications

This methodology can be applied to:
- Investment risk assessment
- Portfolio construction
- Corporate governance analysis
- Event study research

---

**Skills Demonstrated**: NLP, Text Mining, Financial Analysis, Python, Time-Series Analysis
