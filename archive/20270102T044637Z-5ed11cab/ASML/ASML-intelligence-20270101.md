# ASML Intelligence Report

- ticker: **ASML**
- Report as_of: **2027-01-01**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/ASML/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ASML/key-statistics/
- AI analysis snapshot as_of: **2027-01-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-02T04:51:28.011708+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 0, 'ai': 17, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **15** exact headline/source/date matches; prior report **20270101T051715Z-58433a06/ASML** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **11**; {'directional_claim_without_event_type': 5, 'low_uncalibrated_model_confidence': 5, 'negative_sentiment_in_tailwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 9 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 41.67%; oldest publication 2026-12-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1354.2900 |
| Return 1D (%) | -0.9783 |
| Return 1W (%) | 0.7252 |
| Return 1M (%) | 2.8994 |
| Return YTD (%) | 27.3616 |
| Return 1Y (%) | 27.3616 |
| Annualized volatility (%) | 51.0585 |
| Beta vs SPY | 2.1220 |
| Max drawdown (%) | -37.1547 |
| Sharpe (rf=0) | 0.7295 |
| Downside deviation (rf=0, %) | 34.2169 |
| Sortino (rf=0) | 1.0886 |
| Historical VaR 95% (1D, %) | 4.7703 |
| Historical ES 95% (1D, %) | 6.5918 |
| Correlation vs SPY | 0.6603 |
| Tracking error vs SPY (%) | 42.2869 |
| P/E (trailing) | 33.32 |
| P/B | 1162.86 |
| EV/EBITDA | 1780.67 |
| Revenue growth (%) | 55.20 |
| Forward P/E (estimate) | 21.14 |
| Gross margin (%) | 54.34 |
| Operating margin (%) | 38.55 |
| Return on equity (%) | 65.64 |
| Free cash flow yield (%) | N/A |
| MA50 | 1416.9378 |
| Close vs MA50 (%) | -4.4213 |
| MA200 | 1588.6058 |
| Close vs MA200 (%) | -14.7498 |
| RSI (14, Wilder) | 47.9548 |
| MACD (12,26) | -8.8274 |
| MACD signal (9) | -18.7013 |
| MACD histogram | 9.8739 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ASML': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1354.2900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.9783 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.7252 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.8994 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 27.3616 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 27.3616 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 51.0585 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 34.2169 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.0886 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.7703 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.5918 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6603 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 42.2869 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.1220 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.1547 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.7295 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 21.1393 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 38.5520 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 65.6360 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 33.3241 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.9548 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 9.8739 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -4.4213 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -14.7498 -> Clearly below the moving-average trend level.

## TAILWINDS

### Samsung Stock and ASML Shares Facing the AI Cash Crunch
- Summary: ASML shares are pressured by an AI cash crunch, indicating potential downside.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNSVlvc1hfN3o3YUtsOEh6akJTQUxBY3lDU0kxNWVKSkR5QkxldlR2N0tvTUZ6ZGpIWGt0MTJibThHNlhobkloRDVBYXRiMzNKWEw4OWFpQjhhM1dfVzBzaGNnSUZaOElIRE9SeHpJb1Y1TldIeFNEOW95ZmhjV0EzSjZTQmFuVDlhYTZ4QTV2TVhTOVFGVmlRanpLald5UQ?oc=5>

### ASML (NasdaqGS:ASML) Stock Looks To Trade At A Premium As Shares Rose 97%
- Summary: Shares of ASML surged 97%, suggesting a premium valuation trend.
- Date: 2027-01-01 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOMVpXRFVPYUxITUFidHNnV3YxOTNzcGlab010TDFSeDFPMHc3WVBEQlR2VkdDa1ktQkhORENSZGZDaXViNmcwT29CSUs5cjgxaXpfZV93bWN6bUI2WlEway0xUUlVVXdoTHptZUt5YWhjcVhTa2RUYVNKWGdjZTNHMFZBdVhmcUhSRWxjcE1NX0V3SDZOZnJGc2N0RQ?oc=5>

### Why ASML Holding Stock Triumphed Today
- Summary: Analysis of factors contributing to ASML's recent stock performance.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxNd0dZWW5CUnRhVGExd3lMTkNaVDktOW83NFZWYWU1eDZLLXlhczIwWHBaNjR3R3owOWZHbS1vanFZLWV3RmZBZEppelA2eFdZU2kxeE81Rl9icmFQN0RjRkwxMEZ1V1pDdkp6R3pESV9VQjJCdllPUWNtNDk5aGpHekxiTmFsTFNq?oc=5>

### ASML Stock Price Prediction 2027-2028 | ASML Forecast
- Summary: Forecasting ASML's stock price trajectory for 2027-2028.
- Date: 2027-01-01 | Impact: low | Horizon: long | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNcXA5ZXFlTTZrSDJuenpzRUpNaGxuSDhGTjJadGQxaDl1OGhKeFhTVHo3emxYeVJQUTJHT3BlSzRrX2FxU0M2Q2xSQlI3cUExV1lNZHhudjZSZ0VuSnNCTnJCOG5hQm1YeEFIUTdXdnFTelJnU2YwdWNEd2FNcFo2cC1PUm9qY055ei1PZ3p5TUxfdw?oc=5>

### ASML Stock Price and Chart — NASDAQ:ASML
- Summary: Current chart and price data for ASML shares.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNWEozcDJPcnJxdXBrV1hWWFMyYkhrR05GZkhRTXVpX1hneVBqZllVbm1mTlRLZXZqRVpGVDVVR2NYLV8xWWpPV2kwTmE5SFFDaFNfdGZsNVFDYU45UU5HaWpuYVh5ai10M1Z0MV82TzFManV5YlNTaDk3YXU1d3RUQ2lndG1Tank1Wlh3SA?oc=5>

### ASML Holding (ASML), What Is Behind The Fresh Attention?
- Summary: Explores reasons for recent investor focus on ASML.
- Date: 2027-01-01 | Impact: low | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNT0l0aGdnVkkycFVWZHhILWJVLU8taFZGX1VmNEFzTGJwQW85LW5PWGN3aUJSNEpnaVJJbldqcTJDMUNFanB6U3NpczJzQVFSamFORlBTVE00NDVfekpTVkw0UFVVd1J4TDk3WUI4R3NHNUhfYlMxTGs0VDRvNlFtenFEVEFqZXlZTmZOajhtNmJFR3NVeUROTEhzWQ?oc=5>

## HEADWINDS

### Trump Refused to Sign the Chip Bill—Why That Quiet Move Has Me Buying ASML Now
- Summary: Policy risk from Trump’s refusal to sign chip bill.
- Date: 2026-12-30 | Impact: high | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNZzNHS2RMRFZpMm03QzRUOFRhOW9RRUdpSjM5cVV3anFOcXVjQnE1U2ZXcFAxckVnQlZXQ0ozMzYzaU1wTGVIbUJadmx0NExQakRhZFZxUTlJaGc4LVlyc2pjNWQ4aEZ6NkJxbXQxWjdUQ0pJZ1VhWVVveGpKMEo5SDdQMVY1aGE1cTJQX2EyOXlFbjhyMGpyZEd2MkN2blNaczFSOWZnQWhZU2J3ckNkWWZyRTZnaVZMYURacC1UOA?oc=5>

### AI Chip Stocks Facing Tariffs With ASML Stock In Focus
- Summary: Tariffs threaten AI chip sector, impacting ASML stock.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE11NmhpMjBPZXZCYkJOYktZay01S3dZb28ySEhWUl9aRUhrNUFjaW9taGpGMHg3VFB3dE1WMGhKZzhSUmxhdUM3Ynl4RS0yN19wcDFhUll1QU0?oc=5>

## CATALYSTS

### Why is ASML stock rallying today?
- Summary: Investors are buying ASML shares, driving the price up.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPX2QtMEE4cmJ2VmMwX1k3RnpIWmZMcDdJQVluaGdhYW5DVkRHb3k0QUZPMGh6MjJtRVkzVmJTSk9PZjN6MnpXNENvWFVvd3BPUnE3XzZNelMyZDNSaGJSQkFoSDdNaTRMRVltSlpnazFkX3FlbGUzWXN1enBxeHdwMHhaMzgyYTUxXzdmRU1ySnh3R2xKYnJqMm1n?oc=5>

### SK Hynix Stock Rises Premarket After $7B ASML Order
- Summary: ASML order lifts SK Hynix premarket stock.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPS1RYUnFsRGd2TWVDR3dfdk5MQXQweTh5S042S0U3dGwzb0xoMEZGbThZZ2JZUWNOUHlxRjh3TlZUdmVCc01fNmlrd3g1d0l3OXFMNTRORWFlcEZDa1ZxcjNoZnJzZnhLUFMtYmtaVUVGYld4VjFmd21nbjBIT0pOX3VaVXJhUEVxcmZ4enUwMWxKOTR4b01yVExJUQ?oc=5>

### ASML Stock: A 29% Growth Forecast Meets New Export Rules on Chip Tools
- Summary: Positive growth forecast amid new export rules.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxNVnpuXzZuTE12M1RKMld5N09Fdk5NdGVxZmxfR0xBWWtOdGhYcl9NRW81d1FsUnFmOHF4NkVycmNEdmdqT2hYQ2tsTDF5SmVKMlBNWm1ycTg3NU9odFFkajQ3bGU5MnRHWHR6Wkd0T1N4UDNhcERqQkxXX0RVTHo0VDRONHZmQWtTSnNFdFNERHY1cnozbFZYNVEzdDQ3UmIwQVVqUUVqZjdDdS1MSzR2R255RDhCQ29BZHdDWVh3UFpOTWdqTUlZ?oc=5>

### ASML Stock Price Forecast — ASML ($1,396.56) $1,590 Upside Target on Chip Law Relief and €15.2B Q4 Guide
- Summary: Analysts predict a higher price target based on new guidance and regulatory relief.
- Date: 2026-12-28 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQSzUtUm5ETGo2WFNVSzVGdnBObnRWdXA5TzBpblhTTW9taGVnN3R0U0ZwOW90UDl5NEQtamlWRUhrOGRNbW5VbVJVdmNWQWRsNEt5VFdLeEl1amk1cnRDOWZIU0E5amRNMTJaVEpVcnZmSDRKYWVZVUphOUl1dWtBYW9IUnlQclpBNDFGUU1QZnpncHpGTDcyQzZxVHpLdWs2clFRQWF2VDlYMHJQQzJxRVg1dw?oc=5>

### SK hynix’s $7 Billion ASML Deal Raises the Stakes for Micron as AI Memory Race Intensifies
- Summary: SK hynix partners with ASML in $7B deal.
- Date: 2026-12-30 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxPQm95VWdSTVlKNUlqcmtvN3g2bEN5TEwzVWI4OE82MHoxQ08wdEE4ZzNyYndDWGcyRTd4Tm04TEJfaHhFbEtETGVScXB2ZExCU1hqYXlyaWZLZUNsazl5NUpCaTRBSERaM0E4UUU4bU5leE9qa0JESzgzMm95d0xNZ0p2RXdOb24ycDFtQm51aU1Ob3NUN0dZY1RMMVNJbjM4dXZfTlk5dm8tSDRqVHF5MWpYMkUyX3MwSWZHWUlmNFJlNjZELWRJVW9zTlpOSFpp?oc=5>

### ASML Holding (ASML) Up 4.3% and Still Undervalued
- Summary: ASML shares rose 4.3%, suggesting undervaluation remains.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNcHRtZzBzbmptQUJzMzJDWWs2UjlYdnlEQmtYWDNUVlNCLVp4RzFQYVpJX01MMXRELUZXb3J6blAwMGcwVlpqT3gxVGpfWE5wZHJvc05lb3p6SHQtRk1POU8xSVFqbE1BT2tRcXI1RnJHYVZNdWRjRU0tUHhOMmNKbmxVcWY3QzRQbzZFSQ?oc=5>

### Why Is ASML Holding (NasdaqGS:ASML) In Focus After A $7 Billion Order?
- Summary: ASML secured a $7B order for lithography machines, boosting revenue and market position.
- Date: 2027-01-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxQb2RNQmh2LWxqNTJmTmxnUjhSUXpuWG8zQzNIc2F5YUhXc0N1UktiUUtiVDN2dnliV3JfdUlxbDhTTTdrc3FPMG5mWkY5SU1CN0todGdTNlhLaU5PcFBNLWlBTjNiYnhRVTBVdGtuMmVyM19kVzBPMXdfdTd6bnRKVFc4WERXS1hya1lPWWVjd0FyT2E1WFE?oc=5>

### SK Hynix to buy $7 billion of ASML lithography machines to boost AI chip output
- Summary: ASML sold $7B worth of machines to SK Hynix, strengthening client base and sales.
- Date: 2026-12-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxPdmJDcnZ6SE9xVEtaSFZqOXNLLTV5Z0NSS0w0a2VkbTh4dXVGNGczdEJoMm5ZTDBHN2JiMW9IZ2MwRFI1S2I1WFNwbTlrWHZLSTB2UjR3YllzTXVxckxyOWlZYlp5SWFLSjBKc2pnMk5ZWXhpbW9NR2pKMm5XWHByNTU0aWIxMzhFSVJVa1Zud0VDY2Nra2hSdWI5VDh1ZkU0OEFOZUx0YkhWOHhMQU5pQ0JaT1pYempJVlFUVV9GNHhtbkVVVk1iblNHSkxQSFJlY2VCMkJ0bGl4QQ?oc=5>

## RISKS

### ASML Has More to Lose in China Than Chipmaking Equipment Sales
- Summary: China exposure poses significant risk to ASML’s revenue and strategic positioning.
- Date: 2026-12-29 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxPQnVQMWtqSDFVYnp3UVlwNG5nNmZoeGFjbWVvWEFmU0hud2J2STJHVWFwSG5nMzRzVlZ3TDVHUmRtd0xXeTZpRm5JVGRmUmNhRXVVUVduZEcwWE1yQk9uV05OQnVJeUNnZG0tWFhwZ09Rc2ZzRXVZSlZIeHRucG5VM0toU0oxR0lHbEM3blNVbG9SN1dWLTJTa0I3ejZxbWR3b0RRXzlnd0dQUQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ASML** | **33.32** | **1,162.86** | **1,780.67** | **55.20** | **521,967,403,008.00 USD** | **27.36** |
| AMAT | 23.18 | 8.66 | 18.73 | 53.10 | 225,307,377,664.00 USD | 11.95 |
| LRCX | 25.68 | 15.47 | 20.91 | 54.40 | 215,219,650,560.00 USD | 1.11 |
| KLAC | 33.64 | 26.82 | 26.77 | 28.90 | 174,909,685,760.00 USD | 11.06 |

Peers fetched as_of: 2027-01-01; ASML reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-14
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2027-01-01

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

- https://news.google.com/rss/articles/CBMingFBVV95cUxNSVlvc1hfN3o3YUtsOEh6akJTQUxBY3lDU0kxNWVKSkR5QkxldlR2N0tvTUZ6ZGpIWGt0MTJibThHNlhobkloRDVBYXRiMzNKWEw4OWFpQjhhM1dfVzBzaGNnSUZaOElIRE9SeHpJb1Y1TldIeFNEOW95ZmhjV0EzSjZTQmFuVDlhYTZ4QTV2TVhTOVFGVmlRanpLald5UQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOMVpXRFVPYUxITUFidHNnV3YxOTNzcGlab010TDFSeDFPMHc3WVBEQlR2VkdDa1ktQkhORENSZGZDaXViNmcwT29CSUs5cjgxaXpfZV93bWN6bUI2WlEway0xUUlVVXdoTHptZUt5YWhjcVhTa2RUYVNKWGdjZTNHMFZBdVhmcUhSRWxjcE1NX0V3SDZOZnJGc2N0RQ?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxNd0dZWW5CUnRhVGExd3lMTkNaVDktOW83NFZWYWU1eDZLLXlhczIwWHBaNjR3R3owOWZHbS1vanFZLWV3RmZBZEppelA2eFdZU2kxeE81Rl9icmFQN0RjRkwxMEZ1V1pDdkp6R3pESV9VQjJCdllPUWNtNDk5aGpHekxiTmFsTFNq?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE5BRWRvelJ3OHhMdmVhTnYtZVFFcGlkRFptelphUmJtUU9lSG15SXc3MVNUZ29YWWxqWkV5NGRSdDlCQ0VkMndnMWh2VmFUWVFuMVpvY2pXc1Q?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNcXA5ZXFlTTZrSDJuenpzRUpNaGxuSDhGTjJadGQxaDl1OGhKeFhTVHo3emxYeVJQUTJHT3BlSzRrX2FxU0M2Q2xSQlI3cUExV1lNZHhudjZSZ0VuSnNCTnJCOG5hQm1YeEFIUTdXdnFTelJnU2YwdWNEd2FNcFo2cC1PUm9qY055ei1PZ3p5TUxfdw?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNWEozcDJPcnJxdXBrV1hWWFMyYkhrR05GZkhRTXVpX1hneVBqZllVbm1mTlRLZXZqRVpGVDVVR2NYLV8xWWpPV2kwTmE5SFFDaFNfdGZsNVFDYU45UU5HaWpuYVh5ai10M1Z0MV82TzFManV5YlNTaDk3YXU1d3RUQ2lndG1Tank1Wlh3SA?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNT0l0aGdnVkkycFVWZHhILWJVLU8taFZGX1VmNEFzTGJwQW85LW5PWGN3aUJSNEpnaVJJbldqcTJDMUNFanB6U3NpczJzQVFSamFORlBTVE00NDVfekpTVkw0UFVVd1J4TDk3WUI4R3NHNUhfYlMxTGs0VDRvNlFtenFEVEFqZXlZTmZOajhtNmJFR3NVeUROTEhzWQ?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNZzNHS2RMRFZpMm03QzRUOFRhOW9RRUdpSjM5cVV3anFOcXVjQnE1U2ZXcFAxckVnQlZXQ0ozMzYzaU1wTGVIbUJadmx0NExQakRhZFZxUTlJaGc4LVlyc2pjNWQ4aEZ6NkJxbXQxWjdUQ0pJZ1VhWVVveGpKMEo5SDdQMVY1aGE1cTJQX2EyOXlFbjhyMGpyZEd2MkN2blNaczFSOWZnQWhZU2J3ckNkWWZyRTZnaVZMYURacC1UOA?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE11NmhpMjBPZXZCYkJOYktZay01S3dZb28ySEhWUl9aRUhrNUFjaW9taGpGMHg3VFB3dE1WMGhKZzhSUmxhdUM3Ynl4RS0yN19wcDFhUll1QU0?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPX2QtMEE4cmJ2VmMwX1k3RnpIWmZMcDdJQVluaGdhYW5DVkRHb3k0QUZPMGh6MjJtRVkzVmJTSk9PZjN6MnpXNENvWFVvd3BPUnE3XzZNelMyZDNSaGJSQkFoSDdNaTRMRVltSlpnazFkX3FlbGUzWXN1enBxeHdwMHhaMzgyYTUxXzdmRU1ySnh3R2xKYnJqMm1n?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPS1RYUnFsRGd2TWVDR3dfdk5MQXQweTh5S042S0U3dGwzb0xoMEZGbThZZ2JZUWNOUHlxRjh3TlZUdmVCc01fNmlrd3g1d0l3OXFMNTRORWFlcEZDa1ZxcjNoZnJzZnhLUFMtYmtaVUVGYld4VjFmd21nbjBIT0pOX3VaVXJhUEVxcmZ4enUwMWxKOTR4b01yVExJUQ?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxNVnpuXzZuTE12M1RKMld5N09Fdk5NdGVxZmxfR0xBWWtOdGhYcl9NRW81d1FsUnFmOHF4NkVycmNEdmdqT2hYQ2tsTDF5SmVKMlBNWm1ycTg3NU9odFFkajQ3bGU5MnRHWHR6Wkd0T1N4UDNhcERqQkxXX0RVTHo0VDRONHZmQWtTSnNFdFNERHY1cnozbFZYNVEzdDQ3UmIwQVVqUUVqZjdDdS1MSzR2R255RDhCQ29BZHdDWVh3UFpOTWdqTUlZ?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxQSzUtUm5ETGo2WFNVSzVGdnBObnRWdXA5TzBpblhTTW9taGVnN3R0U0ZwOW90UDl5NEQtamlWRUhrOGRNbW5VbVJVdmNWQWRsNEt5VFdLeEl1amk1cnRDOWZIU0E5amRNMTJaVEpVcnZmSDRKYWVZVUphOUl1dWtBYW9IUnlQclpBNDFGUU1QZnpncHpGTDcyQzZxVHpLdWs2clFRQWF2VDlYMHJQQzJxRVg1dw?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxPQm95VWdSTVlKNUlqcmtvN3g2bEN5TEwzVWI4OE82MHoxQ08wdEE4ZzNyYndDWGcyRTd4Tm04TEJfaHhFbEtETGVScXB2ZExCU1hqYXlyaWZLZUNsazl5NUpCaTRBSERaM0E4UUU4bU5leE9qa0JESzgzMm95d0xNZ0p2RXdOb24ycDFtQm51aU1Ob3NUN0dZY1RMMVNJbjM4dXZfTlk5dm8tSDRqVHF5MWpYMkUyX3MwSWZHWUlmNFJlNjZELWRJVW9zTlpOSFpp?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNcHRtZzBzbmptQUJzMzJDWWs2UjlYdnlEQmtYWDNUVlNCLVp4RzFQYVpJX01MMXRELUZXb3J6blAwMGcwVlpqT3gxVGpfWE5wZHJvc05lb3p6SHQtRk1POU8xSVFqbE1BT2tRcXI1RnJHYVZNdWRjRU0tUHhOMmNKbmxVcWY3QzRQbzZFSQ?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxQb2RNQmh2LWxqNTJmTmxnUjhSUXpuWG8zQzNIc2F5YUhXc0N1UktiUUtiVDN2dnliV3JfdUlxbDhTTTdrc3FPMG5mWkY5SU1CN0todGdTNlhLaU5PcFBNLWlBTjNiYnhRVTBVdGtuMmVyM19kVzBPMXdfdTd6bnRKVFc4WERXS1hya1lPWWVjd0FyT2E1WFE?oc=5
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxPdmJDcnZ6SE9xVEtaSFZqOXNLLTV5Z0NSS0w0a2VkbTh4dXVGNGczdEJoMm5ZTDBHN2JiMW9IZ2MwRFI1S2I1WFNwbTlrWHZLSTB2UjR3YllzTXVxckxyOWlZYlp5SWFLSjBKc2pnMk5ZWXhpbW9NR2pKMm5XWHByNTU0aWIxMzhFSVJVa1Zud0VDY2Nra2hSdWI5VDh1ZkU0OEFOZUx0YkhWOHhMQU5pQ0JaT1pYempJVlFUVV9GNHhtbkVVVk1iblNHSkxQSFJlY2VCMkJ0bGl4QQ?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPQnVQMWtqSDFVYnp3UVlwNG5nNmZoeGFjbWVvWEFmU0hud2J2STJHVWFwSG5nMzRzVlZ3TDVHUmRtd0xXeTZpRm5JVGRmUmNhRXVVUVduZEcwWE1yQk9uV05OQnVJeUNnZG0tWFhwZ09Rc2ZzRXVZSlZIeHRucG5VM0toU0oxR0lHbEM3blNVbG9SN1dWLTJTa0I3ejZxbWR3b0RRXzlnd0dQUQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
