# CAT Intelligence Report

- ticker: **CAT**
- Report as_of: **2026-12-29**
- Market data as_of: **2026-12-29**
- Quant sources: https://finance.yahoo.com/quote/CAT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CAT/key-statistics/
- AI analysis snapshot as_of: **2026-12-29**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-30T05:02:19.337516+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 13, 'rule': 2, 'ai': 5, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261229T055141Z-13bf21da/CAT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 13 unique headlines; 9 named publishers; 0 exact duplicates; 13 HTTPS source links; largest publisher share 23.08%; oldest publication 2026-12-22

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 584.0000 |
| Return 1D (%) | -0.3940 |
| Return 1W (%) | 1.6855 |
| Return 1M (%) | 3.9627 |
| Return YTD (%) | 2.8097 |
| Return 1Y (%) | 1.7898 |
| Annualized volatility (%) | 43.5519 |
| Beta vs SPY | 1.7723 |
| Max drawdown (%) | -51.8628 |
| Sharpe (rf=0) | 0.2582 |
| Downside deviation (rf=0, %) | 30.8456 |
| Sortino (rf=0) | 0.3646 |
| Historical VaR 95% (1D, %) | 4.4448 |
| Historical ES 95% (1D, %) | 6.1296 |
| Correlation vs SPY | 0.6452 |
| Tracking error vs SPY (%) | 35.4562 |
| P/E (trailing) | 22.92 |
| P/B | 12.44 |
| EV/EBITDA | 18.01 |
| Revenue growth (%) | 17.30 |
| Forward P/E (estimate) | 18.14 |
| Gross margin (%) | 29.54 |
| Operating margin (%) | 18.76 |
| Return on equity (%) | 56.14 |
| Free cash flow yield (%) | 1.49 |
| MA50 | 595.5176 |
| Close vs MA50 (%) | -1.9341 |
| MA200 | 780.0399 |
| Close vs MA200 (%) | -25.1320 |
| RSI (14, Wilder) | 52.1223 |
| MACD (12,26) | -3.0771 |
| MACD signal (9) | -10.5500 |
| MACD histogram | 7.4728 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CAT': 312, 'SPY': 312}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 584.0000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.3940 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.6855 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 3.9627 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 2.8097 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 1.7898 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 43.5519 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 30.8456 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3646 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4448 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.1296 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6452 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 35.4562 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.7723 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -51.8628 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2582 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.1424 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 29.5420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 18.7610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 56.1350 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.4868 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.9199 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.1223 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 7.4728 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.9341 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -25.1320 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### Caterpillar stock is on pace for its worst year since 2018 as AI trade cools
- Summary: Caterpillar stock is on pace for its worst year since 2018 as AI trade cools
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTE1IY1I3SkVSelVXNmdGNG00bVB6c1pPMWpHc196aUpOYWtoQUMwQXBzeWRkbHpmdFBOcmRHYzVEdFNib3d4SkJHUnNIZjVQUUMwZnpDQXJnbEV6emxrNFpSZVdyZFRFOFdUTlZQTTFSOTFfT1FBUEpjTjJB?oc=5>

### Caterpillar Heads for Worst Year Since 2018 on AI Bust Fears
- Summary: Caterpillar may face its worst year since 2018 due to AI bust concerns.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxOMlZZLXZDQ2RjVW80UktxVkxSWDlNQVlCZzVhYS13bGplVXg2ZU9Ddk1yajJiMTk0SWtCQlVGSEUydDZYanhlY1NjUzNFdmVNUlBjNXBWR0E2ajF0YVlZMmFYak5PVkN3OWhocTQxc3N3aHUyR1gzSXkzOVFCZFVyQ2hQbU1DTm9DRFV3alRMb1lJZ0hLX0xnUnFoUk96UExlWThSNmNSbEZpaUZhS2RMTlBFOA?oc=5>

## CATALYSTS

### Caterpillar CFO Epley Acquires Phantom Stock Units
- Summary: Caterpillar CFO Epley Acquires Phantom Stock Units
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPVi1GS3RwTEhPWlpVYVQ5c2UxN0JHaU0yYzJCdGJMMlZRdEE0LXI5ZHI2b21talBzc3Z3VDhmb3pMaDROLV9tYkpXdFozWFJJSFhhNHU4Mk45Y3NET0hnelhNREU4S2VTXzdyeGIxcU1Bd0M2SHdCOS1oWFFsZ2EzMGl5SUxScVNGaGhrbk5yd2M4bVRTM0JyaEdBaUN5ZUNNZFNZZ0NITEtkN19q?oc=5>

### Caterpillar: I'm Downgrading, Though Gas Compression Has My Attention (NYSE:CAT)
- Summary: Analyst downgrades Caterpillar, focusing on gas compression.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQc3NxV1ZiamhYN3VKcDlDcnA1TXF2cFRKMjJyMHRpcEJZRVd2VWoxRzFhWDNDUmNlMUdqeXlCcHVBS2xpa2IxQ2tpdUZ4ZkpBV21YbTBQTmM3Y2Z5aGotOTRSZm9IYmdxMGtmRlVyRFpTZV8wLW5GSjZsczdPU0dSQ2JRQVBCOUl3NF85T2F2ajRSdVU1eDZKUzFYeFlla2hyMFA3SFVxVG50ckk?oc=5>

### Should Record Q3 Results Require Action From Caterpillar (CAT) Investors?
- Summary: Caterpillar Q3 results may prompt investor action.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQUThnNmlmSzA5SzBOZURxOVNBR2lKSDRBc0lEY181TW5YX1k4UG9uT2NZdUpvZUM3ODJETFpFa0NMMzROcFAtU3hNM3F1YXh3d3lYUVNPYm5jOHJvYl8xNzN3SzRLdTRFUmVFT1dDZ0dDQ2tLenJWZDZvTUxQXzNTS1htdE9JWHV5eGVNT0pGVS15bi1RUERYT3dyT1B4QQ?oc=5>

## RISKS

### Is Caterpillar (CAT) Overvalued After 0.4% Rally?
- Summary: Investors question CAT’s valuation amid a modest rally, suggesting potential overvaluation and risk of price correction.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOYURPZGowSl9ycFJka2JzWjBKRXB5VXZFaDlaTTJOXzJmOEE1aHBkYkJzLUhzRlNnWFVpODVHd1pNM1hhQ2h4NVJBY1lIYkREYS1wMzdjTU9PSWJjdldvSGNVSWlYd2dfMkpySW9CQjJfTV9VQXkyVlRTYVI2UnY2WGQzNm1ZcmlvVjVj?oc=5>

### Did AI Project Delay Just Shift Caterpillar (CAT) Stock's Investment Narrative?
- Summary: AI project delay may alter investor perception, potentially affecting future earnings outlook.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxQSHlZMEtlVVdFRHppQnhwOWRNdGl5Z201ZE4tVnZiYzFtdnhxdHBMSHY4SG5GVXhXRUxMbjdnRzZkcE15eVdzQkxici1CX25Ma1NWRmhiZzZ6WlRaSVU5bUl6NzJNeGE4WnI5TllsQ21KbExVN2czMG5uZkhidmN3TXhLQzRaaC11X2ZkVWFrODNSXzFlb2xiREdVRkl6RmNHSE5oaElTamlwNmdXWnRHYWQxUGMxcEt0US1CaVZNaXh6akFFQlFxZXFRWU7SAdIBQVVfeXFMTUdZOXhQQVdzdGRkSHpRZ2IzVkt6MGhNMTdRbnBsTktzUEUxZVRCZ012SUEyOGVzY0YyaFVpcTliNUJKREpWeHJiN0N3VVJTZWhELUZ5TlRYUlExMjF0cjNYR0ItTXhRQjJPanE3dzNXVW0yemw4Yi1LVkZBV0hLeFZ1UmlIVGZvQUY1MDctMTl1SXdnbXNMa3RzWUVRNU9kUFNWOC1YWFFncnlqc3JmMVplSmRSaVh4Qm1SRjQ2cUw2aTdjVVlzbUlUOG1UZkZ1MWNB?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CAT** | **22.92** | **12.44** | **18.01** | **17.30** | **267,235,000,320.00 USD** | **1.79** |
| DE | 35.44 | 6.07 | 27.55 | -2.30 | 171,505,041,408.00 USD | 36.82 |
| CNH | 57.33 | 1.91 | 36.15 | -1.00 | 14,874,380,288.00 USD | 29.46 |
| CMI | 18.92 | 4.66 | 12.53 | 13.50 | 62,147,309,568.00 USD | -10.48 |

Peers fetched as_of: 2026-12-29; CAT reuses existing data (market data as_of: 2026-12-29); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-29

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

- https://news.google.com/rss/articles/CBMiekFVX3lxTE1IY1I3SkVSelVXNmdGNG00bVB6c1pPMWpHc196aUpOYWtoQUMwQXBzeWRkbHpmdFBOcmRHYzVEdFNib3d4SkJHUnNIZjVQUUMwZnpDQXJnbEV6emxrNFpSZVdyZFRFOFdUTlZQTTFSOTFfT1FBUEpjTjJB?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxOMlZZLXZDQ2RjVW80UktxVkxSWDlNQVlCZzVhYS13bGplVXg2ZU9Ddk1yajJiMTk0SWtCQlVGSEUydDZYanhlY1NjUzNFdmVNUlBjNXBWR0E2ajF0YVlZMmFYak5PVkN3OWhocTQxc3N3aHUyR1gzSXkzOVFCZFVyQ2hQbU1DTm9DRFV3alRMb1lJZ0hLX0xnUnFoUk96UExlWThSNmNSbEZpaUZhS2RMTlBFOA?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPVi1GS3RwTEhPWlpVYVQ5c2UxN0JHaU0yYzJCdGJMMlZRdEE0LXI5ZHI2b21talBzc3Z3VDhmb3pMaDROLV9tYkpXdFozWFJJSFhhNHU4Mk45Y3NET0hnelhNREU4S2VTXzdyeGIxcU1Bd0M2SHdCOS1oWFFsZ2EzMGl5SUxScVNGaGhrbk5yd2M4bVRTM0JyaEdBaUN5ZUNNZFNZZ0NITEtkN19q?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQc3NxV1ZiamhYN3VKcDlDcnA1TXF2cFRKMjJyMHRpcEJZRVd2VWoxRzFhWDNDUmNlMUdqeXlCcHVBS2xpa2IxQ2tpdUZ4ZkpBV21YbTBQTmM3Y2Z5aGotOTRSZm9IYmdxMGtmRlVyRFpTZV8wLW5GSjZsczdPU0dSQ2JRQVBCOUl3NF85T2F2ajRSdVU1eDZKUzFYeFlla2hyMFA3SFVxVG50ckk?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQUThnNmlmSzA5SzBOZURxOVNBR2lKSDRBc0lEY181TW5YX1k4UG9uT2NZdUpvZUM3ODJETFpFa0NMMzROcFAtU3hNM3F1YXh3d3lYUVNPYm5jOHJvYl8xNzN3SzRLdTRFUmVFT1dDZ0dDQ2tLenJWZDZvTUxQXzNTS1htdE9JWHV5eGVNT0pGVS15bi1RUERYT3dyT1B4QQ?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOYURPZGowSl9ycFJka2JzWjBKRXB5VXZFaDlaTTJOXzJmOEE1aHBkYkJzLUhzRlNnWFVpODVHd1pNM1hhQ2h4NVJBY1lIYkREYS1wMzdjTU9PSWJjdldvSGNVSWlYd2dfMkpySW9CQjJfTV9VQXkyVlRTYVI2UnY2WGQzNm1ZcmlvVjVj?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxQSHlZMEtlVVdFRHppQnhwOWRNdGl5Z201ZE4tVnZiYzFtdnhxdHBMSHY4SG5GVXhXRUxMbjdnRzZkcE15eVdzQkxici1CX25Ma1NWRmhiZzZ6WlRaSVU5bUl6NzJNeGE4WnI5TllsQ21KbExVN2czMG5uZkhidmN3TXhLQzRaaC11X2ZkVWFrODNSXzFlb2xiREdVRkl6RmNHSE5oaElTamlwNmdXWnRHYWQxUGMxcEt0US1CaVZNaXh6akFFQlFxZXFRWU7SAdIBQVVfeXFMTUdZOXhQQVdzdGRkSHpRZ2IzVkt6MGhNMTdRbnBsTktzUEUxZVRCZ012SUEyOGVzY0YyaFVpcTliNUJKREpWeHJiN0N3VVJTZWhELUZ5TlRYUlExMjF0cjNYR0ItTXhRQjJPanE3dzNXVW0yemw4Yi1LVkZBV0hLeFZ1UmlIVGZvQUY1MDctMTl1SXdnbXNMa3RzWUVRNU9kUFNWOC1YWFFncnlqc3JmMVplSmRSaVh4Qm1SRjQ2cUw2aTdjVVlzbUlUOG1UZkZ1MWNB?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
