# SPGI Intelligence Report

- ticker: **SPGI**
- Report as_of: **2026-12-08**
- Market data as_of: **2026-12-08**
- Quant sources: https://finance.yahoo.com/quote/SPGI/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SPGI/key-statistics/
- AI analysis snapshot as_of: **2026-12-08**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-09T09:32:41.719710+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 16, 'rule': 1, 'ai': 7, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/SPGI** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'directional_claim_without_event_type': 1}
- RSS source audit (metadata only, not article fact-checking): 16 unique headlines; 7 named publishers; 1 exact duplicates; 16 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-01

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 478.6100 |
| Return 1D (%) | 0.6900 |
| Return 1W (%) | 3.9417 |
| Return 1M (%) | 2.5293 |
| Return YTD (%) | -2.3181 |
| Return 1Y (%) | 3.7342 |
| Annualized volatility (%) | 31.3890 |
| Beta vs SPY | 0.3695 |
| Max drawdown (%) | -28.4781 |
| Sharpe (rf=0) | 0.2758 |
| Downside deviation (rf=0, %) | 23.4106 |
| Sortino (rf=0) | 0.3697 |
| Historical VaR 95% (1D, %) | 2.9286 |
| Historical ES 95% (1D, %) | 4.7258 |
| Correlation vs SPY | 0.1781 |
| Tracking error vs SPY (%) | 32.3260 |
| P/E (trailing) | 28.59 |
| P/B | 7.04 |
| EV/EBITDA | 18.49 |
| Revenue growth (%) | 6.80 |
| Forward P/E (estimate) | 23.72 |
| Gross margin (%) | 70.99 |
| Operating margin (%) | 44.09 |
| Return on equity (%) | 17.88 |
| Free cash flow yield (%) | 4.35 |
| MA50 | 443.4141 |
| Close vs MA50 (%) | 7.9375 |
| MA200 | 417.3989 |
| Close vs MA200 (%) | 14.6649 |
| RSI (14, Wilder) | 63.7954 |
| MACD (12,26) | 6.2399 |
| MACD signal (9) | 5.2273 |
| MACD histogram | 1.0126 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SPGI': 298, 'SPY': 298}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 478.6100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.6900 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.9417 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.5293 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -2.3181 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 3.7342 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.3890 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 23.4106 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3697 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9286 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.7258 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1781 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 32.3260 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3695 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.4781 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2758 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 23.7231 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 70.9940 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 44.0930 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 17.8760 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.3524 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 28.5908 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 63.7954 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.0126 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 7.9375 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 14.6649 -> Clearly above the moving-average trend level.

## TAILWINDS

### OpenZeppelin, now a part of S&P Global, and Bitmine to launch open...
- Summary: OpenZeppelin, now part of S&P Global, partners with Bitmine to launch a new open platform.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPNDBpS2prUlhUSXZOd2FseGFwbi1tSzE2Y1ZPeXlxZ1lvX0ZGeGJTQ0NMdmplQkh5SnlZZUg4RWxCZGVWVUNnMG11SHQyOWViT0lnMkhuM0ZMRG84dkh2YVlsSGpSN0N2YWdIb1VlZGNzcGJuRk9YSDZKdFh3UnROOThsMC0taUN1LTB1aTdkLTdtS3R5bXpnbEZR?oc=5>

### Europe's first awards for specialist lending named S&P Global Ratings its rating agency of the year.
- Summary: S&P Global Ratings wins specialist lending award, boosting brand reputation.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxQcW8zcHJYLVhnNVpvTTNjOVNkM19NUUhOSWsxcnZrN01NZVQ3VW1qQndVTTI2YXZWS2JudTc4bHNNNUNWQjZSYjEweldwMlotZzRIY0VBQXBDSkwySTZZNXBUWDZvUmg5MjZZZGVyWVBTaGF1cXYzeHlWMUNWVUhKQm53SGpQdzljd1NIb3FUMFgzWlRwaU01cE45b3dIX3lZU09ITjNsRjJXMHpRdXF4MGxZOHlxXzhzc05ad0Nn?oc=5>

### Financial exchanges & data stocks Q3 highlights: S&P Global
- Summary: S&P Global highlights Q3 performance in financial exchanges and data stocks, indicating solid market activity.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE5uNFhRcmtVMjFNOGREM1h2Q0lCVGdiQnNEbWNJZTlvMEE0X0pvbGx6ZFVITEQ5ZGZGWDJPRTNieUpLSWZobE8tTnluZEdsLXJ6RTljVXJlTDM?oc=5>

### S&P Dow Jones Indices and Kalshi Launch First Indices Based on...
- Summary: S&P Dow Jones Indices partners with Kalshi to launch new indices, expanding product offerings.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPc3EySHFsX0dFVWlUTFZGSWk1bW9QUDFUamxGbWEzWEpscmZBOERRd3RaYlJST1pLZVdzZE1IT25lUEV6Q0R4WXRhRThNSUZSUmJTcWE1X001azcxVm5uTGJlOHMwbjk3RGExTi1jYlZkYzRUMzVLZEFmZm1PZFpDTm5FMVJJSWJ5S1B3LVEzbzVNQnNBTmpYMkhLdFBaYXlpMGRj?oc=5>

## HEADWINDS

### What Wall Street Is Getting Wrong About S&P Global (SPGI) Stock
- Summary: Analysts highlight misperceptions, potentially dampening investor sentiment.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxOb0lsVG5EVVNnWjdHV0VXUkJ4SjV6anVyU3V5bENLVUF2R1ZvMzVEVWdOVWw2R2NSc2g2anRlcFFNTVVGZnZFWTBWV0EtNjhaQzNEUlBOVURrbmh2UEdWTS0tdGR3ZlBaSDJ6VUZPeGJtUkpBak42ZnVaeFk3aDBOWC1nWXcyMEVFRm1VVGhmYW8?oc=5>

### Is S&P Global Stock Underperforming the Nasdaq?
- Summary: Underperformance relative to Nasdaq may signal weakness to investors.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE9nSk1UcTB5WHNFei1Tdi1lcHpFcnpNOTZBNGo1aWotaW9zenZ0V2VuTFZpQ1g2MWFfYVBjaHJmZkZwSWlUWmFYLV9wZHkwVWZ1R2JjVTU0U0U?oc=5>

## CATALYSTS

No items in this run

## RISKS

### S&P Global (SPGI) Flags A 2027 Credit Market Risk Reward Reset
- Summary: S&P Global (SPGI) Flags A 2027 Credit Market Risk Reward Reset
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxPdXA1LTRoU0RvUFdlV1hpVFJoN0h2N2toSTdZaEYwM1Q4M1p5TkJLeEZfZEI1YnN0Q2RpdXA4UVZTYTIxWmw5YmRqRUF5dGR4N2cwVmpqQlBVR2RxS3M2NFdFcHUxT05kajhQYkNWdXpZZF82bGlTZnpZbUFMX2ZpSWN4UHI3bHZoZ0VYeFAxQVIwSWtJQWhDQlF5aEg3NXVadnpRaEVZSG1xUUx6bnJ3QS1DbnJ2M2lMZDJsallha2UzRUxYcHpCSV9MLUk2Y2plSk5vd29R0gHbAUFVX3lxTE9aT2RHM0RUMlZRY2pucnc0a1gyalJMYWNBZ3U2Vk42b3IyemgtOExFZUlueWxIYjFmS1o5ZHVESDhsbHMyNDFIb3IxUy1UaTR1NUhIVGI3RDU2Y2NwNHJDSWFTeldCdGM0TjV3WHVUbmVyd3F3TFF2bThQSXRQb2pnamMtQmRKWG9OSmNiREloTWc5cFlfOFBPQWx4cERLbW1nYlhCcHNqek1ackdtQkE3OGhQTVJheUd5Umo2RXltNFQwZFNBQ3BBdW1qMUZIejk5SmhFRnlkbnZfUQ?oc=5>

### S&P Global (SPGI) Stock Could Be 12% Overvalued As AI Compute Pricing Expands
- Summary: Analyst warns SPGI may be overvalued by 12% amid AI compute pricing expansion, signaling possible risk.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxQRTZRUnNiNjRKeTNyS0JBcl9RaDFHRXB4RGNzNmVSM1ExdnJhd1ZvTXNDSG1sM2NDQWVsd3BvQm5uZ3ZqaFNtMTNRaFJ3SGxfclEtZEQ4U040SGE1WGNmTFFWeFJGbm5CR0NHV0JrYml3ZjhUb1lTMnJJaHF6YkpvRFJSRUpKWFhDM3pwRkx6SHhWM21kNzdsUG9sQWIwR2xXN1BaaTgzdGtweTAwM0dfQWd5dklZNlJkZl9PWXRKR0kwLWtYMDJLcmV1ZC1wSWI4Y3RnNzBtY9IB3AFBVV95cUxOYWR2bHJuLUZQUjNuendlRlNBU3FTWXdxMnYxRkg0MkdYSXlIa3ZDNVJFd04tTmNRanlZUUpzN3dHeGVVbk1JZlNla1o3MDhMQk13MEczSzNOY2Q2Nm8xNkZuUXZpMjF3NEllUmVZdF9PZ1lrWGRUVmhqaDlpa2pPNVQ4U01OWHJrYTFuRzhjaDR6TS1ZN0tWZ3pXTTdyOThmTFFjZ04wX3lsX3A2V2R0V1Rxcnc4Q0drVlFaYzJnMEtiOW9YdzZiOHRvQ1hOeXg2RVRhUnpnOXBTWUVf?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SPGI** | **28.59** | **7.04** | **18.49** | **6.80** | **138,749,034,496.00 USD** | **3.73** |
| MCO | 30.31 | 26.57 | 22.96 | 0.80 | 86,820,700,160.00 USD | 4.28 |
| MSCI | 34.88 | -15.81 | 26.85 | 12.40 | 47,561,801,728.00 USD | 25.68 |
| FDS | 22.47 | 5.95 | 14.65 | 6.30 | 11,916,766,208.00 USD | 19.88 |

Peers fetched as_of: 2026-12-08; SPGI reuses existing data (market data as_of: 2026-12-08); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-02-09 (yfinance; expected dates may change)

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
- Filing date: 2026-10-28
- Revenue (latest available single quarter): 1,567,000,000.00 USD; period 2018-01-01/2018-03-31; fiscal year/reporting period 2018/Q1
- Net income (latest available single quarter): 1,240,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/64040/000006404026000058/spgi-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimgFBVV95cUxPNDBpS2prUlhUSXZOd2FseGFwbi1tSzE2Y1ZPeXlxZ1lvX0ZGeGJTQ0NMdmplQkh5SnlZZUg4RWxCZGVWVUNnMG11SHQyOWViT0lnMkhuM0ZMRG84dkh2YVlsSGpSN0N2YWdIb1VlZGNzcGJuRk9YSDZKdFh3UnROOThsMC0taUN1LTB1aTdkLTdtS3R5bXpnbEZR?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxQcW8zcHJYLVhnNVpvTTNjOVNkM19NUUhOSWsxcnZrN01NZVQ3VW1qQndVTTI2YXZWS2JudTc4bHNNNUNWQjZSYjEweldwMlotZzRIY0VBQXBDSkwySTZZNXBUWDZvUmg5MjZZZGVyWVBTaGF1cXYzeHlWMUNWVUhKQm53SGpQdzljd1NIb3FUMFgzWlRwaU01cE45b3dIX3lZU09ITjNsRjJXMHpRdXF4MGxZOHlxXzhzc05ad0Nn?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE5uNFhRcmtVMjFNOGREM1h2Q0lCVGdiQnNEbWNJZTlvMEE0X0pvbGx6ZFVITEQ5ZGZGWDJPRTNieUpLSWZobE8tTnluZEdsLXJ6RTljVXJlTDM?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPc3EySHFsX0dFVWlUTFZGSWk1bW9QUDFUamxGbWEzWEpscmZBOERRd3RaYlJST1pLZVdzZE1IT25lUEV6Q0R4WXRhRThNSUZSUmJTcWE1X001azcxVm5uTGJlOHMwbjk3RGExTi1jYlZkYzRUMzVLZEFmZm1PZFpDTm5FMVJJSWJ5S1B3LVEzbzVNQnNBTmpYMkhLdFBaYXlpMGRj?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxOb0lsVG5EVVNnWjdHV0VXUkJ4SjV6anVyU3V5bENLVUF2R1ZvMzVEVWdOVWw2R2NSc2g2anRlcFFNTVVGZnZFWTBWV0EtNjhaQzNEUlBOVURrbmh2UEdWTS0tdGR3ZlBaSDJ6VUZPeGJtUkpBak42ZnVaeFk3aDBOWC1nWXcyMEVFRm1VVGhmYW8?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE9nSk1UcTB5WHNFei1Tdi1lcHpFcnpNOTZBNGo1aWotaW9zenZ0V2VuTFZpQ1g2MWFfYVBjaHJmZkZwSWlUWmFYLV9wZHkwVWZ1R2JjVTU0U0U?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOMVU5STM1VDY2Z3h3SVRlTjJhVVdsUzlIVXVqUnpPVWY3dWRYMjlvemt2anFHaktIX3ZHSzJqc2RJTGQ4YTZLZk5LRzlNTXJwVTZoZmlJaUJEb0dPTHlEWkxwY01uajlGazZGTnJpMjRCT2hkQ3EzZG1jUEM4ME81Z1JwMGozSnlOTnVJc3NGV0VMRVU1?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxPdXA1LTRoU0RvUFdlV1hpVFJoN0h2N2toSTdZaEYwM1Q4M1p5TkJLeEZfZEI1YnN0Q2RpdXA4UVZTYTIxWmw5YmRqRUF5dGR4N2cwVmpqQlBVR2RxS3M2NFdFcHUxT05kajhQYkNWdXpZZF82bGlTZnpZbUFMX2ZpSWN4UHI3bHZoZ0VYeFAxQVIwSWtJQWhDQlF5aEg3NXVadnpRaEVZSG1xUUx6bnJ3QS1DbnJ2M2lMZDJsallha2UzRUxYcHpCSV9MLUk2Y2plSk5vd29R0gHbAUFVX3lxTE9aT2RHM0RUMlZRY2pucnc0a1gyalJMYWNBZ3U2Vk42b3IyemgtOExFZUlueWxIYjFmS1o5ZHVESDhsbHMyNDFIb3IxUy1UaTR1NUhIVGI3RDU2Y2NwNHJDSWFTeldCdGM0TjV3WHVUbmVyd3F3TFF2bThQSXRQb2pnamMtQmRKWG9OSmNiREloTWc5cFlfOFBPQWx4cERLbW1nYlhCcHNqek1ackdtQkE3OGhQTVJheUd5Umo2RXltNFQwZFNBQ3BBdW1qMUZIejk5SmhFRnlkbnZfUQ?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxQRTZRUnNiNjRKeTNyS0JBcl9RaDFHRXB4RGNzNmVSM1ExdnJhd1ZvTXNDSG1sM2NDQWVsd3BvQm5uZ3ZqaFNtMTNRaFJ3SGxfclEtZEQ4U040SGE1WGNmTFFWeFJGbm5CR0NHV0JrYml3ZjhUb1lTMnJJaHF6YkpvRFJSRUpKWFhDM3pwRkx6SHhWM21kNzdsUG9sQWIwR2xXN1BaaTgzdGtweTAwM0dfQWd5dklZNlJkZl9PWXRKR0kwLWtYMDJLcmV1ZC1wSWI4Y3RnNzBtY9IB3AFBVV95cUxOYWR2bHJuLUZQUjNuendlRlNBU3FTWXdxMnYxRkg0MkdYSXlIa3ZDNVJFd04tTmNRanlZUUpzN3dHeGVVbk1JZlNla1o3MDhMQk13MEczSzNOY2Q2Nm8xNkZuUXZpMjF3NEllUmVZdF9PZ1lrWGRUVmhqaDlpa2pPNVQ4U01OWHJrYTFuRzhjaDR6TS1ZN0tWZ3pXTTdyOThmTFFjZ04wX3lsX3A2V2R0V1Rxcnc4Q0drVlFaYzJnMEtiOW9YdzZiOHRvQ1hOeXg2RVRhUnpnOXBTWUVf?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
