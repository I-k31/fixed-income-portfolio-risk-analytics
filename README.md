# Fixed-Income Portfolio Risk Analytics

A Python and Power BI project analyzing a simulated fixed-income portfolio, with a focus on bond valuation, interest-rate risk, government and corporate exposure, historical yield movements, and portfolio stress testing.

The project combines historical Canadian government benchmark yield data from the Bank of Canada with simulated government and corporate bonds to evaluate portfolio-level and bond-level interest-rate risk.

## Dashboard Preview

### Portfolio Risk Dashboard
![Fixed-Income Portfolio Risk Dashboard](Portfolio_analytics%20(Page%201%20of%20Dashboard).png)

### Advanced Risk Analysis Dashboard
![Advanced Risk Analysis Dashboard](Advanced%20Risk%20Analysis%20Dashboard%20(Page%202%20of%20Dashboard).png)

## Key Findings

- **Portfolio market value:** $4,904,724
- **Weighted modified duration:** 5.4071
- **Historical stress loss:** $569,107 (11.60%) under the 2021–2023 yield-shift scenario
- **Historical one-day VaR:** $25,406 at 95% confidence and $38,526 at 99% confidence
- **Monte Carlo one-day VaR:** $24,679 at 95% confidence and $34,451 at 99% confidence
- **Monte Carlo one-day Expected Shortfall:** $30,811 at 95% confidence and $39,353 at 99% confidence
- **Repricing validation:** The duration-convexity approximation had an average absolute error of $0.0044 and a maximum absolute error of $0.0142 per $100 face value compared with full repricing across the tested scenarios.

## Project Objectives

- Construct and value a simulated fixed-income portfolio.
- Measure interest-rate sensitivity using modified duration and convexity.
- Analyze government and corporate exposure and assumed credit spreads.
- Evaluate portfolio losses under historical yield shocks.
- Estimate one-day portfolio VaR using historical and Monte Carlo approaches.
- Calculate Expected Shortfall to assess losses beyond VaR thresholds.
- Apply Principal Component Analysis (PCA) to identify major patterns in yield movements.
- Validate the duration-convexity approximation against full bond repricing.
- Build an interactive Power BI dashboard to communicate portfolio risk results.

## Methodology

### 1. Data Collection and Portfolio Construction

Historical Canadian government benchmark yields were retrieved from the Bank of Canada Valet API. The dataset contains 1,726 observations from January 2020 to December 2026 across six maturities: 2Y, 3Y, 5Y, 7Y, 10Y, and Long-Term.

A simulated portfolio of five government and corporate bonds was constructed, each with $1 million in face value. Bond terms include coupon rates, maturities, and assumed corporate credit spreads.

Bond prices were calculated using discounted semiannual coupon and principal cash flows.

### 2. Duration and Convexity Analysis

Modified duration and convexity were calculated for each bond and aggregated at the portfolio level.

The duration-convexity approximation was used to estimate the percentage change in bond prices resulting from changes in yields:

\[
\frac{\Delta P}{P}\approx-D_{\mathrm{mod}}\Delta y+\frac{1}{2}C(\Delta y)^2
\]

Parallel yield shocks were applied to evaluate the portfolio's sensitivity to interest-rate changes.

### 3. Historical Stress Testing

Historical changes in benchmark yields were used to construct a stress scenario based on the change in annual average yields between 2021 and 2023.

The resulting maturity-specific yield changes were applied to the portfolio using the duration-convexity approximation. Bond-level loss contributions were then calculated to identify which holdings contributed most to the portfolio's stress loss.

### 4. Historical Value at Risk (VaR)

Historical VaR was estimated using daily changes in the 2Y, 5Y, and 10Y benchmark yields.

Historical daily yield changes were applied to the portfolio using the duration-convexity approximation to estimate daily profit and loss. The 5th and 1st percentiles of the resulting loss distribution were used to calculate one-day VaR at 95% and 99% confidence levels, respectively.

### 5. Monte Carlo Simulation and Expected Shortfall

A Monte Carlo simulation was performed using 10,000 scenarios of correlated daily yield changes across the 2Y, 5Y, and 10Y maturities.

The simulation used historical yield-change means and covariance estimates to model the relationship and volatility between maturities. Simulated yield changes were applied using the duration-convexity approximation to generate a distribution of portfolio profit and loss.

One-day VaR was calculated at 95% and 99% confidence levels. Expected Shortfall (ES) was calculated as the average loss beyond each corresponding VaR threshold.

### 6. Principal Component Analysis (PCA)

PCA was applied to historical yield changes across the six benchmark maturities to identify the main factors driving yield movements.

The analysis examined the proportion of variance explained by each principal component and interpreted the main components in terms of level, slope, and curvature movements in the yield curve.

### 7. Model Validation: Full Repricing vs. Duration-Convexity

The duration-convexity approximation was compared against full bond repr
