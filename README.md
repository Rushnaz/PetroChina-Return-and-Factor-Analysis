PetroChina Stock Return & Asset Pricing Analysis (2015–2025)

Project Overview

This project presents a comprehensive empirical analysis of PetroChina’s stock returns relative to the broader market over the period 2015–2025, using daily financial data. The study applies financial econometrics and asset pricing theory, implemented entirely in Python, to evaluate risk, return, and systematic exposure.

The analysis progresses from return construction and descriptive statistics to CAPM estimation, diagnostic testing, and an extension using the Fama–French Three-Factor Model.

<img width="525" height="249" alt="Screenshot 2025-12-23 at 01 43 09" src="https://github.com/user-attachments/assets/6ae1b567-9010-4f65-86ff-418f59bc0822" />


Objectives
	•	Analyse PetroChina’s daily stock performance relative to the market
	•	Compare arithmetic vs logarithmic returns
	•	Compute and interpret risk premiums
	•	Estimate and evaluate the Capital Asset Pricing Model (CAPM)
	•	Diagnose residual behaviour (normality, autocorrelation, heteroskedasticity)
	•	Extend the analysis using the Fama–French 3-factor model
	•	Assess whether PetroChina earns abnormal returns after controlling for risk



Project Journey & Methodology

1. Data Preparation
	•	Daily closing prices for PetroChina stock and the Hang Seng market index
	•	Risk-free rate approximated from a 10-year government bond yield, converted to a daily rate
	•	Data cleaned and aligned for consistent time-series analysis



2. Return Construction
	•	Arithmetic returns calculated for CAPM consistency
	•	Logarithmic returns calculated for robustness and statistical comparison
	•	Formal t-tests used to demonstrate that arithmetic and log returns are statistically different, driven by volatility effects  ￼



3. Risk Premium Analysis
	•	Stock and market excess returns computed as:
R_t - R_f
	•	Time-series plots show that PetroChina’s risk premium closely follows market movements but with greater volatility
	•	Both the stock and market exhibit negative average risk premiums over the sample period, highlighting challenging macroeconomic conditions



4. Descriptive Statistics & Correlation
	•	PetroChina exhibits:
	•	Higher average daily return
	•	Higher volatility than the market
	•	Moderate positive correlation (~0.54) between PetroChina and the market
	•	Near-zero correlation with the risk-free rate, consistent with theory  ￼

<img width="476" height="268" alt="Screenshot 2025-12-23 at 01 42 20" src="https://github.com/user-attachments/assets/5d0cd98b-5786-495d-8344-57062fc18790" />


5. CAPM Estimation

The CAPM was estimated using OLS:

R_{i,t} - R_{f,t} = \alpha + \beta (R_{m,t} - R_{f,t}) + \varepsilon_t

Key findings:
	•	Beta ≈ 0.76, positive and highly significant
	•	Alpha statistically insignificant, implying no abnormal excess return
	•	R² ≈ 29%, indicating meaningful explanatory power from the market factor
	•	PetroChina has lower systematic risk than the market (β < 1)



6. Diagnostic Testing
	•	Residual normality rejected (Shapiro–Wilk test): heavy tails and leptokurtosis
	•	Mild first-order autocorrelation, statistically significant but economically negligible
	•	Evidence of heteroskedasticity, common in daily financial returns
	•	Interpretation carefully distinguishes statistical significance vs economic relevance  ￼



7. Fama–French 3-Factor Extension

The model estimated:

R_{i,t} - R_{f,t} = \alpha + \beta_{MKT}(MKT-RF) + \beta_{SMB}SMB + \beta_{HML}HML + \varepsilon_t

Results:
	•	Factor loadings on SMB and HML are economically small and statistically weak
	•	R² ≈ 0.8%, substantially lower than CAPM
	•	Conclusion: CAPM outperforms the Fama–French model for PetroChina in this sample, suggesting limited relevance of size and value factors

<img width="499" height="205" alt="Screenshot 2025-12-23 at 01 43 37" src="https://github.com/user-attachments/assets/996de3c7-5e79-48c3-b81e-90e2e4e15fd8" />


Tools & Technologies

Programming Language
	•	Python – used for:
	•	Return calculations (arithmetic & log)
	•	Risk premium computation
	•	Valuation-related financial metrics
	•	Regression modelling (CAPM, Fama–French)
	•	Statistical testing and diagnostics

Libraries
	•	pandas – data manipulation
	•	numpy – numerical computation
	•	matplotlib / seaborn – visualisation
	•	statsmodels – econometric modelling and hypothesis testing



Repository Structure

├── data/                 # Raw and processed financial data
├── notebook/
│   └── PetroChina_Project.ipynb   # Full Python analysis
├── report/
│   └── PetroChina_Report.pdf      # Written analytical report
├── figures/              # Plots and visual outputs
└── README.md




Key Takeaways
	•	PetroChina’s returns are positively linked to market movements, but with lower systematic risk
	•	No evidence of persistent abnormal returns after controlling for risk
	•	CAPM provides stronger explanatory power than the Fama–French model for this stock
	•	Python enables transparent, reproducible, and extensible financial modelling, replacing spreadsheet-based analysis with scalable code



Academic & Practical Relevance

This project demonstrates:
	•	Applied financial econometrics
	•	Real-world asset pricing model implementation
	•	Strong alignment between theory, empirical evidence, and interpretation
	•	Industry-relevant Python skills for finance, consulting, and data analytics roles

