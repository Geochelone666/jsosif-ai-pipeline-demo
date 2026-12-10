# MU Intelligence Report

- ticker: **MU**
- Report as_of: **2026-12-09**
- Market data as_of: **2026-12-09**
- Quant sources: https://finance.yahoo.com/quote/MU/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MU/key-statistics/
- AI analysis snapshot as_of: **2026-12-09**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-10T13:04:37.956286+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 2, 'ai': 14, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261209T093044Z-532e7f5b/MU** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 2}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 9 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 47.62%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 739.0800 |
| Return 1D (%) | 11.1148 |
| Return 1W (%) | 2.7199 |
| Return 1M (%) | 0.8088 |
| Return YTD (%) | 159.1432 |
| Return 1Y (%) | 193.1303 |
| Annualized volatility (%) | 89.0352 |
| Beta vs SPY | 3.5132 |
| Max drawdown (%) | -50.9958 |
| Sharpe (rf=0) | 1.6538 |
| Downside deviation (rf=0, %) | 55.3161 |
| Sortino (rf=0) | 2.6618 |
| Historical VaR 95% (1D, %) | 7.6794 |
| Historical ES 95% (1D, %) | 10.8712 |
| Correlation vs SPY | 0.5968 |
| Tracking error vs SPY (%) | 80.9231 |
| P/E (trailing) | 8.95 |
| P/B | 6.04 |
| EV/EBITDA | 7.33 |
| Revenue growth (%) | 379.30 |
| Forward P/E (estimate) | 3.63 |
| Gross margin (%) | 80.72 |
| Operating margin (%) | 74.59 |
| Return on equity (%) | 88.26 |
| Free cash flow yield (%) | 3.47 |
| MA50 | 832.8795 |
| Close vs MA50 (%) | -11.2621 |
| MA200 | 789.4039 |
| Close vs MA200 (%) | -6.3749 |
| RSI (14, Wilder) | 49.9637 |
| MACD (12,26) | -31.2355 |
| MACD signal (9) | -44.0010 |
| MACD histogram | 12.7655 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MU': 299, 'SPY': 299}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 739.0800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 11.1148 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.7199 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.8088 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 159.1432 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 193.1303 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 89.0352 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 55.3161 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.6618 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.6794 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.8712 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5968 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 80.9231 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.5132 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.9958 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.6538 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 3.6302 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 80.7160 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 74.5860 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 88.2600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.4740 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 8.9488 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 49.9637 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 12.7655 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -11.2621 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -6.3749 -> Clearly below the moving-average trend level.

## TAILWINDS

### Micron Stock Is on Track to More Than Double for a 2nd Straight Year. History Says What Happened the Only Other Time.
- Summary: Micron stock projected to double again, citing historical precedent.
- Date: 2026-12-08 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxOZGVrNmxvbk1jYTB5M3BTcnY1S1B6Q0tHMUdKN3NyQjJTNmpuS0J2aTBuclM2TXBvTTlocmpaWG5aSjFsaFAxa2pPYXc0MnZUVjFCYWYwSE51UVVYMjdpeTJqa2djYnF4Ri0zakM3cGVBaFJPNnRnUEZLYzRCamdhZjNfUlhkMEZkdGhTWWtzQXVZeEE4SUhaY2hFd3B0TzVNUkZXUVhnZ1FpYjA4LXlpdml0Y245cElKYUE?oc=5>

### Micron stock surges as lockup for stock repurchases expires
- Summary: Micron’s stock price jumps as the lockup period for its repurchase program ends, allowing the company to buy back shares.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxNREp4NTA3VjRWUmVNWXg5RmxtSTdUTDdrTndsRXltN2RvNkVNTzBHTDFEY21vdlBvNTE5aGFVb1c5U1p5c1VWM1JyTEtkTS1Oa1RwdHg3UWphLVB3WFZjVndtU0lseUF0OGJRa2dBNWJqa1JrVkJObF8zS2RCOUlGXzVzLTNHRG82MF96MHRvdlRGcFA5WW5xOE5seExVVldXT1EzM1p5SFk1TlN6ZkZVNWtlSlpyQTVOWHc?oc=5>

### Micron’s Buyback Window Opens Today: Why a Wall of Cash Could Put a Floor Under the Stock
- Summary: Micron opens its buyback window today, signaling potential share repurchases that could support the stock price.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxQLVRuZTFsWkxvWFRNMnp5aHZmTmdIbVhadGRpZW9IVGZyaVNRSGtKWFlvNE80OXFkclRXRS1yTDNRRTZZd3R0RFRCU1Fwd1B1STdGekRTWGNEYW9mbEZFUVF4U3dkbkZYc1pDSjRISW9HMkJaVUF4dHZEaHI0N2J6aWZ3UFF2cGVvZmRiNDJKX1UtWjZKVGxuSnl3MExYaG1uUmZtWTl0bWxlZHY3WXNEdmhRd19pZmhaUkNHVXpWTjlranBhUHVQRUEwRQ?oc=5>

### Micron Stock (MU) Jumps Nearly 10% as CHIPS Act Buyback Limits Expire Ahead of Earnings
- Summary: Buyback limits expire, boosting stock by ~10% before earnings.
- Date: 2026-12-09 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQSmJsbmVEcjVQdXdOajV6bkpWY3I5cW5zU0tIQzA1RDU5SVczVkVBZk9XclNZWWxkX3BWZklTb2ppUkJIS3B5NjZKXzdseVFSQnpNV2pxYl9xbWpSdDIzQnJDU1JCTnU4X2FkZ1c2ZXdRU05oQl9MSnNPcWVTbkVrZll6cllJN2F5ZG1hUGxaemVUQlY3Z2NlcmE3Y0tjZGNtTTJKMmRzYkdJd2oxQWZRaUVBNE8?oc=5>

### Why Micron Stock Suddenly Popped Today
- Summary: Stock surged today, indicating positive market sentiment.
- Date: 2026-12-09 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPOXJmenNCSDRobEVpOC1UVzBvYVdaaWliRHlfQXE4UHpqMjBqdURadjRtT2hiUlByMTZCX1J2YTgyWjFjTlUzSVdRWVd0ejdjQUFjeFVwTTJfd0J2SDd3ZUJGZGVSSmlpQ3pJd3lKcUZnSmlzSEhMaE53Q0l5RUR3UjRZZ1BWVzMtNHBKR1RZVGcxLUlFTnA2M01zNENRQQ?oc=5>

### Micron Stock Is Rallying Today — What Top Analysts See Ahead of December 17 Earnings
- Summary: Analysts view rally positively ahead of earnings.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQcVEycVNPekthQlYxOVhwOWlOQWNNM0Y1Q0htT1A3enJ4T2dtQjBVWW9DbWpwcF9nWERaeEFDU3lSclVxUUpuMmhhUTZrM1JNQThuQkRsXy1jLVhHMFhUZUItT1ZJSEt0Xzh5cWhhaTNPOTRnUnlqaUxVc2JVTkw0eFBOWUVEbWRvaVQ0VnNtTDUwNGJLMDEwdDBzeDA?oc=5>

### What You Need to Know About the 2-Year Buyback Restriction That Just Ended for Micron and Why MU Stock Is Surging Today
- Summary: Micron’s 2‑year buyback restriction ended, lifting investor confidence and driving the stock higher.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi9gFBVV95cUxNWXYzdEwxLTd0UHNDbTRsejVRbms0QXo5Vmk1TkhEelhpcE8tTVMzd1UxLUxOeWw5cGlVZTEtbDVqWjN0WDRQZTNuc095bmhSWjJZaV82ekVLZEt4emVFWVV1b0o1YXBjMm9tMjZPR3RIYWtlVVRremJBVk15SkR6QW9QRVpzbTdLZmRFUGI5YmpZRDYxT0NQNXN1eE5KZHMtX0FXeXVDNUF1UnRqMlFBWTFmZmdqWXFocEFNR3QwVl8wY1hJYkowVXNEclZNQWw2WUpibWZhWnBydmtGTUpUWWs3MTd0dkxxeTJxQm5FaXVXOVRYamc?oc=5>

## HEADWINDS

### MU Stock Warning: Why This Analyst Just Downgraded Micron Stock
- Summary: MU Stock Warning: Why This Analyst Just Downgraded Micron Stock
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxQOEdrM0wyZ3BXTm5FQThHUVFNNm5WdklBM3RlLTFJQWJBOUZMRHREcFN1aWxveG5HQlkxQ19zV3lvZ25JLTU1VWZ0VncyWVFsczhKR2xORGdhdlpwTl83MXF5dkFtWlRaLTdNUUp1aVdjT3JIZGpOaUNRdW1TTFlya2s0STl2NTVNZGZra1pxeDY2MTd3dWRVLWZBazNfNEhZdmJ6cTlJbS0tZw?oc=5>

### Micron Faces ‘Limited’ Memory Oversupply Risk Amid Strong AI Demand, Says RBC — Firm Cuts MU Stock Price Target By 33%
- Summary: RBC cuts price target due to limited oversupply risk amid AI demand.
- Date: 2026-12-09 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxOQWcwa0p3RTBiTUhiekNEVXVsVkxJSGRMZXdaTDdqQUk5MnZqS1FvWENHSTBMV0pNMTZKZDBtVjR3Mlp3dno4M2IzaDd6YzRlaXNpN19CTnRLZkZ1bWFuczhNR3V4OHdDd1ctUVVtS0ZUMXEzOGkzUlBiT1dMdEFZRVctS0NfU2dDRUJLSjNxZVNvLURuZTQyVTZIenZqSDMyRTgzbDJB?oc=5>

### Why Is Micron Stock Falling Wednesday?
- Summary: Micron shares dropped on Wednesday amid market concerns, reflecting short‑term negative sentiment.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQZEk4Y3kzT0s5NWRsZVBxQlA1NEdCMXVVOFo0cW5oYjhVZWJkTDlVd3BsSWlvNTdHOTc3Sm05N0owbFZzUXBZdjZPRkJjLTVqbmpCaEdmTzZoVVZWSXZvU1BxNE9NNEhGYjRiZDRwdmxicDk3Ri1zYmthRDY0anNyWng0N0NYYUpRN08xQlF3eDBMdEJf?oc=5>

## CATALYSTS

### Micron Technology (MU) Can Restart $35 Billion Repurchases Before Earnings
- Summary: Micron Technology (MU) Can Restart $35 Billion Repurchases Before Earnings
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNdnBGWVl3NlRDbktXS3h5dC1INHB2U1RaUzdIU05KZHBDN1Z5WkdLcEtMRXlWNmhzTGtlV2x5TjBMRTRyR3RyZUVxWUdpMU5SN3V6ZC1WUWZyR0R1YXBZY2ktdW4yZG5Td2p0enhtMGo2RDRWMzBlTEdUaXROVHpuTTYxN1gwbnU1QnRjeVE1dmY3ei1zZDdlSUVnckY?oc=5>

### Micron Stock Is Waiting on Buybacks. What Happens When They Come.
- Summary: Micron awaiting buybacks, potential positive impact on stock price.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMieEFVX3lxTFBwVkxmdlRDaWtteHlJci1mSmZoWWM0WkNlVWlQVG5yUEpZdzNXQ3g4VUwybEE2aHprVVhRZXBscTk3XzI1TW9BTlVVaElaM1FZMUxEbjFGVHAxRUpTZnFNUWZHZm94cUtwYjdKZFJBM0NLaS1aSUFDWQ?oc=5>

### The Pullback Jim Cramer Wanted Before Micron Stock More Than Doubled
- Summary: Jim Cramer’s pullback predicted a rebound for Micron stock.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPanpwSU5HQ2tOWVkwWDdxcUJGemdZRkJ6Y2VyV2JtQ1c4cC1NSGI1WEp3OEdVQUdzZS0xRHhiQXA5M3FRTDIxcWxhRFhuWTd4OWhkb1B2enVfYi04aXRWb1BOTGFWdlRfa09KQ3U5VUV1WF9nN1I0cFZ3VzhtNUZ4MXpBRFFFY1A4bGtBbjlDRHZBUG1seF9ZREVWTG0xMFE?oc=5>

### Micron Technology Stock: Should You Buy It Before Dec. 17?
- Summary: Advice on buying Micron stock before December 17.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQRVRJd0swN2ljbWotQy1rYnZ4QVdFSWJXYjdJbmFkeDMzOG5KeXZmd3Blb3pzSm9tMVRZVXUtM3prZ3kybV8xa1pIOFBUSzhoTmNuRnZGTWU1Y1Y4NHhwSzhRX3pNdTFUTnNYV2JVTUh3a2pZZGh1S2ZHejBKWHdhTXgwMTVzWElNeGFZaW5TdEZ1S1RXTEFJaFViMnk?oc=5>

### Prediction: Micron Stock Will Do This After Its December Earnings Report
- Summary: Analysts predict a post‑earnings rally for Micron, suggesting potential upside after December results.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxQLWxRLWpHOVp6aW1jZm5VTUFuU0hXMW1vYWlxcEkzYUNBOXFHWnplODhPN18yUHFpT0gxUmNnVV91aUtKLWR1c2QyTi0xZk4xdGdXWWVvYTYzdS0yaVB2LVFIRDBiMjlybFZpdFMtdEg4YjZVSFZGR1ZQd0l2ZzNyM3BTa28xcl9hN1prZFMtMVBTd21pcGVSTHMxYzZJb0ZCNDRXOEQzMTNCUQ?oc=5>

## RISKS

### Micron Technology (MU) is Amongst the Names That Will Make You Rich in 2027
- Summary: Long‑term speculation about future gains.
- Date: 2026-12-07 | Impact: low | Horizon: long | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQZDFSRHlGUkUtaVBMRXU1WW1zT3NoR0xUS2NYS2cwMExmd2J5cWpaT1NWWkhtWTNyazhhX3dyaGZTaHpFNXRXNkdCV0ljbUZLVjh6SVYwSGF6RFpMU2dJNGJkNmRaMEdWRDlqMGFwUHBLeWtCbUdSNHJhRjZTVVNjV3d0NjdBaWhrMEVtVDlCZzk4aDBQcXRrYnpUZmhoT0V3?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MU** | **8.95** | **6.04** | **7.33** | **379.30** | **838,807,257,088.00 USD** | **193.13** |
| WDC | 10.50 | 12.61 | 18.63 | 55.50 | 117,956,747,264.00 USD | 86.16 |
| STX | 28.21 | 35.78 | 21.29 | 61.00 | 123,485,503,488.00 USD | 91.29 |
| NXPI | 20.07 | 5.46 | 13.64 | 19.30 | 66,053,005,312.00 USD | 17.41 |

Peers fetched as_of: 2026-12-09; MU reuses existing data (market data as_of: 2026-12-09); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-09-30
- Next expected earnings: 2026-12-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-09

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-10-09
- Revenue (latest available single quarter): 8,440,000,000.00 USD; period 2018-06-01/2018-08-30; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 28,243,000,000.00 USD; period 2026-02-27/2026-05-28; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiugFBVV95cUxOZGVrNmxvbk1jYTB5M3BTcnY1S1B6Q0tHMUdKN3NyQjJTNmpuS0J2aTBuclM2TXBvTTlocmpaWG5aSjFsaFAxa2pPYXc0MnZUVjFCYWYwSE51UVVYMjdpeTJqa2djYnF4Ri0zakM3cGVBaFJPNnRnUEZLYzRCamdhZjNfUlhkMEZkdGhTWWtzQXVZeEE4SUhaY2hFd3B0TzVNUkZXUVhnZ1FpYjA4LXlpdml0Y245cElKYUE?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxNREp4NTA3VjRWUmVNWXg5RmxtSTdUTDdrTndsRXltN2RvNkVNTzBHTDFEY21vdlBvNTE5aGFVb1c5U1p5c1VWM1JyTEtkTS1Oa1RwdHg3UWphLVB3WFZjVndtU0lseUF0OGJRa2dBNWJqa1JrVkJObF8zS2RCOUlGXzVzLTNHRG82MF96MHRvdlRGcFA5WW5xOE5seExVVldXT1EzM1p5SFk1TlN6ZkZVNWtlSlpyQTVOWHc?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxQLVRuZTFsWkxvWFRNMnp5aHZmTmdIbVhadGRpZW9IVGZyaVNRSGtKWFlvNE80OXFkclRXRS1yTDNRRTZZd3R0RFRCU1Fwd1B1STdGekRTWGNEYW9mbEZFUVF4U3dkbkZYc1pDSjRISW9HMkJaVUF4dHZEaHI0N2J6aWZ3UFF2cGVvZmRiNDJKX1UtWjZKVGxuSnl3MExYaG1uUmZtWTl0bWxlZHY3WXNEdmhRd19pZmhaUkNHVXpWTjlranBhUHVQRUEwRQ?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQSmJsbmVEcjVQdXdOajV6bkpWY3I5cW5zU0tIQzA1RDU5SVczVkVBZk9XclNZWWxkX3BWZklTb2ppUkJIS3B5NjZKXzdseVFSQnpNV2pxYl9xbWpSdDIzQnJDU1JCTnU4X2FkZ1c2ZXdRU05oQl9MSnNPcWVTbkVrZll6cllJN2F5ZG1hUGxaemVUQlY3Z2NlcmE3Y0tjZGNtTTJKMmRzYkdJd2oxQWZRaUVBNE8?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPOXJmenNCSDRobEVpOC1UVzBvYVdaaWliRHlfQXE4UHpqMjBqdURadjRtT2hiUlByMTZCX1J2YTgyWjFjTlUzSVdRWVd0ejdjQUFjeFVwTTJfd0J2SDd3ZUJGZGVSSmlpQ3pJd3lKcUZnSmlzSEhMaE53Q0l5RUR3UjRZZ1BWVzMtNHBKR1RZVGcxLUlFTnA2M01zNENRQQ?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxOT19UbmtJXzVFOVV5cllUaVhSQjdSa090ckFyNzZWLU5GdDF4ejU5eGFwWXY3bkx6YzhFbk01R3o1b1pZbzZLOWlGYTlTWW1iUzV6TVBRUnVYeXpwcjRqQjZnNzFxZ25tTmtGX3plLXpHN1k0TVREQmk0c2VIWldxVklZUklLa0Nx?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQcVEycVNPekthQlYxOVhwOWlOQWNNM0Y1Q0htT1A3enJ4T2dtQjBVWW9DbWpwcF9nWERaeEFDU3lSclVxUUpuMmhhUTZrM1JNQThuQkRsXy1jLVhHMFhUZUItT1ZJSEt0Xzh5cWhhaTNPOTRnUnlqaUxVc2JVTkw0eFBOWUVEbWRvaVQ0VnNtTDUwNGJLMDEwdDBzeDA?oc=5
- https://news.google.com/rss/articles/CBMi9gFBVV95cUxNWXYzdEwxLTd0UHNDbTRsejVRbms0QXo5Vmk1TkhEelhpcE8tTVMzd1UxLUxOeWw5cGlVZTEtbDVqWjN0WDRQZTNuc095bmhSWjJZaV82ekVLZEt4emVFWVV1b0o1YXBjMm9tMjZPR3RIYWtlVVRremJBVk15SkR6QW9QRVpzbTdLZmRFUGI5YmpZRDYxT0NQNXN1eE5KZHMtX0FXeXVDNUF1UnRqMlFBWTFmZmdqWXFocEFNR3QwVl8wY1hJYkowVXNEclZNQWw2WUpibWZhWnBydmtGTUpUWWs3MTd0dkxxeTJxQm5FaXVXOVRYamc?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQOEdrM0wyZ3BXTm5FQThHUVFNNm5WdklBM3RlLTFJQWJBOUZMRHREcFN1aWxveG5HQlkxQ19zV3lvZ25JLTU1VWZ0VncyWVFsczhKR2xORGdhdlpwTl83MXF5dkFtWlRaLTdNUUp1aVdjT3JIZGpOaUNRdW1TTFlya2s0STl2NTVNZGZra1pxeDY2MTd3dWRVLWZBazNfNEhZdmJ6cTlJbS0tZw?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxOQWcwa0p3RTBiTUhiekNEVXVsVkxJSGRMZXdaTDdqQUk5MnZqS1FvWENHSTBMV0pNMTZKZDBtVjR3Mlp3dno4M2IzaDd6YzRlaXNpN19CTnRLZkZ1bWFuczhNR3V4OHdDd1ctUVVtS0ZUMXEzOGkzUlBiT1dMdEFZRVctS0NfU2dDRUJLSjNxZVNvLURuZTQyVTZIenZqSDMyRTgzbDJB?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxQZEk4Y3kzT0s5NWRsZVBxQlA1NEdCMXVVOFo0cW5oYjhVZWJkTDlVd3BsSWlvNTdHOTc3Sm05N0owbFZzUXBZdjZPRkJjLTVqbmpCaEdmTzZoVVZWSXZvU1BxNE9NNEhGYjRiZDRwdmxicDk3Ri1zYmthRDY0anNyWng0N0NYYUpRN08xQlF3eDBMdEJf?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNdnBGWVl3NlRDbktXS3h5dC1INHB2U1RaUzdIU05KZHBDN1Z5WkdLcEtMRXlWNmhzTGtlV2x5TjBMRTRyR3RyZUVxWUdpMU5SN3V6ZC1WUWZyR0R1YXBZY2ktdW4yZG5Td2p0enhtMGo2RDRWMzBlTEdUaXROVHpuTTYxN1gwbnU1QnRjeVE1dmY3ei1zZDdlSUVnckY?oc=5
- https://news.google.com/rss/articles/CBMieEFVX3lxTFBwVkxmdlRDaWtteHlJci1mSmZoWWM0WkNlVWlQVG5yUEpZdzNXQ3g4VUwybEE2aHprVVhRZXBscTk3XzI1TW9BTlVVaElaM1FZMUxEbjFGVHAxRUpTZnFNUWZHZm94cUtwYjdKZFJBM0NLaS1aSUFDWQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPanpwSU5HQ2tOWVkwWDdxcUJGemdZRkJ6Y2VyV2JtQ1c4cC1NSGI1WEp3OEdVQUdzZS0xRHhiQXA5M3FRTDIxcWxhRFhuWTd4OWhkb1B2enVfYi04aXRWb1BOTGFWdlRfa09KQ3U5VUV1WF9nN1I0cFZ3VzhtNUZ4MXpBRFFFY1A4bGtBbjlDRHZBUG1seF9ZREVWTG0xMFE?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQRVRJd0swN2ljbWotQy1rYnZ4QVdFSWJXYjdJbmFkeDMzOG5KeXZmd3Blb3pzSm9tMVRZVXUtM3prZ3kybV8xa1pIOFBUSzhoTmNuRnZGTWU1Y1Y4NHhwSzhRX3pNdTFUTnNYV2JVTUh3a2pZZGh1S2ZHejBKWHdhTXgwMTVzWElNeGFZaW5TdEZ1S1RXTEFJaFViMnk?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQLWxRLWpHOVp6aW1jZm5VTUFuU0hXMW1vYWlxcEkzYUNBOXFHWnplODhPN18yUHFpT0gxUmNnVV91aUtKLWR1c2QyTi0xZk4xdGdXWWVvYTYzdS0yaVB2LVFIRDBiMjlybFZpdFMtdEg4YjZVSFZGR1ZQd0l2ZzNyM3BTa28xcl9hN1prZFMtMVBTd21pcGVSTHMxYzZJb0ZCNDRXOEQzMTNCUQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQZDFSRHlGUkUtaVBMRXU1WW1zT3NoR0xUS2NYS2cwMExmd2J5cWpaT1NWWkhtWTNyazhhX3dyaGZTaHpFNXRXNkdCV0ljbUZLVjh6SVYwSGF6RFpMU2dJNGJkNmRaMEdWRDlqMGFwUHBLeWtCbUdSNHJhRjZTVVNjV3d0NjdBaWhrMEVtVDlCZzk4aDBQcXRrYnpUZmhoT0V3?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
