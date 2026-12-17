# TSM Intelligence Report

- ticker: **TSM**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/TSM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TSM/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:38:22.807970+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 3, 'ai': 13, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **0** exact headline/source/date matches; prior report **N/A** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 13 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-12

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 333.4000 |
| Return 1D (%) | 5.0376 |
| Return 1W (%) | -2.0478 |
| Return 1M (%) | -10.4463 |
| Return YTD (%) | 10.9177 |
| Return 1Y (%) | 17.4985 |
| Annualized volatility (%) | 47.0075 |
| Beta vs SPY | 2.3341 |
| Max drawdown (%) | -34.4589 |
| Sharpe (rf=0) | 0.5784 |
| Downside deviation (rf=0, %) | 32.3118 |
| Sortino (rf=0) | 0.8414 |
| Historical VaR 95% (1D, %) | 4.5104 |
| Historical ES 95% (1D, %) | 6.3861 |
| Correlation vs SPY | 0.7693 |
| Tracking error vs SPY (%) | 36.4588 |
| P/E (trailing) | 20.94 |
| P/B | 64.04 |
| EV/EBITDA | 3.04 |
| Revenue growth (%) | 50.90 |
| Forward P/E (estimate) | 14.23 |
| Gross margin (%) | 65.85 |
| Operating margin (%) | 57.96 |
| Return on equity (%) | 41.86 |
| Free cash flow yield (%) | N/A |
| MA50 | 386.6547 |
| Close vs MA50 (%) | -13.7732 |
| MA200 | 399.5568 |
| Close vs MA200 (%) | -16.5575 |
| RSI (14, Wilder) | 42.5200 |
| MACD (12,26) | -16.7642 |
| MACD signal (9) | -15.9921 |
| MACD histogram | -0.7721 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TSM': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 333.4000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 5.0376 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.0478 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -10.4463 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 10.9177 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 17.4985 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 47.0075 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 32.3118 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.8414 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.5104 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.3861 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7693 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.4588 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.3341 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.4589 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5784 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.2329 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 65.8460 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 57.9610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 41.8600 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 20.9422 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.5200 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.7721 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -13.7732 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -16.5575 -> Clearly below the moving-average trend level.

## TAILWINDS

### TSMC Stock Up 3.65% as $22.6B Texas Campus Awaits Tax Vote
- Summary: TSMC Stock Up 3.65% as $22.6B Texas Campus Awaits Tax Vote
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNdjdjQUdIUXIxeC1tWjZ1ZHNuZlV1WHd0MzF2VTZXdE9mT0hUa1lnQkRXb1VOS3NudE13NEZkblVtTHZIQlNNNWMxbDZocDBwa3hQNHhQYTFkWVM2RFlvOVFXcHlNYUlhSzlMdVpkM1JBUDhXX3NxOTZiYUQ0NElGQkp0cmRoQmsza3M1azg4UVBhdUxKSkVUTFBFRWxtdw?oc=5>

### Taiwan Semiconductor Manufacturing Co Ltd (TSM) Stock Up 5.0% and Still Undervalued -- GF Score: 100/100
- Summary: Taiwan Semiconductor Manufacturing Co Ltd (TSM) Stock Up 5.0% and Still Undervalued -- GF Score: 100/100
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxQaDB5Tjc0UjdBd3ZseVFEQ3lyRm00aHl0c0ZrSjRSN25nQmIwWEdIRXJZd0dvSHBjaFVXdERSZC1PUk90V0ltY3ZjZG9NU2FMRDA1b1NuYXNrODRwVFJObEVjTGc4dWF5ZWJvY1lHWkFpYUxHSUprUVp3LWljaVMtUWw3andna3RnX2NBTXhpelNGS3prVVZlWjlQX2tXOFdHbnFUX1BmbWFWQUgwdTQ4MXNTODZURDJMSmFkcXB2aU1zT1RTVGpsc0R1dWpaeE0?oc=5>

### TSMC Stock Rises After $22.6 Billion Texas Chipmaking Expansion Plan
- Summary: TSMC Stock Rises After $22.6 Billion Texas Chipmaking Expansion Plan
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxNaFpDOHp1SDE4TXNZdWNwazZmVEtCN2dScXJ2azZQVTExMkdhQUV5OWlOb2JTb25kNmlTbzhUTXM5OERwZDdoWUZDYm1weFpVYmsyRkIyZmRlMnRBMFZXcW9YWjVVNVNiNnFkR3hkVk9mOF85bUdNSlNVMjVxZFY5bmZoS196TkExMUZzUWpOYVVuZzdRMjVYb1BCYm1uM3RQYTcycVhXeDU3aGJiaDF2U0Q4T2FhdFJENU9EWVR3c0JGanRfeXc?oc=5>

### 'Immense Market Demand for Advanced Silicon,' Says TSMC CEO C.C. Wei. Taiwan Semiconductor Just Rose 3% as Goldman Sachs Lifts Its Target to $700
- Summary: TSMC CEO highlights strong silicon demand, boosting stock and analyst target.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijwJBVV95cUxORFFqd0pIcFJ6VFdrZ2UxZ0VCTzV5LTdtTk5XZ3U1WWlRUVY3NTJjUGRWdnlaSFF5el9PQXZmTEdLYURWaTBLanpXbXlncmlxOXcwODdZVXlBc3dTbExqcElacVlvb3FQWHFEWEpJQVZsZU0xQUtzUkh2d1FpLUlKb1cwMHpvQ2lHWVViSlQ0cGtZMkhaZ0NNSnZ6THRMb05tUjlWc2Z5QmI2U0poLS02Y0U4UGdadk5haUtEQ1hwc0JhejNsUjF6ajdROHBFWW5kd2Z2bGkwMTdwMmFKYk9ic29KbDBLa1JYa0pNY1RBdnNEaFJDaTRKUWdtbWVaNGVCQmRYMGZXWUlxNXNxN1E0?oc=5>

### TSMC (TSM) Accelerates U.S. Expansion with $22.6 Billion Texas Chip Plant
- Summary: TSMC invests $22.6B in Texas, expanding U.S. manufacturing capacity.
- Date: 2026-12-16 | Impact: high | Horizon: medium | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPV1ZiRUZVd2k3NGY1WUZzczlkTWZFSU9LQ3hsaHI1MDlWUW5MSGdPS0hmekxJcThhWmQ1Xy1EZ01pSURIdG1ETnZsbjF1QlRDa0F0cTdxdG5MS2NmUW4yaENhb0R6bm00V2FWNkNOVnotWXhPc2dBblMwZDRpR0hJWHdGTEhkbE1DTXJzME1qQlhoQzgyVmZtZGlGd0RfLV84?oc=5>

### TSMC expands U.S. footprint with $22.6B Texas manufacturing campus
- Summary: New Texas campus adds to TSMC’s U.S. footprint, supporting growth.
- Date: 2026-12-16 | Impact: high | Horizon: medium | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNd0FiUlQxbUtJbFN3R2ZHQ3VMN0ZRWmcyVlYxbVVfeGVRVGlPbkRQWE9qclE4YnpNaW1pWWlZVnlrdFp6Y3FLRmF6MTU3V2ZfMHdLMEh2czVZRTlFb2V0N1ZTSUthS09adXZrLUdRYU5ncFFUakJncnFKRk9jbVljUXJoNEJYYjRSQjM3X01iNkotVHdQQ3N6S0FzYUNWOFJBOWc?oc=5>

### Investors Heavily Search Taiwan Semiconductor Manufacturing Company Ltd. (TSM): Here is What You Need to Know
- Summary: High investor search interest signals growing attention to TSM, potentially boosting demand for its shares.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQVl9YRmFqS2NGUkQ3ZWlQOW42U3Yxd3FUNkJMU25GVzJqNnpRSklqa0tOTTFVZFY1aGpNTzVsQWxkRU8ydGVpbmZ3dmJaU2gzUXJFMnFUM2Q2Y1ZCT2xOVzE1T3M1UXNDUHNTUnNvZUJQRGdSWVRFSGl3ZXkxa2czQUItMGpwNHVqZXdGRDBBNkg2MXozMnhBM1dn?oc=5>

### Is Taiwan Semiconductor Manufacturing (TSM) Undervalued After Record November Revenue?
- Summary: Record November revenue suggests strong earnings, potentially undervaluation.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxNclJ6cWxXcTgtVTFYeENzd0JQemZRcXBqTkFxRmlNZ1h1dENWUkxCOXpCTnJRTnEwSzl1YzBsLUVQRnZOU0xpbUw3VGdLQWZIM2dqTVVkcmg4bi1GUmJhUi1hWF9FUGRYNWRYaGVOZUMxaVh0aUJUN0NJbnY1ZnhwT1h2TWlSd3FNeXRGbS1zcFo0VG9jV0lKbGxaVVgtaXR1cnlQQVJLMFBNX3lDclY4TXF2Rk8tdw?oc=5>

### Taiwan Semiconductor Soars 5% on Trump-Xi Chip Talks, $22.6 Billion Texas Plant: CEO Cites “Immense Market Demand”
- Summary: Positive market demand and new Texas plant boost investor sentiment.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxORkxPcUhkVHVYb1hhY0xfbWlxVXY0TUNBQlVobkRmSXJHQXRtT3JhZEVraU5ib0U0bG1ORE5LU3lhekZxTXRnQ2JrNXowQ1laMlJuam5oNVhRWmpid3RoWEp4c2VfNVRqYmFEVms2RGhKM080SEVJamZBRVNON0N6MU9NaHFwclpLX3E5cHZNNF9IUkJKQUh2ODNYM2lSQk1q?oc=5>

### Taiwan Semiconductor (TSM) Posted a Record November. Here’s the Catch.
- Summary: Record November earnings indicate strong financial performance.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQa3hQSUowcHlERm9yaE5nNXc2MzNUd3pyQ00yb0lpRzVQWG5iSTQ4WDlyMGJ6dWVGV3lZTUxubzBZMWZjRC02QUhObnpWckJ6MkRvSTBaTzFhWGxMQXZlRDJzYnBRVUZ3QnQyNU5mV0ZNb0NXQlNDa2ttcW9hRm1JRUhra3p6aFlmdk9jTTlSV1pVMGd1M1dlWGtGSE5KUjMzSnZkY3B3?oc=5>

### TSMC A Stronger Buy After AI Selloff, Goldman Sachs Says, As Chip Stocks Rally On US-China Cooperation Hopes
- Summary: Analyst upgrade amid AI selloff and US-China cooperation optimism.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPNDNjS2FHR2h6LXRQVFpNdFM2LXBpbXJHbWtoekltdHYwT1c4R0RYZ2d4RWwzdWRvaFlBV3lsUHRVeXFvVlpoOXVfaTRHSlhMRUlCRXpEeDhod3FCVmdicVgwc21RblZqVFg3MC14UGJUUUVKTUhROU80T0dFdTVMWm9FdHBMVmhmcDJqa3QyTUpubTJWcGpGVQ?oc=5>

### Taiwan stocks reverse early losses, TSMC shares rise on report of Stabilization Fund buying (TSM)
- Summary: Stabilization Fund buying supports TSMC share price rebound.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxOakwzQXBIVldtekRBSW9rcGdwQ3psVTRXdlFJeUVCb2lpT2RrUW40SEV3WUZuRjhfMHJ0eG9hNjBPQ2U3anAzY2MteU1KY3dPc3dqRmdrRGkydjVERFBvbHdfWVhsN0lNYm9OY0tpQTEyTDJLYzVWcGZ6OW52TUxRZVA1SnFvZEZ0cnFSVmhRWmJQSGpIbmMwWjlyZTJ5S2FLUE1mUTd2TUlRaVJBSkM2R3VpWTBNT0hqeC1CZy0zWndzT2ppaXRB?oc=5>

## HEADWINDS

### Why TSMC stock is plunging as Taiwan’s market loses over 1,000 points
- Summary: TSMC shares fall amid broader market sell‑off in Taiwan.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxNYXJHcGc1SXFBSGVaUEd6TUtnbmZZOFd0XzRsTEIyOHU2cUNoQ1BUM3ctRW93bFZpLVdmdjNMRFQ2RHZra3MwTnIwYzNUQ3VheU5UMWJlM3k4ZGRBQ1dQdG0zSHVBZkVKdFZGbllrTUZhbDBfN09NR1hTaWdqYlBxMG94UUtLU0tq?oc=5>

## CATALYSTS

### Samsung, TSMC Plan $155B Texas Chip Investment - Taiwan Semiconductor (NYSE:TSM)
- Summary: TSMC and Samsung jointly invest $155B in Texas chip facilities, expanding U.S. manufacturing capacity.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQbzRtX2pZSEhROXdJdUJGaTBha2JwRzBkN1Y2dnFxNnE4c201MDVweGZWMDhJX284N0c5M2g1OFlnaXJGN3ljZ1RBUmNzVkdHWHVmODEycUpDQ0dlY3p4OXJTM1lFZm1raW1UMklPUVZzeHd5TnZMcUJwTnJnVUx6c092WldJeVBRcmJpZUV0NUl6WlpNQ1F3dEJBMVdxYTlRcERz?oc=5>

### TSMC Picks Texas’s Brazos County for Its Next $22.6 Billion Chip Campus
- Summary: TSMC’s new Texas campus expands capacity, positioning it for future demand and strengthening its competitive edge.
- Date: 2026-12-16 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxNQ0wwUkRYQkZTVzFPZHBZMEdlV1VfcGhuZkZkNXRvSl9KYzhZSy1LZ2F5d0NRc240WExjSTBGa1JzR2FNNWVXbU1FMV9sVkoxTlotRnJ3SGE2ZTJ0cDc4c1pkZDBwNlRFSjVkaENrLXh3WW9TTGdLaXlpWU51OXFiWTA4eDlEZUdvUE94Njd4Qkp3aXdxbTRFbHd1bWp6Q2JYQUVWbm9TNzNYRzJPZTVMd3FuTQ?oc=5>

### Taiwan Semiconductor Manufacturing (TSM) Hits Record 74% Foundry Share On AI Demand
- Summary: TSM achieved a record 74% share of foundry business driven by AI demand, boosting revenue prospects.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxNRW9CMjZXN3RlamM4TzNZbnVlanlhd3NSd2VVdThtLTZZZDc5Y2NIclpMenl6STZpdmdiSnRmaEJRaXNWcFBHRk5EUTdiOWRFa0ozQXhNWkJOMmp5bmVSOTNkQllfb0pDS0kyU0c5dDU2RGpuT09haTQtMTZ5OE43S3JFNEdJSHFrelZaQ0NYbWtVVWt0Q1ZmeUl4eVRVa1NZYzFGcUFLRQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TSM** | **20.94** | **64.04** | **3.04** | **50.90** | **1,729,170,112,512.00 USD** | **17.50** |
| UMC | 11.92 | 2.20 | -0.34 | 25.60 | 32,043,458,560.00 USD | 64.44 |
| GFS | 107.40 | 1.76 | 10.07 | 12.50 | 20,954,499,072.00 USD | 1.78 |
| INTC | N/A | 2.48 | 15.57 | 20.90 | 285,149,757,440.00 USD | 43.80 |

Peers fetched as_of: 2026-12-16; TSM reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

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
- https://news.google.com/rss/articles/CBMizwFBVV95cUxQaDB5Tjc0UjdBd3ZseVFEQ3lyRm00aHl0c0ZrSjRSN25nQmIwWEdIRXJZd0dvSHBjaFVXdERSZC1PUk90V0ltY3ZjZG9NU2FMRDA1b1NuYXNrODRwVFJObEVjTGc4dWF5ZWJvY1lHWkFpYUxHSUprUVp3LWljaVMtUWw3andna3RnX2NBTXhpelNGS3prVVZlWjlQX2tXOFdHbnFUX1BmbWFWQUgwdTQ4MXNTODZURDJMSmFkcXB2aU1zT1RTVGpsc0R1dWpaeE0?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNaFpDOHp1SDE4TXNZdWNwazZmVEtCN2dScXJ2azZQVTExMkdhQUV5OWlOb2JTb25kNmlTbzhUTXM5OERwZDdoWUZDYm1weFpVYmsyRkIyZmRlMnRBMFZXcW9YWjVVNVNiNnFkR3hkVk9mOF85bUdNSlNVMjVxZFY5bmZoS196TkExMUZzUWpOYVVuZzdRMjVYb1BCYm1uM3RQYTcycVhXeDU3aGJiaDF2U0Q4T2FhdFJENU9EWVR3c0JGanRfeXc?oc=5
- https://news.google.com/rss/articles/CBMijwJBVV95cUxORFFqd0pIcFJ6VFdrZ2UxZ0VCTzV5LTdtTk5XZ3U1WWlRUVY3NTJjUGRWdnlaSFF5el9PQXZmTEdLYURWaTBLanpXbXlncmlxOXcwODdZVXlBc3dTbExqcElacVlvb3FQWHFEWEpJQVZsZU0xQUtzUkh2d1FpLUlKb1cwMHpvQ2lHWVViSlQ0cGtZMkhaZ0NNSnZ6THRMb05tUjlWc2Z5QmI2U0poLS02Y0U4UGdadk5haUtEQ1hwc0JhejNsUjF6ajdROHBFWW5kd2Z2bGkwMTdwMmFKYk9ic29KbDBLa1JYa0pNY1RBdnNEaFJDaTRKUWdtbWVaNGVCQmRYMGZXWUlxNXNxN1E0?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPV1ZiRUZVd2k3NGY1WUZzczlkTWZFSU9LQ3hsaHI1MDlWUW5MSGdPS0hmekxJcThhWmQ1Xy1EZ01pSURIdG1ETnZsbjF1QlRDa0F0cTdxdG5MS2NmUW4yaENhb0R6bm00V2FWNkNOVnotWXhPc2dBblMwZDRpR0hJWHdGTEhkbE1DTXJzME1qQlhoQzgyVmZtZGlGd0RfLV84?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNd0FiUlQxbUtJbFN3R2ZHQ3VMN0ZRWmcyVlYxbVVfeGVRVGlPbkRQWE9qclE4YnpNaW1pWWlZVnlrdFp6Y3FLRmF6MTU3V2ZfMHdLMEh2czVZRTlFb2V0N1ZTSUthS09adXZrLUdRYU5ncFFUakJncnFKRk9jbVljUXJoNEJYYjRSQjM3X01iNkotVHdQQ3N6S0FzYUNWOFJBOWc?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQVl9YRmFqS2NGUkQ3ZWlQOW42U3Yxd3FUNkJMU25GVzJqNnpRSklqa0tOTTFVZFY1aGpNTzVsQWxkRU8ydGVpbmZ3dmJaU2gzUXJFMnFUM2Q2Y1ZCT2xOVzE1T3M1UXNDUHNTUnNvZUJQRGdSWVRFSGl3ZXkxa2czQUItMGpwNHVqZXdGRDBBNkg2MXozMnhBM1dn?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxNclJ6cWxXcTgtVTFYeENzd0JQemZRcXBqTkFxRmlNZ1h1dENWUkxCOXpCTnJRTnEwSzl1YzBsLUVQRnZOU0xpbUw3VGdLQWZIM2dqTVVkcmg4bi1GUmJhUi1hWF9FUGRYNWRYaGVOZUMxaVh0aUJUN0NJbnY1ZnhwT1h2TWlSd3FNeXRGbS1zcFo0VG9jV0lKbGxaVVgtaXR1cnlQQVJLMFBNX3lDclY4TXF2Rk8tdw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxORkxPcUhkVHVYb1hhY0xfbWlxVXY0TUNBQlVobkRmSXJHQXRtT3JhZEVraU5ib0U0bG1ORE5LU3lhekZxTXRnQ2JrNXowQ1laMlJuam5oNVhRWmpid3RoWEp4c2VfNVRqYmFEVms2RGhKM080SEVJamZBRVNON0N6MU9NaHFwclpLX3E5cHZNNF9IUkJKQUh2ODNYM2lSQk1q?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQa3hQSUowcHlERm9yaE5nNXc2MzNUd3pyQ00yb0lpRzVQWG5iSTQ4WDlyMGJ6dWVGV3lZTUxubzBZMWZjRC02QUhObnpWckJ6MkRvSTBaTzFhWGxMQXZlRDJzYnBRVUZ3QnQyNU5mV0ZNb0NXQlNDa2ttcW9hRm1JRUhra3p6aFlmdk9jTTlSV1pVMGd1M1dlWGtGSE5KUjMzSnZkY3B3?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPNDNjS2FHR2h6LXRQVFpNdFM2LXBpbXJHbWtoekltdHYwT1c4R0RYZ2d4RWwzdWRvaFlBV3lsUHRVeXFvVlpoOXVfaTRHSlhMRUlCRXpEeDhod3FCVmdicVgwc21RblZqVFg3MC14UGJUUUVKTUhROU80T0dFdTVMWm9FdHBMVmhmcDJqa3QyTUpubTJWcGpGVQ?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxOakwzQXBIVldtekRBSW9rcGdwQ3psVTRXdlFJeUVCb2lpT2RrUW40SEV3WUZuRjhfMHJ0eG9hNjBPQ2U3anAzY2MteU1KY3dPc3dqRmdrRGkydjVERFBvbHdfWVhsN0lNYm9OY0tpQTEyTDJLYzVWcGZ6OW52TUxRZVA1SnFvZEZ0cnFSVmhRWmJQSGpIbmMwWjlyZTJ5S2FLUE1mUTd2TUlRaVJBSkM2R3VpWTBNT0hqeC1CZy0zWndzT2ppaXRB?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxNYXJHcGc1SXFBSGVaUEd6TUtnbmZZOFd0XzRsTEIyOHU2cUNoQ1BUM3ctRW93bFZpLVdmdjNMRFQ2RHZra3MwTnIwYzNUQ3VheU5UMWJlM3k4ZGRBQ1dQdG0zSHVBZkVKdFZGbllrTUZhbDBfN09NR1hTaWdqYlBxMG94UUtLU0tq?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQbzRtX2pZSEhROXdJdUJGaTBha2JwRzBkN1Y2dnFxNnE4c201MDVweGZWMDhJX284N0c5M2g1OFlnaXJGN3ljZ1RBUmNzVkdHWHVmODEycUpDQ0dlY3p4OXJTM1lFZm1raW1UMklPUVZzeHd5TnZMcUJwTnJnVUx6c092WldJeVBRcmJpZUV0NUl6WlpNQ1F3dEJBMVdxYTlRcERz?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxNQ0wwUkRYQkZTVzFPZHBZMEdlV1VfcGhuZkZkNXRvSl9KYzhZSy1LZ2F5d0NRc240WExjSTBGa1JzR2FNNWVXbU1FMV9sVkoxTlotRnJ3SGE2ZTJ0cDc4c1pkZDBwNlRFSjVkaENrLXh3WW9TTGdLaXlpWU51OXFiWTA4eDlEZUdvUE94Njd4Qkp3aXdxbTRFbHd1bWp6Q2JYQUVWbm9TNzNYRzJPZTVMd3FuTQ?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPMVBZUUtoQVFVOVdQTVpPQ0cxb29nLWNPVDd6U2pKWDFoNTBGVTJDcGRaVHU0MlhpWXUxMkIzOTBzMjZueDdycjhSeHVJTGlrbi1NcGx4SXNMUmhhblR0RUZPakhFQXcza1lDekVPVXRQOGhVLXBmV2lVTFJzSGVvUU1XQmNFMFZLOENtcmw5VTJLeWdTTXc?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxNRW9CMjZXN3RlamM4TzNZbnVlanlhd3NSd2VVdThtLTZZZDc5Y2NIclpMenl6STZpdmdiSnRmaEJRaXNWcFBHRk5EUTdiOWRFa0ozQXhNWkJOMmp5bmVSOTNkQllfb0pDS0kyU0c5dDU2RGpuT09haTQtMTZ5OE43S3JFNEdJSHFrelZaQ0NYbWtVVWt0Q1ZmeUl4eVRVa1NZYzFGcUFLRQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
