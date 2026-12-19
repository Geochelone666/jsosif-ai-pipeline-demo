# PEP Intelligence Report

- ticker: **PEP**
- Report as_of: **2026-12-18**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/PEP/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PEP/key-statistics/
- AI analysis snapshot as_of: **2026-12-18**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-19T03:53:45.795312+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 3, 'ai': 10, 'unknown': 0, 'irrelevant': 11})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261217T043442Z-8127f757/PEP** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 11 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-11

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 139.3700 |
| Return 1D (%) | 2.1250 |
| Return 1W (%) | 4.0307 |
| Return 1M (%) | -0.7088 |
| Return YTD (%) | 1.1374 |
| Return 1Y (%) | -2.8236 |
| Annualized volatility (%) | 22.2600 |
| Beta vs SPY | -0.1295 |
| Max drawdown (%) | -25.2176 |
| Sharpe (rf=0) | -0.0187 |
| Downside deviation (rf=0, %) | 14.9919 |
| Sortino (rf=0) | -0.0277 |
| Historical VaR 95% (1D, %) | 2.2237 |
| Historical ES 95% (1D, %) | 2.7033 |
| Correlation vs SPY | -0.0922 |
| Tracking error vs SPY (%) | 28.4894 |
| P/E (trailing) | 17.16 |
| P/B | 8.53 |
| EV/EBITDA | 12.04 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 16.29 |
| Gross margin (%) | 54.33 |
| Operating margin (%) | 16.05 |
| Return on equity (%) | 52.19 |
| Free cash flow yield (%) | 4.76 |
| MA50 | 136.6823 |
| Close vs MA50 (%) | 1.9664 |
| MA200 | 139.7737 |
| Close vs MA200 (%) | -0.2888 |
| RSI (14, Wilder) | 54.0794 |
| MACD (12,26) | -0.2319 |
| MACD signal (9) | -0.0381 |
| MACD histogram | -0.1938 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PEP': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 139.3700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.1250 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.0307 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.7088 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 1.1374 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -2.8236 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.2600 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.9919 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0277 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.2237 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.7033 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0922 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 28.4894 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1295 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -25.2176 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0187 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.2916 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3270 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.0460 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 52.1870 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.7620 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.1638 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 54.0794 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.1938 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.9664 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -0.2888 -> Slightly below the moving-average trend level.

## TAILWINDS

### PepsiCo (PEP) Shares Jump 4% on Report Its Board Is Weighing a CEO Replacement
- Summary: PepsiCo (PEP) Shares Jump 4% on Report Its Board Is Weighing a CEO Replacement
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxPb0NyQW9UWEIzMVBZVzFsb1hUd0lrWjZGeEgtel96MWpWQllDWHk3R0ZVRTJ0alRyRFZVZUYzNHRLUG9VUmxoQmRjaDFEVG9ob29BU3VmNWtVekNKRkI5dWI5WThhX2JGRzMxZnJMX0tVYlB0cDljRl9rQW5tbF9pVnJUOGpEaV9fVnZMd18xcDFqLU1PSGxtbGJsQkF5MVdpeWxJZHFfb0xuS2o5MXQ4SUszc2Y?oc=5>

### PepsiCo (PEP) Shares Rise on Possible CEO Change and Restructuring Hopes
- Summary: PepsiCo (PEP) Shares Rise on Possible CEO Change and Restructuring Hopes
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxOT2ZiUjkyUlRTN2JMbDFTYU15QVJxaXlNelFHYkZuV2puS1QxZ0MwLUlXQmMwTms2b0FxUEVxLXN3VHk5aEx2UmF2azh4b2ZWamhGall5Q19LWjA1VjYwYkxtT3JfcU5IcGY0SFFJd1BUZEIxQ2ZMMU1QTVMtZ3NEVGl3bjlBUFZLdWI2cmJySzhxOTkyM1hCSEZkSTNJQVdTUGRZaTVKNFhtOFVtTVE?oc=5>

## HEADWINDS

### PepsiCo (PEP) Board Reportedly Eyes CEO Replacement as Stock Falls 32% from 2023 Peak
- Summary: PepsiCo (PEP) Board Reportedly Eyes CEO Replacement as Stock Falls 32% from 2023 Peak
- Date: 2026-12-13 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxOcmJNMmhDa1VoOC1vUDNYaW9hMHRtTW5NdlRseExlQl9FaGtQR0JIVnJ4ajRKQV9ld2s0Qlk3M0t4ZVpVWG45OVdPNE1SZ3RQVndXaDBteVRqMktyLTRFNm9ZUGhfTS1KVE5lTzQxdDJIVTFYa2ZXUkxITGZmMTYxY3pUTFl4ZWVwOEItSFZySV9pRmkzN0FEOVNXSlJYZ1NHWkNCV2E0aFVib1VJMjFYdEJ3?oc=5>

## CATALYSTS

### What Will Decide PepsiCo Stock Before Spring
- Summary: Analysts discuss factors influencing PepsiCo’s stock performance ahead of spring, focusing on earnings outlook and market conditions.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOWEtLQTh3cEtka3RlT2pYTEFOZmx4anlnbm9IeTlhNlZrZ21TZXdwMXduNVEwSGV0NVBVa0MzZ2pJS21WbEVqbmlCYi13dXFjSmlNLTh2X0VNSUpCTlprNzdENFNJUFZpM2JiNEtUQ0dtVnBramt4TlNXSXQyY3YxR0pyU1BXOGlNb0VRdmw5YmpYaU9vcjFHdEMxREpQQ3BnTk0wY25Waw?oc=5>

### PepsiCo (PEP) Stock May Trade Below Fair Value After CEO Review
- Summary: Post-CEO review, analysts predict PepsiCo shares could trade below fair value due to perceived undervaluation.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxONzVfYnNtVkQ5UlctNWttVDFOZDFTdFVFN3JyN0YycWhQclVacHFfaHNlLWI1c1VTdUhQZDJmd0sxb3lTWjNFOFV5TFduX3ZteWltU1R6M096a0c1VmdZcnpzTUc3akJRVXk3a0pDZlFheXdhOGxPUU5TOFNHNkUwUjZ0RFdGZF8tWEVzdEJiRS1JNkxrQnBET1B1eGpZZ2pYOTlEN19VZEk4Wk9IY2hiNHVVcUFmb3Jxak8tUnZlYnUzUzBpVS1hSmxHaTgyeFd4enllUNIB2gFBVV95cUxPMVZQUVNnWEV0RzRaZU04RmVkem9PcVk0bVdxeWlZR3NtT3BrWXBSWl85Rjk5SFl3cm5Bazc0bEExX3hwNGFobUR1UDhFellsb0lNMVRYZnl0cHRKenA1LThQNDY3RDJJbzVUNnRXUks3U0hfeDJFXzBicTRQandPb1RtNHFrXzE0aUNCblRNUlBnT01ncmNFcm9xb1pQblRBLS1sRDFZcnRtRkd1OXBUQlF5enBORnprdnFpZjhwbWkyWnI1MnFmMkU1WWNRVUtlWGtiQm45R2RnQQ?oc=5>

### Activist Elliott increasing pressure on PepsiCo - WSJ (PEP)
- Summary: Elliott Management intensifies its campaign against PepsiCo, seeking changes in governance and strategy.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPMGxHLXRpbVlKaHZyVllJeWxJR0J4eWItSk9Yek9TTk5Cek8zT0xHRTgwcEF3Wjh4RjdOZkpFVXc3UVdWTjItMTBMSks0d3NsSkxpaVlJdUppNy1Hdk4zcmhnWlFvdUlRRElLU1RjQ0g5V1l3aHFvenNZeTFuWWRWYV9RUzFfZWR1U1dUeEZsRnYtOVE?oc=5>

### PEP Stock: Elliott Escalates PepsiCo Campaign, CEO Review
- Summary: Elliott escalates pressure while a CEO review is underway, signaling potential strategic shifts at PepsiCo.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNVDdlNENUcDRHVHRuUk11S0dBaFNoQnNZcV9walpJSFkzZ3VSVzNYZzZlTXdsdjZOQWR3NkVvdzIwMHg3Z0VWSGpoNm9ZZzF2MlJ3MVppMW1wdm9oMW9GbVVuYUlQQ0xBbW5fNmZrRDRRdmV1OXpOZjdoejZ1OUJCUFVJc0R3NmpKcW9DNi0yMUlXUlA4a0ZTbndR?oc=5>

### PepsiCo Stock Looks Undervalued: Is It a Smart Buy or Risky Bet?
- Summary: Analysts suggest PepsiCo may be undervalued, offering potential upside for investors.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxPdkVxX2g0N015UGFPRmpiZVJxYXJaYW5obzlxLVFNejJFZGE3d0ZicjJsRndpMkpidlNSM3BGM1kxY1dQZ3FqdS1ma2V4ekRlUnZRVVJzVm9ac2FqTWNWVUhvbmxMTFUzT3lubVVrTUlsdmVZZjJGVEplcGpVTTB1c25oN1duM3YwcGdia280TWVKdFVBbldUWlJfbVJRREtycUJUWnR1dXk2SFdfaXh1all4S3R4dXVo?oc=5>

### PepsiCo Stock: 3 Things to Know Before You Buy in 2027
- Summary: Key factors highlighted for investors considering PepsiCo stock in 2027.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxOa0JGdFVvcGp4QXVvNmtMTm1Pdk1NLXdad3U3aGdRY182b0NjVjl6X0dqWExUTzBhbV9CNVlyazFRRDVrcktIUFVXTkNXXzZxSmtGMFVkYjVKeVFDSW1GVjcwZGwycGcwekZSWlBfUkFIX0cxQXotYzVGWFJyQlZ3TXNpemhCU2VXVWMyWE4zelBQUFF5SGE0YXBzcU5nUkp2MGJnQ08zUUkxMjlUOWZULXlKanNfeDd0dUZjTWNNdXhaXzR3MFZKLS1abjBiQ3ltNF9F?oc=5>

## RISKS

### PepsiCo rises as potential leadership change puts turnaround in focus
- Summary: Potential leadership change could drive turnaround, high impact.
- Date: 2026-12-14 | Impact: high | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQTnhFNFp0Q0k4cW50OXd2ekd4S2x2RFN6eWtuV01wdTFSQ01qM2JKc2EzSWNGcnpWemFaSEJjTXlCeEd0YWlncVRxemR6V0x4elE3bkZGdC1fVEhYMWl5TVZaZWhudklpSHY5S1VLSXZYU19VYlh2UGFuVGI5X2ZaQkhsazYtbEtUbWNZS3BZUEN1QVgtSVJGckxEZXFua2lEekFoMkhCWHhuTnc?oc=5>

### PepsiCo Stock (PEP) Climbs 3% amid Report That Board May Replace CEO Ramon Laguarta
- Summary: Board may replace CEO Ramon Laguarta, potentially impacting leadership stability.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQYi1yYkhabW5jV0dXZ1ZURkl3TlladjJfLXU4WjYyOVJiUzh1cVFmQkdGaDRva0pNdk00RVNQYlhLTXpmS1NyZFBhRE1kTVhoZUtZNkNhRnh2b0NUM2U3cVlEVk9NZXVyX051dXU5VzNLdkVlRWtoeGdqUm9GZDVUM1BHeVdwSktHLTh4YUI5ZmhPZmFQZWRCOTVyMVRaRkY2cmZaUUFGMmdrc0lZ?oc=5>

### A stock slump, an activist, and the CEO’s wife in meetings: PepsiCo’s succession question gets urgent
- Summary: Succession concerns amid stock slump and activist pressure may pose risks to PepsiCo.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPaU9CY2ZNeVVrVXJ6ZE1aSFl1N3dvenlPdWxadGZ2S05qOGF3Z0l6eFRSQTdVTkRNN2wwalNJTTlEZi14eGxtdkJ6c1dCOHlyODFqRWt2N2Y4SU5ZVHgzVU8wOUxUel9NVXpSaEs4cFRtS0M1NXh2LWJGYWYxd0NWTHZZdHAtbXAxYzlfdE5XSnVKNG5pclNVSUF3?oc=5>

### Is PepsiCo's CEO on his way out? Here's what we know
- Summary: Potential CEO departure raises uncertainty about PepsiCo's leadership stability.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOSDd4TkNwMHM1M0dSckxyb2llLW5kYzFBT25iNUNxQ0JubDlGTVJBSWZqQWZWcnR2VTVvTEJKNlFZellNdGwwT3FzT21hMlhmaVA1MGVwcHQ4dm1Gc1g3NEVnWFI2MGVIQ3JSZUVXcV9wWmV1RG5xMzlwaXZ6cE1nOGVNbEw5ZFJmLUR6UVR3SFRfY0hEbHY4?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PEP** | **17.16** | **8.53** | **12.04** | **5.60** | **189,925,228,544.00 USD** | **-2.82** |
| KO | 27.38 | 10.75 | 24.64 | 7.40 | 401,711,628,288.00 USD | 36.05 |
| MNST | 40.27 | 8.81 | 27.90 | 16.70 | 86,717,775,872.00 USD | 17.41 |
| KDP | 29.49 | 1.78 | 15.86 | 70.60 | 47,568,130,048.00 USD | 22.35 |

Peers fetched as_of: 2026-12-18; PEP reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-08
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-18

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-08
- Revenue (latest available single quarter): 25,274,000,000.00 USD; period 2026-06-14/2026-09-05; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,048,000,000.00 USD; period 2026-06-14/2026-09-05; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/77476/000007747626000048/pep-20260905.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMitAFBVV95cUxPb0NyQW9UWEIzMVBZVzFsb1hUd0lrWjZGeEgtel96MWpWQllDWHk3R0ZVRTJ0alRyRFZVZUYzNHRLUG9VUmxoQmRjaDFEVG9ob29BU3VmNWtVekNKRkI5dWI5WThhX2JGRzMxZnJMX0tVYlB0cDljRl9rQW5tbF9pVnJUOGpEaV9fVnZMd18xcDFqLU1PSGxtbGJsQkF5MVdpeWxJZHFfb0xuS2o5MXQ4SUszc2Y?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxOT2ZiUjkyUlRTN2JMbDFTYU15QVJxaXlNelFHYkZuV2puS1QxZ0MwLUlXQmMwTms2b0FxUEVxLXN3VHk5aEx2UmF2azh4b2ZWamhGall5Q19LWjA1VjYwYkxtT3JfcU5IcGY0SFFJd1BUZEIxQ2ZMMU1QTVMtZ3NEVGl3bjlBUFZLdWI2cmJySzhxOTkyM1hCSEZkSTNJQVdTUGRZaTVKNFhtOFVtTVE?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxOcmJNMmhDa1VoOC1vUDNYaW9hMHRtTW5NdlRseExlQl9FaGtQR0JIVnJ4ajRKQV9ld2s0Qlk3M0t4ZVpVWG45OVdPNE1SZ3RQVndXaDBteVRqMktyLTRFNm9ZUGhfTS1KVE5lTzQxdDJIVTFYa2ZXUkxITGZmMTYxY3pUTFl4ZWVwOEItSFZySV9pRmkzN0FEOVNXSlJYZ1NHWkNCV2E0aFVib1VJMjFYdEJ3?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOWEtLQTh3cEtka3RlT2pYTEFOZmx4anlnbm9IeTlhNlZrZ21TZXdwMXduNVEwSGV0NVBVa0MzZ2pJS21WbEVqbmlCYi13dXFjSmlNLTh2X0VNSUpCTlprNzdENFNJUFZpM2JiNEtUQ0dtVnBramt4TlNXSXQyY3YxR0pyU1BXOGlNb0VRdmw5YmpYaU9vcjFHdEMxREpQQ3BnTk0wY25Waw?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxONzVfYnNtVkQ5UlctNWttVDFOZDFTdFVFN3JyN0YycWhQclVacHFfaHNlLWI1c1VTdUhQZDJmd0sxb3lTWjNFOFV5TFduX3ZteWltU1R6M096a0c1VmdZcnpzTUc3akJRVXk3a0pDZlFheXdhOGxPUU5TOFNHNkUwUjZ0RFdGZF8tWEVzdEJiRS1JNkxrQnBET1B1eGpZZ2pYOTlEN19VZEk4Wk9IY2hiNHVVcUFmb3Jxak8tUnZlYnUzUzBpVS1hSmxHaTgyeFd4enllUNIB2gFBVV95cUxPMVZQUVNnWEV0RzRaZU04RmVkem9PcVk0bVdxeWlZR3NtT3BrWXBSWl85Rjk5SFl3cm5Bazc0bEExX3hwNGFobUR1UDhFellsb0lNMVRYZnl0cHRKenA1LThQNDY3RDJJbzVUNnRXUks3U0hfeDJFXzBicTRQandPb1RtNHFrXzE0aUNCblRNUlBnT01ncmNFcm9xb1pQblRBLS1sRDFZcnRtRkd1OXBUQlF5enBORnprdnFpZjhwbWkyWnI1MnFmMkU1WWNRVUtlWGtiQm45R2RnQQ?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPMGxHLXRpbVlKaHZyVllJeWxJR0J4eWItSk9Yek9TTk5Cek8zT0xHRTgwcEF3Wjh4RjdOZkpFVXc3UVdWTjItMTBMSks0d3NsSkxpaVlJdUppNy1Hdk4zcmhnWlFvdUlRRElLU1RjQ0g5V1l3aHFvenNZeTFuWWRWYV9RUzFfZWR1U1dUeEZsRnYtOVE?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNVDdlNENUcDRHVHRuUk11S0dBaFNoQnNZcV9walpJSFkzZ3VSVzNYZzZlTXdsdjZOQWR3NkVvdzIwMHg3Z0VWSGpoNm9ZZzF2MlJ3MVppMW1wdm9oMW9GbVVuYUlQQ0xBbW5fNmZrRDRRdmV1OXpOZjdoejZ1OUJCUFVJc0R3NmpKcW9DNi0yMUlXUlA4a0ZTbndR?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxPdkVxX2g0N015UGFPRmpiZVJxYXJaYW5obzlxLVFNejJFZGE3d0ZicjJsRndpMkpidlNSM3BGM1kxY1dQZ3FqdS1ma2V4ekRlUnZRVVJzVm9ac2FqTWNWVUhvbmxMTFUzT3lubVVrTUlsdmVZZjJGVEplcGpVTTB1c25oN1duM3YwcGdia280TWVKdFVBbldUWlJfbVJRREtycUJUWnR1dXk2SFdfaXh1all4S3R4dXVo?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxOa0JGdFVvcGp4QXVvNmtMTm1Pdk1NLXdad3U3aGdRY182b0NjVjl6X0dqWExUTzBhbV9CNVlyazFRRDVrcktIUFVXTkNXXzZxSmtGMFVkYjVKeVFDSW1GVjcwZGwycGcwekZSWlBfUkFIX0cxQXotYzVGWFJyQlZ3TXNpemhCU2VXVWMyWE4zelBQUFF5SGE0YXBzcU5nUkp2MGJnQ08zUUkxMjlUOWZULXlKanNfeDd0dUZjTWNNdXhaXzR3MFZKLS1abjBiQ3ltNF9F?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPWUFWSjZCaTI0WmJsRkkzbUhUTFQxSEVUdlBDZldqcWlDMUVmdVI0UmpzUTc1eDhGZUdQRlFNQWpoRk1ab2wzczRzaGlrcUpsOVJYaGkzSmlNZ1V2VG5XQWJEbVhMQ2RNUjkxb0lZRVlJRlZReWFBOUQ4M1ZyYnc1SjRiSEw0d2JxTkkwZ2U4YTZWWXlwMlktNWlTMzg?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQTnhFNFp0Q0k4cW50OXd2ekd4S2x2RFN6eWtuV01wdTFSQ01qM2JKc2EzSWNGcnpWemFaSEJjTXlCeEd0YWlncVRxemR6V0x4elE3bkZGdC1fVEhYMWl5TVZaZWhudklpSHY5S1VLSXZYU19VYlh2UGFuVGI5X2ZaQkhsazYtbEtUbWNZS3BZUEN1QVgtSVJGckxEZXFua2lEekFoMkhCWHhuTnc?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQYi1yYkhabW5jV0dXZ1ZURkl3TlladjJfLXU4WjYyOVJiUzh1cVFmQkdGaDRva0pNdk00RVNQYlhLTXpmS1NyZFBhRE1kTVhoZUtZNkNhRnh2b0NUM2U3cVlEVk9NZXVyX051dXU5VzNLdkVlRWtoeGdqUm9GZDVUM1BHeVdwSktHLTh4YUI5ZmhPZmFQZWRCOTVyMVRaRkY2cmZaUUFGMmdrc0lZ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPaU9CY2ZNeVVrVXJ6ZE1aSFl1N3dvenlPdWxadGZ2S05qOGF3Z0l6eFRSQTdVTkRNN2wwalNJTTlEZi14eGxtdkJ6c1dCOHlyODFqRWt2N2Y4SU5ZVHgzVU8wOUxUel9NVXpSaEs4cFRtS0M1NXh2LWJGYWYxd0NWTHZZdHAtbXAxYzlfdE5XSnVKNG5pclNVSUF3?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxOSDd4TkNwMHM1M0dSckxyb2llLW5kYzFBT25iNUNxQ0JubDlGTVJBSWZqQWZWcnR2VTVvTEJKNlFZellNdGwwT3FzT21hMlhmaVA1MGVwcHQ4dm1Gc1g3NEVnWFI2MGVIQ3JSZUVXcV9wWmV1RG5xMzlwaXZ6cE1nOGVNbEw5ZFJmLUR6UVR3SFRfY0hEbHY4?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
