# META Intelligence Report

- ticker: **META**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/META/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/META/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:47:26.654119+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 6, 'ai': 6, 'unknown': 0, 'irrelevant': 12})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/META** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 13 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 29.17%; oldest publication 2026-12-09

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 677.9100 |
| Return 1D (%) | 3.0697 |
| Return 1W (%) | 4.1860 |
| Return 1M (%) | 8.3042 |
| Return YTD (%) | 3.0427 |
| Return 1Y (%) | 3.5037 |
| Annualized volatility (%) | 43.4641 |
| Beta vs SPY | 1.3429 |
| Max drawdown (%) | -28.7332 |
| Sharpe (rf=0) | 0.2945 |
| Downside deviation (rf=0, %) | 28.6756 |
| Sortino (rf=0) | 0.4464 |
| Historical VaR 95% (1D, %) | 3.9703 |
| Historical ES 95% (1D, %) | 5.8106 |
| Correlation vs SPY | 0.4787 |
| Tracking error vs SPY (%) | 38.5292 |
| P/E (trailing) | 23.13 |
| P/B | 6.36 |
| EV/EBITDA | 15.19 |
| Revenue growth (%) | 26.10 |
| Forward P/E (estimate) | 19.06 |
| Gross margin (%) | 81.03 |
| Operating margin (%) | 37.78 |
| Return on equity (%) | 32.26 |
| Free cash flow yield (%) | 0.97 |
| MA50 | 649.7528 |
| Close vs MA50 (%) | 4.3335 |
| MA200 | 626.5955 |
| Close vs MA200 (%) | 8.1894 |
| RSI (14, Wilder) | 58.6271 |
| MACD (12,26) | 9.0410 |
| MACD signal (9) | 3.0487 |
| MACD histogram | 5.9923 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'META': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 677.9100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 3.0697 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.1860 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 8.3042 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 3.0427 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 3.5037 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 43.4641 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 28.6756 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.4464 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.9703 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8106 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4787 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 38.5292 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3429 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.7332 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2945 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 19.0649 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 81.0340 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7770 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 32.2640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9723 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.1290 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 58.6271 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 5.9923 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 4.3335 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 8.1894 -> Clearly above the moving-average trend level.

## TAILWINDS

### Meta Platforms Stock (META) Climbs Amid New Teen Safety Rules Rollout
- Summary: Meta Platforms Stock (META) Climbs Amid New Teen Safety Rules Rollout
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQQ2lXbVlsU3ZfTlBjeFhEOE92QXJGZFc1WTNTVlZrRW45RTFsY2VZUm5oNVQ3akdrbDlLZjN4LUxMT0dOWlBJTUdGZGYzUmZyZUJ3SGRXZm81bnlYcGFVQks1MkVVMjFIQlhvR2d4NzA3cnJuQmdUanN6eGs1ZjVUYzZvVEpKOGJjNnJxb0NZeDEwNFNzaUl3R2I5RF9ydw?oc=5>

### Meta rolls out Muse Video 2 and Muse Image 2 models
- Summary: Meta launches new Muse Video 2 and Muse Image 2 AI models, expanding its generative AI offerings.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQbXdlbmRVMVE5WXFhNU5Mc3pQaGNMODJLRmhERndJdGhvNThMSm0wT21TSXVCWjJvUmhCYzZWUHhMSVV5X2NqZzEyV1dnY2NwVmVLdU4wWUE0RUJ6S0ZkRGM1cmJUdHdKUk1vellOOVhjdk84OWd6bHJCY1AyOEE0RXVJWG9naUxpX1M4WGtwNDZJNUk?oc=5>

## HEADWINDS

### Meta Platforms (NASDAQ:META) Stock Falls 4.1% on Analyst Downgrade
- Summary: Meta Platforms (NASDAQ:META) Stock Falls 4.1% on Analyst Downgrade
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxQdWdESmtGOVplR1JfTnNMLUxSZWxCdmZyQnFNREFxanlNX2hiUFFCNVBYRmJFNFBwQzBuQVh2ZGZIRlp1ZGZabTNiVVU3cDliNUlUeXpqd2NfZkZ0TTZTbWFRUDhKLXJRTzlCbi1MODJYdGZSZnRXQVNvbzU1MFJFQmR1Y1ZiN0dtWTJXVGdlSGd0c1QxX2JZOUFjaVl4QzRsSXp3MHY4MEpTM3B2WGN1N2xUVUdTemJSMmo5dlRMYw?oc=5>

### Meta Platforms Stock (META) Drops as Company Says Outages Are ‘Not a Cyber Attack’
- Summary: Meta Platforms Stock (META) Drops as Company Says Outages Are ‘Not a Cyber Attack’
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxOZzQySVF4OVVRN1dDbW9DOThfRnJEYmJ0eWNmRDkzQUFBQXlFTmhqNTd5YVlSNndPU0xoN2NqRlZ1X2VMSU82MnhTbnVHbWVWSWVVSEF2WEJsYzZFVjE3SHV5X1cyRGF4S2MxSmlvQkFUU2tzWHZFaDF0SG1JZWx6RWJwakdZNGhnejFkTzlmQUtvcDdpS014NjFqaUpWTzBYMm5wdzN3OFplVDV0?oc=5>

### Meta Stock Rose 10% in a Week the Market Fell. Time to Take Profits?
- Summary: Meta Stock Rose 10% in a Week the Market Fell. Time to Take Profits?
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxNbkdQTUZNUDhJcEE5b1FKWm5QQXYzWkk0bWJjZHdQa0oydVJtVXRCcU56X1JkNTVMeFBabEZkYUVxQm9HU1l6VzJkaDNtdFIwY3hZUUx5emdLcER2WXBpTDVtdnVlaTkwZEdKV0JUMFdzTVZ6NTNyeGJIMmtMX3o0dXIyZ1JBUm1qT29zV0I1a0JHSmJTMnptdUM5VlZtV0JwQWZYaGxDQkFoUHFSaFE?oc=5>

### Meta Stock Slides After Weekend Outages, Wells Fargo Target Cut
- Summary: Meta Stock Slides After Weekend Outages, Wells Fargo Target Cut
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQbzFPMHpkV0ItSDBqeVotTjRvLU1sdS1CNWJJQ1VXdTc0OUR2ZzAtZUVjS3ZMSFROUTA2Z1c5QlNDaXJncnAtOVBqbzZUSG9pZV9rM1ZrVzRGTkNvMFdkUVNLeE5uWGJEUTRHLXBQT1M4dUJieEZCbm9lSnFBaFpNUWs1T05ETWI1eWJfYlBVZGhmVTc4TExTY2hhaUpMU0hOMV9lbnJ1Q3pISlpUUFVKSGNwY1lFYUdjY01JbmxIeHc?oc=5>

### Outages Hit Meta Platforms: How to Play META Stock After Facebook, Instagram, WhatsApp Went Down
- Summary: Meta’s services outage may pressure stock; investors wary of operational disruptions.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxNODVaUjc5R3pDdGprZUpDMWVBQVpOOXI2QXJQcDZERHBvV212VkM0TExral9GVWtaeG5GbGhMc2dMQ183MFpHNEltYUZVNmczTENoR0xMTS1NNHMtb25QN3k0QjRZMy0tMy1MeTZLN0FDUEQtbUdTMkRpdXdCUkw3cjN0WFcwNnJRaVFMSDk2djJNbnVXN3pFNG5QQm1tbmJzRWNrNlBWSjVaZ1RHbDc1bTJvVzFZZVl3NlFxdHJ6UHVXNGh5eUVxSmZSLS14a0R3RUJR?oc=5>

## CATALYSTS

### Meta Platforms (META) Launches Teen Safety Tools Tied To $18 Billion Settlement
- Summary: Meta Platforms (META) Launches Teen Safety Tools Tied To $18 Billion Settlement
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPczRjQmM2d3Fudi1TOThXdHcyNGQzdk9WQmxMTVpsa0xsekpxZ21uT0xLMDhOZjdUVDdUd2I1VjRSSW5SV3VuQ3Vlam44ZnVFdlI2ZGM4Q05SSjl1OXIycGhkR1lPNWJMM3owU0R4bTdEd2VHbG1aSThQb09BcDhHa1FoNUdLcXlpQXhXdm1ycWNfOWdEXy1VdlVEdW41ejg?oc=5>

### Muse Rollout May Change The Case For Meta Stock
- Summary: Meta’s new Muse platform could boost user engagement and revenue, potentially improving long‑term prospects.
- Date: 2026-12-13 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNSS1rSnBkMmtmNmprMEpMYzZHRlU3T1VLc19YM2dsd3JmWGFCckNDemJ2V0JjZDBsbElPemI4SXVRaHRaRWFQTUhTdXVaaWJtVWRQUk5wZ1M1V3dnRGdka2MxNER3YVc4ZjQyYThSNjloYWFkSWNlY0dhWFJNaFVDZTBtd2dmSE50TXptOVZPdi1yQlNiOFg4Sw?oc=5>

### Prediction: Meta Stock Could Have More Room to Run Despite Its Recent Rally
- Summary: Analysts predict Meta’s stock may continue rising after recent gains.
- Date: 2026-12-13 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOeEl4QXE0a3EyXzdjUnRiYkpwbFhfcU56MUUxOTNvTHpSdndLdVd3OHRGNEN5dWxiekE3dk5LYkJSX0RRZFVIVHAzT1pOTXRLUXVPNmRETFUwanpzYlp5ZHN5WlY5VG1oUndhZFJJNzlta2NpMW1LSWN4ZW5uWkpHc1M2NEN2YlV0WXc0TlNHb1dHNlZELTRuSXlxZXNpZw?oc=5>

### JPMorgan Loves Meta Stock for 2027. Muse Could Make It Even More Attractive.
- Summary: JPMorgan praises Meta’s stock, suggesting 2027 outlook could be more attractive with Muse integration.
- Date: 2026-12-15 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQUi1LSDAwTWVRRTFSRjFYOHJpUXVha1lHc0k5bGs0b1NpVnFFQ1JTaFQ2d1N4NDIxbmw0VzEwcGJBQkc5aVhhT01DZGVWSXdmUUZFQ29MTWliUlYtWVRfUkdLLVpERGJiaUE2bG5WYTRiU2Q2RV9SMV93Ql9LcG1wajZBOTI0MGlJelF2X0kxSjk4bTB1UG1RVFVB?oc=5>

## RISKS

### Meta Platforms (META) Stock Sinks As Market Gains: Here's Why
- Summary: Meta shares fall while broader market gains.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOQkYxNlV0aFM1Z3V3NFdDUXpQUUViNG1mdHptQ1hJT0sxRks4VTYzZllnNUt6b1I1V3QyWWcxVWlNQVpRNWFSbTU4VENXMGxnTFdDRGVhRlQtRTVBWDczQjRaNUNKZ2VjY2E1R05DcG5heWJyMDA3M254VTUzeEdYemtJZWpRTmJraU5LdGV5MzhiaFdhTVVPdFBQQVE?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **META** | **23.13** | **6.36** | **15.19** | **26.10** | **1,732,901,339,136.00 USD** | **3.50** |
| GOOGL | 13.89 | 4.96 | 17.11 | 24.70 | 3,270,203,932,672.00 USD | -13.00 |
| SNAP | N/A | 4.09 | 55.57 | 14.30 | 9,168,122,880.00 USD | -27.95 |
| PINS | 82.70 | 3.51 | 35.91 | 11.90 | 10,908,119,040.00 USD | -26.22 |

Peers fetched as_of: 2026-12-16; META reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-22
- Revenue (latest available single quarter): 13,727,000,000.00 USD; period 2018-07-01/2018-09-30; fiscal year/reporting period 2018/Q3
- Net income (latest available single quarter): 9,860,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1326801/000162828026066773/meta-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMingFBVV95cUxQQ2lXbVlsU3ZfTlBjeFhEOE92QXJGZFc1WTNTVlZrRW45RTFsY2VZUm5oNVQ3akdrbDlLZjN4LUxMT0dOWlBJTUdGZGYzUmZyZUJ3SGRXZm81bnlYcGFVQks1MkVVMjFIQlhvR2d4NzA3cnJuQmdUanN6eGs1ZjVUYzZvVEpKOGJjNnJxb0NZeDEwNFNzaUl3R2I5RF9ydw?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQbXdlbmRVMVE5WXFhNU5Mc3pQaGNMODJLRmhERndJdGhvNThMSm0wT21TSXVCWjJvUmhCYzZWUHhMSVV5X2NqZzEyV1dnY2NwVmVLdU4wWUE0RUJ6S0ZkRGM1cmJUdHdKUk1vellOOVhjdk84OWd6bHJCY1AyOEE0RXVJWG9naUxpX1M4WGtwNDZJNUk?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxQdWdESmtGOVplR1JfTnNMLUxSZWxCdmZyQnFNREFxanlNX2hiUFFCNVBYRmJFNFBwQzBuQVh2ZGZIRlp1ZGZabTNiVVU3cDliNUlUeXpqd2NfZkZ0TTZTbWFRUDhKLXJRTzlCbi1MODJYdGZSZnRXQVNvbzU1MFJFQmR1Y1ZiN0dtWTJXVGdlSGd0c1QxX2JZOUFjaVl4QzRsSXp3MHY4MEpTM3B2WGN1N2xUVUdTemJSMmo5dlRMYw?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOZzQySVF4OVVRN1dDbW9DOThfRnJEYmJ0eWNmRDkzQUFBQXlFTmhqNTd5YVlSNndPU0xoN2NqRlZ1X2VMSU82MnhTbnVHbWVWSWVVSEF2WEJsYzZFVjE3SHV5X1cyRGF4S2MxSmlvQkFUU2tzWHZFaDF0SG1JZWx6RWJwakdZNGhnejFkTzlmQUtvcDdpS014NjFqaUpWTzBYMm5wdzN3OFplVDV0?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxNbkdQTUZNUDhJcEE5b1FKWm5QQXYzWkk0bWJjZHdQa0oydVJtVXRCcU56X1JkNTVMeFBabEZkYUVxQm9HU1l6VzJkaDNtdFIwY3hZUUx5emdLcER2WXBpTDVtdnVlaTkwZEdKV0JUMFdzTVZ6NTNyeGJIMmtMX3o0dXIyZ1JBUm1qT29zV0I1a0JHSmJTMnptdUM5VlZtV0JwQWZYaGxDQkFoUHFSaFE?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQbzFPMHpkV0ItSDBqeVotTjRvLU1sdS1CNWJJQ1VXdTc0OUR2ZzAtZUVjS3ZMSFROUTA2Z1c5QlNDaXJncnAtOVBqbzZUSG9pZV9rM1ZrVzRGTkNvMFdkUVNLeE5uWGJEUTRHLXBQT1M4dUJieEZCbm9lSnFBaFpNUWs1T05ETWI1eWJfYlBVZGhmVTc4TExTY2hhaUpMU0hOMV9lbnJ1Q3pISlpUUFVKSGNwY1lFYUdjY01JbmxIeHc?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxNODVaUjc5R3pDdGprZUpDMWVBQVpOOXI2QXJQcDZERHBvV212VkM0TExral9GVWtaeG5GbGhMc2dMQ183MFpHNEltYUZVNmczTENoR0xMTS1NNHMtb25QN3k0QjRZMy0tMy1MeTZLN0FDUEQtbUdTMkRpdXdCUkw3cjN0WFcwNnJRaVFMSDk2djJNbnVXN3pFNG5QQm1tbmJzRWNrNlBWSjVaZ1RHbDc1bTJvVzFZZVl3NlFxdHJ6UHVXNGh5eUVxSmZSLS14a0R3RUJR?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPczRjQmM2d3Fudi1TOThXdHcyNGQzdk9WQmxMTVpsa0xsekpxZ21uT0xLMDhOZjdUVDdUd2I1VjRSSW5SV3VuQ3Vlam44ZnVFdlI2ZGM4Q05SSjl1OXIycGhkR1lPNWJMM3owU0R4bTdEd2VHbG1aSThQb09BcDhHa1FoNUdLcXlpQXhXdm1ycWNfOWdEXy1VdlVEdW41ejg?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNSS1rSnBkMmtmNmprMEpMYzZHRlU3T1VLc19YM2dsd3JmWGFCckNDemJ2V0JjZDBsbElPemI4SXVRaHRaRWFQTUhTdXVaaWJtVWRQUk5wZ1M1V3dnRGdka2MxNER3YVc4ZjQyYThSNjloYWFkSWNlY0dhWFJNaFVDZTBtd2dmSE50TXptOVZPdi1yQlNiOFg4Sw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOeEl4QXE0a3EyXzdjUnRiYkpwbFhfcU56MUUxOTNvTHpSdndLdVd3OHRGNEN5dWxiekE3dk5LYkJSX0RRZFVIVHAzT1pOTXRLUXVPNmRETFUwanpzYlp5ZHN5WlY5VG1oUndhZFJJNzlta2NpMW1LSWN4ZW5uWkpHc1M2NEN2YlV0WXc0TlNHb1dHNlZELTRuSXlxZXNpZw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQUi1LSDAwTWVRRTFSRjFYOHJpUXVha1lHc0k5bGs0b1NpVnFFQ1JTaFQ2d1N4NDIxbmw0VzEwcGJBQkc5aVhhT01DZGVWSXdmUUZFQ29MTWliUlYtWVRfUkdLLVpERGJiaUE2bG5WYTRiU2Q2RV9SMV93Ql9LcG1wajZBOTI0MGlJelF2X0kxSjk4bTB1UG1RVFVB?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOQkYxNlV0aFM1Z3V3NFdDUXpQUUViNG1mdHptQ1hJT0sxRks4VTYzZllnNUt6b1I1V3QyWWcxVWlNQVpRNWFSbTU4VENXMGxnTFdDRGVhRlQtRTVBWDczQjRaNUNKZ2VjY2E1R05DcG5heWJyMDA3M254VTUzeEdYemtJZWpRTmJraU5LdGV5MzhiaFdhTVVPdFBQQVE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
