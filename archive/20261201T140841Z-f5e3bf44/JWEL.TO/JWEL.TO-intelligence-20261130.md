# JWEL.TO Intelligence Report

- ticker: **JWEL.TO**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/JWEL.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/JWEL.TO/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:25:13.507702+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 6, 'rule': 3, 'ai': 2, 'unknown': 0, 'irrelevant': 1})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **0** exact headline/source/date matches; prior report **N/A** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 6 unique headlines; 5 named publishers; 0 exact duplicates; 6 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-11-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 45.7300 |
| Return 1D (%) | 0.0219 |
| Return 1W (%) | 0.1314 |
| Return 1M (%) | 0.2851 |
| Return YTD (%) | 38.4145 |
| Return 1Y (%) | 34.9261 |
| Annualized volatility (%) | 21.3385 |
| Beta vs SPY | 0.1673 |
| Max drawdown (%) | -14.6220 |
| Sharpe (rf=0) | 1.5563 |
| Downside deviation (rf=0, %) | 10.2462 |
| Sortino (rf=0) | 3.2410 |
| Historical VaR 95% (1D, %) | 1.4950 |
| Historical ES 95% (1D, %) | 2.0739 |
| Correlation vs SPY | 0.1175 |
| Tracking error vs SPY (%) | 24.7958 |
| P/E (trailing) | 27.88 |
| P/B | 3.74 |
| EV/EBITDA | 16.89 |
| Revenue growth (%) | 2.20 |
| Forward P/E (estimate) | 18.54 |
| Gross margin (%) | 41.94 |
| Operating margin (%) | 14.24 |
| Return on equity (%) | 13.48 |
| Free cash flow yield (%) | 0.01 |
| MA50 | 45.5546 |
| Close vs MA50 (%) | 0.3850 |
| MA200 | 40.0246 |
| Close vs MA200 (%) | 14.2548 |
| RSI (14, Wilder) | 68.1708 |
| MACD (12,26) | 0.0573 |
| MACD signal (9) | 0.0629 |
| MACD histogram | -0.0056 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'JWEL.TO': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 45.7300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.0219 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.1314 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.2851 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 38.4145 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 34.9261 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 21.3385 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 10.2462 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 3.2410 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.4950 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.0739 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1175 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.7958 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1673 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -14.6220 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.5563 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.5442 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 41.9450 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 14.2360 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 13.4750 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.0055 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 27.8841 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 68.1708 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0056 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.3850 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 14.2548 -> Clearly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Jamieson Wellness Inc. Announces Closing of Acquisition by Kirin Holdings Company, Limited
- Summary: Jamieson Wellness Inc. Announces Closing of Acquisition by Kirin Holdings Company, Limited
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQYlYwMnB5SEU5NWphMFZQcnAyODgwdXE3c280bjV1eDZUUjl6dDFSUF9sdk9rNUFNZ2tuSklZcmpSUWczdmVpeUJxUkVDSTR1U1g3X3dHVUxVcTc3Nm9zRGtKMUNzUlZTYUJYNVRyM1g4TFJFNGxoRXh5dVdQeVZFeDFZeTRfRGJrUGFEWDhUbjgtUQ?oc=5>

### Jamieson Wellness acquisition by Kirin closes in C$2.5 billion deal
- Summary: Jamieson Wellness acquisition by Kirin closes in C$2.5 billion deal
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxOUE9QeElSNmRwZ0J0WjBiYWlpTGp2ZmFKRVNpcVdKLTNDYlhtelZJQTFzaEl4V21yMXlMeThDbWdPYUtZaUlPOHFWMnlES3M5MURKSFFVbE1DOGR3dDhucHNhM2dzNlkzeVFCeVhTanJTS3EydFAyQlR2M3VQdnRJM2NkVG5JaHR2SG5PeW1teUVIdw?oc=5>

### Jamieson Wellness (TSX: JWEL) to be acquired by Kirin for C$45.75 a sh…
- Summary: Jamieson Wellness (TSX: JWEL) to be acquired by Kirin for C$45.75 a sh…
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNVXdwMWFObkdzcHVNN004cTJwR2NYR0lqb000ekotRjZvVWcwc3lTTU4wdHVEeEF0UHMtNWZWdnUzckladG5HYjd1ZC1ORURlMDAxUTRZWXY3ZEdiUExXMU5NR1kybkx3U01aWG5aSERDNUwwTUpQMVB2OV91d3JUaVNnNl8tNGtSLUlZaXBJdTdNcDBkNmc?oc=5>

### Jamieson Wellness (TSX:JWEL) Posts Mixed Earnings, Is The Valuation Too Rich?
- Summary: Jamieson Wellness reports mixed earnings, prompting valuation debate.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPR2RlTHBIVTRrM0dNQ2hiOFVGWWFDb0tLYWkzOWNtNlFKWk4yV0JfMUVJdEtjbUN1V250SnBnTTM0NWxXalUzZHhCV1A4eEp5M0tkR3lqc09Zd1ZpbzJHQ0swblktQ1pFY0IyTUo2S3FUQnBrSmxEdjNyZnpjSmFqSlhKUnpqbWgwR3RvSWNta1hyX2lzRnhKTXkxQlk5dw?oc=5>

### Consumer Focus: Jamieson Wellness Inc. (TSX:JWEL) — S&P/TSX Composite Mid Cap Value Stock in Focus After Fresh Corporate News
- Summary: Analysts highlight new corporate developments for Jamieson Wellness, potentially boosting investor interest.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4wFBVV95cUxPTW9TUU1IcHNyUjczTkdZZE5OVUFxNFBSLXlPMkZxZlR3R2REaFhNeTI2RW0zQ0hMaUZ2OWhfVWN4M3FaZDBsTWFBN1lmTjd6N29CMHhDVXlyRm00My03UjZ3R09yU1NleDhwVWRqQkoxYS1jNG5vMllDdG5CTUFQQkVDaThHRXRJdXEzYm5JNTB2LVIyS2FST1FhaElYVWoxR0JMNjE4alJFMU1pMUw3MnBsUTl5RldBS2xub0J6R0FTUDM5YUZUOUZZREI2bGJyV1hVdHFGWG1UTHRsaHpRbi02VQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **JWEL.TO** | **27.88** | **3.74** | **16.89** | **2.20** | **1,898,321,280.00 CAD** | **34.93** |
| HLF | 10.40 | -4.52 | 5.59 | 6.00 | 1,854,557,440.00 USD | 38.88 |
| USNA | N/A | 0.46 | 1.46 | -3.60 | 240,168,880.00 USD | -34.56 |
| NATR | 13.12 | 1.09 | 3.05 | -9.10 | 186,457,632.00 USD | -47.72 |

Peers fetched as_of: 2026-11-30; JWEL.TO reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-16
- Next expected earnings: 2027-02-25 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: N/A
- Filing date: N/A
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: N/A

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMikgFBVV95cUxQYlYwMnB5SEU5NWphMFZQcnAyODgwdXE3c280bjV1eDZUUjl6dDFSUF9sdk9rNUFNZ2tuSklZcmpSUWczdmVpeUJxUkVDSTR1U1g3X3dHVUxVcTc3Nm9zRGtKMUNzUlZTYUJYNVRyM1g4TFJFNGxoRXh5dVdQeVZFeDFZeTRfRGJrUGFEWDhUbjgtUQ?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxOUE9QeElSNmRwZ0J0WjBiYWlpTGp2ZmFKRVNpcVdKLTNDYlhtelZJQTFzaEl4V21yMXlMeThDbWdPYUtZaUlPOHFWMnlES3M5MURKSFFVbE1DOGR3dDhucHNhM2dzNlkzeVFCeVhTanJTS3EydFAyQlR2M3VQdnRJM2NkVG5JaHR2SG5PeW1teUVIdw?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNVXdwMWFObkdzcHVNN004cTJwR2NYR0lqb000ekotRjZvVWcwc3lTTU4wdHVEeEF0UHMtNWZWdnUzckladG5HYjd1ZC1ORURlMDAxUTRZWXY3ZEdiUExXMU5NR1kybkx3U01aWG5aSERDNUwwTUpQMVB2OV91d3JUaVNnNl8tNGtSLUlZaXBJdTdNcDBkNmc?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPR2RlTHBIVTRrM0dNQ2hiOFVGWWFDb0tLYWkzOWNtNlFKWk4yV0JfMUVJdEtjbUN1V250SnBnTTM0NWxXalUzZHhCV1A4eEp5M0tkR3lqc09Zd1ZpbzJHQ0swblktQ1pFY0IyTUo2S3FUQnBrSmxEdjNyZnpjSmFqSlhKUnpqbWgwR3RvSWNta1hyX2lzRnhKTXkxQlk5dw?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxPTW9TUU1IcHNyUjczTkdZZE5OVUFxNFBSLXlPMkZxZlR3R2REaFhNeTI2RW0zQ0hMaUZ2OWhfVWN4M3FaZDBsTWFBN1lmTjd6N29CMHhDVXlyRm00My03UjZ3R09yU1NleDhwVWRqQkoxYS1jNG5vMllDdG5CTUFQQkVDaThHRXRJdXEzYm5JNTB2LVIyS2FST1FhaElYVWoxR0JMNjE4alJFMU1pMUw3MnBsUTl5RldBS2xub0J6R0FTUDM5YUZUOUZZREI2bGJyV1hVdHFGWG1UTHRsaHpRbi02VQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
