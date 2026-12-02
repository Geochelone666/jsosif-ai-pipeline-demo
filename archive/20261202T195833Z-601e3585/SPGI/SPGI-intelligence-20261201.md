# SPGI Intelligence Report

- ticker: **SPGI**
- Report as_of: **2026-12-01**
- Market data as_of: **2026-12-01**
- Quant sources: https://finance.yahoo.com/quote/SPGI/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SPGI/key-statistics/
- AI analysis snapshot as_of: **2026-12-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-02T20:11:17.948213+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 15, 'rule': 1, 'ai': 3, 'unknown': 0, 'irrelevant': 11})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261201T140841Z-f5e3bf44/SPGI** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 15 unique headlines; 8 named publishers; 1 exact duplicates; 15 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-11-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 460.4600 |
| Return 1D (%) | -0.3441 |
| Return 1W (%) | 1.3782 |
| Return 1M (%) | -1.0946 |
| Return YTD (%) | -6.0224 |
| Return 1Y (%) | -0.8384 |
| Annualized volatility (%) | 31.3238 |
| Beta vs SPY | 0.3957 |
| Max drawdown (%) | -28.4781 |
| Sharpe (rf=0) | 0.1312 |
| Downside deviation (rf=0, %) | 23.4207 |
| Sortino (rf=0) | 0.1754 |
| Historical VaR 95% (1D, %) | 2.9286 |
| Historical ES 95% (1D, %) | 4.7258 |
| Correlation vs SPY | 0.1897 |
| Tracking error vs SPY (%) | 32.0658 |
| P/E (trailing) | 27.99 |
| P/B | 6.89 |
| EV/EBITDA | 17.86 |
| Revenue growth (%) | 6.80 |
| Forward P/E (estimate) | 23.23 |
| Gross margin (%) | 70.99 |
| Operating margin (%) | 44.09 |
| Return on equity (%) | 17.88 |
| Free cash flow yield (%) | 4.45 |
| MA50 | 436.5132 |
| Close vs MA50 (%) | 5.4859 |
| MA200 | 415.3361 |
| Close vs MA200 (%) | 10.8644 |
| RSI (14, Wilder) | 55.1700 |
| MACD (12,26) | 3.8375 |
| MACD signal (9) | 5.2932 |
| MACD histogram | -1.4557 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SPGI': 293, 'SPY': 293}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 460.4600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.3441 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.3782 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.0946 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -6.0224 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -0.8384 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.3238 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 23.4207 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.1754 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9286 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.7258 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1897 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 32.0658 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3957 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.4781 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.1312 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 23.2270 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 70.9940 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 44.0930 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 17.8760 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.4453 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 27.9928 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 55.1700 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.4557 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 5.4859 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 10.8644 -> Clearly above the moving-average trend level.

## TAILWINDS

### S&P Global: AI May Threaten Capital IQ, But It Could Strengthen S&P Global (NYSE:SPGI)
- Summary: AI may threaten Capital IQ but could boost S&P Global's services.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxPTEZxNl9zOVZkSEl3dE9XN0d5V3phd01sdTFEODNQQjAyOUtfelkyS3RQM1RsQW5aM3NNZVBDWUNvSThwczA0N25vT2h5VnlPOU54d3hGcFVKM3pXZldkOVd0cnFKQ2VfSDJyNXdyYlFxOVpQejRLQlZvcktyQ3E0NjN1emdWYlNsTU14TTdYakRQRnlVdVRkNDhVWHU1aVJTTjF1QzEwVEFTTTNEckI1NFpBSFRNYV9p?oc=5>

## HEADWINDS

### Is France Outlook Cut Altering The Investment Case For S&P Global Stock?
- Summary: France's outlook cut may weaken S&P Global's investment case.
- Date: 2026-11-30 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxNSmg3NnUxOXg5RXNzb1lDQTZKSUFhQkl6VHc0UHI1R21vRmNSUGI4b3o3N2FYeXZOUGtwbGN3VU9GV3U2aU5JSUQzMTY2Yk8yNHVjVF9tamxuOF9MNGtjdHZuMndrQXhKd1gybV9BSUliZWJlQkowdWNpQU4zeWtwWnFNSXNEQ3IzampybGpMSExZUkNzTHJ5N1BzbkRMWjNORU1aQndSTmxSa2lhaHhOOExzV2tjVWxMdWhHZWw1N1VCNi1lbnFoRGgzalh4a19Ic1BES3VaUdIB3AFBVV95cUxQU1hjRmtxR0hQbmxKT2pnRkpJZEdCWV9tUGdKTXZySm95WUtPUUo0aDRNVC1WMnJWR2FMVU1HMlIzd1BjQTNRUFRtWFhjZ2t3alRMVC1oLVNFczBQcElEUEJkeGRvbzB3eWxsT290RHlqbk1RS19BQml4amRUc0VscHFNbE9NNTBQVzhGdmotOEZsRHlfdEVsM1ZKMzN1aXR4enZqNks1eXBRUzhGQkVpTTNZZDZQUVo4R3BuQXYxQnhZZ1cxdVVLQnl1OVZTVFoyU2hNX2E3T1ZodmND?oc=5>

## CATALYSTS

### S&P Global (SPGI) Stock Looks Fully Valued Based On Earnings Power
- Summary: S&P Global (SPGI) Stock Looks Fully Valued Based On Earnings Power
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxOTlRWSE12TmM4LUt5VWhRNHBPak9oUHJubFdKYU5lQUlTaEttMHJuQkhIZmlfY0pnbzlaUTk1RDA3QWdIUGI0ZVdhNHdKODZCeWMzWW4ySTRaUFQtb1d1aDI2dGRUcHJQYXpkalFOYV9xalVEcGdpdUNlbU5sVnFHcG1NT1o3WjBtZmEyUFVzcXpxMnI0?oc=5>

### Cognizant in talks for S&P Global's India-based Capital IQ operations - report
- Summary: Cognizant is reportedly negotiating to acquire S&P Global’s India-based Capital IQ operations, potentially expanding its analytics footprint.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxQRmRTVVVxaE9tZ3RMYzcyV1lMRUNSc1BaaWUzWExsT1c5cjhycWpHT3djdWZKcjdsTDZiV1BTd19OY2ZVSE1XQ242aU9yY0pyTEYzNWVsdFJ6NWU0NERZa01RZWNVRW1KT0M2ZEhtZm9abURzb1RWUGU0aUlhOTVZaW1QdHdtSlVGNnZ1NWV5dENzN3dXUmFxOE5JaXR3ZFdKQTZ1dHhKVm1ZQUItWUlCWnhiYndQWW5WWmtybW1fN2kyVmE4OHRHYVJ5UUxhVVpTRVRIUTRB?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SPGI** | **27.99** | **6.89** | **17.86** | **6.80** | **135,847,141,376.00 USD** | **-0.84** |
| MCO | 29.72 | 25.70 | 21.94 | 0.80 | 84,001,562,624.00 USD | -0.68 |
| MSCI | 35.29 | -15.86 | 26.15 | 12.40 | 47,711,948,800.00 USD | 16.97 |
| FDS | 22.53 | 5.78 | 14.06 | 6.30 | 11,573,023,744.00 USD | 18.51 |

Peers fetched as_of: 2026-12-01; SPGI reuses existing data (market data as_of: 2026-12-01); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-02-09 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-28
- Revenue (latest available single quarter): 1,567,000,000.00 USD; period 2018-01-01/2018-03-31; fiscal year/reporting period 2018/Q1
- Net income (latest available single quarter): 1,240,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/64040/000006404026000058/spgi-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiuAFBVV95cUxPTEZxNl9zOVZkSEl3dE9XN0d5V3phd01sdTFEODNQQjAyOUtfelkyS3RQM1RsQW5aM3NNZVBDWUNvSThwczA0N25vT2h5VnlPOU54d3hGcFVKM3pXZldkOVd0cnFKQ2VfSDJyNXdyYlFxOVpQejRLQlZvcktyQ3E0NjN1emdWYlNsTU14TTdYakRQRnlVdVRkNDhVWHU1aVJTTjF1QzEwVEFTTTNEckI1NFpBSFRNYV9p?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxNSmg3NnUxOXg5RXNzb1lDQTZKSUFhQkl6VHc0UHI1R21vRmNSUGI4b3o3N2FYeXZOUGtwbGN3VU9GV3U2aU5JSUQzMTY2Yk8yNHVjVF9tamxuOF9MNGtjdHZuMndrQXhKd1gybV9BSUliZWJlQkowdWNpQU4zeWtwWnFNSXNEQ3IzampybGpMSExZUkNzTHJ5N1BzbkRMWjNORU1aQndSTmxSa2lhaHhOOExzV2tjVWxMdWhHZWw1N1VCNi1lbnFoRGgzalh4a19Ic1BES3VaUdIB3AFBVV95cUxQU1hjRmtxR0hQbmxKT2pnRkpJZEdCWV9tUGdKTXZySm95WUtPUUo0aDRNVC1WMnJWR2FMVU1HMlIzd1BjQTNRUFRtWFhjZ2t3alRMVC1oLVNFczBQcElEUEJkeGRvbzB3eWxsT290RHlqbk1RS19BQml4amRUc0VscHFNbE9NNTBQVzhGdmotOEZsRHlfdEVsM1ZKMzN1aXR4enZqNks1eXBRUzhGQkVpTTNZZDZQUVo4R3BuQXYxQnhZZ1cxdVVLQnl1OVZTVFoyU2hNX2E3T1ZodmND?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOTlRWSE12TmM4LUt5VWhRNHBPak9oUHJubFdKYU5lQUlTaEttMHJuQkhIZmlfY0pnbzlaUTk1RDA3QWdIUGI0ZVdhNHdKODZCeWMzWW4ySTRaUFQtb1d1aDI2dGRUcHJQYXpkalFOYV9xalVEcGdpdUNlbU5sVnFHcG1NT1o3WjBtZmEyUFVzcXpxMnI0?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxQRmRTVVVxaE9tZ3RMYzcyV1lMRUNSc1BaaWUzWExsT1c5cjhycWpHT3djdWZKcjdsTDZiV1BTd19OY2ZVSE1XQ242aU9yY0pyTEYzNWVsdFJ6NWU0NERZa01RZWNVRW1KT0M2ZEhtZm9abURzb1RWUGU0aUlhOTVZaW1QdHdtSlVGNnZ1NWV5dENzN3dXUmFxOE5JaXR3ZFdKQTZ1dHhKVm1ZQUItWUlCWnhiYndQWW5WWmtybW1fN2kyVmE4OHRHYVJ5UUxhVVpTRVRIUTRB?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
