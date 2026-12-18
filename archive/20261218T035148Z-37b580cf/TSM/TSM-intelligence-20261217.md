# TSM Intelligence Report

- ticker: **TSM**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/TSM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TSM/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T04:09:31.955400+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 2, 'ai': 13, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261217T043442Z-8127f757/TSM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 14 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 23.81%; oldest publication 2026-12-12

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 357.0700 |
| Return 1D (%) | 7.0996 |
| Return 1W (%) | 10.1184 |
| Return 1M (%) | -0.4193 |
| Return YTD (%) | 18.7924 |
| Return 1Y (%) | 30.3431 |
| Annualized volatility (%) | 47.3892 |
| Beta vs SPY | 2.3209 |
| Max drawdown (%) | -34.4589 |
| Sharpe (rf=0) | 0.7973 |
| Downside deviation (rf=0, %) | 32.1259 |
| Sortino (rf=0) | 1.1761 |
| Historical VaR 95% (1D, %) | 4.5104 |
| Historical ES 95% (1D, %) | 6.3861 |
| Correlation vs SPY | 0.7737 |
| Tracking error vs SPY (%) | 36.5642 |
| P/E (trailing) | 23.14 |
| P/B | 68.59 |
| EV/EBITDA | 3.31 |
| Revenue growth (%) | 50.90 |
| Forward P/E (estimate) | 15.24 |
| Gross margin (%) | 65.85 |
| Operating margin (%) | 57.96 |
| Return on equity (%) | 41.86 |
| Free cash flow yield (%) | N/A |
| MA50 | 384.3815 |
| Close vs MA50 (%) | -7.1053 |
| MA200 | 399.5744 |
| Close vs MA200 (%) | -10.6374 |
| RSI (14, Wilder) | 50.2139 |
| MACD (12,26) | -14.0382 |
| MACD signal (9) | -15.6013 |
| MACD histogram | 1.5631 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TSM': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 357.0700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 7.0996 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 10.1184 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.4193 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 18.7924 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 30.3431 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 47.3892 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 32.1259 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.1761 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.5104 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.3861 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7737 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.5642 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.3209 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.4589 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.7973 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.2434 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 65.8460 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 57.9610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 41.8600 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.1413 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 50.2139 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.5631 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -7.1053 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -10.6374 -> Clearly below the moving-average trend level.

## TAILWINDS

### TSMC Stock Up 3.65% as $22.6B Texas Campus Awaits Tax Vote
- Summary: TSMC Stock Up 3.65% as $22.6B Texas Campus Awaits Tax Vote
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNdjdjQUdIUXIxeC1tWjZ1ZHNuZlV1WHd0MzF2VTZXdE9mT0hUa1lnQkRXb1VOS3NudE13NEZkblVtTHZIQlNNNWMxbDZocDBwa3hQNHhQYTFkWVM2RFlvOVFXcHlNYUlhSzlMdVpkM1JBUDhXX3NxOTZiYUQ0NElGQkp0cmRoQmsza3M1azg4UVBhdUxKSkVUTFBFRWxtdw?oc=5>

### TSMC Stocks Rise 4.72% After $22.6 Billion Texas 2-Nanometer Fab Plan
- Summary: TSMC Stocks Rise 4.72% After $22.6 Billion Texas 2-Nanometer Fab Plan
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQOVZjV2I3ZzRiS3Q1OUtqeS1mdXpmT21ESWw4b245QVozbGpOTTU0WkhFSjhKQlFYcjRFY3ItV091TGJGNzhVN2c2MWsySm44TFBWaXVlcDVkZzd2TFBVSE00RndoQlZxOU85Z1ZHamRPNERmdHRLT0w1QjE2dlNTOHVsTDdrdWU0TUhmUDFoOGxFMXBCUmQ0TWllYlY0ZEpyUDV2T0tyUGE2RWRlcE5kWVRSQ3djNWZ5T2pKcEdtT1FOX0I0dWc?oc=5>

### TSMC expands U.S. footprint with $22.6B Texas manufacturing campus
- Summary: New Texas campus adds to TSMC’s U.S. footprint, supporting growth.
- Date: 2026-12-16 | Impact: high | Horizon: medium | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNd0FiUlQxbUtJbFN3R2ZHQ3VMN0ZRWmcyVlYxbVVfeGVRVGlPbkRQWE9qclE4YnpNaW1pWWlZVnlrdFp6Y3FLRmF6MTU3V2ZfMHdLMEh2czVZRTlFb2V0N1ZTSUthS09adXZrLUdRYU5ncFFUakJncnFKRk9jbVljUXJoNEJYYjRSQjM3X01iNkotVHdQQ3N6S0FzYUNWOFJBOWc?oc=5>

### 'Immense Market Demand for Advanced Silicon,' Says TSMC CEO C.C. Wei. Taiwan Semiconductor Just Rose 3% as Goldman Sachs Lifts Its Target to $700
- Summary: TSMC CEO highlights strong silicon demand, boosting stock and analyst target.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijwJBVV95cUxORFFqd0pIcFJ6VFdrZ2UxZ0VCTzV5LTdtTk5XZ3U1WWlRUVY3NTJjUGRWdnlaSFF5el9PQXZmTEdLYURWaTBLanpXbXlncmlxOXcwODdZVXlBc3dTbExqcElacVlvb3FQWHFEWEpJQVZsZU0xQUtzUkh2d1FpLUlKb1cwMHpvQ2lHWVViSlQ0cGtZMkhaZ0NNSnZ6THRMb05tUjlWc2Z5QmI2U0poLS02Y0U4UGdadk5haUtEQ1hwc0JhejNsUjF6ajdROHBFWW5kd2Z2bGkwMTdwMmFKYk9ic29KbDBLa1JYa0pNY1RBdnNEaFJDaTRKUWdtbWVaNGVCQmRYMGZXWUlxNXNxN1E0?oc=5>

### Is Taiwan Semiconductor Manufacturing (TSM) Undervalued After Record November Revenue?
- Summary: Record November revenue suggests strong earnings, potentially undervaluation.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxNclJ6cWxXcTgtVTFYeENzd0JQemZRcXBqTkFxRmlNZ1h1dENWUkxCOXpCTnJRTnEwSzl1YzBsLUVQRnZOU0xpbUw3VGdLQWZIM2dqTVVkcmg4bi1GUmJhUi1hWF9FUGRYNWRYaGVOZUMxaVh0aUJUN0NJbnY1ZnhwT1h2TWlSd3FNeXRGbS1zcFo0VG9jV0lKbGxaVVgtaXR1cnlQQVJLMFBNX3lDclY4TXF2Rk8tdw?oc=5>

### Investors Heavily Search Taiwan Semiconductor Manufacturing Company Ltd. (TSM): Here is What You Need to Know
- Summary: High investor search interest signals growing attention to TSM, potentially boosting demand for its shares.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQVl9YRmFqS2NGUkQ3ZWlQOW42U3Yxd3FUNkJMU25GVzJqNnpRSklqa0tOTTFVZFY1aGpNTzVsQWxkRU8ydGVpbmZ3dmJaU2gzUXJFMnFUM2Q2Y1ZCT2xOVzE1T3M1UXNDUHNTUnNvZUJQRGdSWVRFSGl3ZXkxa2czQUItMGpwNHVqZXdGRDBBNkg2MXozMnhBM1dn?oc=5>

### Taiwan Semiconductor (TSM) Posted a Record November. Here’s the Catch.
- Summary: Record November earnings indicate strong financial performance.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQa3hQSUowcHlERm9yaE5nNXc2MzNUd3pyQ00yb0lpRzVQWG5iSTQ4WDlyMGJ6dWVGV3lZTUxubzBZMWZjRC02QUhObnpWckJ6MkRvSTBaTzFhWGxMQXZlRDJzYnBRVUZ3QnQyNU5mV0ZNb0NXQlNDa2ttcW9hRm1JRUhra3p6aFlmdk9jTTlSV1pVMGd1M1dlWGtGSE5KUjMzSnZkY3B3?oc=5>

### TSMC A Stronger Buy After AI Selloff, Goldman Sachs Says, As Chip Stocks Rally On US-China Cooperation Hopes
- Summary: Analyst upgrade amid AI selloff and US-China cooperation optimism.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPNDNjS2FHR2h6LXRQVFpNdFM2LXBpbXJHbWtoekltdHYwT1c4R0RYZ2d4RWwzdWRvaFlBV3lsUHRVeXFvVlpoOXVfaTRHSlhMRUlCRXpEeDhod3FCVmdicVgwc21RblZqVFg3MC14UGJUUUVKTUhROU80T0dFdTVMWm9FdHBMVmhmcDJqa3QyTUpubTJWcGpGVQ?oc=5>

### Taiwan Semiconductor, Morgan Stanley, Viking And More On CNBC’s ‘Final Trades’
- Summary: Coverage on CNBC highlights TSM’s market position and analyst interest.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxOd1NqY2pQOTUzNkh4b3Fmcjd2ZGZMUFpGR1cxTEFwejd4TzlocDJSd0xUcTNXUDlDY0xZUUppM01uNk16bmcybEhrcGU5NlR4Y2VUT2I5R1dzVl9JaVdkR1AwOXI0S1JBNWs3R0cxemhZcE41cG95V0dOME5CZHN6NTdhUUNGWXUtX0dPMkpIdi15UzhRV3NXTThTcVNPX3BhWlltellVeGx2S3pRaTFWNzJDN1E4UDhwTDRTeUVEbmZWdS1oZVNhTVRJZXhoOWRxYldFUw?oc=5>

### Taiwan Semi Locks in on Texas County For $22.6 Billion Project
- Summary: TSM invests $22.6B in Texas County project, expanding U.S. manufacturing footprint.
- Date: 2026-12-17 | Impact: high | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4AFBVV95cUxONC0wWUVlRmFyUkdmbzlmbV9YdHZOek5nNDgwaUtjZFdJaDVPTk45dTB6Y3ZGSGRxUi1SSTBDWHZLMEE2Y0xYTV96QXF6bkl0MmNPTHZ4X1lqNnRkWTE0SEV2ZVRFcEU0UlVLU1hUaHVieVd5cEpkZXQwOTRhbW5Obms5UjZPcFN0YmhlTVdTdmZrSVRuRm1mN3BuaklOUFAxU1lkUWNPU29ZTnl6UTJJWVN1NHk4RmhUX05Rb1dXUFd2UFA0eklBeTNDVE9pWWlhaEJfQXdNQVRSdS0zQVlBMg?oc=5>

### Cathie Wood's ARK Grew Its TSMC Position 21% This Week. Today, TSM Stock Is Climbing 6% as Chip Stocks Rally on U.S.-China Hopes
- Summary: Cathie Wood’s ARK increased its TSMC stake, boosting TSM stock by 6% amid chip rally hopes.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi-gFBVV95cUxNYXBtUi1hLUVSLWRORGVTR29IczZFMDlhT1ljSnM0VVNFcFpQUlBMXzA4TXBUaVNzMkxQYm04cFhEX1dMUXpqSGNmRllzQjFLVC1HTjk4dkNkWFBZeHhweWNfUlhUSF9SekJiUU0tak9nck96UGE3VzA1cF9iQlp0bGNyb0QxZ1JPRGVQTklhYWw3OGlPSXB4TVVBOHpNZjdRMzhKZzFoY3Z1bmxsbFIwYW9peWdmUlJMNUk4ajBuTnFaOHc2blRqVENQaTE3eVFRSWJlQnhqc2Y0cFFUT1dLZFNvMXBqZzdSMDlVNktCUlpZdVZvT0xwV0Rn?oc=5>

### TSMC: 1 AI Chip Stock to Hold Through 2030, Fool Says
- Summary: Analyst predicts one AI chip stock will remain strong through 2030.
- Date: 2026-12-17 | Impact: low | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOeGtlT1BSMUhSYWVraTV3QUFJNC13QnJGRDU4NG1zd0p6UEVCSjdpbExBTVhMVnR6WkJyOWh6WXNhNFdMZ3pwT0FwYkRhbU1KeEp3QnJWUVFzUVZNT09SN2pyWHVjMHpEdW1lM3R2cThtX1ZGdXMtdGRNVjdEa0hCejRRMHFYMEt2a2Q4?oc=5>

## HEADWINDS

### Why TSMC stock is plunging as Taiwan’s market loses over 1,000 points
- Summary: TSMC shares fall amid broader market sell‑off in Taiwan.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxNYXJHcGc1SXFBSGVaUEd6TUtnbmZZOFd0XzRsTEIyOHU2cUNoQ1BUM3ctRW93bFZpLVdmdjNMRFQ2RHZra3MwTnIwYzNUQ3VheU5UMWJlM3k4ZGRBQ1dQdG0zSHVBZkVKdFZGbllrTUZhbDBfN09NR1hTaWdqYlBxMG94UUtLU0tq?oc=5>

## CATALYSTS

### Taiwan Semiconductor Manufacturing (TSM) Hits Record 74% Foundry Share On AI Demand
- Summary: TSM achieved a record 74% share of foundry business driven by AI demand, boosting revenue prospects.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxNRW9CMjZXN3RlamM4TzNZbnVlanlhd3NSd2VVdThtLTZZZDc5Y2NIclpMenl6STZpdmdiSnRmaEJRaXNWcFBHRk5EUTdiOWRFa0ozQXhNWkJOMmp5bmVSOTNkQllfb0pDS0kyU0c5dDU2RGpuT09haTQtMTZ5OE43S3JFNEdJSHFrelZaQ0NYbWtVVWt0Q1ZmeUl4eVRVa1NZYzFGcUFLRQ?oc=5>

### Nvidia, TSM and Coinbase: Cathie Wood Sells $42.2M of One Stock, Buys $18.7M of the Other Two
- Summary: Cathie Wood trades TSM shares, selling and buying other stocks.
- Date: 2026-12-16 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNM2ZjQzR3dS1RalMwcE5zcjNCSGY1UlFtbEZuTVN5bEZ5cnlZbENtQkwtQTFET0tVQVJ1TERDaVY3V3RGSnpSdnBQdmlTMUN3SmsxOVJoV2IzaTlQZlRpY0dXbmQ1Z1FsOEw1dlBpYmhiSE5GVGxsMFpoSnRMdzFxTlctRUstLWVhNU5nLUlDcVYzQWxZMFkydlU4ZEhZQUpacWpuSlE5cEJRcU5ndnJpaldZQWFMWDRDLTRGMUIxT2pvZ2Jp?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TSM** | **23.14** | **68.59** | **3.31** | **50.90** | **1,851,933,982,720.00 USD** | **30.34** |
| UMC | 12.79 | 2.36 | -0.32 | 25.60 | 34,380,746,752.00 USD | 74.01 |
| GFS | 115.26 | 1.89 | 10.82 | 12.50 | 22,487,482,368.00 USD | 1.78 |
| INTC | N/A | 2.71 | 16.94 | 20.90 | 311,405,838,336.00 USD | 62.52 |

Peers fetched as_of: 2026-12-17; TSM reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-17

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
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

- https://news.google.com/rss/articles/CBMingFBVV95cUxNdjdjQUdIUXIxeC1tWjZ1ZHNuZlV1WHd0MzF2VTZXdE9mT0hUa1lnQkRXb1VOS3NudE13NEZkblVtTHZIQlNNNWMxbDZocDBwa3hQNHhQYTFkWVM2RFlvOVFXcHlNYUlhSzlMdVpkM1JBUDhXX3NxOTZiYUQ0NElGQkp0cmRoQmsza3M1azg4UVBhdUxKSkVUTFBFRWxtdw?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQOVZjV2I3ZzRiS3Q1OUtqeS1mdXpmT21ESWw4b245QVozbGpOTTU0WkhFSjhKQlFYcjRFY3ItV091TGJGNzhVN2c2MWsySm44TFBWaXVlcDVkZzd2TFBVSE00RndoQlZxOU85Z1ZHamRPNERmdHRLT0w1QjE2dlNTOHVsTDdrdWU0TUhmUDFoOGxFMXBCUmQ0TWllYlY0ZEpyUDV2T0tyUGE2RWRlcE5kWVRSQ3djNWZ5T2pKcEdtT1FOX0I0dWc?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNd0FiUlQxbUtJbFN3R2ZHQ3VMN0ZRWmcyVlYxbVVfeGVRVGlPbkRQWE9qclE4YnpNaW1pWWlZVnlrdFp6Y3FLRmF6MTU3V2ZfMHdLMEh2czVZRTlFb2V0N1ZTSUthS09adXZrLUdRYU5ncFFUakJncnFKRk9jbVljUXJoNEJYYjRSQjM3X01iNkotVHdQQ3N6S0FzYUNWOFJBOWc?oc=5
- https://news.google.com/rss/articles/CBMijwJBVV95cUxORFFqd0pIcFJ6VFdrZ2UxZ0VCTzV5LTdtTk5XZ3U1WWlRUVY3NTJjUGRWdnlaSFF5el9PQXZmTEdLYURWaTBLanpXbXlncmlxOXcwODdZVXlBc3dTbExqcElacVlvb3FQWHFEWEpJQVZsZU0xQUtzUkh2d1FpLUlKb1cwMHpvQ2lHWVViSlQ0cGtZMkhaZ0NNSnZ6THRMb05tUjlWc2Z5QmI2U0poLS02Y0U4UGdadk5haUtEQ1hwc0JhejNsUjF6ajdROHBFWW5kd2Z2bGkwMTdwMmFKYk9ic29KbDBLa1JYa0pNY1RBdnNEaFJDaTRKUWdtbWVaNGVCQmRYMGZXWUlxNXNxN1E0?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxNclJ6cWxXcTgtVTFYeENzd0JQemZRcXBqTkFxRmlNZ1h1dENWUkxCOXpCTnJRTnEwSzl1YzBsLUVQRnZOU0xpbUw3VGdLQWZIM2dqTVVkcmg4bi1GUmJhUi1hWF9FUGRYNWRYaGVOZUMxaVh0aUJUN0NJbnY1ZnhwT1h2TWlSd3FNeXRGbS1zcFo0VG9jV0lKbGxaVVgtaXR1cnlQQVJLMFBNX3lDclY4TXF2Rk8tdw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQVl9YRmFqS2NGUkQ3ZWlQOW42U3Yxd3FUNkJMU25GVzJqNnpRSklqa0tOTTFVZFY1aGpNTzVsQWxkRU8ydGVpbmZ3dmJaU2gzUXJFMnFUM2Q2Y1ZCT2xOVzE1T3M1UXNDUHNTUnNvZUJQRGdSWVRFSGl3ZXkxa2czQUItMGpwNHVqZXdGRDBBNkg2MXozMnhBM1dn?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQa3hQSUowcHlERm9yaE5nNXc2MzNUd3pyQ00yb0lpRzVQWG5iSTQ4WDlyMGJ6dWVGV3lZTUxubzBZMWZjRC02QUhObnpWckJ6MkRvSTBaTzFhWGxMQXZlRDJzYnBRVUZ3QnQyNU5mV0ZNb0NXQlNDa2ttcW9hRm1JRUhra3p6aFlmdk9jTTlSV1pVMGd1M1dlWGtGSE5KUjMzSnZkY3B3?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPNDNjS2FHR2h6LXRQVFpNdFM2LXBpbXJHbWtoekltdHYwT1c4R0RYZ2d4RWwzdWRvaFlBV3lsUHRVeXFvVlpoOXVfaTRHSlhMRUlCRXpEeDhod3FCVmdicVgwc21RblZqVFg3MC14UGJUUUVKTUhROU80T0dFdTVMWm9FdHBMVmhmcDJqa3QyTUpubTJWcGpGVQ?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxOd1NqY2pQOTUzNkh4b3Fmcjd2ZGZMUFpGR1cxTEFwejd4TzlocDJSd0xUcTNXUDlDY0xZUUppM01uNk16bmcybEhrcGU5NlR4Y2VUT2I5R1dzVl9JaVdkR1AwOXI0S1JBNWs3R0cxemhZcE41cG95V0dOME5CZHN6NTdhUUNGWXUtX0dPMkpIdi15UzhRV3NXTThTcVNPX3BhWlltellVeGx2S3pRaTFWNzJDN1E4UDhwTDRTeUVEbmZWdS1oZVNhTVRJZXhoOWRxYldFUw?oc=5
- https://news.google.com/rss/articles/CBMi4AFBVV95cUxONC0wWUVlRmFyUkdmbzlmbV9YdHZOek5nNDgwaUtjZFdJaDVPTk45dTB6Y3ZGSGRxUi1SSTBDWHZLMEE2Y0xYTV96QXF6bkl0MmNPTHZ4X1lqNnRkWTE0SEV2ZVRFcEU0UlVLU1hUaHVieVd5cEpkZXQwOTRhbW5Obms5UjZPcFN0YmhlTVdTdmZrSVRuRm1mN3BuaklOUFAxU1lkUWNPU29ZTnl6UTJJWVN1NHk4RmhUX05Rb1dXUFd2UFA0eklBeTNDVE9pWWlhaEJfQXdNQVRSdS0zQVlBMg?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPdGFCaFVQZDhfdU9LeGE2Q2RSRXRBSHBDbGVyRFNfczd3UnNUaFdfMktlZkJudDdiUkNXQU1RcnlxVU5wbGJabEdRblBiQnZfbEpaYjZCcUZCbUZxcVdyeG9uUjNIY2hfQVEyYlBIOWs1VHdBMTJHUXo4aEF0N1ZsOVdKSTRUTUlVYklMalZIbTVfMTRmdkhMTDF1OGFmdDgwa25xcnpn?oc=5
- https://news.google.com/rss/articles/CBMi-gFBVV95cUxNYXBtUi1hLUVSLWRORGVTR29IczZFMDlhT1ljSnM0VVNFcFpQUlBMXzA4TXBUaVNzMkxQYm04cFhEX1dMUXpqSGNmRllzQjFLVC1HTjk4dkNkWFBZeHhweWNfUlhUSF9SekJiUU0tak9nck96UGE3VzA1cF9iQlp0bGNyb0QxZ1JPRGVQTklhYWw3OGlPSXB4TVVBOHpNZjdRMzhKZzFoY3Z1bmxsbFIwYW9peWdmUlJMNUk4ajBuTnFaOHc2blRqVENQaTE3eVFRSWJlQnhqc2Y0cFFUT1dLZFNvMXBqZzdSMDlVNktCUlpZdVZvT0xwV0Rn?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOeGtlT1BSMUhSYWVraTV3QUFJNC13QnJGRDU4NG1zd0p6UEVCSjdpbExBTVhMVnR6WkJyOWh6WXNhNFdMZ3pwT0FwYkRhbU1KeEp3QnJWUVFzUVZNT09SN2pyWHVjMHpEdW1lM3R2cThtX1ZGdXMtdGRNVjdEa0hCejRRMHFYMEt2a2Q4?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxNYXJHcGc1SXFBSGVaUEd6TUtnbmZZOFd0XzRsTEIyOHU2cUNoQ1BUM3ctRW93bFZpLVdmdjNMRFQ2RHZra3MwTnIwYzNUQ3VheU5UMWJlM3k4ZGRBQ1dQdG0zSHVBZkVKdFZGbllrTUZhbDBfN09NR1hTaWdqYlBxMG94UUtLU0tq?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxNRW9CMjZXN3RlamM4TzNZbnVlanlhd3NSd2VVdThtLTZZZDc5Y2NIclpMenl6STZpdmdiSnRmaEJRaXNWcFBHRk5EUTdiOWRFa0ozQXhNWkJOMmp5bmVSOTNkQllfb0pDS0kyU0c5dDU2RGpuT09haTQtMTZ5OE43S3JFNEdJSHFrelZaQ0NYbWtVVWt0Q1ZmeUl4eVRVa1NZYzFGcUFLRQ?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNM2ZjQzR3dS1RalMwcE5zcjNCSGY1UlFtbEZuTVN5bEZ5cnlZbENtQkwtQTFET0tVQVJ1TERDaVY3V3RGSnpSdnBQdmlTMUN3SmsxOVJoV2IzaTlQZlRpY0dXbmQ1Z1FsOEw1dlBpYmhiSE5GVGxsMFpoSnRMdzFxTlctRUstLWVhNU5nLUlDcVYzQWxZMFkydlU4ZEhZQUpacWpuSlE5cEJRcU5ndnJpaldZQWFMWDRDLTRGMUIxT2pvZ2Jp?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
