# Fixed-Income Portfolio Risk Analytics

A Python and Power BI project analyzing a simulated fixed-income portfolio, with a focus on bond valuation, interest-rate risk, credit exposure, historical yield movements, and stress testing.

The project combines historical Canadian government benchmark yield data from the Bank of Canada with simulated government and corporate bonds to evaluate portfolio-level and bond-level risk.

## Dashboard Preview

![Fixed-Income Portfolio Risk Dashboard](Portfolio_analytics.png)

## Project Overview

This project evaluates the risk characteristics of a simulated five-bond fixed-income portfolio using Python for financial calculations and Power BI for interactive visualization.

The analysis focuses on understanding how interest-rate movements affect bond valuations, measuring portfolio sensitivity to changes in yields, examining credit exposure, and identifying which holdings contribute most to potential portfolio losses.

### Key Objectives

- Calculate bond prices and market values using discounted cash flows.
- Measure interest-rate sensitivity using Macaulay and modified duration.
- Calculate convexity to account for the curvature of the bond price-yield relationship.
- Analyze government and corporate bond exposure.
- Examine historical Canadian benchmark yield movements.
- Perform interest-rate stress testing using historical yield changes.
- Identify individual bonds contributing most to estimated portfolio losses.
- Build a Power BI dashboard to communicate portfolio risk metrics.

## Technologies Used

| Technology | Application |
|---|---|
| Python | Financial calculations and data analysis |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| SciPy | Scientific computing |
| Requests | Retrieving Bank of Canada data through its API |
| SQL | Not used in the current analysis |
| Power BI | Portfolio risk dashboard |
| Jupyter Notebook | Development environment |

## Data Sources

### Bank of Canada Valet API

Historical Canadian government benchmark bond yields were retrieved through the Bank of Canada's Valet API.

**Dataset:** Canadian benchmark bond yields

**API endpoint:** https://www.bankofcanada.ca/valet/observations/group/bond_yields_benchmark/json

**Date range:** January 2020 – December 2026

**Maturities included:**
- 2-year
- 3-year
- 5-year
- 7-year
- 10-year
- Long-term

The historical dataset contains 1,726 observations across six benchmark maturities.

### Simulated Bond Portfolio

The portfolio consists of five simulated bonds:

| Bond ID | Bond Type | Maturity | Coupon Rate | Credit Spread |
|---|---|---:|---:|---:|
| GOV-2Y | Government | 2 Years | 3.00% | 0 bps |
| GOV-5Y | Government | 5 Years | 3.25% | 0 bps |
| GOV-10Y | Government | 10 Years | 3.50% | 0 bps |
| CORP-5Y | Corporate | 5 Years | 4.25% | 100 bps |
| CORP-10Y | Corporate | 10 Years | 4.75% | 125 bps |

Each bond has an assumed face value of $1 million, resulting in a total initial face value of $5 million.

Corporate credit spreads are illustrative assumptions rather than observed market spreads.

## Methodology

### 1. Bond Valuation

Bond prices were calculated using the present value of expected coupon payments and principal repayment.

The model assumes:
- Semiannual coupon payments.
- Fixed coupon rates.
- Bullet maturity structure.
- Market yields based on the latest available benchmark yields, adjusted for assumed corporate credit spreads.

Market values were calculated by multiplying each bond's face value by its calculated price per $100 of face value.

### 2. Interest-Rate Risk

Two duration measures were calculated:

- **Macaulay Duration:** Measures the present-value-weighted average timing of a bond's cash flows.
- **Modified Duration:** Estimates the percentage change in bond price resulting from a change in yield.

Convexity was also calculated to account for the nonlinear relationship between bond prices and yields.

The duration-convexity approximation was used to estimate bond price changes:

\[
\frac{\Delta P}{P}
\approx -D_{\text{mod}}\Delta y
+\frac{1}{2}C(\Delta y)^2
\]

Where:
- \(D_{\text{mod}}\) = Modified duration
- \(C\) = Convexity
- \(\Delta y\) = Change in yield

### 3. Portfolio Exposure Analysis

The portfolio was analyzed across several dimensions:

- Government versus corporate exposure.
- Market-value-weighted portfolio allocation.
- Corporate credit spread exposure.
- Short-, medium-, and long-term maturity concentration.
- Market-value-weighted portfolio duration and convexity.

### 4. Historical Yield Analysis

Historical Canadian benchmark yields were examined to understand changes in interest-rate conditions between 2020 and 2026.

The analysis included:
- Historical yield trends across six maturities.
- Yield correlation analysis.
- Annual average yields.
- Annualized volatility of daily yield changes.
- Largest historical daily yield increases and decreases.

### 5. Historical Stress Testing

A historical interest-rate scenario was constructed by comparing annual average yields from 2021 and 2023.

The resulting yield changes were mapped to the corresponding portfolio bond maturities.

Duration and convexity were then used to estimate the impact of these historical yield changes on individual bond prices and portfolio market value.

Finally, loss contributions were calculated to identify which bonds accounted for the largest share of estimated portfolio losses.

## Key Results

### Portfolio Valuation

| Metric | Result |
|---|---:|
| Total Face Value | $5,000,000 |
| Total Market Value | $4,904,724 |
| Number of Bonds | 5 |
| Government Exposure | 60.09% |
| Corporate Exposure | 39.91% |

### Portfolio Interest-Rate Risk

| Metric | Result |
|---|---:|
| Weighted Average Modified Duration | 5.41 |
| Weighted Average Convexity | 41.24 |

The portfolio's modified duration of 5.41 indicates an estimated price decline of approximately 5.41% for a one-percentage-point parallel increase in yields, before accounting for convexity.

### Interest-Rate Scenarios

| Scenario | Estimated Portfolio Impact |
|---|---:|
| Rates increase by 0.5 percentage points | -$130,074 |
| Rates increase by 1.0 percentage point | -$255,090 |
| Rates decrease by 1.0 percentage point | +$275,320 |

These estimates incorporate both modified duration and convexity.

### Historical Stress Test

The historical scenario compares annual average yields from 2021 and 2023.

The estimated portfolio impact was approximately:

| Metric | Result |
|---|---:|
| Estimated Portfolio Loss | $569,107 |
| Estimated Portfolio Loss (%) | 11.60% |
| Estimated Remaining Portfolio Value | $4,335,617 |

### Largest Contributors to Estimated Stress Loss

| Bond | Loss Contribution |
|---|---:|
| GOV-10Y | 25.65% |
| CORP-10Y | 24.25% |
| GOV-5Y | 19.23% |
| CORP-5Y | 18.76% |
| GOV-2Y | 12.11% |

The two 10-year bonds account for approximately 49.90% of the estimated total stress loss.

This highlights the importance of longer-duration holdings when assessing portfolio sensitivity to interest-rate movements.

## Power BI Dashboard

The Power BI dashboard summarizes the main portfolio risk metrics and historical analysis.

It includes:

- Portfolio Market Value
- Portfolio Modified Duration
- Portfolio Convexity
- Historical Stress Loss
- Portfolio Allocation by Bond Type
- Modified Duration by Bond
- Historical Stress Loss by Bond
- Canadian Benchmark Bond Yield Trends (2020–2026)

The dashboard provides a visual overview of portfolio composition, interest-rate sensitivity, and estimated stress-test impacts.

## Repository Structure

```text
fixed-income-portfolio-risk-analytics/
│
├── Fixed Income.ipynb
│
├── Portfolio_Dashboard.pbix
│
├── dashboard_preview.png
│
├── portfolio_risk_analysis.csv
├── portfolio_exposure.csv
├── maturity_exposure.csv
├── stress_contributions.csv
├── historical_yields.csv
│
└── README.md
```

## Limitations and Assumptions

This project is an educational portfolio risk analysis using simulated bond holdings and publicly available historical benchmark yield data.

Important assumptions and limitations include:

- Bond characteristics, including coupon rates, face values, and corporate credit spreads, are simulated rather than sourced from actual securities.
- The portfolio is hypothetical and does not represent an actual institutional investment portfolio.
- Canadian benchmark bond yields are used as approximate reference yields rather than a complete zero-coupon spot yield curve.
- Corporate credit spreads are assumed to remain unchanged during interest-rate stress scenarios.
- Stress-test estimates use duration and convexity approximations rather than full bond repricing.
- Large yield movements may reduce the accuracy of duration-convexity approximations.
- The historical stress scenario compares annual average yields across two years rather than reproducing a specific point-in-time market event.

## Conclusion

This project demonstrates how fixed-income portfolio risk can be evaluated through bond valuation, duration and convexity analysis, credit exposure measurement, historical yield analysis, and interest-rate stress testing.

By combining Python-based financial calculations with Power BI visualization, the project provides insight into portfolio sensitivity to changing interest-rate environments and identifies the holdings contributing most to estimated portfolio losses.

**Data source:** Bank of Canada Valet API  
**Tools:** Python, Pandas, NumPy, Matplotlib, SciPy, Power BI  
**Project Type:** Fixed-Income Portfolio Risk Analytics
