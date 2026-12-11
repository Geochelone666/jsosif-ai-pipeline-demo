# NFLX Intelligence Report

- ticker: **NFLX**
- Report as_of: **2026-12-10**
- Market data as_of: **2026-12-10**
- Quant sources: https://finance.yahoo.com/quote/NFLX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NFLX/key-statistics/
- AI analysis snapshot as_of: **2026-12-10**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-11T13:43:12.199371+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 1, 'ai': 15, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **14** exact headline/source/date matches; prior report **20261210T125231Z-f6e71cad/NFLX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 15 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-03

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 59.9900 |
| Return 1D (%) | 0.0834 |
| Return 1W (%) | 0.3513 |
| Return 1M (%) | -5.1691 |
| Return YTD (%) | -36.0175 |
| Return 1Y (%) | -35.2928 |
| Annualized volatility (%) | 35.2742 |
| Beta vs SPY | 0.3515 |
| Max drawdown (%) | -47.3699 |
| Sharpe (rf=0) | -1.0631 |
| Downside deviation (rf=0, %) | 25.3078 |
| Sortino (rf=0) | -1.4818 |
| Historical VaR 95% (1D, %) | 3.1881 |
| Historical ES 95% (1D, %) | 4.8608 |
| Correlation vs SPY | 0.1535 |
| Tracking error vs SPY (%) | 36.2592 |
| P/E (trailing) | 17.34 |
| P/B | 8.41 |
| EV/EBITDA | 16.02 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 15.94 |
| Gross margin (%) | 50.69 |
| Operating margin (%) | 31.30 |
| Return on equity (%) | 53.46 |
| Free cash flow yield (%) | 10.34 |
| MA50 | 63.9172 |
| Close vs MA50 (%) | -6.1442 |
| MA200 | 78.6919 |
| Close vs MA200 (%) | -23.7660 |
| RSI (14, Wilder) | 44.8802 |
| MACD (12,26) | -1.2508 |
| MACD signal (9) | -1.5733 |
| MACD histogram | 0.3225 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NFLX': 300, 'SPY': 300}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 59.9900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.0834 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.3513 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.1691 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -36.0175 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -35.2928 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.2742 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 25.3078 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.4818 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1881 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.8608 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1535 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.2592 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3515 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -47.3699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -1.0631 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.9441 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 50.6850 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.2960 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 53.4630 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 10.3418 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.3381 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 44.8802 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.3225 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.1442 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -23.7660 -> Clearly below the moving-average trend level.

## TAILWINDS

### Ad Growth Plans Could Be A Game Changer For Netflix Stock (NFLX)
- Summary: Netflix plans to boost ad revenue, potentially improving future earnings.
- Date: 2026-12-08 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQUl9lSENTZ21RTDY4dWNHU0VHcHVJUkFLMTBScTVWbVN1cUYtc2plQUx0ZnRoSi1qemVIX2xaQ1N1aVNneVlXTlAydjZZMXZfRnVvdXktRnF1cmw0US13SjVqLWpfQWpnVC1sY1RWNGY0QkdzUTJ2Uzg2TFVoNXJNMEJZQjlGWDB5RTVsWkZBdTVWRzBZRWFMTGdB?oc=5>

### Netflix (NFLX) Stock May Be 32% Undervalued On New Film Label Hires
- Summary: New film label hires suggest potential upside, indicating undervaluation and growth prospects.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPQUlCTU5oYjBIb2R6Z3pBWHQ5NGpLa3hlTWhfdG5mYkFPQmRsdjdlMVJ1ZWRKQ0xfRm1aVWgyYzh6VUFqbmJybThmbXlhX3FXLVk5Ty1WdVZvTjZKb25qTEpxYllVM2JLbzBOcjhkc2FDc0hoQ1hMSjBJVnFZZ3d3LU93Tm43TUFjQXJvSUxiWGRSeTV4?oc=5>

### Netflix Stock Has a New Growth Opportunity. Could Shares Reach $100?
- Summary: Highlights potential upside and growth prospects for Netflix shares.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxOckFKaWlDM25xNXpuQjFMWXlyN082NElYSl9mdmFsRllWY09HanpDMEZNYVFRVHl5dlpyaGZ5WGlRemhDbTRwVnFWRkloOGRMV05tQU44dUVKVHFMUlFUMTZlT3hhZjlkTGNhc1hzWkRGWGtWYjNITFhfNGszY09WaUhPWnVFR3h4VkFDT0tLRjk1LV9hcnhNRFc3blcwYzJ6X01VblpVMk1CcDRELXc?oc=5>

## HEADWINDS

### Is Netflix Stock Riskier Than It Looks?
- Summary: Questions the risk profile of Netflix stock, suggesting potential volatility.
- Date: 2026-12-09 | Impact: high | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPZ3YzYV8yVlh2c20xN3ZzclpVaVpabVQ1eUJ4elBlclJkRXR4ZWE5NzNpV21KNTNLTU1LV0hsdFdaMU9vcUR4OG45U1NwX0dJeHFuTFdzVGJvSmt1d3dmbHZKbFctX3hqYnBTVTRsOFIyTFJWcjRRVG1BTDhyM3Y3Qnp6dDVxQ20zc2NpeWlHRXc0RlNhRF96Nm1kVkFyS1kt?oc=5>

### 3 Movie Theater Stocks to Buy While Netflix (NFLX) Wallows
- Summary: Commentary suggests Netflix is underperforming compared to movie theater stocks.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE9heUVReGJmWW52VUlaYjBaQk03OHlqWGVNdERObXp2WXMwOGFVNVFiQXh6ZXV2Qm9US1h2d3RFNl9MV3dhVW1BMF96bHNtSndfSV9nSEZxMmY1NjRRME54OUNET2d1eGQxVXVpS3FISlJKVmo0ZEFQOFgyLVJzT0k?oc=5>

### Could Netflix Stock Lose Half Its Value Again?
- Summary: Speculates on a possible significant decline in Netflix shares.
- Date: 2026-12-08 | Impact: high | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxQdHBCMG1rcEVRaDZCcnhEZkF6UFFsTGQxMkx2b0M2VTBsS0pHaklWNDVvQ3pMX1p6VTkxTU5Ja0VET3ROTjd1ZlFHc1RFbXRCQ0NVOGhLTHlFUGJrYm9KRDBjcXdGdmZ5TjZ1RGNPVmVXUnVuQ3daMkJxYUR0S24wQ01NQXpEMU50NERXdW9ZNEUyNHNkeWYwaF9EMGJtMjViUTRSTWY5U1AtUQ?oc=5>

### Netflix’s Ad Revenue Missed Its Own Forecast. Sarandos Says 80% Growth Is “Not Too Bad”
- Summary: Ad revenue fell short of expectations, indicating weaker performance.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNY0tma3VoSUlQNENLd0gyUFN3VzZ6VVhEVlhqX1NqYm1TUks5QTRoajl4WGpaanBFNk5iZmk0M2lINEt4R0RtOVFUbjZnMEg5NnNCd19OaWEwNkN2MjhXbHNyeXp0a2hfOG5FMXlGdnNpTVRmYnZhaTNQcklXeWo1ZndpVmN1cS1lZW5NMUZIcWhMbXJMYzhQc24tSHQwYkpyZVYtOTZsWUZXOHF1eTNXVERvYkFoQTdqNm5RTk4xYkQ2NGJo?oc=5>

### Netflix Stock (NFLX) Gets a Hold Rating from Stifel as “Better U.S. Content Execution Will Take Time”
- Summary: Stifel downgrades Netflix to Hold, citing content execution delays.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxQN2pMS0Rpc21ZQkFtRl80X2lHOXNtOFVxVVg0V3RCVE90am5MN1Q2N0dDd25qU3FVMEdSb2VmRXBkTDdEcHljT3VlYnBHY2Uyam9rZ1hPajdoa2xoV1NoZ3hQMVQ0NjFPSFNwMGNkakt3amlGR3RTeVVtQmw5LUZyUzM2c29IbDY3ZlhIOFp3QmpCVHlLQ2RmTExCdUxlMFBJNkNvTW5qVmFzeXhNelNEWDIzNHhyWHFLVmZaVkU4dGtQemJQ?oc=5>

### Netflix: Too Much Pessimism Reflected In Multiple (NASDAQ:NFLX)
- Summary: Analyst commentary highlighting negative market sentiment toward Netflix.
- Date: 2026-12-10 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNd1M4NGxZRm9va1N6OE0zV2czMm4zRHU1ak5MRjRLRkJ0RXkwQlVpbHBYcHpwcVJha0JGbHBPOXBVVTluN1RpNndqdnZOVE1NRW5kTmRWTklPOXJkV3g4ZDBPUjVwV2QzaG1XaWhUNTM4X09WU3lKOUtOX0tJb3g2bGR6eVZEemtqOXFFSUdhNUVLOXM?oc=5>

## CATALYSTS

### Netflix (NFLX) Stock Sees Modest Fair Value Cut As Analysts Debate Engagement And Ad Growth
- Summary: Netflix (NFLX) Stock Sees Modest Fair Value Cut As Analysts Debate Engagement And Ad Growth
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNSHR3REMzdExaaDVWcTBrY3BJSGhPN1RwbmtqcmJqdTA0cjhGZ3NjZ2tnYVcwZFU5MTh2Z2E0M2RKd1hBX1UzZndGQ2hMVDRrTkJiMnVzcmhKSTJncVRZbDBVRE1WZFFmYllmRTF0MkRGNFdZdGVNUm45S0ROX2JSRXd3SE9GZzBURTdWSW5OeVZwS3hFd3NmbWE0dw?oc=5>

### Netflix CEO sees long runway for double-digit growth, margin expansion with streaming (NFLX:NASDAQ)
- Summary: CEO projects sustained double‑digit growth and margin expansion via streaming.
- Date: 2026-12-07 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNalVMRThsLTZmNmdOSFNUa1hrdTNIakRIWS1lXy1CWU9XVjhPY2VxZy1sNV9ZTHVJb1JaSUFoOEdnMWd3VzVLUVpSdms4aHRibkdIckpsRWpkeVoxZENwWmhvV0dyR3NpQmdTV1d0ZjJ5Y0xPbTRraVpZMmZRaXRkamlidHd2MHp6M2s5NkZYYVdPQW5mLVJLaWs3UXlCekdmM3BBMVJjaWxoRGN4VzQ4ZFIxTnhtMFZYRVdFOTU4Zw?oc=5>

### Bill Ackman Recently Bought Netflix (NFLX) Stock. Should You?
- Summary: Major investor Bill Ackman purchased Netflix shares, indicating potential confidence in the company.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQX3pKUGxEdldNQTlvdzJNNHdHQXFHbkgwdUZXSzNmMUFyc1FUbGxWNm56M18ydmQ3UlpSYTJOaThTdkFwTEZMVFd0VlpleGFDWlo0ZnJpRGJUWENDMHVGdHp4UW9OZDJNb3FfWk9JdXJzbHFQUkRKZzQ3N29ILV9EVnB1YzFYTTVzOGpqQ09lNlRFalNRT0ctd2hrdEJLTzRmUkE?oc=5>

## RISKS

### Netflix, Inc. (NFLX) Stock Forecasts
- Summary: Analysts issue stock forecasts for Netflix.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxQVlU2ZWE1YWJYN1hVYVI4aWpnaTZpMlZkY3g2QmRXOUdiMktfS2dkSV9BcG9SYUY5U1R4R3JZM0V4OHQxbmNMZkpjSlpoMFJmLXI4a3RKTWMtamhqYk52TUpDRWNnbm9LTHRxMEJEU19NOWJfZlhSa3BLTkNxTXVEMHRSbkdwRkV4QXc?oc=5>

### Netflix, Inc. (NFLX) Stock forecasts
- Summary: Another forecast release for Netflix stock.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQR1ZEZXZKUjJkZFZYeDdiY1RFRjBBcXhLT0xKbkxoSG5QNE1JSnB0NE1JSmpVdU9QaTlPZEJOVnRHTVlSQlp3NkstbjBFZGs4Sm15V1I0cW5hU05tVHI4eV9vaV9lSlJaVFYtLUNlME1uR2lyQVBqNWN6aWJFdXliQjBWUkJ1NUc0T3pB?oc=5>

### Stifel initiated coverage on Netflix with a new price target
- Summary: Stifel sets new price target for Netflix.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNaV92UEdXYUVfRzc4ZGJtR2FOSDBDM3A3ckJFQ2ZxVTdVNFM5a2c4aElyQnhNeHp3OVhEUG9wenhqQS12UUhVdnQ4cVhqSWMxLVVGVV9zN0Z3dnRpUk5jZ0JNdEhCc0dWYXlQX1ZEQ0ZTRWdmZEZMWDk0RUgtcUdFTjdweWtRTEI5ZkF4U2dxVWZRMG55aWxFZVItRUFLYzlaWGE2WTFB?oc=5>

### Netflix (NFLX) Stock May Be 30% Undervalued As Film Label Hiring Raises Questions
- Summary: Hiring questions raise risk for Netflix stock.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxOSXo1NDduQ0VYdFFKaFFERUIxeEhiTFFvSlJ3Z0M4NTNGamhxTnBzejdSWmlWZlVaY2xDLWdIbllsZFVsb1JhaXpDenBGdGxvWDRCblhNcmloaldUd2FOdlJHREhmaERyQ25nTFdwdldqMGNzX01tWlpTdldvNkR4TzJQZFduLW9RbUUwSENobExYeDlGRFVTZ0ZIWVREVDhiTXkzNWtOeWI4NnhBd1JLSmFfTkNJTEpLUENMbHlTRGbSAcYBQVVfeXFMTzRxV045b3RLd3M3d3RlWHNWV20xby1ZUjhoemF6ekdKQXg0YXNtcl9rVDZWMUNXd2dmYzVIRTJ0OHJueE9iT1FYVWRFYWIzTThYaFhHNlpScW14a3hBeS00dk9yVXRhUXpCcWwwcVFldERvdXBhN1dnTUduVHoweHBob2hNOV9XSmNhRUdXSFNlbmJvOGRoMnhXVG1NRVNrSFFpWmRNQnFRbi1kbVRnYlRWWk9VZDFueVhqODl0cno1ajhUZW9B?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NFLX** | **17.34** | **8.41** | **16.02** | **11.80** | **246,338,502,656.00 USD** | **-35.29** |
| DIS | 23.52 | 2.06 | 12.17 | 15.50 | 226,160,214,016.00 USD | 23.43 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| CMCSA | 8.32 | 1.01 | 5.17 | -6.10 | 93,320,445,952.00 USD | 7.12 |

Peers fetched as_of: 2026-12-10; NFLX reuses existing data (market data as_of: 2026-12-10); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-19 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-10

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 12,874,176,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,663,927,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1065280/000106528026000291/nflx-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimgFBVV95cUxQUl9lSENTZ21RTDY4dWNHU0VHcHVJUkFLMTBScTVWbVN1cUYtc2plQUx0ZnRoSi1qemVIX2xaQ1N1aVNneVlXTlAydjZZMXZfRnVvdXktRnF1cmw0US13SjVqLWpfQWpnVC1sY1RWNGY0QkdzUTJ2Uzg2TFVoNXJNMEJZQjlGWDB5RTVsWkZBdTVWRzBZRWFMTGdB?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPQUlCTU5oYjBIb2R6Z3pBWHQ5NGpLa3hlTWhfdG5mYkFPQmRsdjdlMVJ1ZWRKQ0xfRm1aVWgyYzh6VUFqbmJybThmbXlhX3FXLVk5Ty1WdVZvTjZKb25qTEpxYllVM2JLbzBOcjhkc2FDc0hoQ1hMSjBJVnFZZ3d3LU93Tm43TUFjQXJvSUxiWGRSeTV4?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxOckFKaWlDM25xNXpuQjFMWXlyN082NElYSl9mdmFsRllWY09HanpDMEZNYVFRVHl5dlpyaGZ5WGlRemhDbTRwVnFWRkloOGRMV05tQU44dUVKVHFMUlFUMTZlT3hhZjlkTGNhc1hzWkRGWGtWYjNITFhfNGszY09WaUhPWnVFR3h4VkFDT0tLRjk1LV9hcnhNRFc3blcwYzJ6X01VblpVMk1CcDRELXc?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPZ3YzYV8yVlh2c20xN3ZzclpVaVpabVQ1eUJ4elBlclJkRXR4ZWE5NzNpV21KNTNLTU1LV0hsdFdaMU9vcUR4OG45U1NwX0dJeHFuTFdzVGJvSmt1d3dmbHZKbFctX3hqYnBTVTRsOFIyTFJWcjRRVG1BTDhyM3Y3Qnp6dDVxQ20zc2NpeWlHRXc0RlNhRF96Nm1kVkFyS1kt?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE9heUVReGJmWW52VUlaYjBaQk03OHlqWGVNdERObXp2WXMwOGFVNVFiQXh6ZXV2Qm9US1h2d3RFNl9MV3dhVW1BMF96bHNtSndfSV9nSEZxMmY1NjRRME54OUNET2d1eGQxVXVpS3FISlJKVmo0ZEFQOFgyLVJzT0k?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQdHBCMG1rcEVRaDZCcnhEZkF6UFFsTGQxMkx2b0M2VTBsS0pHaklWNDVvQ3pMX1p6VTkxTU5Ja0VET3ROTjd1ZlFHc1RFbXRCQ0NVOGhLTHlFUGJrYm9KRDBjcXdGdmZ5TjZ1RGNPVmVXUnVuQ3daMkJxYUR0S24wQ01NQXpEMU50NERXdW9ZNEUyNHNkeWYwaF9EMGJtMjViUTRSTWY5U1AtUQ?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNY0tma3VoSUlQNENLd0gyUFN3VzZ6VVhEVlhqX1NqYm1TUks5QTRoajl4WGpaanBFNk5iZmk0M2lINEt4R0RtOVFUbjZnMEg5NnNCd19OaWEwNkN2MjhXbHNyeXp0a2hfOG5FMXlGdnNpTVRmYnZhaTNQcklXeWo1ZndpVmN1cS1lZW5NMUZIcWhMbXJMYzhQc24tSHQwYkpyZVYtOTZsWUZXOHF1eTNXVERvYkFoQTdqNm5RTk4xYkQ2NGJo?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxQN2pMS0Rpc21ZQkFtRl80X2lHOXNtOFVxVVg0V3RCVE90am5MN1Q2N0dDd25qU3FVMEdSb2VmRXBkTDdEcHljT3VlYnBHY2Uyam9rZ1hPajdoa2xoV1NoZ3hQMVQ0NjFPSFNwMGNkakt3amlGR3RTeVVtQmw5LUZyUzM2c29IbDY3ZlhIOFp3QmpCVHlLQ2RmTExCdUxlMFBJNkNvTW5qVmFzeXhNelNEWDIzNHhyWHFLVmZaVkU4dGtQemJQ?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNd1M4NGxZRm9va1N6OE0zV2czMm4zRHU1ak5MRjRLRkJ0RXkwQlVpbHBYcHpwcVJha0JGbHBPOXBVVTluN1RpNndqdnZOVE1NRW5kTmRWTklPOXJkV3g4ZDBPUjVwV2QzaG1XaWhUNTM4X09WU3lKOUtOX0tJb3g2bGR6eVZEemtqOXFFSUdhNUVLOXM?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNSHR3REMzdExaaDVWcTBrY3BJSGhPN1RwbmtqcmJqdTA0cjhGZ3NjZ2tnYVcwZFU5MTh2Z2E0M2RKd1hBX1UzZndGQ2hMVDRrTkJiMnVzcmhKSTJncVRZbDBVRE1WZFFmYllmRTF0MkRGNFdZdGVNUm45S0ROX2JSRXd3SE9GZzBURTdWSW5OeVZwS3hFd3NmbWE0dw?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNalVMRThsLTZmNmdOSFNUa1hrdTNIakRIWS1lXy1CWU9XVjhPY2VxZy1sNV9ZTHVJb1JaSUFoOEdnMWd3VzVLUVpSdms4aHRibkdIckpsRWpkeVoxZENwWmhvV0dyR3NpQmdTV1d0ZjJ5Y0xPbTRraVpZMmZRaXRkamlidHd2MHp6M2s5NkZYYVdPQW5mLVJLaWs3UXlCekdmM3BBMVJjaWxoRGN4VzQ4ZFIxTnhtMFZYRVdFOTU4Zw?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQX3pKUGxEdldNQTlvdzJNNHdHQXFHbkgwdUZXSzNmMUFyc1FUbGxWNm56M18ydmQ3UlpSYTJOaThTdkFwTEZMVFd0VlpleGFDWlo0ZnJpRGJUWENDMHVGdHp4UW9OZDJNb3FfWk9JdXJzbHFQUkRKZzQ3N29ILV9EVnB1YzFYTTVzOGpqQ09lNlRFalNRT0ctd2hrdEJLTzRmUkE?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxQVlU2ZWE1YWJYN1hVYVI4aWpnaTZpMlZkY3g2QmRXOUdiMktfS2dkSV9BcG9SYUY5U1R4R3JZM0V4OHQxbmNMZkpjSlpoMFJmLXI4a3RKTWMtamhqYk52TUpDRWNnbm9LTHRxMEJEU19NOWJfZlhSa3BLTkNxTXVEMHRSbkdwRkV4QXc?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQR1ZEZXZKUjJkZFZYeDdiY1RFRjBBcXhLT0xKbkxoSG5QNE1JSnB0NE1JSmpVdU9QaTlPZEJOVnRHTVlSQlp3NkstbjBFZGs4Sm15V1I0cW5hU05tVHI4eV9vaV9lSlJaVFYtLUNlME1uR2lyQVBqNWN6aWJFdXliQjBWUkJ1NUc0T3pB?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxOYVQ3ZDlITGF1RXJaNUMxSG4talZCNzI4RzRuVlpxX25BZXQ5X0NyTGVpZzEwa0thRWNYOVZGOVo0cEdLNW5DenpFYWtDLWZmaExfbklLLXBaX3QxMS0ydWxHOUl5NHROM2VHc3ZJSmtncHVvNUZ3TG9ZM2lLRkJfYWpnaUxuZGk3WkE?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNaV92UEdXYUVfRzc4ZGJtR2FOSDBDM3A3ckJFQ2ZxVTdVNFM5a2c4aElyQnhNeHp3OVhEUG9wenhqQS12UUhVdnQ4cVhqSWMxLVVGVV9zN0Z3dnRpUk5jZ0JNdEhCc0dWYXlQX1ZEQ0ZTRWdmZEZMWDk0RUgtcUdFTjdweWtRTEI5ZkF4U2dxVWZRMG55aWxFZVItRUFLYzlaWGE2WTFB?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxOSXo1NDduQ0VYdFFKaFFERUIxeEhiTFFvSlJ3Z0M4NTNGamhxTnBzejdSWmlWZlVaY2xDLWdIbllsZFVsb1JhaXpDenBGdGxvWDRCblhNcmloaldUd2FOdlJHREhmaERyQ25nTFdwdldqMGNzX01tWlpTdldvNkR4TzJQZFduLW9RbUUwSENobExYeDlGRFVTZ0ZIWVREVDhiTXkzNWtOeWI4NnhBd1JLSmFfTkNJTEpLUENMbHlTRGbSAcYBQVVfeXFMTzRxV045b3RLd3M3d3RlWHNWV20xby1ZUjhoemF6ekdKQXg0YXNtcl9rVDZWMUNXd2dmYzVIRTJ0OHJueE9iT1FYVWRFYWIzTThYaFhHNlpScW14a3hBeS00dk9yVXRhUXpCcWwwcVFldERvdXBhN1dnTUduVHoweHBob2hNOV9XSmNhRUdXSFNlbmJvOGRoMnhXVG1NRVNrSFFpWmRNQnFRbi1kbVRnYlRWWk9VZDFueVhqODl0cno1ajhUZW9B?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
