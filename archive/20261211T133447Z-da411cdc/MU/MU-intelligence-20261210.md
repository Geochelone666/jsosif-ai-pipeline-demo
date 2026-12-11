# MU Intelligence Report

- ticker: **MU**
- Report as_of: **2026-12-10**
- Market data as_of: **2026-12-10**
- Quant sources: https://finance.yahoo.com/quote/MU/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MU/key-statistics/
- AI analysis snapshot as_of: **2026-12-10**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-11T13:42:15.653697+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 3, 'ai': 10, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261210T125231Z-f6e71cad/MU** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 9 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 47.62%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 709.7700 |
| Return 1D (%) | -3.9657 |
| Return 1W (%) | -6.7442 |
| Return 1M (%) | -2.1155 |
| Return YTD (%) | 148.8663 |
| Return 1Y (%) | 169.4536 |
| Annualized volatility (%) | 89.0652 |
| Beta vs SPY | 3.4351 |
| Max drawdown (%) | -50.9958 |
| Sharpe (rf=0) | 1.5581 |
| Downside deviation (rf=0, %) | 55.4586 |
| Sortino (rf=0) | 2.5022 |
| Historical VaR 95% (1D, %) | 7.6794 |
| Historical ES 95% (1D, %) | 10.8711 |
| Correlation vs SPY | 0.5940 |
| Tracking error vs SPY (%) | 80.8720 |
| P/E (trailing) | 9.55 |
| P/B | 5.80 |
| EV/EBITDA | 7.03 |
| Revenue growth (%) | 379.30 |
| Forward P/E (estimate) | 3.49 |
| Gross margin (%) | 80.72 |
| Operating margin (%) | 74.59 |
| Return on equity (%) | 88.26 |
| Free cash flow yield (%) | 3.62 |
| MA50 | 825.7761 |
| Close vs MA50 (%) | -14.0481 |
| MA200 | 790.8094 |
| Close vs MA200 (%) | -10.2476 |
| RSI (14, Wilder) | 47.4544 |
| MACD (12,26) | -28.5742 |
| MACD signal (9) | -40.9156 |
| MACD histogram | 12.3415 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MU': 300, 'SPY': 300}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 709.7700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -3.9657 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -6.7442 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.1155 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 148.8663 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 169.4536 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 89.0652 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 55.4586 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.5022 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.6794 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.8711 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5940 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 80.8720 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.4351 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.9958 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.5581 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 3.4862 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 80.7160 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 74.5860 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 88.2600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.6175 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 9.5489 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.4544 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 12.3415 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -14.0481 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -10.2476 -> Clearly below the moving-average trend level.

## TAILWINDS

### Micron Stock (MU) Jumps Nearly 10% as CHIPS Act Buyback Limits Expire Ahead of Earnings
- Summary: Buyback limits expire, boosting stock by ~10% before earnings.
- Date: 2026-12-09 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQSmJsbmVEcjVQdXdOajV6bkpWY3I5cW5zU0tIQzA1RDU5SVczVkVBZk9XclNZWWxkX3BWZklTb2ppUkJIS3B5NjZKXzdseVFSQnpNV2pxYl9xbWpSdDIzQnJDU1JCTnU4X2FkZ1c2ZXdRU05oQl9MSnNPcWVTbkVrZll6cllJN2F5ZG1hUGxaemVUQlY3Z2NlcmE3Y0tjZGNtTTJKMmRzYkdJd2oxQWZRaUVBNE8?oc=5>

### Micron’s Buyback Window Opens Today: Why a Wall of Cash Could Put a Floor Under the Stock
- Summary: Micron opens its buyback window today, signaling potential share repurchases that could support the stock price.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxQLVRuZTFsWkxvWFRNMnp5aHZmTmdIbVhadGRpZW9IVGZyaVNRSGtKWFlvNE80OXFkclRXRS1yTDNRRTZZd3R0RFRCU1Fwd1B1STdGekRTWGNEYW9mbEZFUVF4U3dkbkZYc1pDSjRISW9HMkJaVUF4dHZEaHI0N2J6aWZ3UFF2cGVvZmRiNDJKX1UtWjZKVGxuSnl3MExYaG1uUmZtWTl0bWxlZHY3WXNEdmhRd19pZmhaUkNHVXpWTjlranBhUHVQRUEwRQ?oc=5>

### Micron Stock Is Rallying Today — What Top Analysts See Ahead of December 17 Earnings
- Summary: Analysts view rally positively ahead of earnings.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQcVEycVNPekthQlYxOVhwOWlOQWNNM0Y1Q0htT1A3enJ4T2dtQjBVWW9DbWpwcF9nWERaeEFDU3lSclVxUUpuMmhhUTZrM1JNQThuQkRsXy1jLVhHMFhUZUItT1ZJSEt0Xzh5cWhhaTNPOTRnUnlqaUxVc2JVTkw0eFBOWUVEbWRvaVQ0VnNtTDUwNGJLMDEwdDBzeDA?oc=5>

### Micron Technology (MU) Soars Ahead of This Multi-Billion-Dollar Move
- Summary: Micron’s stock rises ahead of a large buyback program.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPMnA4WVJPcmFIdjl2dW1wMjE5TnRmdUg2NnAyYmVjYjdUV1k0YzBVbVhTR3lwVVEwWVlyc3lka29pa2JORW9NVTlQbjNrc2s1aHdxVFZGcHNBSjlPckVDS0pCMHpRZXZZZ25taVRRMTdnWGxubHROS0N1YmVMVEt4RkNlOWo4Rkg2ZGtnTDk2V0NtNGhlU2JncWkyZThudw?oc=5>

### Why Micron Stock Suddenly Popped Today
- Summary: Micron’s share price jumps today, indicating a positive market move.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPOXJmenNCSDRobEVpOC1UVzBvYVdaaWliRHlfQXE4UHpqMjBqdURadjRtT2hiUlByMTZCX1J2YTgyWjFjTlUzSVdRWVd0ejdjQUFjeFVwTTJfd0J2SDd3ZUJGZGVSSmlpQ3pJd3lKcUZnSmlzSEhMaE53Q0l5RUR3UjRZZ1BWVzMtNHBKR1RZVGcxLUlFTnA2M01zNENRQQ?oc=5>

## HEADWINDS

### Micron Technology Stock Is Falling Thursday: What's Going On?
- Summary: Micron Technology Stock Is Falling Thursday: What's Going On?
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxOMlpxbzYzb2YtVzFFZVQ2amFyNlZqRXZ5VW5BdVR1WUd4NERMa2ZjSzRIcm11WElqeThkMGJvRHdCTDhxWnJkRlJuX01UQmxCUXphM0NtbHdkSUhFYzNHSWYzd0dPVnA2TUVDaHJLVkVzQnFFRFVicHFwRjhtREZwcW5sb0VoZlBMLWxJc1pWU1Y1OTEwYUhta1FCMXRZTk1XdzE0Rm9YTWlaLThCcnpkS01oSQ?oc=5>

### MU Stock Warning: Why This Analyst Just Downgraded Micron Stock
- Summary: MU Stock Warning: Why This Analyst Just Downgraded Micron Stock
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPZjdiNEJabWJhYWpMeEVzSFJ4d2ZPX25JYWItdEctbGVsQjkydGEwRm53RnRsLWlmYjJMcHNFcXRZbG9ud0gtZUluS2tTckJBV0ZhbnpVNjRhbHZ3MXZfMktvYWxNU180QzREYXRrdlhsV2VkcFJGR2RHR0VtSXQteGRmWTdfUkxGLWhVUzBKa1IxVVNNOGU3ZA?oc=5>

### Micron Faces ‘Limited’ Memory Oversupply Risk Amid Strong AI Demand, Says RBC — Firm Cuts MU Stock Price Target By 33%
- Summary: RBC cuts price target due to limited oversupply risk amid AI demand.
- Date: 2026-12-09 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxOQWcwa0p3RTBiTUhiekNEVXVsVkxJSGRMZXdaTDdqQUk5MnZqS1FvWENHSTBMV0pNMTZKZDBtVjR3Mlp3dno4M2IzaDd6YzRlaXNpN19CTnRLZkZ1bWFuczhNR3V4OHdDd1ctUVVtS0ZUMXEzOGkzUlBiT1dMdEFZRVctS0NfU2dDRUJLSjNxZVNvLURuZTQyVTZIenZqSDMyRTgzbDJB?oc=5>

### Stock Market Today, Dec. 10: Why Micron Stock Fell 4% Today Despite a Massive $35 Billion Buyback
- Summary: Micron’s shares fell despite a large buyback, signaling a negative market reaction.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxOU0R1MXNOWERSUUFqc3MzR1dOdjdlWGhmbkMwRWowS3pEZGRib2oyeFE1MUE0aUk2MDFIUmhvRUw1S3BkMld6WWw3R2lnSTNLYm80NnpndHNITndzaEM3aUh2WEN6YUthRUR4NmMzb2pCNTVmemxmVk9LRGRuQ1hPbktLOFdObkM2R2RUSmFQaEhmTkpxS0V3TVBRYkFPSHEzRTVOU3RpT0VaRXVFQ0NRVHBKbVB4ZVB5NTduWTBHZDMxSkhsTmk0clNqdHVkNzZhenNvUGpsZTMzS3IwMUFEZFhlaTJleDkxTy1TOQ?oc=5>

## CATALYSTS

### Micron Technology (MU) Can Restart $35 Billion Repurchases Before Earnings
- Summary: Micron Technology (MU) Can Restart $35 Billion Repurchases Before Earnings
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNdnBGWVl3NlRDbktXS3h5dC1INHB2U1RaUzdIU05KZHBDN1Z5WkdLcEtMRXlWNmhzTGtlV2x5TjBMRTRyR3RyZUVxWUdpMU5SN3V6ZC1WUWZyR0R1YXBZY2ktdW4yZG5Td2p0enhtMGo2RDRWMzBlTEdUaXROVHpuTTYxN1gwbnU1QnRjeVE1dmY3ei1zZDdlSUVnckY?oc=5>

### The Pullback Jim Cramer Wanted Before Micron Stock More Than Doubled
- Summary: Jim Cramer’s pullback predicted a rebound for Micron stock.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPanpwSU5HQ2tOWVkwWDdxcUJGemdZRkJ6Y2VyV2JtQ1c4cC1NSGI1WEp3OEdVQUdzZS0xRHhiQXA5M3FRTDIxcWxhRFhuWTd4OWhkb1B2enVfYi04aXRWb1BOTGFWdlRfa09KQ3U5VUV1WF9nN1I0cFZ3VzhtNUZ4MXpBRFFFY1A4bGtBbjlDRHZBUG1seF9ZREVWTG0xMFE?oc=5>

### Micron’s CEO Sees the Memory Supply Shortage Lasting Through 2028. Here’s What That Means for the Stock.
- Summary: CEO forecasts prolonged memory supply shortage through 2028, implying sustained demand and potential pricing power for Micron.
- Date: 2026-12-10 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxONVl4TE1ORzJUTXVpZ296VmRZQzRsOHNob2hoMmhfX2pwb1dZVDB1cVRTWWM0Ym8tNUVOenJYQjFhR3kycGVHOFpTOTlGelZiODFwb1dVZDNNVXo2Vkg3LVFBbXZPdFRkaFBza2Z4OXI0WWVrdlJUeGllWnNHcVhhdEtSRm1YbDdyNDc4Z3p3UUdNbUlreXgyUHRR?oc=5>

### Micron: It's Finally Payback Time (NASDAQ:MU)
- Summary: Micron signals potential upside, suggesting a rebound in performance and investor confidence.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMifEFVX3lxTE9lYVI3NU1tTldldkVKQlVFM1BfMXVoa1licHM3cG9pbld5N1UtTGJXNVVvdzFyWVFlemRqNHhOcnh2VzNiOTI1TWZucWpPT3RLQ1p5OTBncXItZEthY3RCaHdhbi12SklQbWN0Yko1UUxNb2d6SVlULXd6X3M?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MU** | **9.55** | **5.80** | **7.03** | **379.30** | **805,542,297,600.00 USD** | **169.45** |
| WDC | 10.50 | 11.87 | 17.54 | 55.50 | 111,076,679,680.00 USD | 63.35 |
| STX | 26.46 | 33.57 | 19.98 | 61.00 | 115,829,645,312.00 USD | 69.79 |
| NXPI | 20.02 | 5.24 | 13.13 | 19.30 | 63,330,832,384.00 USD | 10.74 |

Peers fetched as_of: 2026-12-10; MU reuses existing data (market data as_of: 2026-12-10); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-09-30
- Next expected earnings: 2026-12-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-10

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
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

- https://news.google.com/rss/articles/CBMitAFBVV95cUxQSmJsbmVEcjVQdXdOajV6bkpWY3I5cW5zU0tIQzA1RDU5SVczVkVBZk9XclNZWWxkX3BWZklTb2ppUkJIS3B5NjZKXzdseVFSQnpNV2pxYl9xbWpSdDIzQnJDU1JCTnU4X2FkZ1c2ZXdRU05oQl9MSnNPcWVTbkVrZll6cllJN2F5ZG1hUGxaemVUQlY3Z2NlcmE3Y0tjZGNtTTJKMmRzYkdJd2oxQWZRaUVBNE8?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxQLVRuZTFsWkxvWFRNMnp5aHZmTmdIbVhadGRpZW9IVGZyaVNRSGtKWFlvNE80OXFkclRXRS1yTDNRRTZZd3R0RFRCU1Fwd1B1STdGekRTWGNEYW9mbEZFUVF4U3dkbkZYc1pDSjRISW9HMkJaVUF4dHZEaHI0N2J6aWZ3UFF2cGVvZmRiNDJKX1UtWjZKVGxuSnl3MExYaG1uUmZtWTl0bWxlZHY3WXNEdmhRd19pZmhaUkNHVXpWTjlranBhUHVQRUEwRQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQcVEycVNPekthQlYxOVhwOWlOQWNNM0Y1Q0htT1A3enJ4T2dtQjBVWW9DbWpwcF9nWERaeEFDU3lSclVxUUpuMmhhUTZrM1JNQThuQkRsXy1jLVhHMFhUZUItT1ZJSEt0Xzh5cWhhaTNPOTRnUnlqaUxVc2JVTkw0eFBOWUVEbWRvaVQ0VnNtTDUwNGJLMDEwdDBzeDA?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPMnA4WVJPcmFIdjl2dW1wMjE5TnRmdUg2NnAyYmVjYjdUV1k0YzBVbVhTR3lwVVEwWVlyc3lka29pa2JORW9NVTlQbjNrc2s1aHdxVFZGcHNBSjlPckVDS0pCMHpRZXZZZ25taVRRMTdnWGxubHROS0N1YmVMVEt4RkNlOWo4Rkg2ZGtnTDk2V0NtNGhlU2JncWkyZThudw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPOXJmenNCSDRobEVpOC1UVzBvYVdaaWliRHlfQXE4UHpqMjBqdURadjRtT2hiUlByMTZCX1J2YTgyWjFjTlUzSVdRWVd0ejdjQUFjeFVwTTJfd0J2SDd3ZUJGZGVSSmlpQ3pJd3lKcUZnSmlzSEhMaE53Q0l5RUR3UjRZZ1BWVzMtNHBKR1RZVGcxLUlFTnA2M01zNENRQQ?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTE1JMWFuZ1NfakNoaW1CNDQtdFk5b1VMbGU0RDZWeUlDMUFRZHJwV2pGblN2eWw0d2NnZ0FtdFZuVTBZMVotQXFvYTRJRDYtSGc1V0pRcUk2S3cwRU9QaUNFdnFJbHNtQ3E3dTUzUXFrVVVVZVI4T0VhbkNR?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxOMlpxbzYzb2YtVzFFZVQ2amFyNlZqRXZ5VW5BdVR1WUd4NERMa2ZjSzRIcm11WElqeThkMGJvRHdCTDhxWnJkRlJuX01UQmxCUXphM0NtbHdkSUhFYzNHSWYzd0dPVnA2TUVDaHJLVkVzQnFFRFVicHFwRjhtREZwcW5sb0VoZlBMLWxJc1pWU1Y1OTEwYUhta1FCMXRZTk1XdzE0Rm9YTWlaLThCcnpkS01oSQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPZjdiNEJabWJhYWpMeEVzSFJ4d2ZPX25JYWItdEctbGVsQjkydGEwRm53RnRsLWlmYjJMcHNFcXRZbG9ud0gtZUluS2tTckJBV0ZhbnpVNjRhbHZ3MXZfMktvYWxNU180QzREYXRrdlhsV2VkcFJGR2RHR0VtSXQteGRmWTdfUkxGLWhVUzBKa1IxVVNNOGU3ZA?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxOQWcwa0p3RTBiTUhiekNEVXVsVkxJSGRMZXdaTDdqQUk5MnZqS1FvWENHSTBMV0pNMTZKZDBtVjR3Mlp3dno4M2IzaDd6YzRlaXNpN19CTnRLZkZ1bWFuczhNR3V4OHdDd1ctUVVtS0ZUMXEzOGkzUlBiT1dMdEFZRVctS0NfU2dDRUJLSjNxZVNvLURuZTQyVTZIenZqSDMyRTgzbDJB?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxOU0R1MXNOWERSUUFqc3MzR1dOdjdlWGhmbkMwRWowS3pEZGRib2oyeFE1MUE0aUk2MDFIUmhvRUw1S3BkMld6WWw3R2lnSTNLYm80NnpndHNITndzaEM3aUh2WEN6YUthRUR4NmMzb2pCNTVmemxmVk9LRGRuQ1hPbktLOFdObkM2R2RUSmFQaEhmTkpxS0V3TVBRYkFPSHEzRTVOU3RpT0VaRXVFQ0NRVHBKbVB4ZVB5NTduWTBHZDMxSkhsTmk0clNqdHVkNzZhenNvUGpsZTMzS3IwMUFEZFhlaTJleDkxTy1TOQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNdnBGWVl3NlRDbktXS3h5dC1INHB2U1RaUzdIU05KZHBDN1Z5WkdLcEtMRXlWNmhzTGtlV2x5TjBMRTRyR3RyZUVxWUdpMU5SN3V6ZC1WUWZyR0R1YXBZY2ktdW4yZG5Td2p0enhtMGo2RDRWMzBlTEdUaXROVHpuTTYxN1gwbnU1QnRjeVE1dmY3ei1zZDdlSUVnckY?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPanpwSU5HQ2tOWVkwWDdxcUJGemdZRkJ6Y2VyV2JtQ1c4cC1NSGI1WEp3OEdVQUdzZS0xRHhiQXA5M3FRTDIxcWxhRFhuWTd4OWhkb1B2enVfYi04aXRWb1BOTGFWdlRfa09KQ3U5VUV1WF9nN1I0cFZ3VzhtNUZ4MXpBRFFFY1A4bGtBbjlDRHZBUG1seF9ZREVWTG0xMFE?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxONVl4TE1ORzJUTXVpZ296VmRZQzRsOHNob2hoMmhfX2pwb1dZVDB1cVRTWWM0Ym8tNUVOenJYQjFhR3kycGVHOFpTOTlGelZiODFwb1dVZDNNVXo2Vkg3LVFBbXZPdFRkaFBza2Z4OXI0WWVrdlJUeGllWnNHcVhhdEtSRm1YbDdyNDc4Z3p3UUdNbUlreXgyUHRR?oc=5
- https://news.google.com/rss/articles/CBMifEFVX3lxTE9lYVI3NU1tTldldkVKQlVFM1BfMXVoa1licHM3cG9pbld5N1UtTGJXNVVvdzFyWVFlemRqNHhOcnh2VzNiOTI1TWZucWpPT3RLQ1p5OTBncXItZEthY3RCaHdhbi12SklQbWN0Yko1UUxNb2d6SVlULXd6X3M?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
