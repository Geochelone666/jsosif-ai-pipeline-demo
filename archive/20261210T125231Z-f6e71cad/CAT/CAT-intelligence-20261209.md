# CAT Intelligence Report

- ticker: **CAT**
- Report as_of: **2026-12-09**
- Market data as_of: **2026-12-09**
- Quant sources: https://finance.yahoo.com/quote/CAT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CAT/key-statistics/
- AI analysis snapshot as_of: **2026-12-09**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-10T12:58:19.367876+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 12, 'rule': 2, 'ai': 5, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261209T093044Z-532e7f5b/CAT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 2}
- RSS source audit (metadata only, not article fact-checking): 12 unique headlines; 10 named publishers; 0 exact duplicates; 12 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-04

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 574.8700 |
| Return 1D (%) | 2.0358 |
| Return 1W (%) | -1.9261 |
| Return 1M (%) | -4.0092 |
| Return YTD (%) | 1.2025 |
| Return 1Y (%) | -2.4567 |
| Annualized volatility (%) | 43.1171 |
| Beta vs SPY | 1.8169 |
| Max drawdown (%) | -51.8628 |
| Sharpe (rf=0) | 0.1570 |
| Downside deviation (rf=0, %) | 30.5261 |
| Sortino (rf=0) | 0.2218 |
| Historical VaR 95% (1D, %) | 4.5111 |
| Historical ES 95% (1D, %) | 5.8851 |
| Correlation vs SPY | 0.6374 |
| Tracking error vs SPY (%) | 35.4473 |
| P/E (trailing) | 22.11 |
| P/B | 12.24 |
| EV/EBITDA | 17.77 |
| Revenue growth (%) | 17.30 |
| Forward P/E (estimate) | 17.87 |
| Gross margin (%) | 29.54 |
| Operating margin (%) | 18.76 |
| Return on equity (%) | 56.14 |
| Free cash flow yield (%) | 1.51 |
| MA50 | 656.7169 |
| Close vs MA50 (%) | -12.4630 |
| MA200 | 790.1135 |
| Close vs MA200 (%) | -27.2421 |
| RSI (14, Wilder) | 44.6941 |
| MACD (12,26) | -19.3321 |
| MACD signal (9) | -27.4795 |
| MACD histogram | 8.1474 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CAT': 299, 'SPY': 299}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 574.8700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.0358 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.9261 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.0092 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 1.2025 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -2.4567 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 43.1171 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 30.5261 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.2218 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.5111 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8851 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6374 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 35.4473 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.8169 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -51.8628 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.1570 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 17.8725 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 29.5420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 18.7610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 56.1350 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.5104 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.1104 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 44.6941 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 8.1474 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -12.4630 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -27.2421 -> Clearly below the moving-average trend level.

## TAILWINDS

### Caterpillar (CAT) Stock May Be 38% Undervalued As Safety Tech Rolls Out
- Summary: Investors see potential upside as safety technology adoption may boost future earnings.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxOa2hUMHR6MnhZQlBsREtCc0tQQklwM1BZdk9wa1ZyT3ctYVpxdW40TEFRM2t6bDQtQkt4VENtNzZKUFRqaGtrclRHRVh4MGVETlRNeFZQZWI5c3BzQmcxU0Rocnlta1RJVXRQRzRrVnNFZXpKaUlUZ1ZKb2dhaDFENEhOVTM2M3NJUEZBYnpZZ0x4Y1RHRHJFOXIwcmZZa2plczFjZ2V4ZWh4WXVyV25ITVRBY1dfamJyV0NTMkszN1BfZUMxdWpxcmVKMWo?oc=5>

### Caterpillar Turned $1,000 Into $7,725 in 10 Years. Now It’s Cashing In on the AI Boom
- Summary: Historical growth highlighted; current focus on AI could drive further gains.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPYmJwSGEydktpMFN0dkowSEttNGJpRGI1clh5dnlZYWhUeW5qNlV4YzhkakU0WS1rcmNfczM2c0VEV2NEZElTZzNmaGFlamZPWW1kc0tKTUNTc0tzc0NwVlhoZVlTaEl2ZjdidXJwRGhxYUJ1T1FnMENRVFBnaTM2Mm83NFBqaU1SQXZsc2F6NFoyd0ZLWVNEWlF4dnQ1UW1PVGlrY3M5TmloM0NHTC1lN01KeklZS1VJanhPRkp0ZW8?oc=5>

## HEADWINDS

### Caterpillar Stock Is Down 45% From Its High. Jefferies Says It’s a Solid Entry Point
- Summary: Caterpillar Stock Is Down 45% From Its High. Jefferies Says It’s a Solid Entry Point
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNVWEwMWFfalFQZkVMaGFLNV9ZSjJULUFENjMtWGN0MFNCc1daRGJobUF4dkRXNG11UjV5cDc0MmRDbXAtTDRya3lwR1pnS0tieXFWbGh1OERhQ1hmMXhTRXNCMHVaOVRwdXR5NDgzQ3hwclFWb0szQml6c29pdWpISmxLWUxQLXFPcS1GVVdwWlZWOVc5UTlpWGZZRUJXbGh1Zk84dnh5ZGViekktMEpkaDE1eU9IbG13NFc2NkFFLUM0Y2s?oc=5>

### Caterpillar Inc Stock (CAT) Moved Down by 3.65% on Dec 7: Key Drivers Unveiled
- Summary: Caterpillar Inc Stock (CAT) Moved Down by 3.65% on Dec 7: Key Drivers Unveiled
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxQZVRaYUZ2REpzWXVYZnhlS2xxX1lCbzd1VWJrUXVuckd5Y0FjSjUxQkNfZENKVXJKRFAxMlNzOXNKTGY4ajFWZ3NHZ1BnSlgxaV9wOFJudWJWYk44dUhfRVJWY0hFNktSZklQeWRoT3BvLXh0RURRdkFMM2JyYTZrLUtBb1dOc2lmNmc?oc=5>

## CATALYSTS

### Caterpillar (CAT) Could Be 31% Undervalued After Recent Selloff
- Summary: Market perception suggests CAT may be undervalued after a recent selloff.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPZm83X2hucWYtOE1RcUI4YWZoUE5VQ21sNjhTaTdZWUdDSFJtZk1ZNURjRzNaNmREZmRsZDliRlNYM2VkSVI5cnh5Zm9RQnBMTG1qWXJvajY5dnYyZjhKWk1nQ1FmbTdadWpNenI3WE5EUFA3Uy1NNHRobnQ2RVpYNmpjbHNxczVmaW5yVkhTMTFnLTcwb3dQM3FSMVBCY25uVW9V?oc=5>

### Caterpillar: Healthy Backlog, Strong Earnings Growth And A Compelling Valuation (NYSE:CAT)
- Summary: Highlights strong backlog and earnings growth, indicating positive outlook.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNcThmS2ZEeUVLdHM4cE4xNG9rdDZJNGp1em5WM2dMR1VFcWF1VW5rNEdkUGttdmM5ZG83c0tIZldnNmd1NkNDWGs2ODQwVVU0Yy1pdHdidk92bjl1cTZvaWFKQmJYMnB3b3hjSGpKT3NlVVhSZHlMQ0tIMUxydWViTnFoTmREeExqSkVIQWNPXzZTLXp3VXFOU3JSNzgySlNkODZVb0xfNTlVRDVjQXhsYld5THJSUFVhclNVUlZ6OA?oc=5>

### Manufacturing made up 46% of Georgia's new jobs announced in 2025. Caterpillar will fund worker training.
- Summary: Caterpillar will fund worker training for new Georgia jobs.
- Date: 2026-12-08 | Impact: low | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNemtPaEJPTi13SHFuVG1WTjV0cDJxWVNtUXRscWpKenhva0pIZE9CLW5fUDJWYkYzV2VBeVdBVVdrdDZQcDM0WlZHVzdBRnN0dDJvTjhEZTRVd3I4bk12SkpmdzlyaUJtdVFneG5kQnl5MFJqbkVrY0ZaaXlqZGlzR3NvOTRvYXpSYmhDRXgzMHd1WHBKRmxFY1AzeVVvYlVZQkE?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CAT** | **22.11** | **12.24** | **17.77** | **17.30** | **263,057,162,240.00 USD** | **-2.46** |
| DE | 37.47 | 6.34 | 26.22 | -1.80 | 178,998,919,168.00 USD | 45.07 |
| CNH | 57.43 | 1.91 | 36.17 | -1.00 | 19,366,510,592.00 USD | 30.09 |
| CMI | 18.23 | 4.54 | 12.23 | 13.50 | 60,549,890,048.00 USD | -10.26 |

Peers fetched as_of: 2026-12-09; CAT reuses existing data (market data as_of: 2026-12-09); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-09

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMizAFBVV95cUxOa2hUMHR6MnhZQlBsREtCc0tQQklwM1BZdk9wa1ZyT3ctYVpxdW40TEFRM2t6bDQtQkt4VENtNzZKUFRqaGtrclRHRVh4MGVETlRNeFZQZWI5c3BzQmcxU0Rocnlta1RJVXRQRzRrVnNFZXpKaUlUZ1ZKb2dhaDFENEhOVTM2M3NJUEZBYnpZZ0x4Y1RHRHJFOXIwcmZZa2plczFjZ2V4ZWh4WXVyV25ITVRBY1dfamJyV0NTMkszN1BfZUMxdWpxcmVKMWo?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPYmJwSGEydktpMFN0dkowSEttNGJpRGI1clh5dnlZYWhUeW5qNlV4YzhkakU0WS1rcmNfczM2c0VEV2NEZElTZzNmaGFlamZPWW1kc0tKTUNTc0tzc0NwVlhoZVlTaEl2ZjdidXJwRGhxYUJ1T1FnMENRVFBnaTM2Mm83NFBqaU1SQXZsc2F6NFoyd0ZLWVNEWlF4dnQ1UW1PVGlrY3M5TmloM0NHTC1lN01KeklZS1VJanhPRkp0ZW8?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNVWEwMWFfalFQZkVMaGFLNV9ZSjJULUFENjMtWGN0MFNCc1daRGJobUF4dkRXNG11UjV5cDc0MmRDbXAtTDRya3lwR1pnS0tieXFWbGh1OERhQ1hmMXhTRXNCMHVaOVRwdXR5NDgzQ3hwclFWb0szQml6c29pdWpISmxLWUxQLXFPcS1GVVdwWlZWOVc5UTlpWGZZRUJXbGh1Zk84dnh5ZGViekktMEpkaDE1eU9IbG13NFc2NkFFLUM0Y2s?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxQZVRaYUZ2REpzWXVYZnhlS2xxX1lCbzd1VWJrUXVuckd5Y0FjSjUxQkNfZENKVXJKRFAxMlNzOXNKTGY4ajFWZ3NHZ1BnSlgxaV9wOFJudWJWYk44dUhfRVJWY0hFNktSZklQeWRoT3BvLXh0RURRdkFMM2JyYTZrLUtBb1dOc2lmNmc?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPZm83X2hucWYtOE1RcUI4YWZoUE5VQ21sNjhTaTdZWUdDSFJtZk1ZNURjRzNaNmREZmRsZDliRlNYM2VkSVI5cnh5Zm9RQnBMTG1qWXJvajY5dnYyZjhKWk1nQ1FmbTdadWpNenI3WE5EUFA3Uy1NNHRobnQ2RVpYNmpjbHNxczVmaW5yVkhTMTFnLTcwb3dQM3FSMVBCY25uVW9V?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNcThmS2ZEeUVLdHM4cE4xNG9rdDZJNGp1em5WM2dMR1VFcWF1VW5rNEdkUGttdmM5ZG83c0tIZldnNmd1NkNDWGs2ODQwVVU0Yy1pdHdidk92bjl1cTZvaWFKQmJYMnB3b3hjSGpKT3NlVVhSZHlMQ0tIMUxydWViTnFoTmREeExqSkVIQWNPXzZTLXp3VXFOU3JSNzgySlNkODZVb0xfNTlVRDVjQXhsYld5THJSUFVhclNVUlZ6OA?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNemtPaEJPTi13SHFuVG1WTjV0cDJxWVNtUXRscWpKenhva0pIZE9CLW5fUDJWYkYzV2VBeVdBVVdrdDZQcDM0WlZHVzdBRnN0dDJvTjhEZTRVd3I4bk12SkpmdzlyaUJtdVFneG5kQnl5MFJqbkVrY0ZaaXlqZGlzR3NvOTRvYXpSYmhDRXgzMHd1WHBKRmxFY1AzeVVvYlVZQkE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
