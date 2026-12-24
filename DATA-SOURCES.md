# The Investment Lab: Data Sources, Assumptions and Corrections

This file lists the formulas behind each simulation, which numbers are classroom assumptions, and what was corrected in December 2026.

Each figure has one of three labels:

- **Published figure**: checked against the source named.
- **Standard formula**: textbook finance, with a reference.
- **Teaching assumption**: a rounded or stylised number chosen for the lesson. It is not market data and should not be used for investment decisions.

## 1. Historical market falls (Crash Survival Simulator)

| Event | Figure used | Source |
|---|---|---|
| Dot-com bust | Nasdaq Composite fell about 78% from March 2000 (5,048) to October 2002 (about 1,114) | Widely reported index levels; see [Stock market downturn of 2002](https://en.wikipedia.org/wiki/Stock_market_downturn_of_2002) for the index series |
| Global financial crisis | S&P 500 fell 56.8% from 9 October 2007 to 9 March 2009 | [Federal Reserve Bank of Atlanta, Notes from the Vault, September 2009](https://www.atlantafed.org/cenfis/publications/notesfromthevault/0909) |
| COVID-19 crash | S&P 500 fell about 34% in 33 days, from 19 February to 23 March 2020 | [Reuters, 18 August 2020](https://www.investing.com/news/stock-market-news/say-goodbye-to-the-shortest-bear-market-in-sp-500-history-2270085) |

**Important:** the month-by-month paths in the Crash Survival Simulator and the Portfolio Battleground are **stylised teaching data**. They are shaped to resemble each crisis (a long slide in 2000–02, a sharp fall and recovery in 2020) but they are not historical index or sector returns. The Crash Survival Simulator also adds small random variation, so two runs can differ slightly.

## 2. Standard formulas

### Bond prices and duration (Bond Duration Race)

- Price of a bond with annual coupon C, face value 100, maturity T and yield y:
  P = Σ C / (1 + y)^t + 100 / (1 + y)^T
- The 3-month T-bill is treated as a zero-coupon instrument: P = 100 / (1 + y)^0.25.
- Macaulay duration = Σ t × (cash flow at t) / (1 + y)^t ÷ P. Durations shown are calculated at the 6% base yield.
- Price change when the rate moves = P(new yield) ÷ P(6%) − 1. The simulator reprices each bond exactly, so convexity is included.
- Coupons (6% to 9%) and the 6% base yield are teaching assumptions.

| Bond | Coupon | Macaulay duration at 6% | Price change if yields rise 1 point |
|---|---|---|---|
| 3-month T-bill | zero | 0.25 years | −0.23% |
| 1-year | 6% | 1.00 | −0.93% |
| 5-year | 7% | 4.40 | −4.04% |
| 10-year | 8% | 7.45 | −6.71% |
| 20-year | 8.5% | 11.37 | −9.93% |
| 30-year | 9% | 13.64 | −11.66% |

References: F. R. Macaulay, *Some Theoretical Problems Suggested by the Movements of Interest Rates, Bond Yields and Stock Prices in the United States since 1856*, NBER, 1938; Z. Bodie, A. Kane and A. J. Marcus, *Investments*, McGraw-Hill (chapters on bond prices and duration).

### Portfolio risk and the efficient frontier (Frontier Sculptor, Portfolio Battleground)

- Two-asset portfolio return: R = w × Ra + (1 − w) × Rb
- Two-asset portfolio variance: σ² = w²σa² + (1 − w)²σb² + 2w(1 − w)σaσbρ
- The frontier is traced by combining pairs of assets in 5% steps and keeping the highest return at each level of risk.
- Portfolio value over time: V(t+1) = V(t) × (1 + Σ weight × asset return).

Reference: H. Markowitz, "Portfolio Selection", *Journal of Finance* 7(1), 1952, pp. 77–91.

**Teaching assumptions (Frontier Sculptor):** expected annual return and volatility for each asset class (for example large-cap equity 14% and 22%; government bonds 7% and 5%; gold 8% and 14%; cryptocurrency 25% and 55%) and a single correlation of 0.2 between any two assets. These are rounded classroom inputs, not forecasts or historical estimates.

### Behavioural finance (Bias Detective, Investor Archetype Quiz)

- The eight biases covered are anchoring, availability, chasing past performance, familiarity and home bias, loss aversion, overconfidence, representativeness and self-attribution.
- The scenarios and scoring were written for classroom discussion. The archetype result is a reflection exercise, **not** a validated psychometric test.

References: D. Kahneman and A. Tversky, "Prospect Theory: An Analysis of Decision under Risk", *Econometrica* 47(2), 1979, pp. 263–291; Z. Bodie, A. Kane and A. J. Marcus, *Investments*, McGraw-Hill (chapter on behavioural finance).

## 3. Corrections made in December 2026

| Where | Before | After |
|---|---|---|
| Bond Duration Race | Price change was multiplied by 100 twice: a 1-point rate rise showed the 30-year bond losing about 1,745% | Each bond is repriced exactly; the 30-year bond loses about 11.7% |
| Bond Duration Race | Durations were fixed numbers that did not match the coupons (for example 18.5 years for a 30-year 9% bond) | Durations are calculated from coupon, maturity and yield (13.64 years) |
| Bond Duration Race | T-bill shown with a 5.5% coupon | Treated as zero-coupon |
| Frontier Sculptor | Correlation between assets was random on every redraw, so the frontier changed each time | Fixed correlation of 0.2, stated above |
| Bias Detective | Described as "the AI detective"; no AI is used | Described as a rule-based simulator |
| Bias Detective | "9 cognitive biases" | 8, matching the scenarios |
| Crash stories | "Gold surged 25% … one of the strongest negative correlations ever observed" | Gold rose over the period; low correlation with equities |
| Landing page | Promotional wording ("never-before-seen") | Neutral description |

## Report an error

If you find a formula or figure that is wrong, open an issue in this repository or email rahulsharma.rs1988@gmail.com.
