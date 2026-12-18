# PFE Intelligence Report

- ticker: **PFE**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/PFE/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PFE/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T04:07:31.156096+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 4, 'ai': 7, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/PFE** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 13 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 19.05%; oldest publication 2026-12-11

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 26.0100 |
| Return 1D (%) | 2.0000 |
| Return 1W (%) | -7.2727 |
| Return 1M (%) | -8.6407 |
| Return YTD (%) | 11.4533 |
| Return 1Y (%) | 10.8302 |
| Annualized volatility (%) | 21.6159 |
| Beta vs SPY | 0.1984 |
| Max drawdown (%) | -15.9717 |
| Sharpe (rf=0) | 0.5854 |
| Downside deviation (rf=0, %) | 14.7550 |
| Sortino (rf=0) | 0.8576 |
| Historical VaR 95% (1D, %) | 2.1031 |
| Historical ES 95% (1D, %) | 2.8763 |
| Correlation vs SPY | 0.1450 |
| Tracking error vs SPY (%) | 24.8551 |
| P/E (trailing) | 37.70 |
| P/B | 1.67 |
| EV/EBITDA | 7.93 |
| Revenue growth (%) | -0.40 |
| Forward P/E (estimate) | 8.83 |
| Gross margin (%) | 74.90 |
| Operating margin (%) | 29.07 |
| Return on equity (%) | 4.47 |
| Free cash flow yield (%) | 8.77 |
| MA50 | 28.6354 |
| Close vs MA50 (%) | -9.1685 |
| MA200 | 26.4548 |
| Close vs MA200 (%) | -1.6814 |
| RSI (14, Wilder) | 31.7653 |
| MACD (12,26) | -0.5627 |
| MACD signal (9) | -0.2813 |
| MACD histogram | -0.2814 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PFE': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 26.0100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.0000 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -7.2727 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -8.6407 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 11.4533 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 10.8302 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 21.6159 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.7550 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.8576 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1031 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.8763 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1450 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.8551 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1984 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.9717 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5854 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.8340 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.8980 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 29.0660 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 4.4680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 8.7735 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 37.6957 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 31.7653 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.2814 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -9.1685 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -1.6814 -> Slightly below the moving-average trend level.

## TAILWINDS

### Pfizer Shares Edge Higher Overnight - Pfizer (NYSE:PFE)
- Summary: Pfizer Shares Edge Higher Overnight - Pfizer (NYSE:PFE)
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxQbWdVQ3Y5blpUZExnS0xrRnVMQU9fS0EwdnQtNG9jMEV0NnJMSl9sV1ZqWHc2eXl5Mm1WcG92Y3k2bHJ2Mm1kOE9zVm1SdGJiaE5Hc1Itb01ETTZJMTNPekd6dkxqbm9MdmY2eEgxd3pwZV9vQzV6TUxLbFhCU2NPWGNKUzFCd1JGMjFrNDNYcm02cXNjSS1QV0dqSk9zVUN2S0hxbjF0Q2lfMDhwaHl5RUtFVDVEc3c2?oc=5>

### Pfizer wins broader EU label for Talzenna plus Xtandi in prostate cancer
- Summary: Pfizer secured EU label extension for Talzenna and Xtandi, expanding prostate cancer treatment options.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNUmVmUHRrelhVRC1yT3ZOYXc2bEdNXzdHaFJZSHRYalB3S1JONnVEcWhhT2gzbzhOenAtX1NmZ29WNmlnMjdDd2VVQ0p3akdKTnB4WWN5NkR1aUxqTlNWcDNQajE1T0F4QTZhSW5nTGlpZDVLeWNLYWRoODcwSjRVRE02Mzg3Nk9icmlHQ2dGdHE?oc=5>

## HEADWINDS

### Pfizer stock drops nearly 5% on 2027 warning, dragging healthcare sector down
- Summary: Pfizer stock drops nearly 5% on 2027 warning, dragging healthcare sector down
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxNU3ZucDNtcEltQXdWZzc3b3g4OHc1TzZRblgxNmN2dHBqaUtNR3hVMS1taVUwV25ObEpWTk5xOHllSDRUYjdkVnFfSV81VE10Uzlob0txZzNnc2doNjF4eE5BZE5KYzNpdVdrM2htSWhUNnNKSTRrWDYyNUo1WUM5c3Q2QzVTS2Y5OTVqa2NrLW1TSWdzOEl4MEJlRWkzUHJWdUdmV0dCWWU5bkVmNnl3Slh0cWF1QWROS0M2VFBsVE45WXlNRFZJbktxMDhRZ2YxQkdJOS13?oc=5>

## CATALYSTS

### Pfizer (PFE) Stock Fair Value Edges Higher After Split Analyst Views
- Summary: Pfizer (PFE) Stock Fair Value Edges Higher After Split Analyst Views
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQdzdoa0k5dF92c2liblNoU1RramFPeFlFVkg3M2dTOFVLcWJXcF9DUEV1S3dOSkRsOFJfakk0SU9xQlpMUjdMNjlDOTFwX2FuN3k4N3RyOTBhSGQtMk5zeThnNXhKd01BM2pNQ01sQWpKd3pFSWt4SzVCUnJIVlZ6ellfQkNBZlo3c0VzZmJERmFNQThwckRr?oc=5>

### Pfizer (PFE) Stock Retains Dividend Appeal for 2027
- Summary: Pfizer (PFE) Stock Retains Dividend Appeal for 2027
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNMVNITGxybWF2MExvNzdVT2ZXdzF2RjJ1dzA2bVJJaEloWmxhN3I0X2ktU1lFWTVLYlVKNkxlYnJaS2lIaDlSQ1VfZzFxTF9mVmdYOUp0YXRkeDUzNUJXRjlwbHVWNFBjeGVWd2RHd0VJcmJjQzloN25jczZabXo3WGJPZGlONExNQjkya0dVTXg?oc=5>

### Pfizer Inc. (PFE) is Attracting Investor Attention: Here is What You Should Know
- Summary: Pfizer is drawing investor interest, suggesting a short-term positive market outlook.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPQmF4aXFGOF9TZDVVVFdWX3pWV2VpSWMxR1AzbEJuZENSaUdYaXc5dUVMU1lQUzNUekhxYlpTQU13U3BqaHNyVmtSdmdIc2RqaTloWDdzTmNuU2tsY2ZNblM4RFpKSVdwbHdLZ3UzRnRLOWM4X1FvWHVTM2JkNDk5cWJ4aVhXZnNWa2hzTm5TcVhmNVJpZ2U2YVlybnlPcXM1?oc=5>

### Pfizer 2027 earnings outlook trails consensus (PFE:NYSE)
- Summary: 2027 earnings forecast below consensus, raising concerns about future profitability.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeFdFcEJOVjF2Vnl6TzhkdnEzMmlRNVkyVmVQdkV0ZjlTVS12SVlHUlFlazlXNlZFNkVZSEpLZ1hndkxnSDNIWEFtdjh5Q09XaHRxNFdTUy0xQjJKRlczT2tQak9iSWxhUEs1cU1keUFGOFdEU1hSbmh1b2xpLUlrc3QwUlpVa0NxcTJR?oc=5>

### Pfizer (PFE) Stock Looks About Right After Fresh Cancer Trial Data
- Summary: Pfizer’s new cancer trial data suggests the stock is fairly valued.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxQeG4zbUVmZFRueEhFMDZ0SVFBUGp3YXItbm5zbmk5SmdseDVPVElQcERubVJKSTh0eDhlNDhtMkw0UUNkUUx1ZHpoQjB5d1JQaDJFWm5PZWxQYUozaEdWZFdNY0hYRE16dEM1aE1lQWl0VUY5enhGa1Fwdi1YUzJzaHJCblhJWEcwb2EzNlFGZi1QZllla1dldnpvTkt1TkQ2Qkk1S0tMM1FkSzA0Y01WbkxScXZvZk0tNXB4NElicW1DWFRyM2x2QnpRdTRlOHJScmfSAdcBQVVfeXFMUGZWVHBJSlY4a05zZThaaURyQjNpaU5RQ0lkTDJGR01wRlZnWFVXQlFsc080Wk9VekxMRjQ5ME5Xd0trSWNDX0NFd1MwQm9QSWl0MlRwT2ZEbUVOYzd6WVlDLVlaTS1DdDhTa19MMDc4M3B3azZESnkxdF9HYUFiR0VuM2xVd3Bwb3hQajZaM1g0Nm10VDAwUldWVFpzSkhjQXVJU1BSZjdpMVV0UG9nMC1zLU1sZ3h4cGdaT0lNdl9GRTNlNG9XeGNIZk1YSGdKLVc1dkx3bFk?oc=5>

### Pfizer Inc. (PFE) ELREXFIO: Phase III Trials and Expansion Opportunities in Multiple Myeloma - Slideshow
- Summary: Pfizer presented Phase III trial data for ELREXFIO, highlighting expansion prospects in multiple myeloma.
- Date: 2026-12-16 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxQaEFzNlVpMWI4cjRfXy05MDNoSXREOUpGckU1NmJoanhIM0Z2YWJCV2FTMzdJeUVnU3FTLWNNQVpENHNDYXNWd1lEdnhKT3RFM25KRl84VFVfSGs0YnlWVDB4SEVaQS1YR3BPMUhlTTJpTEVPZFl2WWgwSHFSNW5ub3BVdzRRMzhQQk9NSXNacWViSDg5T1N6SW5rZnJvdngwNmh2cWh3cHdOM0s2N0tfaHlYejJJZ0RaMXdIR2hkTkR4Rk9kUmYtbw?oc=5>

## RISKS

### Why Pfizer (PFE) Stock Is Down Today: Analysts Cut Price Targets
- Summary: Analysts lowered price targets, dampening investor sentiment.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQb0ozZlUxWGFrT1FBMFFjWVJBRngtaDVXT09xeXdXcXJNNkV0QTlFOE5McVJVbzg5dkdyOHJXOXc5aEZsaG9GUTJMQjE2LS14WmowUHJkaW1XcGxTc1p5dXJjZGRxcmJvM2NWQUxvaWtTc0xOX2dYR1pwcWg4TVkxR1hNd3NWV2t0Tk1JMnBvRjJDRmxtTWMyQnprTG02V0pJSmc?oc=5>

### Pfizer Down 9% After Issuing Dull 2027 Outlook: How to Play the Stock
- Summary: A weak 2027 outlook triggered a sharp stock decline.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxOUUllUUtwRHFZWm9YbXI2TmVZbW9xZ2U2OEtDRzZJcEs4NGtXRi1jOVdDWVB0SWJvMmFoSnpFUjZHaFJPRWVpVm91dVVtTVp6MW0zTXRVNHYwQkNxYXBKV0pnd3pPc1VPeUJZQnlTYTBjZVYzaGYxR0VVeXExcDJFR21BV3h2eEZLcEFiZElIQXNnblVBS2o2aVpWNDhEOVNiZWJNWkI0R2p0OXhCc1dhTGFEWmZlUE5qRzdsUWNacjY?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PFE** | **37.70** | **1.67** | **7.93** | **-0.40** | **148,253,196,288.00 USD** | **10.83** |
| MRK | 137.89 | 7.58 | 13.03 | 4.70 | 339,932,741,632.00 USD | 42.80 |
| JNJ | 38.38 | 7.47 | 18.44 | 5.90 | 608,856,899,584.00 USD | 22.79 |
| LLY | 43.01 | 29.32 | 26.35 | 38.60 | 1,180,237,168,640.00 USD | 27.95 |

Peers fetched as_of: 2026-12-17; PFE reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-17

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 16,583,000,000.00 USD; period 2026-06-29/2026-09-27; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,242,000,000.00 USD; period 2026-06-29/2026-09-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/78003/000007800326000127/pfe-20260927.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiuAFBVV95cUxQbWdVQ3Y5blpUZExnS0xrRnVMQU9fS0EwdnQtNG9jMEV0NnJMSl9sV1ZqWHc2eXl5Mm1WcG92Y3k2bHJ2Mm1kOE9zVm1SdGJiaE5Hc1Itb01ETTZJMTNPekd6dkxqbm9MdmY2eEgxd3pwZV9vQzV6TUxLbFhCU2NPWGNKUzFCd1JGMjFrNDNYcm02cXNjSS1QV0dqSk9zVUN2S0hxbjF0Q2lfMDhwaHl5RUtFVDVEc3c2?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNUmVmUHRrelhVRC1yT3ZOYXc2bEdNXzdHaFJZSHRYalB3S1JONnVEcWhhT2gzbzhOenAtX1NmZ29WNmlnMjdDd2VVQ0p3akdKTnB4WWN5NkR1aUxqTlNWcDNQajE1T0F4QTZhSW5nTGlpZDVLeWNLYWRoODcwSjRVRE02Mzg3Nk9icmlHQ2dGdHE?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxNU3ZucDNtcEltQXdWZzc3b3g4OHc1TzZRblgxNmN2dHBqaUtNR3hVMS1taVUwV25ObEpWTk5xOHllSDRUYjdkVnFfSV81VE10Uzlob0txZzNnc2doNjF4eE5BZE5KYzNpdVdrM2htSWhUNnNKSTRrWDYyNUo1WUM5c3Q2QzVTS2Y5OTVqa2NrLW1TSWdzOEl4MEJlRWkzUHJWdUdmV0dCWWU5bkVmNnl3Slh0cWF1QWROS0M2VFBsVE45WXlNRFZJbktxMDhRZ2YxQkdJOS13?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQdzdoa0k5dF92c2liblNoU1RramFPeFlFVkg3M2dTOFVLcWJXcF9DUEV1S3dOSkRsOFJfakk0SU9xQlpMUjdMNjlDOTFwX2FuN3k4N3RyOTBhSGQtMk5zeThnNXhKd01BM2pNQ01sQWpKd3pFSWt4SzVCUnJIVlZ6ellfQkNBZlo3c0VzZmJERmFNQThwckRr?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNMVNITGxybWF2MExvNzdVT2ZXdzF2RjJ1dzA2bVJJaEloWmxhN3I0X2ktU1lFWTVLYlVKNkxlYnJaS2lIaDlSQ1VfZzFxTF9mVmdYOUp0YXRkeDUzNUJXRjlwbHVWNFBjeGVWd2RHd0VJcmJjQzloN25jczZabXo3WGJPZGlONExNQjkya0dVTXg?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPQmF4aXFGOF9TZDVVVFdWX3pWV2VpSWMxR1AzbEJuZENSaUdYaXc5dUVMU1lQUzNUekhxYlpTQU13U3BqaHNyVmtSdmdIc2RqaTloWDdzTmNuU2tsY2ZNblM4RFpKSVdwbHdLZ3UzRnRLOWM4X1FvWHVTM2JkNDk5cWJ4aVhXZnNWa2hzTm5TcVhmNVJpZ2U2YVlybnlPcXM1?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeFdFcEJOVjF2Vnl6TzhkdnEzMmlRNVkyVmVQdkV0ZjlTVS12SVlHUlFlazlXNlZFNkVZSEpLZ1hndkxnSDNIWEFtdjh5Q09XaHRxNFdTUy0xQjJKRlczT2tQak9iSWxhUEs1cU1keUFGOFdEU1hSbmh1b2xpLUlrc3QwUlpVa0NxcTJR?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxQeG4zbUVmZFRueEhFMDZ0SVFBUGp3YXItbm5zbmk5SmdseDVPVElQcERubVJKSTh0eDhlNDhtMkw0UUNkUUx1ZHpoQjB5d1JQaDJFWm5PZWxQYUozaEdWZFdNY0hYRE16dEM1aE1lQWl0VUY5enhGa1Fwdi1YUzJzaHJCblhJWEcwb2EzNlFGZi1QZllla1dldnpvTkt1TkQ2Qkk1S0tMM1FkSzA0Y01WbkxScXZvZk0tNXB4NElicW1DWFRyM2x2QnpRdTRlOHJScmfSAdcBQVVfeXFMUGZWVHBJSlY4a05zZThaaURyQjNpaU5RQ0lkTDJGR01wRlZnWFVXQlFsc080Wk9VekxMRjQ5ME5Xd0trSWNDX0NFd1MwQm9QSWl0MlRwT2ZEbUVOYzd6WVlDLVlaTS1DdDhTa19MMDc4M3B3azZESnkxdF9HYUFiR0VuM2xVd3Bwb3hQajZaM1g0Nm10VDAwUldWVFpzSkhjQXVJU1BSZjdpMVV0UG9nMC1zLU1sZ3h4cGdaT0lNdl9GRTNlNG9XeGNIZk1YSGdKLVc1dkx3bFk?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxQaEFzNlVpMWI4cjRfXy05MDNoSXREOUpGckU1NmJoanhIM0Z2YWJCV2FTMzdJeUVnU3FTLWNNQVpENHNDYXNWd1lEdnhKT3RFM25KRl84VFVfSGs0YnlWVDB4SEVaQS1YR3BPMUhlTTJpTEVPZFl2WWgwSHFSNW5ub3BVdzRRMzhQQk9NSXNacWViSDg5T1N6SW5rZnJvdngwNmh2cWh3cHdOM0s2N0tfaHlYejJJZ0RaMXdIR2hkTkR4Rk9kUmYtbw?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQb0ozZlUxWGFrT1FBMFFjWVJBRngtaDVXT09xeXdXcXJNNkV0QTlFOE5McVJVbzg5dkdyOHJXOXc5aEZsaG9GUTJMQjE2LS14WmowUHJkaW1XcGxTc1p5dXJjZGRxcmJvM2NWQUxvaWtTc0xOX2dYR1pwcWg4TVkxR1hNd3NWV2t0Tk1JMnBvRjJDRmxtTWMyQnprTG02V0pJSmc?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxOUUllUUtwRHFZWm9YbXI2TmVZbW9xZ2U2OEtDRzZJcEs4NGtXRi1jOVdDWVB0SWJvMmFoSnpFUjZHaFJPRWVpVm91dVVtTVp6MW0zTXRVNHYwQkNxYXBKV0pnd3pPc1VPeUJZQnlTYTBjZVYzaGYxR0VVeXExcDJFR21BV3h2eEZLcEFiZElIQXNnblVBS2o2aVpWNDhEOVNiZWJNWkI0R2p0OXhCc1dhTGFEWmZlUE5qRzdsUWNacjY?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
