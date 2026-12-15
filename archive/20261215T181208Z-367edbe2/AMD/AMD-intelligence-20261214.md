# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-12-14**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-12-14**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-15T18:18:00.348441+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 3, 'ai': 13, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261214T122013Z-e17bea85/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **9**; {'directional_claim_without_event_type': 3, 'low_uncalibrated_model_confidence': 6}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 12 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 27.27%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 408.5000 |
| Return 1D (%) | -2.8029 |
| Return 1W (%) | -4.7097 |
| Return 1M (%) | -23.5105 |
| Return YTD (%) | 90.7452 |
| Return 1Y (%) | 93.8040 |
| Annualized volatility (%) | 77.2943 |
| Beta vs SPY | 3.3007 |
| Max drawdown (%) | -37.7290 |
| Sharpe (rf=0) | 1.2700 |
| Downside deviation (rf=0, %) | 51.4618 |
| Sortino (rf=0) | 1.9076 |
| Historical VaR 95% (1D, %) | 7.4066 |
| Historical ES 95% (1D, %) | 10.3214 |
| Correlation vs SPY | 0.6591 |
| Tracking error vs SPY (%) | 68.1181 |
| P/E (trailing) | 90.41 |
| P/B | 10.15 |
| EV/EBITDA | 59.54 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 23.99 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 1.05 |
| MA50 | 507.1812 |
| Close vs MA50 (%) | -19.4568 |
| MA200 | 446.8515 |
| Close vs MA200 (%) | -8.5826 |
| RSI (14, Wilder) | 41.7031 |
| MACD (12,26) | -24.4570 |
| MACD signal (9) | -23.2522 |
| MACD histogram | -1.2047 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMD': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 408.5000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.8029 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.7097 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -23.5105 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 90.7452 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 93.8040 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 77.2943 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 51.4618 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.9076 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.4066 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.3214 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6591 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 68.1181 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.3007 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.7290 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.2700 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 23.9864 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.0505 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 90.4136 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 41.7031 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.2047 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -19.4568 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -8.5826 -> Clearly below the moving-average trend level.

## TAILWINDS

### AMD Stock Rises Amid GSA Wins for the Chipmaker
- Summary: AMD Stock Rises Amid GSA Wins for the Chipmaker
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxQSkI1M0YtSkFVZzFlaGRMaFc3SGx1Nm5RMklqV3RkRlg4UFEwZkpoRWZGS21MNEVzZ0NfSzhvOHpieVhCd1ZCZFpTX0QxQUlQYngyVHVISmFoc0taamdTSU1aZy1SeXFha2tScnNEQTZuS0xvUWNYMFVNRTU3Q2tWTVpnUnJmYXlNeWc?oc=5>

### AMD Stock Nearly Doubled in 2026. Its New Leadership Move Could Give Nvidia a Bigger Fight.
- Summary: AMD shares surged, reflecting strong leadership changes and market confidence.
- Date: 2026-12-14 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxOd2ZaQVBGMkMtOUc4V0Z3b2x4R1cwQ3g5VWtoMXVYa0NTWUZYdUE2YUl4b05iM1FSM2cxNWx4VnhteXJkb2psR2Z2UDE2Tl9yc2lJek5PQzZFaENRcFM2WjhCM2M4UTAxZkJFVzg1Yl9RVlJQdHc3T1o2MGkyY0xlcmpTNVlEWmF4VFlTc3pVazhBSzI0WmhhcGxKNEI5bnpocm81b3l6dHozVDBvZDhXRk9tdEl0TkV4ODAzWlJFTF9Gc3VMYmtvSjRSZUliQQ?oc=5>

### Stifel reiterates AMD stock Buy rating after mid-quarter update call
- Summary: Stifel maintains a Buy rating, supporting AMD's valuation.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxNSlBBdWdqX2pIUzZFLVkxdjBZaHZfeU5fcUt1SzY0MFpaVXdEQzRxdDRQY25lMmQ5SFFHdTFWZ1FYdFJJWklHQjFUZDJtaGhlQjlGbDVmZGVEdkhwTHJ5TzdjZS1oNmY5TmJRbHFEVEQyUUhNRkRLb0NVY0xjbHBxaDFZSWlXRUs1bWlmNjAyMUhDYUhYOGZDenBOZDUyOFo4TVpjenNFU3RQVE4zYTJMUzlsNG11dHR6bEEzYjM3V1h2VXc5MXZF?oc=5>

### Prediction: This Will Be AMD's Stock Price by the End of 2027
- Summary: Speculative forecast of AMD's future stock price.
- Date: 2026-12-11 | Impact: low | Horizon: long | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMiggFBVV95cUxOZkpBeEdnWV94eTRKZGo4eXNGaERNdkFNT1MyUWNMVk0zOXpIMVRESXlKVFBVdnVqV0ZnS0VKRTFoUEcyTEhGYThQQmxfTFNGOExuZ2RNM2JuSzkwRjA1QVpkUnBhbTZsX3lPUS1RNkRlSHVYUmcxd195NTA2NlYzR09B?oc=5>

### How Low Can AMD Stock Go From Here?
- Summary: Questioning potential downside of AMD stock.
- Date: 2026-12-14 | Impact: low | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNSmNiUV9obTEwcmtYZHlQV1lLYWIyVXBhX05XeWZnQmR1LUgyUDNBejVNTzFzUmxsTjJHN0FVcFlZUnFkOEdielJsUFRib3hoSUVFMW9qNTM0emdzU3R6N012Qy1NSF9VaTdUbVhxaUVHNVYxbjdlMDFyNDVDYTE3MkhOZk5MVVg0TjZVbXNvRGVFenFhdWlyYXJR?oc=5>

### AMD Rises 103% in a Year: Should You Buy, Sell or Hold the Stock?
- Summary: Review of AMD's recent performance and investment advice.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNbUpmQlJfY0IxbFl2Wkp0RXlIdHJWWFFyX3l4VFdkZ2hoU3hSb1ZOMkI1dkVXUm5RaXNBXzZMbE5SSlk1Rmx2WU9kZS1OLW42WnZFT3ZVVDFYcXVJRkpkVjVxMWoyemZQaWFKR2VqTXpHU0dhM2d1MGpRdUsxTVNoVkw4VmZfbHh0U3lSVQ?oc=5>

### Advanced Micro Devices (AMD) Pushes Brain Interface Hardware And Joins AI Rules Fight
- Summary: AMD's expansion into brain interface tech and AI regulation.
- Date: 2026-12-14 | Impact: medium | Horizon: medium | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPSmlNcWtKalFGdGdtQ2hWMDlxaUZIS2VSZDlPYkE2el9vcUxGY0FleS1HYTBYdWRaYkRMbDkyaVFfMXJjZEkxYUZqQWpadWhkdk9neHVkT3Z5ZGhwemJUMHRxU1pISEZaZUtleWRmT3A1ZXAtbnRaYzlkZ3FHSEltSFc4al90VmFXWUdmNWlWZDRCWlRqR1dtajQ4T1ljdw?oc=5>

### Why AMD Could Be a Top AI Stock for 2027
- Summary: Analysis of AMD's potential as a leading AI stock.
- Date: 2026-12-12 | Impact: medium | Horizon: long | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxPQkJnQmo2MHB0QzZSLVdHOEwxT2hMa3VsQUpKQmFINHE5U1pLNWtTZDZZRTJVdzVOR1BNR1pNMVFtNG5tQmZFWjlHYjRQTFVKdmpZTFE4M2dsQXNMZlBfcmpUZ0g5ZHliZ3ZCN3NKV3hadDhpNWZnVlZiN3Brek9XU0t5T1luQlJCcmZUUg?oc=5>

## HEADWINDS

### AMD Stock Is Falling Thursday: What's Going On?
- Summary: AMD Stock Is Falling Thursday: What's Going On?
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPTWhGZFdsd2dDdHpQVzBhY0szdHBpMHBnRjdmRlVVRFdDN0RKc1lvY3JwQ2hwd2h6WXJWNEotangwakdtbDJLam5wRVB4eGgzMldUanV0eUlEU1NKQ1ZzUkVhZHp2LUN4UkdNclFIV1hVVlJyVU5xYjBjbnNNa1pVelltb1hUN01FYzVlMXdMV2Y3dV9NNGxqaXhOa0dCQQ?oc=5>

### No Nvidia Chip Renter Should “Trade at Valuations Higher Than Nvidia,” Says Jim Chanos. A Warning for AMD and Broadcom
- Summary: Analyst warns AMD may face valuation pressure.
- Date: 2026-12-13 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxPT09XZjZDTUZjU2hreGstWUI3bER6SG9hTnFRdUFOMmM1Qy1UWnYyQ0RiUl9FUHFiSUNtVldTWTZKNGo2VDFOWUlvM00waEtoSGMtT3dpOGFiaXRjWnlNVEFkUXRPMUtvdlFUM1RtTUVnWnFhRy1Jc3lrNjhwbHR2Y0pCMWdicE0wOHFsbWEzLV9NakJIUkxTbWJrY2FNT0Zhd25VSVhrSXFncnI5V1lSYkNmTEhjQlR2M1ZlQ0lqOWlGS05GUTlLcXM2RDY5U3M2ZUpfYThIdw?oc=5>

### Advanced Micro Devices (AMD) Suffers a Larger Drop Than the General Market: Key Insights
- Summary: AMD shares fell more than the broader market, indicating a negative market reaction.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQT3RsWjVkcGo4SFJic2MyYmhlTDZIQi0yUXY3bWNpYkFyZms4czNpNFptVENsZHpVdzZWTmZxajZpNnpLWDR1TW9JNXRWVTFvNDRDaFdJN1JVSTZFVkp1ZEx3V21HcndHZF9wM29Ka3g0bDJNR1hKakw4V2JVQjRiUWNJT1RSRHd5NGMwcTJWRkdFRDd6eGk3M3VTNFJRWFN2?oc=5>

### Bank of America Has Lowered Expectations for Advanced Micro Devices (NASDAQ:AMD) Stock Price
- Summary: Bank of America cuts price expectations, signaling weaker outlook.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi5wFBVV95cUxQRDY4ZlVvV0tkVDhCd09hdktQSFdlV25UMHBlUkUxZWNFT3lkYmpIcjFqOEMwWXktQzNTekszbnplT1ZJQ1JJWlgzdk1mcnZBc2dzQ2stOTdydmZ2N3JLOWhIaDhJaUI5dzJaU1BPVXhFb01rVnlJakVMenlnTmtiWGlieEltTlhCYXhHa2Zmd1pYaGdOQkpMbk50REVQTklXYU5LQTFURGFjbWkwRHAtWXNweEdIVEwySXBOWkROUjRkckJxZ0hDWUMzSDg1VGFWTFZDTWFab2o4M2dHV1RkVEsyckUxeGc?oc=5>

### What's Going On With AMD Stock Monday?
- Summary: Market commentary indicates potential volatility for AMD shares.
- Date: 2026-12-14 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQWlhLWERHcWdiRndPY1c5QUJEUmFNZXhUYmhQemU5S0RONHJZbWVsb2VCMFZVeFl4TzVrMWxibHZzU21XTEowUVlhTEtycHJqc3ZkUG9iTGpQSlVuODVXUW5lOXowYWJDakdYUVFqUFoyTkV2WnVwRDdfTGR1Z1dfbmJGemNMMFZ6MzVGb2pJUnRJMmZEX1BN?oc=5>

## CATALYSTS

### AMD just delivered a massive AI demand signal, not unlike Broadcom
- Summary: AMD just delivered a massive AI demand signal, not unlike Broadcom
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxOckI1NF9icjE2SkFnN1ZRRFUycWdmeTRyNHZUZHd1LTI0UEdUTG45QklNZU0xcURoLWtWeG9aS0dxQ2VCcllSSGRsVEZibUlzYXA3X2p3SVpvMExhMTFoMy1MZFp1WW1Hdkl0N2RIYlE3ZlJGQ2pqai0zdTVnZm9xNmRsNUt1b1psTUZ6UFZUSU5wQkxPOFpEemlsSmpYVEptZWxBYmREbFpFTlg0dHgzYUxubzlTTHAwUUlidnNZYw?oc=5>

### Why AMD's biggest AI customers could become a problem
- Summary: Analyst warns that large AI customers may pose challenges for AMD's revenue stability.
- Date: 2026-12-11 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNV1lFRGdrYldlV0Y4NHJDMlM3UDVrR1JDYlhjVkZRLW5zQXZjMkRHaFBFcGplVkotcnBsa3d2U3dMNWc5ZDJtUzJfNlM4aXJaTFlsZUxDa3RUNVpIQnphTTN0c1BnX0o1WlpGQnpiOVVjV3I3aTFOZWVMMWgxTGZIUWtWVXozUU5MMHl2TzMwc2FGek9wY3E3S3p3?oc=5>

### Cathie Wood's ARK Bought $11 Million of AMD Last Week While Selling NVIDIA. AMD Stock Has Sunk 25% in a Month Despite a 94% Gain This Year
- Summary: Cathie Wood’s ARK invested $11M in AMD, signaling confidence amid recent price decline.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiAJBVV95cUxQT0szcWRzNU9GNnAtNUlvdC1QZHpoQjh2a3FTZHZKOGk5OC04N042aXk0bzRUQkFxMGQtSzdBVnZnX1ZfUkRHd3JMZjVjbkRtZWNlSTJ5dThfUS1XaV9OSUI0ZTNraU5WakdibXFrSVBWQ0Fqa1NjY1JNaGw1MURab184R0pmTDNDOFlEZm1iS2pxQjFqdmFmb1pua3M1eThncmV0SXpfdmZVVHFVVElieldPWlRYOWhLY1YyNnpmUTgzS0NweVF3Z0F4RGpWZHh5cUNJbVhTLWlxN09IZkxxUHNwSmYwa0VhLWdjMlBTaEc3cmhUN043SDJVQUtkbnhrZHhSVlFzWWk?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **90.41** | **10.15** | **59.54** | **44.70** | **700,317,499,392.00 USD** | **93.80** |
| NVDA | 13.01 | 10.93 | 12.04 | 103.20 | 2,906,640,089,088.00 USD | -29.09 |
| INTC | N/A | 2.41 | 15.07 | 20.90 | 277,495,087,104.00 USD | 37.16 |
| AVGO | 37.99 | 15.03 | 26.49 | 96.70 | 1,688,480,645,120.00 USD | -2.56 |

Peers fetched as_of: 2026-12-14; AMD reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-14

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 1,584,000,000.00 USD; period 2017-07-02/2017-09-30; fiscal year/reporting period 2018/Q3
- Net income (latest available single quarter): 2,428,000,000.00 USD; period 2026-06-28/2026-09-26; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/2488/000000248826000191/amd-20260926.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiigFBVV95cUxQSkI1M0YtSkFVZzFlaGRMaFc3SGx1Nm5RMklqV3RkRlg4UFEwZkpoRWZGS21MNEVzZ0NfSzhvOHpieVhCd1ZCZFpTX0QxQUlQYngyVHVISmFoc0taamdTSU1aZy1SeXFha2tScnNEQTZuS0xvUWNYMFVNRTU3Q2tWTVpnUnJmYXlNeWc?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxOd2ZaQVBGMkMtOUc4V0Z3b2x4R1cwQ3g5VWtoMXVYa0NTWUZYdUE2YUl4b05iM1FSM2cxNWx4VnhteXJkb2psR2Z2UDE2Tl9yc2lJek5PQzZFaENRcFM2WjhCM2M4UTAxZkJFVzg1Yl9RVlJQdHc3T1o2MGkyY0xlcmpTNVlEWmF4VFlTc3pVazhBSzI0WmhhcGxKNEI5bnpocm81b3l6dHozVDBvZDhXRk9tdEl0TkV4ODAzWlJFTF9Gc3VMYmtvSjRSZUliQQ?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxNSlBBdWdqX2pIUzZFLVkxdjBZaHZfeU5fcUt1SzY0MFpaVXdEQzRxdDRQY25lMmQ5SFFHdTFWZ1FYdFJJWklHQjFUZDJtaGhlQjlGbDVmZGVEdkhwTHJ5TzdjZS1oNmY5TmJRbHFEVEQyUUhNRkRLb0NVY0xjbHBxaDFZSWlXRUs1bWlmNjAyMUhDYUhYOGZDenBOZDUyOFo4TVpjenNFU3RQVE4zYTJMUzlsNG11dHR6bEEzYjM3V1h2VXc5MXZF?oc=5
- https://news.google.com/rss/articles/CBMiggFBVV95cUxOZkpBeEdnWV94eTRKZGo4eXNGaERNdkFNT1MyUWNMVk0zOXpIMVRESXlKVFBVdnVqV0ZnS0VKRTFoUEcyTEhGYThQQmxfTFNGOExuZ2RNM2JuSzkwRjA1QVpkUnBhbTZsX3lPUS1RNkRlSHVYUmcxd195NTA2NlYzR09B?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNSmNiUV9obTEwcmtYZHlQV1lLYWIyVXBhX05XeWZnQmR1LUgyUDNBejVNTzFzUmxsTjJHN0FVcFlZUnFkOEdielJsUFRib3hoSUVFMW9qNTM0emdzU3R6N012Qy1NSF9VaTdUbVhxaUVHNVYxbjdlMDFyNDVDYTE3MkhOZk5MVVg0TjZVbXNvRGVFenFhdWlyYXJR?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNbUpmQlJfY0IxbFl2Wkp0RXlIdHJWWFFyX3l4VFdkZ2hoU3hSb1ZOMkI1dkVXUm5RaXNBXzZMbE5SSlk1Rmx2WU9kZS1OLW42WnZFT3ZVVDFYcXVJRkpkVjVxMWoyemZQaWFKR2VqTXpHU0dhM2d1MGpRdUsxTVNoVkw4VmZfbHh0U3lSVQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPSmlNcWtKalFGdGdtQ2hWMDlxaUZIS2VSZDlPYkE2el9vcUxGY0FleS1HYTBYdWRaYkRMbDkyaVFfMXJjZEkxYUZqQWpadWhkdk9neHVkT3Z5ZGhwemJUMHRxU1pISEZaZUtleWRmT3A1ZXAtbnRaYzlkZ3FHSEltSFc4al90VmFXWUdmNWlWZDRCWlRqR1dtajQ4T1ljdw?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxPQkJnQmo2MHB0QzZSLVdHOEwxT2hMa3VsQUpKQmFINHE5U1pLNWtTZDZZRTJVdzVOR1BNR1pNMVFtNG5tQmZFWjlHYjRQTFVKdmpZTFE4M2dsQXNMZlBfcmpUZ0g5ZHliZ3ZCN3NKV3hadDhpNWZnVlZiN3Brek9XU0t5T1luQlJCcmZUUg?oc=5
- https://news.google.com/rss/articles/CBMidEFVX3lxTFBNYUZMZ19QVENwcG1yYXVxU3ZzeUZ2UG52THBFSWxldFY5bkxrZ29EYkZWZnhSUTAzN3BZOEZ2LXlmY1JSb1h4NFJrLXZBbWJuRDdvSXRSYWNaTFZwSWF1bEJyMEs0dGRlUkJ4WVR1QWpxZGF0?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPTWhGZFdsd2dDdHpQVzBhY0szdHBpMHBnRjdmRlVVRFdDN0RKc1lvY3JwQ2hwd2h6WXJWNEotangwakdtbDJLam5wRVB4eGgzMldUanV0eUlEU1NKQ1ZzUkVhZHp2LUN4UkdNclFIV1hVVlJyVU5xYjBjbnNNa1pVelltb1hUN01FYzVlMXdMV2Y3dV9NNGxqaXhOa0dCQQ?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxPT09XZjZDTUZjU2hreGstWUI3bER6SG9hTnFRdUFOMmM1Qy1UWnYyQ0RiUl9FUHFiSUNtVldTWTZKNGo2VDFOWUlvM00waEtoSGMtT3dpOGFiaXRjWnlNVEFkUXRPMUtvdlFUM1RtTUVnWnFhRy1Jc3lrNjhwbHR2Y0pCMWdicE0wOHFsbWEzLV9NakJIUkxTbWJrY2FNT0Zhd25VSVhrSXFncnI5V1lSYkNmTEhjQlR2M1ZlQ0lqOWlGS05GUTlLcXM2RDY5U3M2ZUpfYThIdw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQT3RsWjVkcGo4SFJic2MyYmhlTDZIQi0yUXY3bWNpYkFyZms4czNpNFptVENsZHpVdzZWTmZxajZpNnpLWDR1TW9JNXRWVTFvNDRDaFdJN1JVSTZFVkp1ZEx3V21HcndHZF9wM29Ka3g0bDJNR1hKakw4V2JVQjRiUWNJT1RSRHd5NGMwcTJWRkdFRDd6eGk3M3VTNFJRWFN2?oc=5
- https://news.google.com/rss/articles/CBMi5wFBVV95cUxQRDY4ZlVvV0tkVDhCd09hdktQSFdlV25UMHBlUkUxZWNFT3lkYmpIcjFqOEMwWXktQzNTekszbnplT1ZJQ1JJWlgzdk1mcnZBc2dzQ2stOTdydmZ2N3JLOWhIaDhJaUI5dzJaU1BPVXhFb01rVnlJakVMenlnTmtiWGlieEltTlhCYXhHa2Zmd1pYaGdOQkpMbk50REVQTklXYU5LQTFURGFjbWkwRHAtWXNweEdIVEwySXBOWkROUjRkckJxZ0hDWUMzSDg1VGFWTFZDTWFab2o4M2dHV1RkVEsyckUxeGc?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQWlhLWERHcWdiRndPY1c5QUJEUmFNZXhUYmhQemU5S0RONHJZbWVsb2VCMFZVeFl4TzVrMWxibHZzU21XTEowUVlhTEtycHJqc3ZkUG9iTGpQSlVuODVXUW5lOXowYWJDakdYUVFqUFoyTkV2WnVwRDdfTGR1Z1dfbmJGemNMMFZ6MzVGb2pJUnRJMmZEX1BN?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxOckI1NF9icjE2SkFnN1ZRRFUycWdmeTRyNHZUZHd1LTI0UEdUTG45QklNZU0xcURoLWtWeG9aS0dxQ2VCcllSSGRsVEZibUlzYXA3X2p3SVpvMExhMTFoMy1MZFp1WW1Hdkl0N2RIYlE3ZlJGQ2pqai0zdTVnZm9xNmRsNUt1b1psTUZ6UFZUSU5wQkxPOFpEemlsSmpYVEptZWxBYmREbFpFTlg0dHgzYUxubzlTTHAwUUlidnNZYw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNV1lFRGdrYldlV0Y4NHJDMlM3UDVrR1JDYlhjVkZRLW5zQXZjMkRHaFBFcGplVkotcnBsa3d2U3dMNWc5ZDJtUzJfNlM4aXJaTFlsZUxDa3RUNVpIQnphTTN0c1BnX0o1WlpGQnpiOVVjV3I3aTFOZWVMMWgxTGZIUWtWVXozUU5MMHl2TzMwc2FGek9wY3E3S3p3?oc=5
- https://news.google.com/rss/articles/CBMiiAJBVV95cUxQT0szcWRzNU9GNnAtNUlvdC1QZHpoQjh2a3FTZHZKOGk5OC04N042aXk0bzRUQkFxMGQtSzdBVnZnX1ZfUkRHd3JMZjVjbkRtZWNlSTJ5dThfUS1XaV9OSUI0ZTNraU5WakdibXFrSVBWQ0Fqa1NjY1JNaGw1MURab184R0pmTDNDOFlEZm1iS2pxQjFqdmFmb1pua3M1eThncmV0SXpfdmZVVHFVVElieldPWlRYOWhLY1YyNnpmUTgzS0NweVF3Z0F4RGpWZHh5cUNJbVhTLWlxN09IZkxxUHNwSmYwa0VhLWdjMlBTaEc3cmhUN043SDJVQUtkbnhrZHhSVlFzWWk?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
