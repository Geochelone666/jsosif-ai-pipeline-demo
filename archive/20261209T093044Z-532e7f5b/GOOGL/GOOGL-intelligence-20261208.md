# GOOGL Intelligence Report

- ticker: **GOOGL**
- Report as_of: **2026-12-08**
- Market data as_of: **2026-12-08**
- Quant sources: https://finance.yahoo.com/quote/GOOGL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/GOOGL/key-statistics/
- AI analysis snapshot as_of: **2026-12-08**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-09T09:46:34.004518+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 6, 'ai': 8, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/GOOGL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 15 named publishers; 0 exact duplicates; 21 HTTPS source links; largest publisher share 19.05%; oldest publication 2026-12-03

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 284.5500 |
| Return 1D (%) | -1.1121 |
| Return 1W (%) | -5.0705 |
| Return 1M (%) | -0.0037 |
| Return YTD (%) | -8.8423 |
| Return 1Y (%) | -9.0516 |
| Annualized volatility (%) | 34.5088 |
| Beta vs SPY | 1.2593 |
| Max drawdown (%) | -34.0273 |
| Sharpe (rf=0) | -0.1033 |
| Downside deviation (rf=0, %) | 24.4343 |
| Sortino (rf=0) | -0.1459 |
| Historical VaR 95% (1D, %) | 3.1808 |
| Historical ES 95% (1D, %) | 4.8274 |
| Correlation vs SPY | 0.5520 |
| Tracking error vs SPY (%) | 29.0414 |
| P/E (trailing) | 15.02 |
| P/B | 5.30 |
| EV/EBITDA | 18.34 |
| Revenue growth (%) | 24.70 |
| Forward P/E (estimate) | 18.47 |
| Gross margin (%) | 60.86 |
| Operating margin (%) | 33.32 |
| Return on equity (%) | 44.29 |
| Free cash flow yield (%) | -0.03 |
| MA50 | 308.8368 |
| Close vs MA50 (%) | -7.8640 |
| MA200 | 335.0827 |
| Close vs MA200 (%) | -15.0807 |
| RSI (14, Wilder) | 45.3776 |
| MACD (12,26) | -4.6790 |
| MACD signal (9) | -7.1204 |
| MACD histogram | 2.4414 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'GOOGL': 298, 'SPY': 298}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 284.5500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.1121 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -5.0705 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.0037 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -8.8423 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -9.0516 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.5088 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 24.4343 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.1459 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1808 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.8274 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5520 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.0414 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2593 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.0273 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.1033 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.4686 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 60.8570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 33.3210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 44.2860 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: -0.0332 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.0238 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 45.3776 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.4414 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -7.8640 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -15.0807 -> Clearly below the moving-average trend level.

## TAILWINDS

### Alphabet Stock Moves Higher: What's Happening?
- Summary: Alphabet Stock Moves Higher: What's Happening?
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxNSjV0UkxPajlzMHhjUlpubElhTGJaYjRtcm9nMVo0M21Od3MycG5YZFNQaVlRRGdtM01VZElOckVDMFNodHV6M0pkb3A4eDYyZ3FZOFhCN2g3UC11UGNRdzd1U2w4QTRMWDBQMmhDcG5HclJ5NjRic05JR01kVDhfaF9JSjNHalFPdE1YMGtEQmpvdzM5V0xyWjRWNTJoSXJJdUNBX3hUNA?oc=5>

### Alphabet (NASDAQ:GOOGL) Stock: Google Cloud Surges 103% as USD 0.22 Payout Nears Its December 7 Ex-Date
- Summary: Alphabet (NASDAQ:GOOGL) Stock: Google Cloud Surges 103% as USD 0.22 Payout Nears Its December 7 Ex-Date
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxQSlYxNWZaWUxmWUxzVEd3MTdDaDM1bU1WVTVOVjZNbGhwRm5EY0gxb19sRXN0dEkzdERmY1hCbjZ0TThlV29iX3pwNV9jSWI5OGlSdVJELWNnUEZWUDhvRnhkNlhWVmlfUENFQ2tFN0M2WGNXc2NudGdOR2MyVXZxQXgzYjNHWlZURnNieGtHNV9qcmhLVldNVVF6OU9sMG1uclFsWmNnVDVoUktONm45bGlkVlczSnJoTWp4eXRrWU5ob2RiaVdNdExiLUZWWERES2Nj?oc=5>

### Alphabet Stocks Rise 1.39% as YouTube Cuts Royalties on Fully AI-Made Music
- Summary: Alphabet Stocks Rise 1.39% as YouTube Cuts Royalties on Fully AI-Made Music
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxNcVZlNFBkYXlGN1JzdVBXYzdQYmVQUkh1X2E0WmZvU3FQYUhvVWhFWDUxdkdQSHlQRTlLMFBlUDd6SFVhWEZ5SE0ySlBrUm9YTzc4REJldzZKazJlZDU1LVZpVjdwaTM3UEF1M2dvaFlPaHluLXJRR2hYb2pJaEsxOWZiWW9DbURHRHE3ZWo5dDFDUi0zNHhEMU1nS1F3UnRsVlBEWmNxZEJETTVJZmFzU1dHNVVYUVBBc19pa2UyWFZYYWVrVEpWTTYwOHZRQ1U?oc=5>

### Alphabet (NASDAQ:GOOGL) Stock: December 7 Ex-Date for USD 0.22 Payout Lands After a 103% Cloud Revenue Jump
- Summary: Alphabet (NASDAQ:GOOGL) Stock: December 7 Ex-Date for USD 0.22 Payout Lands After a 103% Cloud Revenue Jump
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxPZjJ6MEdnZ2JfT0U4NnN0bF9rdExTNVZ6cTN0elE2cV9Cb05ncy1VcUtNQmhkeVRia3NfU3VJWmkwc2M3M2lRM0w2MHVpTTJWQ0NVRV8zZTEyd3h5YTFDZlE3UkFOLXg2bTNoVlkxTm5ZeXdhekh2MnhFNEhvTzNDVkw2ODlEMkxLTUpMM3BrcXJpMzg5OFU2Rm5DVjlXVzNEbDk2X0F3OHM2Q0hFaXdzUFFZLVpzdzJOWHRjQkNEM1o2VEYxVlhpQVoySndOcWJUM0pMbmVNY3d2RDVuY1E?oc=5>

### 1 Reason Alphabet Could Be the Best Quantum Computing Stock to Buy Before 2027
- Summary: Alphabet’s quantum computing prospects position it as a top buy before 2027.
- Date: 2026-12-06 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxNVi14dW9WT3R6dDllRl9TN2tISS1hMDZIU1VVZHA0UHRpeVdYQ3dZNkh5S1pueGNORFhZSVBVQ2pqNnNUSGphUTh1QVNoRERoSU1uazJvaFZ2aVUtc19LTGQ1RHFQaDBFWUVic2trNWk1OC1pT0hQcWZkai0zS0JvZWJpQVhwc2t4U0JTTnkzVXVsQWRlTTctbUExajU3MkNJT0prTlVLMThVZEFOOGh6MlBPS2hqMWNhRnBZaEVB?oc=5>

### Alphabet (GOOGL) Stock Looks Reasonable Given Its Cash Flow Outlook
- Summary: Positive cash flow outlook suggests reasonable valuation.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPWVZYU2RlV0xYVU1IVkZRU2dGY1FSbExyaU0wa2xRMHZCYlNXbHdCVDE4SlkyTURiQUxWV3RnYmZUN0k0Qk1SWkROS1FiQXJDTExtTnYtQmZDVFFLbWJORHhNSEhLMU5MUjNUSUxXcm92OFlHdlNzNzdjbEpoVFpGNURWYlFxaHh1MDZWWnR4eFM2T2gtNlltelhRMUlzY21Xa1dYNA?oc=5>

## HEADWINDS

### Google Cloud Doubled, the Stock Fell. Is Alphabet (GOOGL) a 2027 Buy-and-Hold?
- Summary: Google Cloud Doubled, the Stock Fell. Is Alphabet (GOOGL) a 2027 Buy-and-Hold?
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOdFVjRms5cHBhV1EtYVFTbnpYWWhDMU56TVNZOTZwQ29tMm0yamNodHlTUnAyNFlEdG4wUEZESnR4dm9hTzBBOWtMU3ExeWJ1ZkY2ak1CYVhwVzJqU05td1ZnSzhIenktemVxVlBtUlhkbnZDSzlncFZ0dHg5dmdLbTZvN29EYjUwZ0xaWF9IS0s1Q3lRejhRME5TZVY?oc=5>

### Google Stock (GOOGL) Falls 2.2% as AI Stocks Slide (Dec 4)
- Summary: Google Stock (GOOGL) Falls 2.2% as AI Stocks Slide (Dec 4)
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxQWUxNSEFnSU1ncDl6U0dIUGtTYlBob2J3WC1jOVhfcTZ1ZkVQanoxaTF6ZXdWTXU5X3dTaHZUNGhweUFSdE5XY0hPb3lNYmVUQ2xyQXlfS3ozUGkyNmx5MkNYUlh0QTMyTTlUdnlVMFpkVGFSS0c1ajFlLW1TVmVXYQ?oc=5>

### Alphabet Stock Is 29% Off Its High as Waymo Eyes a $140 Billion Valuation
- Summary: Stock price drop amid Waymo valuation concerns signals weakness.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxNb3hFVGwxXzlFcy1JUGF6czBzdGt1WWxVanJqcVdTWVpJN0QzVktfaWhIZG5zY1NhMThObzhsNXI5R19nWmxZU3k1WjlDc3RSMmNXbmxWVWNRSWduYUZ0THQwc1owMXZOZlphSkFjaFdmQ3lGRDU5OFFFNWxobXYyNXhnYjFaeG9sZ1BaSHhTN0w0aUVBTHBPNVh4U1k2QVlEQkxUb2FUZ2JaR2NrX0xuQUxIR0dUdw?oc=5>

### Alphabet Stock Forecast: AI Spending Weighs on GOOGL
- Summary: Projected AI spend expected to pressure Alphabet’s earnings.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQVWFpcjRlUFNnMklqdW1RaS1qT21DV2RCX1FrZDZFRUQ0TUM1MTVaLUlJT2xKSWQyeEV6TGZDNGtMb0l4R2t5SDRHRDhqdkZEYmY4dERKMnVyN3hiaS1BLUF5eWRUeDZuS3lWSm4yQUlkOHlhRktFZlVWS2ptcGw1ZklPVFFfM0hVS1hvUGVXVDRsQ2pvRnRTMG9UX3g?oc=5>

### Alphabet: The House Doesn't Always Win (Rating Downgrade) (NASDAQ:GOOG)
- Summary: Downgrade signals potential downside pressure on Alphabet’s valuation.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOU25PMmlMUGxRRkdLYm1QX1FLaFpibGJJanFTMU5pNWc4S0ZyZXlHNDhTUVV2N3JIWkgxQmJHZmNMeUV0bDdwT0RNODdXZHBBRTAzZ0pVVFlCRFc5T3FrNEdOclFLWVUwN3R1elZaeU1SMTUzajdaV3lWSG5RSkpibVcyRm5vNWVHTkxKdHYxeFJKX3lzcVhfcFV3?oc=5>

## CATALYSTS

### Alphabet (NASDAQ: GOOGL) stock performance following Brin’s AI expansion
- Summary: Alphabet's stock moved after Brin announced AI expansion, reflecting investor reaction.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQOW1wSVp6NnQtV3k5ZnQ3bTNtUXRoaFZGaEtjbWk5dmNKTzNfY1JzcVdldWdUSE9jWnVPUjgwV2x4bmtuMGlJZE51VWxoajRLb0t6SkNEM0NoRjVDcGx3QnNxZUt4cjQ1M1hhSGczVS1xZG5kTWhRT1ZCazVmSFFQSUFoS3gtWkljYnR5RHh4Qk1pTHc4TUdlSWx3OA?oc=5>

### What Is Alphabet (GOOGL) Turning Google Search Into By 2027?
- Summary: Speculation on Alphabet's future product direction for Google Search.
- Date: 2026-12-06 | Impact: medium | Horizon: medium | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQYVZ6ZF9tUTJhS3dTVkt0cFFBMXJ5V24zWjUybEtULWVpSXdQcTJVUXlPZFVKOFRRTEQyU2ktNFlicFR2LXVtYzhjX3B2UHBoZUloRHVUV0hEZDQwZWpyZWJ1OTkxTkppMVYwc1BoZF9jX3RiTnhtSE9NYmVhSnhyWVdDclp2dW5LTUxzWlM3SGpwd1hUTkdwOXR4YXdScW50bGc?oc=5>

### Google Wants to Know You "Extremely Well." That's Alphabet's Biggest Moat in the AI Agent Race.
- Summary: Analysis of Alphabet's AI agent strategy as a competitive moat.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNOHVOdTI4bWdaYldRVHg2cmgtS3AyQlRkYTNqYWV3NzZFY0xCWTlIUDBfTkRtVi1fcnF1UTJSMks4YXAteWRYMzZ2VkhvMjhtWk9VcDI2SzU3MmtTSW45VmtEcFNTRWZNVWpXMXpPVGluWl92WW9ORDRiRC1LOWtPcjJmaDFLMVZna1hNYlhrSVZRUTRkOUk5U0VjQ1Vfd1pSMmE3aEJRYk9VeGh6RXFrc01xZWc5ekx5eVZNekY2cjEzaGM?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **GOOGL** | **15.02** | **5.30** | **18.34** | **24.70** | **3,498,257,416,192.00 USD** | **-9.05** |
| META | 21.80 | 6.20 | 14.81 | 26.10 | 1,688,703,991,808.00 USD | -0.59 |
| MSFT | 24.89 | 7.53 | 17.55 | 18.80 | 3,541,403,697,152.00 USD | -2.07 |
| AMZN | 20.64 | 4.57 | 16.31 | 12.10 | 2,805,252,227,072.00 USD | 14.34 |

Peers fetched as_of: 2026-12-08; GOOGL reuses existing data (market data as_of: 2026-12-08); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-08

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-29
- Revenue (latest available single quarter): 127,577,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 26,468,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1652044/000165204426000084/goog-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMipwFBVV95cUxNSjV0UkxPajlzMHhjUlpubElhTGJaYjRtcm9nMVo0M21Od3MycG5YZFNQaVlRRGdtM01VZElOckVDMFNodHV6M0pkb3A4eDYyZ3FZOFhCN2g3UC11UGNRdzd1U2w4QTRMWDBQMmhDcG5HclJ5NjRic05JR01kVDhfaF9JSjNHalFPdE1YMGtEQmpvdzM5V0xyWjRWNTJoSXJJdUNBX3hUNA?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxQSlYxNWZaWUxmWUxzVEd3MTdDaDM1bU1WVTVOVjZNbGhwRm5EY0gxb19sRXN0dEkzdERmY1hCbjZ0TThlV29iX3pwNV9jSWI5OGlSdVJELWNnUEZWUDhvRnhkNlhWVmlfUENFQ2tFN0M2WGNXc2NudGdOR2MyVXZxQXgzYjNHWlZURnNieGtHNV9qcmhLVldNVVF6OU9sMG1uclFsWmNnVDVoUktONm45bGlkVlczSnJoTWp4eXRrWU5ob2RiaVdNdExiLUZWWERES2Nj?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxNcVZlNFBkYXlGN1JzdVBXYzdQYmVQUkh1X2E0WmZvU3FQYUhvVWhFWDUxdkdQSHlQRTlLMFBlUDd6SFVhWEZ5SE0ySlBrUm9YTzc4REJldzZKazJlZDU1LVZpVjdwaTM3UEF1M2dvaFlPaHluLXJRR2hYb2pJaEsxOWZiWW9DbURHRHE3ZWo5dDFDUi0zNHhEMU1nS1F3UnRsVlBEWmNxZEJETTVJZmFzU1dHNVVYUVBBc19pa2UyWFZYYWVrVEpWTTYwOHZRQ1U?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxPZjJ6MEdnZ2JfT0U4NnN0bF9rdExTNVZ6cTN0elE2cV9Cb05ncy1VcUtNQmhkeVRia3NfU3VJWmkwc2M3M2lRM0w2MHVpTTJWQ0NVRV8zZTEyd3h5YTFDZlE3UkFOLXg2bTNoVlkxTm5ZeXdhekh2MnhFNEhvTzNDVkw2ODlEMkxLTUpMM3BrcXJpMzg5OFU2Rm5DVjlXVzNEbDk2X0F3OHM2Q0hFaXdzUFFZLVpzdzJOWHRjQkNEM1o2VEYxVlhpQVoySndOcWJUM0pMbmVNY3d2RDVuY1E?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxNVi14dW9WT3R6dDllRl9TN2tISS1hMDZIU1VVZHA0UHRpeVdYQ3dZNkh5S1pueGNORFhZSVBVQ2pqNnNUSGphUTh1QVNoRERoSU1uazJvaFZ2aVUtc19LTGQ1RHFQaDBFWUVic2trNWk1OC1pT0hQcWZkai0zS0JvZWJpQVhwc2t4U0JTTnkzVXVsQWRlTTctbUExajU3MkNJT0prTlVLMThVZEFOOGh6MlBPS2hqMWNhRnBZaEVB?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPWVZYU2RlV0xYVU1IVkZRU2dGY1FSbExyaU0wa2xRMHZCYlNXbHdCVDE4SlkyTURiQUxWV3RnYmZUN0k0Qk1SWkROS1FiQXJDTExtTnYtQmZDVFFLbWJORHhNSEhLMU5MUjNUSUxXcm92OFlHdlNzNzdjbEpoVFpGNURWYlFxaHh1MDZWWnR4eFM2T2gtNlltelhRMUlzY21Xa1dYNA?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOdFVjRms5cHBhV1EtYVFTbnpYWWhDMU56TVNZOTZwQ29tMm0yamNodHlTUnAyNFlEdG4wUEZESnR4dm9hTzBBOWtMU3ExeWJ1ZkY2ak1CYVhwVzJqU05td1ZnSzhIenktemVxVlBtUlhkbnZDSzlncFZ0dHg5dmdLbTZvN29EYjUwZ0xaWF9IS0s1Q3lRejhRME5TZVY?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxQWUxNSEFnSU1ncDl6U0dIUGtTYlBob2J3WC1jOVhfcTZ1ZkVQanoxaTF6ZXdWTXU5X3dTaHZUNGhweUFSdE5XY0hPb3lNYmVUQ2xyQXlfS3ozUGkyNmx5MkNYUlh0QTMyTTlUdnlVMFpkVGFSS0c1ajFlLW1TVmVXYQ?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxNb3hFVGwxXzlFcy1JUGF6czBzdGt1WWxVanJqcVdTWVpJN0QzVktfaWhIZG5zY1NhMThObzhsNXI5R19nWmxZU3k1WjlDc3RSMmNXbmxWVWNRSWduYUZ0THQwc1owMXZOZlphSkFjaFdmQ3lGRDU5OFFFNWxobXYyNXhnYjFaeG9sZ1BaSHhTN0w0aUVBTHBPNVh4U1k2QVlEQkxUb2FUZ2JaR2NrX0xuQUxIR0dUdw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQVWFpcjRlUFNnMklqdW1RaS1qT21DV2RCX1FrZDZFRUQ0TUM1MTVaLUlJT2xKSWQyeEV6TGZDNGtMb0l4R2t5SDRHRDhqdkZEYmY4dERKMnVyN3hiaS1BLUF5eWRUeDZuS3lWSm4yQUlkOHlhRktFZlVWS2ptcGw1ZklPVFFfM0hVS1hvUGVXVDRsQ2pvRnRTMG9UX3g?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOU25PMmlMUGxRRkdLYm1QX1FLaFpibGJJanFTMU5pNWc4S0ZyZXlHNDhTUVV2N3JIWkgxQmJHZmNMeUV0bDdwT0RNODdXZHBBRTAzZ0pVVFlCRFc5T3FrNEdOclFLWVUwN3R1elZaeU1SMTUzajdaV3lWSG5RSkpibVcyRm5vNWVHTkxKdHYxeFJKX3lzcVhfcFV3?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQOW1wSVp6NnQtV3k5ZnQ3bTNtUXRoaFZGaEtjbWk5dmNKTzNfY1JzcVdldWdUSE9jWnVPUjgwV2x4bmtuMGlJZE51VWxoajRLb0t6SkNEM0NoRjVDcGx3QnNxZUt4cjQ1M1hhSGczVS1xZG5kTWhRT1ZCazVmSFFQSUFoS3gtWkljYnR5RHh4Qk1pTHc4TUdlSWx3OA?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQYVZ6ZF9tUTJhS3dTVkt0cFFBMXJ5V24zWjUybEtULWVpSXdQcTJVUXlPZFVKOFRRTEQyU2ktNFlicFR2LXVtYzhjX3B2UHBoZUloRHVUV0hEZDQwZWpyZWJ1OTkxTkppMVYwc1BoZF9jX3RiTnhtSE9NYmVhSnhyWVdDclp2dW5LTUxzWlM3SGpwd1hUTkdwOXR4YXdScW50bGc?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNOHVOdTI4bWdaYldRVHg2cmgtS3AyQlRkYTNqYWV3NzZFY0xCWTlIUDBfTkRtVi1fcnF1UTJSMks4YXAteWRYMzZ2VkhvMjhtWk9VcDI2SzU3MmtTSW45VmtEcFNTRWZNVWpXMXpPVGluWl92WW9ORDRiRC1LOWtPcjJmaDFLMVZna1hNYlhrSVZRUTRkOUk5U0VjQ1Vfd1pSMmE3aEJRYk9VeGh6RXFrc01xZWc5ekx5eVZNekY2cjEzaGM?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
