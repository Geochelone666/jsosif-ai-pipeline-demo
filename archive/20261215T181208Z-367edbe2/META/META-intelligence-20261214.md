# META Intelligence Report

- ticker: **META**
- Report as_of: **2026-12-14**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/META/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/META/key-statistics/
- AI analysis snapshot as_of: **2026-12-14**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-15T18:28:04.164643+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 8, 'ai': 6, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261214T122013Z-e17bea85/META** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 1, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 14 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 34.78%; oldest publication 2026-12-09

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 659.1400 |
| Return 1D (%) | -4.0295 |
| Return 1W (%) | 1.3901 |
| Return 1M (%) | 2.7979 |
| Return YTD (%) | 0.1897 |
| Return 1Y (%) | 2.7399 |
| Annualized volatility (%) | 43.4684 |
| Beta vs SPY | 1.3414 |
| Max drawdown (%) | -28.7332 |
| Sharpe (rf=0) | 0.2640 |
| Downside deviation (rf=0, %) | 28.7320 |
| Sortino (rf=0) | 0.3994 |
| Historical VaR 95% (1D, %) | 3.9718 |
| Historical ES 95% (1D, %) | 5.8106 |
| Correlation vs SPY | 0.4763 |
| Tracking error vs SPY (%) | 38.5827 |
| P/E (trailing) | 22.76 |
| P/B | 6.26 |
| EV/EBITDA | 14.78 |
| Revenue growth (%) | 26.10 |
| Forward P/E (estimate) | 18.76 |
| Gross margin (%) | 81.03 |
| Operating margin (%) | 37.78 |
| Return on equity (%) | 32.26 |
| Free cash flow yield (%) | 0.99 |
| MA50 | 652.6332 |
| Close vs MA50 (%) | 0.9970 |
| MA200 | 626.4388 |
| Close vs MA200 (%) | 5.2202 |
| RSI (14, Wilder) | 54.5982 |
| MACD (12,26) | 6.9761 |
| MACD signal (9) | 0.1190 |
| MACD histogram | 6.8571 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'META': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 659.1400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -4.0295 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.3901 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.7979 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 0.1897 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 2.7399 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 43.4684 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 28.7320 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3994 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.9718 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8106 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4763 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 38.5827 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3414 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.7332 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2640 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.7582 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 81.0340 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7770 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 32.2640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9882 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.7569 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 54.5982 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 6.8571 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.9970 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 5.2202 -> Clearly above the moving-average trend level.

## TAILWINDS

### Meta Stock Jumps As JPMorgan Names It Among Top Internet Picks For 2027, Muse Tops EU App Store Charts
- Summary: Meta Stock Jumps As JPMorgan Names It Among Top Internet Picks For 2027, Muse Tops EU App Store Charts
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNMGxWbDQtcFJtd1JVbE1JQTdsM0I1c29iOHFZeDJlTUxGaDR3RmxST3lyOFpEZzQ1WDF1Q3VES1l4TmRSdkdaRlNKSVJxbXEyaEVQZTNMczQzZTdHTUt4Qmc2X0NEN2JIbnNGWmM0NUJLdExLX011ZVNLajRnelBTUFpKV0pfS3owWHR1M1VRSF9ETjRya0w4YUJSNHc?oc=5>

### Meta Soars 5% on JPMorgan’s Top 2027 Pick: Analyst Expects 2027 to Mark “Peak Burn”
- Summary: Meta Soars 5% on JPMorgan’s Top 2027 Pick: Analyst Expects 2027 to Mark “Peak Burn”
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPXy1ZT2RsaGRNZ0tBNGJFUHVUcUp0RjlVdEpwdnZOQ1RxeWQyTHRQVGZyY2pTTzdocEEwMDNFX0ZicU90a1hPbnBtU2hyazA1Z0lYOVhpV1poRVQwTWhmdDlyRnNOYTQ5T1hIVXN0TDg5a2J5azFFeEVQWGpNYWJ3RW84OVlrYTNUMzFpM2ttYnZfakZP?oc=5>

## HEADWINDS

### Meta Platforms Stock (META) Drops as Company Says Outages Are ‘Not a Cyber Attack’
- Summary: Meta Platforms Stock (META) Drops as Company Says Outages Are ‘Not a Cyber Attack’
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxOZzQySVF4OVVRN1dDbW9DOThfRnJEYmJ0eWNmRDkzQUFBQXlFTmhqNTd5YVlSNndPU0xoN2NqRlZ1X2VMSU82MnhTbnVHbWVWSWVVSEF2WEJsYzZFVjE3SHV5X1cyRGF4S2MxSmlvQkFUU2tzWHZFaDF0SG1JZWx6RWJwakdZNGhnejFkTzlmQUtvcDdpS014NjFqaUpWTzBYMm5wdzN3OFplVDV0?oc=5>

### Meta Platforms (NASDAQ:META) Stock Falls 4.1% on Analyst Downgrade
- Summary: Meta Platforms (NASDAQ:META) Stock Falls 4.1% on Analyst Downgrade
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxQdWdESmtGOVplR1JfTnNMLUxSZWxCdmZyQnFNREFxanlNX2hiUFFCNVBYRmJFNFBwQzBuQVh2ZGZIRlp1ZGZabTNiVVU3cDliNUlUeXpqd2NfZkZ0TTZTbWFRUDhKLXJRTzlCbi1MODJYdGZSZnRXQVNvbzU1MFJFQmR1Y1ZiN0dtWTJXVGdlSGd0c1QxX2JZOUFjaVl4QzRsSXp3MHY4MEpTM3B2WGN1N2xUVUdTemJSMmo5dlRMYw?oc=5>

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

### Meta Launched Muse Ember 1.1, Its Most Token-Efficient Model Yet. It Won’t Settle Meta’s Spending Debate on Its Own.
- Summary: Meta Launched Muse Ember 1.1, Its Most Token-Efficient Model Yet. It Won’t Settle Meta’s Spending Debate on Its Own.
- Date: 2026-12-13 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQUDNWRGRmNUpUWFFiNFEyU1hwbTlOREZoZ2k0N3ZFcjJ5QzZoaURTRUpaeEcxV29MckMtQWZrSVBBUE5rWHBnaGk0dDhBZWs4ek5LeDVyRE5LUURWTlhnRmc3Vnh2cmhHMm9NdUtlX3Jkc3oxdEJVS1hxY2NOY1N0b0FsNEU2X1BsaEw1YWpfOVRNSFk1?oc=5>

### Can Meta Bring Back The Buzz In Muse AI? Zuckerberg Eyes Expansion
- Summary: Potential product expansion could enhance Meta’s AI offerings and user engagement.
- Date: 2026-12-11 | Impact: medium | Horizon: medium | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNRmRLLU5kZTU2RlV3ek92cUVaeG16TGF3YmJnRnNOWnFFXzRWcklkTHMweHBiNkp1WU85MlZIWkRVb1pYZlVMd3JSb0xQVGlPNlM3dXgxN1NmZE1ONnlwQ212OUI4S285Q3JGMXZZbjdYMzB1SXdYSXBYbGJfa3R3ZTRjeWpweGxhczE1aGl5d1ZaUQ?oc=5>

### Muse Rollout May Change The Case For Meta Stock
- Summary: Meta’s new Muse platform could boost user engagement and revenue, potentially improving long‑term prospects.
- Date: 2026-12-13 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNSS1rSnBkMmtmNmprMEpMYzZHRlU3T1VLc19YM2dsd3JmWGFCckNDemJ2V0JjZDBsbElPemI4SXVRaHRaRWFQTUhTdXVaaWJtVWRQUk5wZ1M1V3dnRGdka2MxNER3YVc4ZjQyYThSNjloYWFkSWNlY0dhWFJNaFVDZTBtd2dmSE50TXptOVZPdi1yQlNiOFg4Sw?oc=5>

### Prediction: Meta Stock Could Have More Room to Run Despite Its Recent Rally
- Summary: Analysts predict Meta’s stock may continue rising after recent gains.
- Date: 2026-12-13 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOeEl4QXE0a3EyXzdjUnRiYkpwbFhfcU56MUUxOTNvTHpSdndLdVd3OHRGNEN5dWxiekE3dk5LYkJSX0RRZFVIVHAzT1pOTXRLUXVPNmRETFUwanpzYlp5ZHN5WlY5VG1oUndhZFJJNzlta2NpMW1LSWN4ZW5uWkpHc1M2NEN2YlV0WXc0TlNHb1dHNlZELTRuSXlxZXNpZw?oc=5>

## RISKS

### Meta Platforms (META) Draws UK Antitrust Probe As Muse Rolls Across Services
- Summary: Meta Platforms (META) Draws UK Antitrust Probe As Muse Rolls Across Services
- Date: 2026-12-13 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQX3NGOXBhOGh3UWNLWEN1bjZLUFJVY0JsTXRLYjBTSEp3UGFfZ0RtT045alEtLTYxUFdlMFNmU1A4WHp1V3haVkZFY3ktUlhVeGkxaGphTFE2NVUxMjg4anFob2l0YzdMdHFrVnJDalQtZU5lVHlmMksxZlJUM0FzNzFLRWZWTHlaLU1paHdnTnlNcmhOeWlV?oc=5>

### Meta Platforms (META) Stock Sinks As Market Gains: Here's Why
- Summary: Meta shares fall while broader market gains.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOQkYxNlV0aFM1Z3V3NFdDUXpQUUViNG1mdHptQ1hJT0sxRks4VTYzZllnNUt6b1I1V3QyWWcxVWlNQVpRNWFSbTU4VENXMGxnTFdDRGVhRlQtRTVBWDczQjRaNUNKZ2VjY2E1R05DcG5heWJyMDA3M254VTUzeEdYemtJZWpRTmJraU5LdGV5MzhiaFdhTVVPdFBQQVE?oc=5>

### The AI Sell-Off Puts "Magnificent Seven" Spending Under the Microscope. Meta Platforms Has the Most to Prove.
- Summary: Meta faces scrutiny as AI-driven sell-off pressures its valuation, highlighting concerns over future growth and profitability.
- Date: 2026-12-13 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxOdE5RUDB4eTNfc0Z4SHRaT18wSkljSnlQLWd1VllibVlKTVRKM2I2dzF5RHBySnpvemVYdU5qTXZsNVBwWGwyVVFaa3haTTVpcXJqUHZ3RjJIT0R3VVljX3lUUlR5cXhmdVE5ZjByNTdsaGxEdG5aLVo1bEpuYmxvcFVfQ3JtanVlUXhVdEpCTlJJdXVXSkVKYTBUcmY4bWdwelM1TE11TUJKek5CZ1JPUGVadjFmcHdiakE?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **META** | **22.76** | **6.26** | **14.78** | **26.10** | **1,705,025,601,536.00 USD** | **2.74** |
| GOOGL | 13.79 | 4.92 | 17.14 | 24.70 | 3,246,787,657,728.00 USD | -13.57 |
| SNAP | N/A | 4.07 | 56.12 | 14.30 | 9,124,958,208.00 USD | -26.54 |
| PINS | 80.67 | 3.57 | 37.03 | 11.90 | 11,103,112,192.00 USD | -24.59 |

Peers fetched as_of: 2026-12-14; META reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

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
- Filing date: 2026-10-22
- Revenue (latest available single quarter): 13,727,000,000.00 USD; period 2018-07-01/2018-09-30; fiscal year/reporting period 2018/Q3
- Net income (latest available single quarter): 9,860,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1326801/000162828026066773/meta-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMinAFBVV95cUxNMGxWbDQtcFJtd1JVbE1JQTdsM0I1c29iOHFZeDJlTUxGaDR3RmxST3lyOFpEZzQ1WDF1Q3VES1l4TmRSdkdaRlNKSVJxbXEyaEVQZTNMczQzZTdHTUt4Qmc2X0NEN2JIbnNGWmM0NUJLdExLX011ZVNLajRnelBTUFpKV0pfS3owWHR1M1VRSF9ETjRya0w4YUJSNHc?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPXy1ZT2RsaGRNZ0tBNGJFUHVUcUp0RjlVdEpwdnZOQ1RxeWQyTHRQVGZyY2pTTzdocEEwMDNFX0ZicU90a1hPbnBtU2hyazA1Z0lYOVhpV1poRVQwTWhmdDlyRnNOYTQ5T1hIVXN0TDg5a2J5azFFeEVQWGpNYWJ3RW84OVlrYTNUMzFpM2ttYnZfakZP?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOZzQySVF4OVVRN1dDbW9DOThfRnJEYmJ0eWNmRDkzQUFBQXlFTmhqNTd5YVlSNndPU0xoN2NqRlZ1X2VMSU82MnhTbnVHbWVWSWVVSEF2WEJsYzZFVjE3SHV5X1cyRGF4S2MxSmlvQkFUU2tzWHZFaDF0SG1JZWx6RWJwakdZNGhnejFkTzlmQUtvcDdpS014NjFqaUpWTzBYMm5wdzN3OFplVDV0?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxQdWdESmtGOVplR1JfTnNMLUxSZWxCdmZyQnFNREFxanlNX2hiUFFCNVBYRmJFNFBwQzBuQVh2ZGZIRlp1ZGZabTNiVVU3cDliNUlUeXpqd2NfZkZ0TTZTbWFRUDhKLXJRTzlCbi1MODJYdGZSZnRXQVNvbzU1MFJFQmR1Y1ZiN0dtWTJXVGdlSGd0c1QxX2JZOUFjaVl4QzRsSXp3MHY4MEpTM3B2WGN1N2xUVUdTemJSMmo5dlRMYw?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxNbkdQTUZNUDhJcEE5b1FKWm5QQXYzWkk0bWJjZHdQa0oydVJtVXRCcU56X1JkNTVMeFBabEZkYUVxQm9HU1l6VzJkaDNtdFIwY3hZUUx5emdLcER2WXBpTDVtdnVlaTkwZEdKV0JUMFdzTVZ6NTNyeGJIMmtMX3o0dXIyZ1JBUm1qT29zV0I1a0JHSmJTMnptdUM5VlZtV0JwQWZYaGxDQkFoUHFSaFE?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQbzFPMHpkV0ItSDBqeVotTjRvLU1sdS1CNWJJQ1VXdTc0OUR2ZzAtZUVjS3ZMSFROUTA2Z1c5QlNDaXJncnAtOVBqbzZUSG9pZV9rM1ZrVzRGTkNvMFdkUVNLeE5uWGJEUTRHLXBQT1M4dUJieEZCbm9lSnFBaFpNUWs1T05ETWI1eWJfYlBVZGhmVTc4TExTY2hhaUpMU0hOMV9lbnJ1Q3pISlpUUFVKSGNwY1lFYUdjY01JbmxIeHc?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxNODVaUjc5R3pDdGprZUpDMWVBQVpOOXI2QXJQcDZERHBvV212VkM0TExral9GVWtaeG5GbGhMc2dMQ183MFpHNEltYUZVNmczTENoR0xMTS1NNHMtb25QN3k0QjRZMy0tMy1MeTZLN0FDUEQtbUdTMkRpdXdCUkw3cjN0WFcwNnJRaVFMSDk2djJNbnVXN3pFNG5QQm1tbmJzRWNrNlBWSjVaZ1RHbDc1bTJvVzFZZVl3NlFxdHJ6UHVXNGh5eUVxSmZSLS14a0R3RUJR?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxQUDNWRGRmNUpUWFFiNFEyU1hwbTlOREZoZ2k0N3ZFcjJ5QzZoaURTRUpaeEcxV29MckMtQWZrSVBBUE5rWHBnaGk0dDhBZWs4ek5LeDVyRE5LUURWTlhnRmc3Vnh2cmhHMm9NdUtlX3Jkc3oxdEJVS1hxY2NOY1N0b0FsNEU2X1BsaEw1YWpfOVRNSFk1?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNRmRLLU5kZTU2RlV3ek92cUVaeG16TGF3YmJnRnNOWnFFXzRWcklkTHMweHBiNkp1WU85MlZIWkRVb1pYZlVMd3JSb0xQVGlPNlM3dXgxN1NmZE1ONnlwQ212OUI4S285Q3JGMXZZbjdYMzB1SXdYSXBYbGJfa3R3ZTRjeWpweGxhczE1aGl5d1ZaUQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNSS1rSnBkMmtmNmprMEpMYzZHRlU3T1VLc19YM2dsd3JmWGFCckNDemJ2V0JjZDBsbElPemI4SXVRaHRaRWFQTUhTdXVaaWJtVWRQUk5wZ1M1V3dnRGdka2MxNER3YVc4ZjQyYThSNjloYWFkSWNlY0dhWFJNaFVDZTBtd2dmSE50TXptOVZPdi1yQlNiOFg4Sw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOeEl4QXE0a3EyXzdjUnRiYkpwbFhfcU56MUUxOTNvTHpSdndLdVd3OHRGNEN5dWxiekE3dk5LYkJSX0RRZFVIVHAzT1pOTXRLUXVPNmRETFUwanpzYlp5ZHN5WlY5VG1oUndhZFJJNzlta2NpMW1LSWN4ZW5uWkpHc1M2NEN2YlV0WXc0TlNHb1dHNlZELTRuSXlxZXNpZw?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQX3NGOXBhOGh3UWNLWEN1bjZLUFJVY0JsTXRLYjBTSEp3UGFfZ0RtT045alEtLTYxUFdlMFNmU1A4WHp1V3haVkZFY3ktUlhVeGkxaGphTFE2NVUxMjg4anFob2l0YzdMdHFrVnJDalQtZU5lVHlmMksxZlJUM0FzNzFLRWZWTHlaLU1paHdnTnlNcmhOeWlV?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOQkYxNlV0aFM1Z3V3NFdDUXpQUUViNG1mdHptQ1hJT0sxRks4VTYzZllnNUt6b1I1V3QyWWcxVWlNQVpRNWFSbTU4VENXMGxnTFdDRGVhRlQtRTVBWDczQjRaNUNKZ2VjY2E1R05DcG5heWJyMDA3M254VTUzeEdYemtJZWpRTmJraU5LdGV5MzhiaFdhTVVPdFBQQVE?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxOdE5RUDB4eTNfc0Z4SHRaT18wSkljSnlQLWd1VllibVlKTVRKM2I2dzF5RHBySnpvemVYdU5qTXZsNVBwWGwyVVFaa3haTTVpcXJqUHZ3RjJIT0R3VVljX3lUUlR5cXhmdVE5ZjByNTdsaGxEdG5aLVo1bEpuYmxvcFVfQ3JtanVlUXhVdEpCTlJJdXVXSkVKYTBUcmY4bWdwelM1TE11TUJKek5CZ1JPUGVadjFmcHdiakE?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxNV2RHRFBzZmhVdGthaHdEcFNaVy1rVnZtSTFyNzJWZDMxQUVsZUZVTXhkeWZZVWJUQnJLSGcxX01CaF9tNWtMU1Z3RWUxY1dmR3RUcldIYzVMc0RwaXd6REE4SFQ5MmNSV1RDa2hSajk3Zl9QTmI3bDRqZHVkcUliQlBRVUJYY1JtLUlKUFdOdGVWWHRXZkFzcmh2ZUpjd1JJLXh1LWhhTHVzbVJvVm1MLWNQdGhRQ0lEWTVlMVlSSmdPY3V6MFlCVmg2MUMtWldUQTdtYnBQbUlZZ2tONHJDblJB?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
