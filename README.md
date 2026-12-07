# fixed-income-portfolio-risk-analytics

# Fixed-Income Portfolio Risk Analytics

A Python and Power BI project analyzing a simulated fixed-income portfolio, with a focus on bond valuation, interest-rate risk, credit exposure, historical yield movements, and stress testing.

The project combines historical Canadian government benchmark yield data from the Bank of Canada with simulated government and corporate bonds to evaluate portfolio-level and bond-level risk.

## Dashboard Preview

![Fixed-Income Portfolio Risk Dashboard](dashboard_preview.png)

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
- **Modified Duration:** Estimates the
