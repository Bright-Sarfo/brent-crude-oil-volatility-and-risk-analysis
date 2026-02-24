# Brent Crude Oil Volatility & Risk Analysis
**Quantifying Energy Market Risk Using Historical Time-Series Data**

# 📌 Project Overview

## [Quantifying Oil Price Volatility: A Data-Driven Risk Analysis of Brent Crude](https://brightsarfo.carrd.co/#pythonproject)
**Domain**: Oil and Gas/ Risk Management

Oil prices are often described as “volatile,” yet volatility is rarely measured rigorously in public discourse.
<img width="1167" height="355" alt="OIL PRICE" src="https://github.com/user-attachments/assets/68dc33bc-b304-42a5-974e-bf65e09e90d9" />


This project analyses nearly four decades of Brent crude oil price data to:
- Quantify daily and annualised volatility
- Identify structural regime shifts
- Examine volatility clustering
- Assess risk implications for energy markets

Rather than relying on narrative explanations, this project uses statistical transformation and time-series analysis to measure market behaviour empirically.

---

# 🎯 Business & Strategic Relevance

Understanding oil price volatility is critical for:
- Energy firms making capital allocation decisions
- Trading desks managing commodity exposure
- Risk teams estimating Value at Risk (VaR)
- Policymakers assessing market stability
- Investors evaluating commodity portfolio risk

This project demonstrates how raw price data can be transformed into actionable risk metrics.

---

# 📊 Dataset
- Source: U.S. Energy Information Administration (EIA)
- Coverage: ~38 years of daily Brent crude prices
- Observations: 9,708 records
- Format: CSV (brent.csv)

The dataset provides a long historical horizon suitable for structural and volatility analysis.

---

# 🧠 Analytical Approach

## 1️⃣ Data Preparation
- Imported CSV into pandas DataFrame
- Parsed Date as datetime
- Sorted chronologically
- Reset index for time-series consistency
<img width="527" height="527" alt="df4" src="https://github.com/user-attachments/assets/1865edd2-1617-4add-be9c-909a40b5d9f7" />


## 2️⃣ Log Return Transformation
- Price levels were converted into log returns:
rt = ln(Pt)−ln(Pt−1)

Why log returns?
- Capture proportional change
- Additive over time
- Standard in financial econometrics
- Suitable for volatility modelling

## 3️⃣ Descriptive Statistics
Computed:
- Mean return
- Standard deviation
- Min / Max shocks
- Distribution shape
<img width="355" height="192" alt="stats" src="https://github.com/user-attachments/assets/c4b0b085-d228-4d9c-9981-ba3585b976f1" />


## 4️⃣ Annualised Volatility

Daily standard deviation scaled by:

σ annual = σ daily × sqrt(252)
	​
**Result:** ~40% annualised volatility

## 5️⃣ Rolling Volatility (21-day Window)

Used to identify:
- Volatility clustering
- Regime shifts
- Crisis periods

---

# 📈 Key Visualisations
<img width="1420" height="750" alt="final chart" src="https://github.com/user-attachments/assets/1f0302cb-0ce0-45f4-9fcf-042b5354c102" />

## 1. Brent Price (Level)
- Long-term trend cycles
- Structural shifts
- Macroeconomic phases

## 2. Log Returns
- Shock intensity
- Crisis spikes
- Volatility clustering

These two plots together illustrate both structural evolution and short-term market instability.

---

# 🔎 Key Findings
- Brent crude exhibits high structural volatility (~40% annualised).
- Downside shocks are more extreme than upside rallies (asymmetric risk).
- Volatility clusters around geopolitical and macroeconomic crises.
- Calm and turbulent regimes alternate systematically.
- Oil markets are shock-sensitive and regime-driven, not randomly unstable.

---

# ⚠️ Risk & Modelling Implications
- Normal distribution assumptions underestimate tail risk.
- Fat tails suggest need for non-parametric VaR approaches.
- Volatility clustering supports GARCH-type modelling.
- Risk management strategies must account for regime shifts.
- This analysis forms a foundation for advanced risk modelling in commodity markets.

---

# 🛠 Tools & Libraries
- Python
- pandas
- numpy
- matplotlib
- statsmodels (future modelling extensions)

---

# 📌 What This Project Demonstrates
- Time-series transformation and financial return modelling
- Statistical risk quantification
- Economic interpretation of empirical findings
- Linking data science to energy economics
- Structuring analysis for decision-relevance

---

## 👤 Author

Analytical professional with cross-sector experience in:

Healthcare operations analytics

Financial risk modelling

Energy economics and commodity markets

This project reflects an evidence-based approach to risk, markets, and quantitative analysis.
