# T Intelligence Report

- ticker: **T**
- Report as_of: **2026-12-02**
- Market data as_of: **2026-12-02**
- Quant sources: https://finance.yahoo.com/quote/T/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/T/key-statistics/
- AI analysis snapshot as_of: **2026-12-02**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-03T23:43:45.731752+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 18, 'rule': 6, 'ai': 7, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/T** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 18 unique headlines; 8 named publishers; 0 exact duplicates; 18 HTTPS source links; largest publisher share 22.22%; oldest publication 2026-11-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 23.0500 |
| Return 1D (%) | 1.2297 |
| Return 1W (%) | 0.3483 |
| Return 1M (%) | 7.5093 |
| Return YTD (%) | -2.7787 |
| Return 1Y (%) | -5.3692 |
| Annualized volatility (%) | 28.8013 |
| Beta vs SPY | -0.3235 |
| Max drawdown (%) | -28.8854 |
| Sharpe (rf=0) | -0.0470 |
| Downside deviation (rf=0, %) | 21.9669 |
| Sortino (rf=0) | -0.0616 |
| Historical VaR 95% (1D, %) | 2.8546 |
| Historical ES 95% (1D, %) | 4.6484 |
| Correlation vs SPY | -0.1686 |
| Tracking error vs SPY (%) | 34.6537 |
| P/E (trailing) | 12.24 |
| P/B | 1.45 |
| EV/EBITDA | 7.47 |
| Revenue growth (%) | 5.30 |
| Forward P/E (estimate) | 8.82 |
| Gross margin (%) | 59.74 |
| Operating margin (%) | 22.59 |
| Return on equity (%) | 11.61 |
| Free cash flow yield (%) | 7.76 |
| MA50 | 22.7449 |
| Close vs MA50 (%) | 1.3414 |
| MA200 | 24.1545 |
| Close vs MA200 (%) | -4.5725 |
| RSI (14, Wilder) | 57.8489 |
| MACD (12,26) | 0.1460 |
| MACD signal (9) | -0.0120 |
| MACD histogram | 0.1580 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'T': 294, 'SPY': 294}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 23.0500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.2297 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.3483 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 7.5093 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -2.7787 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -5.3692 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 28.8013 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.9669 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0616 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.8546 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.6484 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1686 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.6537 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.3235 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.8854 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0470 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.8181 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 59.7420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 22.5930 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.6130 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.7574 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 12.2406 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 57.8489 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.1580 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.3414 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -4.5725 -> Slightly below the moving-average trend level.

## TAILWINDS

### AT&T (NYSE:T) Stock Price Up 1.1% - Here's What Happened
- Summary: AT&T (NYSE:T) Stock Price Up 1.1% - Here's What Happened
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPSHBMOHJ2VUpPeTFfVGg1ZlR5WmIzZWdaMnRpVkF4YmxSSl9vYnRldlZUQVNqcUpQY1l4U0VDSkl1OWcya1IwLUJ0MFFRZTVNeE1XVkdQMGlvZTVSVUJ1bUVMRGptbUdhbXViUUxLVWhiZ2gzUDVheFItQzEtd0FMcWJUOXJDcGlGTURrZ25SZXl0TjNLb1ZfQk0tSmdDcmF3VmFjSk1mOEpsRkRB?oc=5>

### AT&T: 9.67 Times Earnings And A Debt Load The FCF Can Handle (NYSE:T)
- Summary: AT&T’s strong earnings multiple and manageable debt suggest a solid financial position, potentially boosting investor confidence.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQN0xPOXg4WTVKX2RGNnd2NTZkaWdIelNDQjgzUzdvbUQ0bk5rRWtOLVpVNk95eGNyVG1sSGU1M0ctYjc1dVg1eGVpaGNVZnhTS2R3VHFjcWlDTG12YzhUcHZwdW1sSjJLUk1zX0NyQkpwSEY0ZDBLNTEyRzc3SWpOazZqVzBNVGFoWWhSaG9BSndPU00?oc=5>

### Should You Buy AT&T Stock For Its Cash?
- Summary: Question about buying AT&T stock for its cash dividends.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxOVnpBNG5hWTNILUh6NmJRQTFrMHpmVU5MZlBfTlBXbXl4SEMxU2ZjWkl5VTVjbnd5WEVpUGZINXRZamFpWWstNmtLT0VYTXl0YXc0endVNUszb0JLSFlzY01kMU5nSUozUnlzWkk4WnV3cElJeUItMFluVmJ3dmdhdVRtOWFPUDR6?oc=5>

## HEADWINDS

### AT&T downgraded by Arete with a new price target
- Summary: AT&T downgraded by Arete with a new price target
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQWDZDeFVQZm9HQzhtbVVCVklOUEtmZHVtYmVYblpmZk5aei1fZ2ZzMVFKek9QRkhPaUVva1dxU0dGbmhVQXdkQWhpRlNsdURsc09CQmVaSng3NWlDTW4tZ2JsRnQ1VUZyOU1ocDJCeUgtZzlfRmJtc0xvZWR3aEw1ZnRNejZxWHNLd2tJT01KbzlTREls?oc=5>

### AT&T (NYSE:T) Stock Falls 1.5% Following Analyst Downgrade
- Summary: AT&T (NYSE:T) Stock Falls 1.5% Following Analyst Downgrade
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxPalkyM3BJNzB0Qy1ZXzR3U0xLd2l3YUlqUHh3aTFPVFp1SjdKblNJcEhSeXFxbS1CR1RKeDhqdlVJZVJRLXRZeE5QMEdpbzBxTkVJZjItelR4Qmh2cFNuUVFxcjd5Q04ydEtyUVl5S1VYSmdZdnB5UkZIYWdTYURtY29SUUphNEJqdUd0ZU1uVXFQV1BaZ0pNdDBjdEhWUUF2bGRhM0VobFJtX0JkdWFoc2RGdw?oc=5>

### AT&T (T) Stock Could Trade Below Fair Value Even Now
- Summary: AT&T stock may be undervalued, suggesting potential downside risk for investors.
- Date: 2026-11-25 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQdUxaQ2tPUG0zNGxhVUpYbHdIbEEyZ25RdXNvOTBMZzN5aVhjbER6SWdueVNHa3NOQXRkNFhkc2RwU0tzMVBORG9QamFOeEVYNEZTTjE3OVhtUmUzWTVBcUt5MjZOUFB6OVVNc2tZazNrY0JPUC1CTmtlUTdpTDNGb0xDeFpwNjA3RF9PYk04cw?oc=5>

### AT&T (T) Faces SpaceX Fears On Downgrade, Is The Stock Still Cheap?
- Summary: Downgrade concerns create headwinds for AT&T stock.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxPcmJieFZMbnBNYUNYNXN6RVowaWE3RTRVSnJ5UThXUDZjcmNSQnE1TjI4RHpXYmc1TEczcTlfdmJQYjYwUFc5WHAxMUx0M2w2bkZEQVN1NUpwNWM4U2luejVfTzVzWTZLLU9pQkRKU0dYZlBBTGVMUThOV1NKUVRSSmpLdzN6Zkd1bXVQUmJuT3l2VUcxb2RVMjhVa0IyYko1MXRCeUNCdmJuYW1scWRVelJaYVRFSm_SAbwBQVVfeXFMTXdJbnRCYUN0Zlg0aTBwVkt5ajJNS19zNzM5Rkk4V1NfZXJ3UHU3TUNJZWpIM25lYUdXYW94b01nVU9YWmM0QUJBZEVWYlpQVThWUnl6SFlWSExfQk93RHVGWElyQnFuQXg2dWN3VEZlOGdfOEJaRWhOV2xjV1k1Y3BNaEFXWVhsWTZESEpZbkhVc2xhZ3dCQW5CNzBmYXI4WE13M1JONmd3T2JMWk5wcDFGYkZxcU5PVmtyY0U?oc=5>

## CATALYSTS

### AT&T Is A Black Friday Bargain With A Nice Dividend Yield
- Summary: AT&T Is A Black Friday Bargain With A Nice Dividend Yield
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQSkh6WmF3elNMeThXSWR3UEVwc05Ebk5fNlYyaDRiVXF1UTdTSDNOaHZIU2Z2SGNQdGRoLUVyQkVHMzdnQzBKakZxemMwdlNyN1NBMDdicndUSTVwYVFUcXYxTXpwbW8xMjRZQUpnUlVINFMybmtMNW9Lc1M3WGV1eE1vYjU3Y2hIanhGR3h2U3ROLUlldnRiRTVaSQ?oc=5>

### AT&T (T) granted Sanders 23,876 stock units. She acquired 227 deferred units via payroll and a company match.
- Summary: AT&T (T) granted Sanders 23,876 stock units. She acquired 227 deferred units via payroll and a company match.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPWEJnLUpPdEpTNHdHNVRLbXhqMGNfemZER21oUnlTX0loalluZUVJOWdJeFpVR1FpbkJxeHlBMmFNQlgweTlYZHlsZHNCblZfM1g4eUJOaF9ZUXlHU1BZelZOQWhBSGF3Q2Vrd24tal90bGYtUW1YQW00ODM1eDVqWFlDTWhsbS02dTJEMUFCWGFYamZuRlBQTXlvcUMzWjVI?oc=5>

### AT&T (T) CFO Desroches acquired 1,939.032 deferred stock units via payroll deductions and a partial company match.
- Summary: AT&T (T) CFO Desroches acquired 1,939.032 deferred stock units via payroll deductions and a partial company match.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQb2N4ZXBEV0VVT1hPTVlCckZHSFJzWmVxcndOaGE5dmFUVnU3Q2hHZXVhMkdzRXNJU2p4NmdkQmlaeU5UWXl4U2QwT1VwOFJGNmpTYW1yRjNvYTFQUUVSTGhxOFpJVlVIREI3LW1xaENkRkk5U2hEaklDaUNDZnNQZ3ZXQkc5ZDlTY2FsNjNOX0lfRTRqTGVqSTByd0hjVGFm?oc=5>

### With a partial company match, AT&T (T) officer Lori Lee acquired 389.612 stock units via payroll.
- Summary: Insider acquisition signals confidence in AT&T.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNUWhXeHJ0eUpiZmJXOUlVZ3lmNjNQYWRPeW5ORUdLNU5TSFFGMXVFTzR4Z3dFN2Z4aTA4SUJtZXJQOVdHbUpEbEdBZGxzZWQwWm4wNExlaTRpM1ktZWdXUi14WkNjY0VLMVppaG1ka1BoSHVpZ2V5QVlYRkVlQmNvT1pjNDFIeUwtSEJud09mQXR6bUc1UTVOU0xfSUlWM2Nw?oc=5>

## RISKS

### AT&T (NYSE:T) Stock Rating Cut to "Sell" at Arete Research
- Summary: Arete Research downgrades AT&T to Sell, signaling negative outlook.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxNV05MVERhUFpoLU43bmpoanFUTFVlZ2hJVS1LT25pZUNFOGR0bDZsbVN2WU5rVERFNFdlOU5XU012NC0zWTJkUWwtVFN3anVkdkxINlRwaFhRb1JIV09zV3R4RDYwN1FrdHlQbXd5YTFpR2dsU3ljSkdmOWx3elhTcklIXzJaYTlXOTVZQUtDWjg2dDRqV04xenQ3d3BqaEFXS2pwUm9uX1JQbFNvTGZxVlFRM1RBdw?oc=5>

### The 540 stock units AT&T (T) director Luczo acquired pay out in cash after he leaves the board.
- Summary: Insider sale may signal concerns about AT&T.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOMTh6VldXRkh3bFZaMk94Y3FNaXg2V0VMa1ZVSjh5bWVUTlJ6SWxPNWtUZ1Jqei1VTEpNNVVVRldUdHRZb2JVYmdvTEZWMkVPX3NOaWdvN0wzVm1iR09WN3YzRTdzRWpydTZ3TVB0eTh4eUM2UGt5UGhtQW45U2Q3a0dpbDdlWjNSSVhYUkFpUk9rV05pVDVGczN4TjlyY3pE?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **T** | **12.24** | **1.45** | **7.47** | **5.30** | **154,197,868,544.00 USD** | **-5.37** |
| VZ | 12.04 | 1.85 | 7.49 | 1.50 | 196,578,295,808.00 USD | 25.59 |
| TMUS | 16.27 | 3.18 | 8.41 | 7.40 | 178,720,473,088.00 USD | -15.45 |
| BCE | 11.36 | 1.32 | 7.32 | 2.20 | 19,601,692,672.00 USD | -3.38 |

Peers fetched as_of: 2026-12-02; T reuses existing data (market data as_of: 2026-12-02); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-02

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 32,322,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 891,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/732717/000073271726000372/t-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMirAFBVV95cUxPSHBMOHJ2VUpPeTFfVGg1ZlR5WmIzZWdaMnRpVkF4YmxSSl9vYnRldlZUQVNqcUpQY1l4U0VDSkl1OWcya1IwLUJ0MFFRZTVNeE1XVkdQMGlvZTVSVUJ1bUVMRGptbUdhbXViUUxLVWhiZ2gzUDVheFItQzEtd0FMcWJUOXJDcGlGTURrZ25SZXl0TjNLb1ZfQk0tSmdDcmF3VmFjSk1mOEpsRkRB?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQN0xPOXg4WTVKX2RGNnd2NTZkaWdIelNDQjgzUzdvbUQ0bk5rRWtOLVpVNk95eGNyVG1sSGU1M0ctYjc1dVg1eGVpaGNVZnhTS2R3VHFjcWlDTG12YzhUcHZwdW1sSjJLUk1zX0NyQkpwSEY0ZDBLNTEyRzc3SWpOazZqVzBNVGFoWWhSaG9BSndPU00?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxOVnpBNG5hWTNILUh6NmJRQTFrMHpmVU5MZlBfTlBXbXl4SEMxU2ZjWkl5VTVjbnd5WEVpUGZINXRZamFpWWstNmtLT0VYTXl0YXc0endVNUszb0JLSFlzY01kMU5nSUozUnlzWkk4WnV3cElJeUItMFluVmJ3dmdhdVRtOWFPUDR6?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxQWDZDeFVQZm9HQzhtbVVCVklOUEtmZHVtYmVYblpmZk5aei1fZ2ZzMVFKek9QRkhPaUVva1dxU0dGbmhVQXdkQWhpRlNsdURsc09CQmVaSng3NWlDTW4tZ2JsRnQ1VUZyOU1ocDJCeUgtZzlfRmJtc0xvZWR3aEw1ZnRNejZxWHNLd2tJT01KbzlTREls?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxPalkyM3BJNzB0Qy1ZXzR3U0xLd2l3YUlqUHh3aTFPVFp1SjdKblNJcEhSeXFxbS1CR1RKeDhqdlVJZVJRLXRZeE5QMEdpbzBxTkVJZjItelR4Qmh2cFNuUVFxcjd5Q04ydEtyUVl5S1VYSmdZdnB5UkZIYWdTYURtY29SUUphNEJqdUd0ZU1uVXFQV1BaZ0pNdDBjdEhWUUF2bGRhM0VobFJtX0JkdWFoc2RGdw?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxQdUxaQ2tPUG0zNGxhVUpYbHdIbEEyZ25RdXNvOTBMZzN5aVhjbER6SWdueVNHa3NOQXRkNFhkc2RwU0tzMVBORG9QamFOeEVYNEZTTjE3OVhtUmUzWTVBcUt5MjZOUFB6OVVNc2tZazNrY0JPUC1CTmtlUTdpTDNGb0xDeFpwNjA3RF9PYk04cw?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxPcmJieFZMbnBNYUNYNXN6RVowaWE3RTRVSnJ5UThXUDZjcmNSQnE1TjI4RHpXYmc1TEczcTlfdmJQYjYwUFc5WHAxMUx0M2w2bkZEQVN1NUpwNWM4U2luejVfTzVzWTZLLU9pQkRKU0dYZlBBTGVMUThOV1NKUVRSSmpLdzN6Zkd1bXVQUmJuT3l2VUcxb2RVMjhVa0IyYko1MXRCeUNCdmJuYW1scWRVelJaYVRFSm_SAbwBQVVfeXFMTXdJbnRCYUN0Zlg0aTBwVkt5ajJNS19zNzM5Rkk4V1NfZXJ3UHU3TUNJZWpIM25lYUdXYW94b01nVU9YWmM0QUJBZEVWYlpQVThWUnl6SFlWSExfQk93RHVGWElyQnFuQXg2dWN3VEZlOGdfOEJaRWhOV2xjV1k1Y3BNaEFXWVhsWTZESEpZbkhVc2xhZ3dCQW5CNzBmYXI4WE13M1JONmd3T2JMWk5wcDFGYkZxcU5PVmtyY0U?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQSkh6WmF3elNMeThXSWR3UEVwc05Ebk5fNlYyaDRiVXF1UTdTSDNOaHZIU2Z2SGNQdGRoLUVyQkVHMzdnQzBKakZxemMwdlNyN1NBMDdicndUSTVwYVFUcXYxTXpwbW8xMjRZQUpnUlVINFMybmtMNW9Lc1M3WGV1eE1vYjU3Y2hIanhGR3h2U3ROLUlldnRiRTVaSQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPWEJnLUpPdEpTNHdHNVRLbXhqMGNfemZER21oUnlTX0loalluZUVJOWdJeFpVR1FpbkJxeHlBMmFNQlgweTlYZHlsZHNCblZfM1g4eUJOaF9ZUXlHU1BZelZOQWhBSGF3Q2Vrd24tal90bGYtUW1YQW00ODM1eDVqWFlDTWhsbS02dTJEMUFCWGFYamZuRlBQTXlvcUMzWjVI?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQb2N4ZXBEV0VVT1hPTVlCckZHSFJzWmVxcndOaGE5dmFUVnU3Q2hHZXVhMkdzRXNJU2p4NmdkQmlaeU5UWXl4U2QwT1VwOFJGNmpTYW1yRjNvYTFQUUVSTGhxOFpJVlVIREI3LW1xaENkRkk5U2hEaklDaUNDZnNQZ3ZXQkc5ZDlTY2FsNjNOX0lfRTRqTGVqSTByd0hjVGFm?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNUWhXeHJ0eUpiZmJXOUlVZ3lmNjNQYWRPeW5ORUdLNU5TSFFGMXVFTzR4Z3dFN2Z4aTA4SUJtZXJQOVdHbUpEbEdBZGxzZWQwWm4wNExlaTRpM1ktZWdXUi14WkNjY0VLMVppaG1ka1BoSHVpZ2V5QVlYRkVlQmNvT1pjNDFIeUwtSEJud09mQXR6bUc1UTVOU0xfSUlWM2Nw?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxNV05MVERhUFpoLU43bmpoanFUTFVlZ2hJVS1LT25pZUNFOGR0bDZsbVN2WU5rVERFNFdlOU5XU012NC0zWTJkUWwtVFN3anVkdkxINlRwaFhRb1JIV09zV3R4RDYwN1FrdHlQbXd5YTFpR2dsU3ljSkdmOWx3elhTcklIXzJaYTlXOTVZQUtDWjg2dDRqV04xenQ3d3BqaEFXS2pwUm9uX1JQbFNvTGZxVlFRM1RBdw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOMTh6VldXRkh3bFZaMk94Y3FNaXg2V0VMa1ZVSjh5bWVUTlJ6SWxPNWtUZ1Jqei1VTEpNNVVVRldUdHRZb2JVYmdvTEZWMkVPX3NOaWdvN0wzVm1iR09WN3YzRTdzRWpydTZ3TVB0eTh4eUM2UGt5UGhtQW45U2Q3a0dpbDdlWjNSSVhYUkFpUk9rV05pVDVGczN4TjlyY3pE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
