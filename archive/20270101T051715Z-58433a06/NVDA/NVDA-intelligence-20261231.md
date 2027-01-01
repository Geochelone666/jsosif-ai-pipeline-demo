# NVDA Intelligence Report

- ticker: **NVDA**
- Report as_of: **2026-12-31**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/NVDA/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVDA/key-statistics/
- AI analysis snapshot as_of: **2026-12-31**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-01T05:21:21.659031+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 1, 'ai': 8, 'unknown': 0, 'irrelevant': 15})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261231T045607Z-fd6afa06/NVDA** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 2}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 7 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 37.5%; oldest publication 2026-12-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 134.8500 |
| Return 1D (%) | -1.3317 |
| Return 1W (%) | -4.9214 |
| Return 1M (%) | -11.4615 |
| Return YTD (%) | -27.4093 |
| Return 1Y (%) | -27.4093 |
| Annualized volatility (%) | 55.0839 |
| Beta vs SPY | 2.4981 |
| Max drawdown (%) | -50.0876 |
| Sharpe (rf=0) | -0.3228 |
| Downside deviation (rf=0, %) | 34.2914 |
| Sortino (rf=0) | -0.5185 |
| Historical VaR 95% (1D, %) | 4.4975 |
| Historical ES 95% (1D, %) | 6.4650 |
| Correlation vs SPY | 0.7205 |
| Tracking error vs SPY (%) | 45.0063 |
| P/E (trailing) | 14.48 |
| P/B | 12.17 |
| EV/EBITDA | 13.15 |
| Revenue growth (%) | 103.20 |
| Forward P/E (estimate) | 8.10 |
| Gross margin (%) | 74.92 |
| Operating margin (%) | 66.08 |
| Return on equity (%) | 117.36 |
| Free cash flow yield (%) | 2.39 |
| MA50 | 160.8153 |
| Close vs MA50 (%) | -16.1460 |
| MA200 | 196.6997 |
| Close vs MA200 (%) | -31.4437 |
| RSI (14, Wilder) | 42.5765 |
| MACD (12,26) | -5.4910 |
| MACD signal (9) | -7.9842 |
| MACD histogram | 2.4932 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVDA': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 134.8500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.3317 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.9214 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -11.4615 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -27.4093 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -27.4093 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 55.0839 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 34.2914 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.5185 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4975 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.4650 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7205 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 45.0063 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.4981 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.0876 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.3228 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.1037 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.9210 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.0820 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 117.3640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.3896 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 14.4844 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.5765 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.4932 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -16.1460 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -31.4437 -> Clearly below the moving-average trend level.

## TAILWINDS

### Fund Highlights Nvidia’s (NVDA) Unappreciated Free Cash Flow Growth Potential
- Summary: Highlights strong free cash flow growth potential, indicating robust future earnings.
- Date: 2026-12-31 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxQLUtJeWQ1V1N5bjVOQkgwVTR6UU1VRWU2Z3pMVzNZQms1c3RqekZJdllqMnIyNTF5MWJHUkprbldLTER5Rk5yTzVzQUMxTnUxZjY0MXRIMXdmclFsNVVsVVREb2Vjb1BKZkM2SDcyNGVWSEVodjBUa3JfSGZhQ0c4OHlTUC1WMUUzY1BRQ3VtRVRUMVVFa1NKX096SEoycXh3a0IxM3phODg4dw?oc=5>

### Strategy Increased NVIDIA Corp. (NVDA) Exposure as GPU and Software Moat Expands
- Summary: Strategy boosts exposure due to expanding GPU and software moat, signaling growth.
- Date: 2026-12-31 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPSEdzVzZBcy12TzNpdzFCQVcyQ0pBakJFREJrUS1Yd0JpdVBSWHZYd3FyQXhLc3MzZFVBaVV5cTROdHRXRTN3NDd1WTVCUHQyOVl0RWJWcU5ubWQyWUNMSjNYS1Y2TlNldTFPTFJBQkducDBrRnA2TnhMQ3hTQk5SRW1wVER1Q3djNk4zeWlvYjVBQk1LMjhyajFGYmx2OXFr?oc=5>

## HEADWINDS

### Nvidia Was the Worst-Performing Mag 7 This Year. How to Play NVDA Stock in 2027.
- Summary: Nvidia Was the Worst-Performing Mag 7 This Year. How to Play NVDA Stock in 2027.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxOWWVoT0VEOWMwemh5YkFXcXpfMDJaajdVTkI3TS1wMDdfR3ZqTkJrSHZ3c0MyU1VNay0xQjliTU1UakZxZXp1aWIxdWtjRFFUVXdYX2tCS0Fwa1pILXBpU0dKTmNGeGNSUGJ3bkVTSDhUaEtlbHE2a2VmdkZxdTd3QUlVbmJpZXktWTVvSDEzc0FOcHpZNkk1QW5EcnFkZnJHbEtVdjc2RXRld3dQbjA1UjR1TnRNQlJ2TEZoRWl4OA?oc=5>

### Nvidia lost the stock market crown. History says that usually ends in a rebound: Chart of the Day
- Summary: Lost market crown, but historical trend suggests potential rebound.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi5wFBVV95cUxQdElwTi0tYlFDSElLVHdmSDhUX0ExTlRFakRIa3BCdG1TdkwzWkw2aFJmS0dFOEUwcWNSUHZVYVowLUIxc2ZOWjV1S1ZnSmVJNkozd09FUkNyd0dNN2k0ZHJBNFFTU0RWb3VYd2ZaS2JaVVFNS3NXX0ZidWtFVDdNbXpyVXJ5N21nVlVXMV93bjQ4Ri15MTdNY3FGa2VaRE5UN1B6QWpsSHlSd041WVlGQl9nT2dGU2ppVVN0Wm0xS1NxV1Y5NVVGRnY5U09jNjNRQUhqQ2NqckFGUVpXM3h0bWNoTVl6V00?oc=5>

## CATALYSTS

### One Nvidia Supplier Just Made a Move That Could Boost NVDA Stock in 2027
- Summary: Supplier action may positively influence NVDA’s 2027 stock performance.
- Date: 2026-12-27 | Impact: medium | Horizon: long | Confidence: 0.3
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPUUc3V3F5dS14MFJtRk96SFZBVnYxYjN0ZVpLS1pkOXM2bjJwUXBzZHJURUxtVjRpR0kwV0oyRnlwVTBaQnR3X3Q3aGNTODlTTHNLdDJJRUFXckhDb1JKUGZySFlHaWtNeHNfVklEemlWSnY1aTlFV2N3NHFaSVIyU3FMMW10NkNGN2o2SVl4dS1nTW1jNVVTd1p3?oc=5>

### Nvidia (NVDA) Rose $39.52 a Share When Jensen Huang Returned as CEO, Then Gave Back $30.12
- Summary: Shares surged after CEO return, then declined after a $30.12 buyback announcement.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.4
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxPUjQ0QXNIUzBpbnVLc0pwaEp3blowUGF0RmJCTEkwalJQb0RiOHk1cVNMSXNEZkxrWnhPVzBJVXRYZXp0UWM4UVA0UVNHMUc3NTM3N29INDc0NENERmlrWE1OdHp2ZE54dFJlTi01T2hCMWItalNrQl9FX2RLWTFWRTdtUDBoU09vdEV4T0JtU2U?oc=5>

### NVIDIA Is Down 27% in 2026 as the Megaspeed Chip Probe Hangs Over the Stock. What Will It Take to Get NVDA Stock Back to $175?
- Summary: NVIDIA shares fall 27% in 2026 amid regulatory probe, questioning recovery to $175.
- Date: 2026-12-31 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi-gFBVV95cUxPaUJpVVl6Z3RWbVpvajhhdG1oUlRsdTJIRVl5djVia2V0WnZ6RDdyTlZ4MGlNd2ZHa0ZaX0RybmhFN1l6dXA2dU5YMHNQX2JSdDBUWi1vUUgxS1B5aWl4aUxWMTM5WTNjUzJiTGljZWdNeGdqaElPOHc3YkRHOG5sOXJ6aGhrazl2TGZoVTJYZmxJZ2JCazZpMTRtMlVmN0RkLUdkelVuZ3pHRmk4Q1pXanBudG0wSE1QclZTN29MMm1oazN5X3hBUDE1eVlUWk9pdlZPelFkTEZtd2VUUDhBWlBvdzFaS25PX2ZWN2N2VGxoU3JZWmFwcnFn?oc=5>

### Nvidia Stock Outlook 2027: How High Could NVDA Go?
- Summary: Speculation on NVIDIA's 2027 stock potential, no concrete event.
- Date: 2026-12-31 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxPNDdrMlBvRU4ya29NY3NRNUVteTVjSnZwWE53UXdzSWl2UFJ4TnA3bkhrbkdmdDBHUFJLUGZCQ2ZTcUFidWpxbGpxYlJ6eWh0VVBvUFBMNHU1SGpLc3NvUEQ1MW1sU3hxQWF4QVVqbURpQk9iSXFSRVVqTWhKbFZ3dzF0VDE?oc=5>

### Nvidia Stock (NVDA) Is Set to Finish 2026 Down Nearly 27% as Leadership Turmoil and Order Cancellations Hit Stock
- Summary: Projected 27% decline in 2026 due to leadership issues and order cancellations.
- Date: 2026-12-31 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPZUVZNGZJWmo4NHN6ZkNuUzQtMDdPa2JoQW9HQUtJeVowQ2NQWlBXbXZ1ZEFuejZIcEN3ZDEzRElodnFmYjhQajFDUG5RQUd2bVpaOUxiSDh2UkNWZnR2dkoyOXpISGlyN0xQM0Iza08wQ2UydFNFT2RLclBwaG5WeEFBYnVZaEJyc2Nmd2VyMnFzeTFEVXEzWHJBcTZMSlNURjU5TUJuVXFiVmlEQV9JZmQ1V2VOdUtDRVZwY0Rvank?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVDA** | **14.48** | **12.17** | **13.15** | **103.20** | **3,236,400,201,728.00 USD** | **-27.41** |
| AMD | 99.65 | 11.18 | 68.05 | 44.70 | 771,872,915,456.00 USD | 117.77 |
| AVGO | 41.55 | 16.45 | 29.42 | 96.70 | 1,850,681,327,616.00 USD | 12.60 |
| INTC | N/A | 2.57 | 16.09 | 20.90 | 295,088,783,360.00 USD | 50.46 |

Peers fetched as_of: 2026-12-31; NVDA reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-31

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-12-09
- Revenue (latest available single quarter): 115,844,000,000.00 USD; period 2026-07-27/2026-10-25; fiscal year/reporting period 2027/Q3
- Net income (latest available single quarter): 65,287,000,000.00 USD; period 2026-07-27/2026-10-25; fiscal year/reporting period 2027/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQLUtJeWQ1V1N5bjVOQkgwVTR6UU1VRWU2Z3pMVzNZQms1c3RqekZJdllqMnIyNTF5MWJHUkprbldLTER5Rk5yTzVzQUMxTnUxZjY0MXRIMXdmclFsNVVsVVREb2Vjb1BKZkM2SDcyNGVWSEVodjBUa3JfSGZhQ0c4OHlTUC1WMUUzY1BRQ3VtRVRUMVVFa1NKX096SEoycXh3a0IxM3phODg4dw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPSEdzVzZBcy12TzNpdzFCQVcyQ0pBakJFREJrUS1Yd0JpdVBSWHZYd3FyQXhLc3MzZFVBaVV5cTROdHRXRTN3NDd1WTVCUHQyOVl0RWJWcU5ubWQyWUNMSjNYS1Y2TlNldTFPTFJBQkducDBrRnA2TnhMQ3hTQk5SRW1wVER1Q3djNk4zeWlvYjVBQk1LMjhyajFGYmx2OXFr?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxOWWVoT0VEOWMwemh5YkFXcXpfMDJaajdVTkI3TS1wMDdfR3ZqTkJrSHZ3c0MyU1VNay0xQjliTU1UakZxZXp1aWIxdWtjRFFUVXdYX2tCS0Fwa1pILXBpU0dKTmNGeGNSUGJ3bkVTSDhUaEtlbHE2a2VmdkZxdTd3QUlVbmJpZXktWTVvSDEzc0FOcHpZNkk1QW5EcnFkZnJHbEtVdjc2RXRld3dQbjA1UjR1TnRNQlJ2TEZoRWl4OA?oc=5
- https://news.google.com/rss/articles/CBMi5wFBVV95cUxQdElwTi0tYlFDSElLVHdmSDhUX0ExTlRFakRIa3BCdG1TdkwzWkw2aFJmS0dFOEUwcWNSUHZVYVowLUIxc2ZOWjV1S1ZnSmVJNkozd09FUkNyd0dNN2k0ZHJBNFFTU0RWb3VYd2ZaS2JaVVFNS3NXX0ZidWtFVDdNbXpyVXJ5N21nVlVXMV93bjQ4Ri15MTdNY3FGa2VaRE5UN1B6QWpsSHlSd041WVlGQl9nT2dGU2ppVVN0Wm0xS1NxV1Y5NVVGRnY5U09jNjNRQUhqQ2NqckFGUVpXM3h0bWNoTVl6V00?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPUUc3V3F5dS14MFJtRk96SFZBVnYxYjN0ZVpLS1pkOXM2bjJwUXBzZHJURUxtVjRpR0kwV0oyRnlwVTBaQnR3X3Q3aGNTODlTTHNLdDJJRUFXckhDb1JKUGZySFlHaWtNeHNfVklEemlWSnY1aTlFV2N3NHFaSVIyU3FMMW10NkNGN2o2SVl4dS1nTW1jNVVTd1p3?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPUjQ0QXNIUzBpbnVLc0pwaEp3blowUGF0RmJCTEkwalJQb0RiOHk1cVNMSXNEZkxrWnhPVzBJVXRYZXp0UWM4UVA0UVNHMUc3NTM3N29INDc0NENERmlrWE1OdHp2ZE54dFJlTi01T2hCMWItalNrQl9FX2RLWTFWRTdtUDBoU09vdEV4T0JtU2U?oc=5
- https://news.google.com/rss/articles/CBMi-gFBVV95cUxPaUJpVVl6Z3RWbVpvajhhdG1oUlRsdTJIRVl5djVia2V0WnZ6RDdyTlZ4MGlNd2ZHa0ZaX0RybmhFN1l6dXA2dU5YMHNQX2JSdDBUWi1vUUgxS1B5aWl4aUxWMTM5WTNjUzJiTGljZWdNeGdqaElPOHc3YkRHOG5sOXJ6aGhrazl2TGZoVTJYZmxJZ2JCazZpMTRtMlVmN0RkLUdkelVuZ3pHRmk4Q1pXanBudG0wSE1QclZTN29MMm1oazN5X3hBUDE1eVlUWk9pdlZPelFkTEZtd2VUUDhBWlBvdzFaS25PX2ZWN2N2VGxoU3JZWmFwcnFn?oc=5
- https://news.google.com/rss/articles/CBMisgJBVV95cUxOXzF0QVdfV1NkQWZMR3VXcmhmUk9NR0JGZk9oeGtpRnJEbG9SSUlEVG5keklMUDl6U0wwd0dNUFZoVVVpRnpnMzNMaVREMGlYd1lZaU1XTThuVXFCZ01HUHlZWFdKZWxJNzRRRFBXbnFUdm9qN1NuRUVsSk1CajVEUFJzZVlQaDY2ckZjUThucVdYblNjRnFDSXVuaEJ2eklhS0tJWTRGaklRTHRSWDJCWWlWUTd5NFdzcDFQazJncVBjMHhZLU9qYi0tUHNtcHMzUWJiZDh1QURBNFBtTGRtTjh0cmZsRFhDcHhRZlJsclNmWF94T1RnbThTUVQzejdITXc5Y3docXZVSTIwMjFLNXBRRHhJOVNYbTZlQUttdGZpRmNTTmJhWEtUVjVkckd4Q2c?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxPNDdrMlBvRU4ya29NY3NRNUVteTVjSnZwWE53UXdzSWl2UFJ4TnA3bkhrbkdmdDBHUFJLUGZCQ2ZTcUFidWpxbGpxYlJ6eWh0VVBvUFBMNHU1SGpLc3NvUEQ1MW1sU3hxQWF4QVVqbURpQk9iSXFSRVVqTWhKbFZ3dzF0VDE?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPZUVZNGZJWmo4NHN6ZkNuUzQtMDdPa2JoQW9HQUtJeVowQ2NQWlBXbXZ1ZEFuejZIcEN3ZDEzRElodnFmYjhQajFDUG5RQUd2bVpaOUxiSDh2UkNWZnR2dkoyOXpISGlyN0xQM0Iza08wQ2UydFNFT2RLclBwaG5WeEFBYnVZaEJyc2Nmd2VyMnFzeTFEVXEzWHJBcTZMSlNURjU5TUJuVXFiVmlEQV9JZmQ1V2VOdUtDRVZwY0Rvank?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
