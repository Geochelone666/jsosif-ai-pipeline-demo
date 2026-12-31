# CAT Intelligence Report

- ticker: **CAT**
- Report as_of: **2026-12-30**
- Market data as_of: **2026-12-30**
- Quant sources: https://finance.yahoo.com/quote/CAT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CAT/key-statistics/
- AI analysis snapshot as_of: **2026-12-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-31T05:19:21.008876+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 11, 'rule': 1, 'ai': 4, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261230T045225Z-df65c834/CAT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 11 unique headlines; 7 named publishers; 0 exact duplicates; 11 HTTPS source links; largest publisher share 27.27%; oldest publication 2026-12-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 574.1200 |
| Return 1D (%) | -1.6918 |
| Return 1W (%) | -2.0941 |
| Return 1M (%) | 0.3215 |
| Return YTD (%) | 1.0704 |
| Return 1Y (%) | 0.2792 |
| Annualized volatility (%) | 43.5860 |
| Beta vs SPY | 1.7726 |
| Max drawdown (%) | -51.8628 |
| Sharpe (rf=0) | 0.2239 |
| Downside deviation (rf=0, %) | 30.8914 |
| Sortino (rf=0) | 0.3159 |
| Historical VaR 95% (1D, %) | 4.4448 |
| Historical ES 95% (1D, %) | 6.1296 |
| Correlation vs SPY | 0.6459 |
| Tracking error vs SPY (%) | 35.4651 |
| P/E (trailing) | 22.53 |
| P/B | 12.23 |
| EV/EBITDA | 17.75 |
| Revenue growth (%) | 17.30 |
| Forward P/E (estimate) | 17.84 |
| Gross margin (%) | 29.54 |
| Operating margin (%) | 18.76 |
| Return on equity (%) | 56.14 |
| Free cash flow yield (%) | 1.51 |
| MA50 | 592.5187 |
| Close vs MA50 (%) | -3.1052 |
| MA200 | 779.4330 |
| Close vs MA200 (%) | -26.3413 |
| RSI (14, Wilder) | 48.6802 |
| MACD (12,26) | -2.8420 |
| MACD signal (9) | -9.0084 |
| MACD histogram | 6.1664 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CAT': 313, 'SPY': 313}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 574.1200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.6918 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.0941 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.3215 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 1.0704 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 0.2792 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 43.5860 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 30.8914 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3159 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4448 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.1296 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6459 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 35.4651 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.7726 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -51.8628 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2239 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 17.8354 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 29.5420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 18.7610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 56.1350 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.5124 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.5322 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.6802 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 6.1664 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -3.1052 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -26.3413 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Caterpillar CFO Epley Acquires Phantom Stock Units
- Summary: Caterpillar CFO Epley Acquires Phantom Stock Units
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPVi1GS3RwTEhPWlpVYVQ5c2UxN0JHaU0yYzJCdGJMMlZRdEE0LXI5ZHI2b21talBzc3Z3VDhmb3pMaDROLV9tYkpXdFozWFJJSFhhNHU4Mk45Y3NET0hnelhNREU4S2VTXzdyeGIxcU1Bd0M2SHdCOS1oWFFsZ2EzMGl5SUxScVNGaGhrbk5yd2M4bVRTM0JyaEdBaUN5ZUNNZFNZZ0NITEtkN19q?oc=5>

### Should Record Q3 Results Require Action From Caterpillar (CAT) Investors?
- Summary: Caterpillar Q3 results may prompt investor action.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQUThnNmlmSzA5SzBOZURxOVNBR2lKSDRBc0lEY181TW5YX1k4UG9uT2NZdUpvZUM3ODJETFpFa0NMMzROcFAtU3hNM3F1YXh3d3lYUVNPYm5jOHJvYl8xNzN3SzRLdTRFUmVFT1dDZ0dDQ2tLenJWZDZvTUxQXzNTS1htdE9JWHV5eGVNT0pGVS15bi1RUERYT3dyT1B4QQ?oc=5>

### Caterpillar: I'm Downgrading, Though Gas Compression Has My Attention (NYSE:CAT)
- Summary: Analyst downgrades Caterpillar, focusing on gas compression.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQc3NxV1ZiamhYN3VKcDlDcnA1TXF2cFRKMjJyMHRpcEJZRVd2VWoxRzFhWDNDUmNlMUdqeXlCcHVBS2xpa2IxQ2tpdUZ4ZkpBV21YbTBQTmM3Y2Z5aGotOTRSZm9IYmdxMGtmRlVyRFpTZV8wLW5GSjZsczdPU0dSQ2JRQVBCOUl3NF85T2F2ajRSdVU1eDZKUzFYeFlla2hyMFA3SFVxVG50ckk?oc=5>

## RISKS

### Did AI Project Delay Just Shift Caterpillar (CAT) Stock's Investment Narrative?
- Summary: AI project delay may alter investor perception, potentially affecting future earnings outlook.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxQSHlZMEtlVVdFRHppQnhwOWRNdGl5Z201ZE4tVnZiYzFtdnhxdHBMSHY4SG5GVXhXRUxMbjdnRzZkcE15eVdzQkxici1CX25Ma1NWRmhiZzZ6WlRaSVU5bUl6NzJNeGE4WnI5TllsQ21KbExVN2czMG5uZkhidmN3TXhLQzRaaC11X2ZkVWFrODNSXzFlb2xiREdVRkl6RmNHSE5oaElTamlwNmdXWnRHYWQxUGMxcEt0US1CaVZNaXh6akFFQlFxZXFRWU7SAdIBQVVfeXFMTUdZOXhQQVdzdGRkSHpRZ2IzVkt6MGhNMTdRbnBsTktzUEUxZVRCZ012SUEyOGVzY0YyaFVpcTliNUJKREpWeHJiN0N3VVJTZWhELUZ5TlRYUlExMjF0cjNYR0ItTXhRQjJPanE3dzNXVW0yemw4Yi1LVkZBV0hLeFZ1UmlIVGZvQUY1MDctMTl1SXdnbXNMa3RzWUVRNU9kUFNWOC1YWFFncnlqc3JmMVplSmRSaVh4Qm1SRjQ2cUw2aTdjVVlzbUlUOG1UZkZ1MWNB?oc=5>

### Is Caterpillar (CAT) Overvalued After 0.4% Rally?
- Summary: Investors question CAT’s valuation amid a modest rally, suggesting potential overvaluation and risk of price correction.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOYURPZGowSl9ycFJka2JzWjBKRXB5VXZFaDlaTTJOXzJmOEE1aHBkYkJzLUhzRlNnWFVpODVHd1pNM1hhQ2h4NVJBY1lIYkREYS1wMzdjTU9PSWJjdldvSGNVSWlYd2dfMkpySW9CQjJfTV9VQXkyVlRTYVI2UnY2WGQzNm1ZcmlvVjVj?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CAT** | **22.53** | **12.23** | **17.75** | **17.30** | **262,713,966,592.00 USD** | **0.28** |
| DE | 34.97 | 5.99 | 27.28 | -2.30 | 169,232,187,392.00 USD | 35.09 |
| CNH | 55.86 | 1.86 | 35.80 | -1.00 | 14,491,401,216.00 USD | 26.80 |
| CMI | 18.62 | 4.59 | 12.34 | 13.50 | 61,137,620,992.00 USD | -11.76 |

Peers fetched as_of: 2026-12-30; CAT reuses existing data (market data as_of: 2026-12-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 20,682,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 1,141,000,000.00 USD; period 2011-07-01/2011-09-30; fiscal year/reporting period 2011/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/18230/000001823026000057/cat-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMirAFBVV95cUxPVi1GS3RwTEhPWlpVYVQ5c2UxN0JHaU0yYzJCdGJMMlZRdEE0LXI5ZHI2b21talBzc3Z3VDhmb3pMaDROLV9tYkpXdFozWFJJSFhhNHU4Mk45Y3NET0hnelhNREU4S2VTXzdyeGIxcU1Bd0M2SHdCOS1oWFFsZ2EzMGl5SUxScVNGaGhrbk5yd2M4bVRTM0JyaEdBaUN5ZUNNZFNZZ0NITEtkN19q?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQUThnNmlmSzA5SzBOZURxOVNBR2lKSDRBc0lEY181TW5YX1k4UG9uT2NZdUpvZUM3ODJETFpFa0NMMzROcFAtU3hNM3F1YXh3d3lYUVNPYm5jOHJvYl8xNzN3SzRLdTRFUmVFT1dDZ0dDQ2tLenJWZDZvTUxQXzNTS1htdE9JWHV5eGVNT0pGVS15bi1RUERYT3dyT1B4QQ?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQc3NxV1ZiamhYN3VKcDlDcnA1TXF2cFRKMjJyMHRpcEJZRVd2VWoxRzFhWDNDUmNlMUdqeXlCcHVBS2xpa2IxQ2tpdUZ4ZkpBV21YbTBQTmM3Y2Z5aGotOTRSZm9IYmdxMGtmRlVyRFpTZV8wLW5GSjZsczdPU0dSQ2JRQVBCOUl3NF85T2F2ajRSdVU1eDZKUzFYeFlla2hyMFA3SFVxVG50ckk?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxQSHlZMEtlVVdFRHppQnhwOWRNdGl5Z201ZE4tVnZiYzFtdnhxdHBMSHY4SG5GVXhXRUxMbjdnRzZkcE15eVdzQkxici1CX25Ma1NWRmhiZzZ6WlRaSVU5bUl6NzJNeGE4WnI5TllsQ21KbExVN2czMG5uZkhidmN3TXhLQzRaaC11X2ZkVWFrODNSXzFlb2xiREdVRkl6RmNHSE5oaElTamlwNmdXWnRHYWQxUGMxcEt0US1CaVZNaXh6akFFQlFxZXFRWU7SAdIBQVVfeXFMTUdZOXhQQVdzdGRkSHpRZ2IzVkt6MGhNMTdRbnBsTktzUEUxZVRCZ012SUEyOGVzY0YyaFVpcTliNUJKREpWeHJiN0N3VVJTZWhELUZ5TlRYUlExMjF0cjNYR0ItTXhRQjJPanE3dzNXVW0yemw4Yi1LVkZBV0hLeFZ1UmlIVGZvQUY1MDctMTl1SXdnbXNMa3RzWUVRNU9kUFNWOC1YWFFncnlqc3JmMVplSmRSaVh4Qm1SRjQ2cUw2aTdjVVlzbUlUOG1UZkZ1MWNB?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOYURPZGowSl9ycFJka2JzWjBKRXB5VXZFaDlaTTJOXzJmOEE1aHBkYkJzLUhzRlNnWFVpODVHd1pNM1hhQ2h4NVJBY1lIYkREYS1wMzdjTU9PSWJjdldvSGNVSWlYd2dfMkpySW9CQjJfTV9VQXkyVlRTYVI2UnY2WGQzNm1ZcmlvVjVj?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
