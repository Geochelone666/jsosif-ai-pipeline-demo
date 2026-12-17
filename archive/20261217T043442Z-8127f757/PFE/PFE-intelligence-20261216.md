# PFE Intelligence Report

- ticker: **PFE**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/PFE/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PFE/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:52:41.566774+00:00**
- AI status: **N/A: AI unavailable: Groq HTTP 429; check account limits and retry guidance**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 4, 'ai': 5, 'unknown': 13, 'irrelevant': 1})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/PFE** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 12 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 30.43%; oldest publication 2026-12-09

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 25.5000 |
| Return 1D (%) | -4.0993 |
| Return 1W (%) | -10.1163 |
| Return 1M (%) | -11.6424 |
| Return YTD (%) | 9.2680 |
| Return 1Y (%) | 6.5716 |
| Annualized volatility (%) | 21.6162 |
| Beta vs SPY | 0.1886 |
| Max drawdown (%) | -15.9717 |
| Sharpe (rf=0) | 0.4033 |
| Downside deviation (rf=0, %) | 14.8798 |
| Sortino (rf=0) | 0.5859 |
| Historical VaR 95% (1D, %) | 2.1031 |
| Historical ES 95% (1D, %) | 2.8763 |
| Correlation vs SPY | 0.1352 |
| Tracking error vs SPY (%) | 24.8340 |
| P/E (trailing) | 36.96 |
| P/B | 1.63 |
| EV/EBITDA | 7.81 |
| Revenue growth (%) | -0.40 |
| Forward P/E (estimate) | 8.66 |
| Gross margin (%) | 74.90 |
| Operating margin (%) | 29.07 |
| Return on equity (%) | 4.47 |
| Free cash flow yield (%) | 8.95 |
| MA50 | 28.6672 |
| Close vs MA50 (%) | -11.0481 |
| MA200 | 26.4516 |
| Close vs MA200 (%) | -3.5975 |
| RSI (14, Wilder) | 25.2218 |
| MACD (12,26) | -0.4662 |
| MACD signal (9) | -0.2109 |
| MACD histogram | -0.2553 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PFE': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 25.5000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -4.0993 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -10.1163 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -11.6424 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 9.2680 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 6.5716 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 21.6162 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.8798 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.5859 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1031 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.8763 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1352 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.8340 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1886 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.9717 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4033 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.6608 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.8980 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 29.0660 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 4.4680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 8.9490 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 36.9565 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 25.2218 -> Oversold momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.2553 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -11.0481 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -3.5975 -> Slightly below the moving-average trend level.

## TAILWINDS

### Pfizer Shares Edge Higher Overnight - Pfizer (NYSE:PFE)
- Summary: Pfizer Shares Edge Higher Overnight - Pfizer (NYSE:PFE)
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxQbWdVQ3Y5blpUZExnS0xrRnVMQU9fS0EwdnQtNG9jMEV0NnJMSl9sV1ZqWHc2eXl5Mm1WcG92Y3k2bHJ2Mm1kOE9zVm1SdGJiaE5Hc1Itb01ETTZJMTNPekd6dkxqbm9MdmY2eEgxd3pwZV9vQzV6TUxLbFhCU2NPWGNKUzFCd1JGMjFrNDNYcm02cXNjSS1QV0dqSk9zVUN2S0hxbjF0Q2lfMDhwaHl5RUtFVDVEc3c2?oc=5>

## HEADWINDS

### Pfizer stock drops nearly 5% on 2027 warning, dragging healthcare sector down
- Summary: Pfizer stock drops nearly 5% on 2027 warning, dragging healthcare sector down
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxNU3ZucDNtcEltQXdWZzc3b3g4OHc1TzZRblgxNmN2dHBqaUtNR3hVMS1taVUwV25ObEpWTk5xOHllSDRUYjdkVnFfSV81VE10Uzlob0txZzNnc2doNjF4eE5BZE5KYzNpdVdrM2htSWhUNnNKSTRrWDYyNUo1WUM5c3Q2QzVTS2Y5OTVqa2NrLW1TSWdzOEl4MEJlRWkzUHJWdUdmV0dCWWU5bkVmNnl3Slh0cWF1QWROS0M2VFBsVE45WXlNRFZJbktxMDhRZ2YxQkdJOS13?oc=5>

## CATALYSTS

### Pfizer (PFE) Stock Retains Dividend Appeal for 2027
- Summary: Pfizer (PFE) Stock Retains Dividend Appeal for 2027
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNMVNITGxybWF2MExvNzdVT2ZXdzF2RjJ1dzA2bVJJaEloWmxhN3I0X2ktU1lFWTVLYlVKNkxlYnJaS2lIaDlSQ1VfZzFxTF9mVmdYOUp0YXRkeDUzNUJXRjlwbHVWNFBjeGVWd2RHd0VJcmJjQzloN25jczZabXo3WGJPZGlONExNQjkya0dVTXg?oc=5>

### Pfizer (PFE) Stock Fair Value Edges Higher After Split Analyst Views
- Summary: Pfizer (PFE) Stock Fair Value Edges Higher After Split Analyst Views
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQdzdoa0k5dF92c2liblNoU1RramFPeFlFVkg3M2dTOFVLcWJXcF9DUEV1S3dOSkRsOFJfakk0SU9xQlpMUjdMNjlDOTFwX2FuN3k4N3RyOTBhSGQtMk5zeThnNXhKd01BM2pNQ01sQWpKd3pFSWt4SzVCUnJIVlZ6ellfQkNBZlo3c0VzZmJERmFNQThwckRr?oc=5>

### Pfizer 2027 earnings outlook trails consensus (PFE:NYSE)
- Summary: 2027 earnings forecast below consensus, raising concerns about future profitability.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeFdFcEJOVjF2Vnl6TzhkdnEzMmlRNVkyVmVQdkV0ZjlTVS12SVlHUlFlazlXNlZFNkVZSEpLZ1hndkxnSDNIWEFtdjh5Q09XaHRxNFdTUy0xQjJKRlczT2tQak9iSWxhUEs1cU1keUFGOFdEU1hSbmh1b2xpLUlrc3QwUlpVa0NxcTJR?oc=5>

### Pfizer Inc. (PFE) is Attracting Investor Attention: Here is What You Should Know
- Summary: Pfizer is drawing investor interest, suggesting a short-term positive market outlook.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPQmF4aXFGOF9TZDVVVFdWX3pWV2VpSWMxR1AzbEJuZENSaUdYaXc5dUVMU1lQUzNUekhxYlpTQU13U3BqaHNyVmtSdmdIc2RqaTloWDdzTmNuU2tsY2ZNblM4RFpKSVdwbHdLZ3UzRnRLOWM4X1FvWHVTM2JkNDk5cWJ4aVhXZnNWa2hzTm5TcVhmNVJpZ2U2YVlybnlPcXM1?oc=5>

### Pfizer, Inc. (PFE) Stock Forecasts
- Summary: Pfizer stock forecasts indicate potential short-term market movement.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxPSXlXUnJSRjN0M2hDd0VpMi1HbTdhMWlrVG1pSWVkYTNQRXhpQjF1M0dESXlac1Zfck1COFQwUHMyanJVUjBRZWFrbW1rYlZMVEZPYXA2Q3lydGZXWFZGNVBreGllbUJZd2NPaDFsbVlwcEJfRTRXQlFuQkh5eW1ZdDVTWTM0enNVVTlXVA?oc=5>

### Why Pfizer (PFE) Stock Is Down Today
- Summary: Pfizer shares are down today, showing a short-term negative market movement.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMifkFVX3lxTE85VW4xLWh5MHFpYkRXXzdhTm5rYk5PTVd0SEEwQVl4dnFNeHVyNGZraGl4VEZrNDk1UG9STjhYOGs4c3VObDk0Z0pZc0dPRFBJcWRVTDc4TEExYjBHT25tOWZYUDYtcHBOSVhvdFNBNkhUR0pRN2Y3dE5tODVldw?oc=5>

## RISKS

### Pfizer (PFE) Stock Slides as Market Rises: Facts to Know Before You Trade
- Summary: Pfizer shares fell while the broader market rose, indicating a short‑term negative market move for the company.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQeWNHekdTbnVhMXJXcU1QZkc0dVVoZkpBY2I4cXpqcHF1dlVmZUxRRG9WS1Nvb19mSXN5c3lsNnJSaW9FVVJqdnBkRHVYUDl0eGpXRzIxSk9iZTloMjFVZzVQSGlSQnA3Z1BCeDZNRkFyWTN2cnFzZHY4em52NF8tcUc0WXgxeXFrekp6cEtpS05XaGc0M01za1NXZw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PFE** | **36.96** | **1.63** | **7.81** | **-0.40** | **145,346,265,088.00 USD** | **6.57** |
| MRK | 134.27 | 7.38 | 12.73 | 4.70 | 331,008,540,672.00 USD | 40.34 |
| JNJ | 38.47 | 7.48 | 18.48 | 5.90 | 610,253,144,064.00 USD | 23.68 |
| LLY | 43.20 | 29.46 | 26.46 | 38.60 | 1,185,679,540,224.00 USD | 27.02 |

Peers fetched as_of: 2026-12-16; PFE reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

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
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxNU3ZucDNtcEltQXdWZzc3b3g4OHc1TzZRblgxNmN2dHBqaUtNR3hVMS1taVUwV25ObEpWTk5xOHllSDRUYjdkVnFfSV81VE10Uzlob0txZzNnc2doNjF4eE5BZE5KYzNpdVdrM2htSWhUNnNKSTRrWDYyNUo1WUM5c3Q2QzVTS2Y5OTVqa2NrLW1TSWdzOEl4MEJlRWkzUHJWdUdmV0dCWWU5bkVmNnl3Slh0cWF1QWROS0M2VFBsVE45WXlNRFZJbktxMDhRZ2YxQkdJOS13?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNMVNITGxybWF2MExvNzdVT2ZXdzF2RjJ1dzA2bVJJaEloWmxhN3I0X2ktU1lFWTVLYlVKNkxlYnJaS2lIaDlSQ1VfZzFxTF9mVmdYOUp0YXRkeDUzNUJXRjlwbHVWNFBjeGVWd2RHd0VJcmJjQzloN25jczZabXo3WGJPZGlONExNQjkya0dVTXg?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQdzdoa0k5dF92c2liblNoU1RramFPeFlFVkg3M2dTOFVLcWJXcF9DUEV1S3dOSkRsOFJfakk0SU9xQlpMUjdMNjlDOTFwX2FuN3k4N3RyOTBhSGQtMk5zeThnNXhKd01BM2pNQ01sQWpKd3pFSWt4SzVCUnJIVlZ6ellfQkNBZlo3c0VzZmJERmFNQThwckRr?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeFdFcEJOVjF2Vnl6TzhkdnEzMmlRNVkyVmVQdkV0ZjlTVS12SVlHUlFlazlXNlZFNkVZSEpLZ1hndkxnSDNIWEFtdjh5Q09XaHRxNFdTUy0xQjJKRlczT2tQak9iSWxhUEs1cU1keUFGOFdEU1hSbmh1b2xpLUlrc3QwUlpVa0NxcTJR?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPQmF4aXFGOF9TZDVVVFdWX3pWV2VpSWMxR1AzbEJuZENSaUdYaXc5dUVMU1lQUzNUekhxYlpTQU13U3BqaHNyVmtSdmdIc2RqaTloWDdzTmNuU2tsY2ZNblM4RFpKSVdwbHdLZ3UzRnRLOWM4X1FvWHVTM2JkNDk5cWJ4aVhXZnNWa2hzTm5TcVhmNVJpZ2U2YVlybnlPcXM1?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxPSXlXUnJSRjN0M2hDd0VpMi1HbTdhMWlrVG1pSWVkYTNQRXhpQjF1M0dESXlac1Zfck1COFQwUHMyanJVUjBRZWFrbW1rYlZMVEZPYXA2Q3lydGZXWFZGNVBreGllbUJZd2NPaDFsbVlwcEJfRTRXQlFuQkh5eW1ZdDVTWTM0enNVVTlXVA?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxOYWIyOW9FTTUyNFVoZDRFN0Q1YXh3NkRmQ0tpRkoxcDQxRG4zMVdXMk1nODRUUDRTVGNTRU9zNWNOUDhrdDkwcTl4YVE5aDdUbDUzNG94MnNrUW1BMHhTY3M1R1VCRGpRdUc3M3hvX0F5ZHdwRllKLXhRVWgyQkxsN0tEWTJCc2lFcHVJbHpiZGQ?oc=5
- https://news.google.com/rss/articles/CBMifkFVX3lxTE85VW4xLWh5MHFpYkRXXzdhTm5rYk5PTVd0SEEwQVl4dnFNeHVyNGZraGl4VEZrNDk1UG9STjhYOGs4c3VObDk0Z0pZc0dPRFBJcWRVTDc4TEExYjBHT25tOWZYUDYtcHBOSVhvdFNBNkhUR0pRN2Y3dE5tODVldw?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQeWNHekdTbnVhMXJXcU1QZkc0dVVoZkpBY2I4cXpqcHF1dlVmZUxRRG9WS1Nvb19mSXN5c3lsNnJSaW9FVVJqdnBkRHVYUDl0eGpXRzIxSk9iZTloMjFVZzVQSGlSQnA3Z1BCeDZNRkFyWTN2cnFzZHY4em52NF8tcUc0WXgxeXFrekp6cEtpS05XaGc0M01za1NXZw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
