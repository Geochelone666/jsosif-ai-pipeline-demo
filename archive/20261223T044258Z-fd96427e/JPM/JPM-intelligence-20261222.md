# JPM Intelligence Report

- ticker: **JPM**
- Report as_of: **2026-12-22**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/JPM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/JPM/key-statistics/
- AI analysis snapshot as_of: **2026-12-22**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-23T05:08:57.556636+00:00**
- AI status: **N/A: AI unavailable: Groq HTTP 429; check account limits and retry guidance**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 2, 'ai': 13, 'unknown': 3, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/JPM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'positive_sentiment_in_headwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 12 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 19.05%; oldest publication 2026-12-15

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 305.9300 |
| Return 1D (%) | 0.5588 |
| Return 1W (%) | 4.0260 |
| Return 1M (%) | -1.4813 |
| Return YTD (%) | -3.2270 |
| Return 1Y (%) | -1.6985 |
| Annualized volatility (%) | 22.7806 |
| Beta vs SPY | 0.7781 |
| Max drawdown (%) | -20.0781 |
| Sharpe (rf=0) | -0.0434 |
| Downside deviation (rf=0, %) | 16.7100 |
| Sortino (rf=0) | -0.0591 |
| Historical VaR 95% (1D, %) | 2.5064 |
| Historical ES 95% (1D, %) | 3.2748 |
| Correlation vs SPY | 0.5414 |
| Tracking error vs SPY (%) | 19.4731 |
| P/E (trailing) | 12.83 |
| P/B | 2.32 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 10.20 |
| Forward P/E (estimate) | 12.01 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 44.79 |
| Return on equity (%) | 18.01 |
| Free cash flow yield (%) | N/A |
| MA50 | 325.9316 |
| Close vs MA50 (%) | -6.1367 |
| MA200 | 323.9123 |
| Close vs MA200 (%) | -5.5516 |
| RSI (14, Wilder) | 42.6007 |
| MACD (12,26) | -8.0995 |
| MACD signal (9) | -8.0068 |
| MACD histogram | -0.0927 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'JPM': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 305.9300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.5588 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.0260 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.4813 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -3.2270 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -1.6985 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.7806 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.7100 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0591 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5064 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.2748 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5414 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 19.4731 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7781 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -20.0781 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0434 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 12.0111 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 44.7880 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 18.0130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 12.8339 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.6007 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0927 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.1367 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -5.5516 -> Clearly below the moving-average trend level.

## TAILWINDS

### Jamie Dimon Reportedly Says JPMorgan Chase Is Targeting Post-Quantum Encryption By July 2027
- Summary: JPM plans post-quantum encryption rollout by July 2027, signaling future-proofing strategy.
- Date: 2026-12-18 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNcmN0Q3UxSVZ6dGREMk1jZnUyYnJWMjFkejNCUUx0VGRfbENyZGt1X2l5alhxcUtiTW5NZjdqRF9zVVlsa2luOVIwWnRBVTgycF84VGRRdFB3c2MxSHo5VWk5UjNEcE9XdjM0LTZFTlhlek5oVmR3bk9HRVlzT1Bhd25USHFoa1Z4ZFNNWEFvR2VVQ3FXR01QV2tEemgtZGlKRVE?oc=5>

### JPMorgan Chase Series GG Preferreds: Attractive Income From A Strong Credit Profile
- Summary: JPM launches Series GG preferreds, offering attractive income due to strong credit profile.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxNekdPMDEwLThCVTJ4amZTazBXQ3ZYdi1wSFVweDFMYm5PT3lHSHF2ZG9WZ0p1T3JfWEUyQ2NhVzZCVG9NbjBEOFlBRVAyTVFsMUJMMkd2cTN1dWZqNVBuUXdLNnUzRjh5UlpqMzJsZXI3clFCZ201TFNOb3M2SjRKUzNZbFBoTEFIWk1Oa1d5Tm1idXF6NWhhTk1ONThKZFNteFJkR2lXWmVlVHNBQWM4ZGJoTUtFbzNYeUk3TVVVR2c?oc=5>

### JPMorgan Chase (JPM) Opens Kinexys To Japanese Banks For 24 7 Payments
- Summary: JPM opens Kinexys platform to Japanese banks for continuous payments.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNRnpqay0xYUpZT1FKcDVsclJMN1c0bjRsYkY3N1R1TUxRWGNYdW5yTjZYdGZJR3Atdmh4R3d4LXhKYXpYVjg1MG9ld0Nrdl8yNEY2QzdUS1ZybTJwUGdyMFRVNXRlcnRyY3JvU3R2Zi1UNDZjWDRTV0FfM0RCVDhZVXZmSFdrN0tzQVhENWRKdnQ2ZWUwdUNqamVVd1daYWJBTjZLQTRTMGlRRVFmd3A3Q0xLRUF5UG5ZanZNbXJuT1dWUUZY0gHKAUFVX3lxTE1hUEhfRXBKN3FzUEw1Zzd4Sms5bi1KZGx0ejViSnhlenZNQ2RURVBXUzNTTV8xNzN3ZVBQYjVHWkRTb0lnaExoX3RrR0xLWlNIYlc3bFYzMm9jWDJaZV9ERVRQa0ZES1lkcDNHblBYeUpjZjZQdXBIVFZ1b2t1NlJ6UGctSzFKMmhZaUJidUxzRTY5X0g5SnV1amJqX0x3cF85UmVjci1zY0JwNWQzSHBPNGM1dTZJNy11U0x6RGlZRmtQNl9fcWdoVnc?oc=5>

## HEADWINDS

### JPMorgan Stock Loses Over 100% of Its Post-Election Rally. But Why?
- Summary: Stock decline reflects market uncertainty post-election, weighing on investor sentiment.
- Date: 2026-12-19 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMic0FVX3lxTFA2VUVBYW54dVVraFBES0VLMXk3VHV6WUZBZDJJbDRiandUZUxRLU1WaGh6dEQ1ZGxqbmY1UEMxd2NOeHJxU1J6bUtscnhJNTJVZ09Pbm93VUNaTlhSbkw3RGc5dy1CQU5LTFBINFJJWFg1Ulk?oc=5>

### JPMorgan Chase (JPM) Up 3.0% and Still Undervalued
- Summary: Stock rose 3%, yet analysts view it as undervalued, indicating potential upside.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxPVUdFcU5NYkNNWGJNSWJydVlZRWtXd3lSZ19KODd0TmtvdFpYdlIxQTB0S2NyZ25nM3FsRFpsejVpcnQyejJEVDhIdEhTcGt5OGs3RmFjZDNkU1JsRDBST2drYjEyUkRDRXdXbW91dGhZeDdSd3pyQ2pLczlKLVIyMXJVZnJ0WVprNnk4SVJn?oc=5>

## CATALYSTS

### JPMorgan Chase Confirms 2026 Earnings Call for Jan. 14
- Summary: JPMorgan Chase Confirms 2026 Earnings Call for Jan. 14
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxPSzhFdkdDVm1VQksySTRHTGVhYU81bmNQM0UyMDdfX2MtQ05IS2hQMjVJNlJ0SlgxRHVvTHlwejhPNmpuVGo0OE9tMmI5eEtINjJ5YWZ5dUJLb09HUENidEFxZ2VrMkE2NWl1cnZwcTZNaXAzdXMzSWxrMDFrVS1RWldCWE5HMFY3YmF3SzdYM1FjYUtQOFNRbUNDNDdTVVdVT2ZtWEphMXZJTnhibFNTYkJJanFrN3RobWRIUA?oc=5>

### JPMorgan Chase & Co. (JPM) Declares Series CC Preferred Stock Dividends
- Summary: JPMorgan Chase & Co. (JPM) Declares Series CC Preferred Stock Dividends
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxOQWJxQmZxUHFLY2gxVFRJRi1QR3UxUUdyT3JKZzlaTFlLd1Q1cTIxaGltRTRDN3owOVZSV0pOdVF4R1F3M2QxdThibUFWaXRVcmNMWk12LVRLVDJHck9HSzdpX1dhcjlVb0tYakd5WmRfd0o4ZUdZV3JkMDhFVlVrLWQ3cUtSRmdNTEFLOUlqSzkzbDhOQjBLSlhsbFFueGlLWTJxUS0yTmVOZzRUVXhlTV9YOXFXcmo2V3N1ZURBamh1QmZIVi1n?oc=5>

### Dimon pushes JPMorgan toward post-quantum encryption by July: Reuters (JPM)
- Summary: JPM's CEO signals move to post-quantum encryption by July.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxQR0VHWkpRZ2U1N2tiWTNjRE1ObDQwSTF2WnNKR2FsSE5XUVFTVjNkM3VZM0xncVVrZUdJRXdNdUNjazI3MWEwa1hjM1ZDVUJGSExMVGt1V2ZjMGxuQjhZRmpkN1ZiU1FtQ2FPaF9CQUN3Ml9HR0U3ZkFibnBwYUMzQm83Vi1DanFiVnhhRTRnRmxFY3EtYzc3UFBDeVJlTDdLbkRnTV9ucmtvQQ?oc=5>

### Large banks defy Iran war concerns with expansion in UAE - report (JPM)
- Summary: JPM expands operations in UAE amid Iran war concerns, signaling growth potential.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNTTZUR2pmT0ZjOXplR3Q5Y2dYRThfcnNQVGFoejU5b3VrVElrN0FVMDRlV0VIMTRmRkgzcmtJbG4xRGQxNFpvdlRhZmJ0NzV2SFNyT1JRenExQmR4UVU1SW1qWTRnVGNSRWJwUUkxQnJWVEdnWEpqZlJSSTI5X0VIOWJvam1tTnM2d3JmUGFSb2JEcUp1cHR3RHYtVkQwdml4SmZpRmtn?oc=5>

### JPMorgan Forecasts $140 Billion Of Stock Buying Into Year’s End
- Summary: JPMorgan projects $140B in stock purchases by year-end, signaling confidence in its valuation and a bullish stance on future earnings.
- Date: 2026-12-17 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNMGtLWGxjU0ZBWTF2RlY3bjloQXBFN3NwMDVocGtHc3N3R3VIcTlhQlJudlRnQU80MGVyYWNHeWRmRkE4TzdHalpsSmF5ME1VNWxSZ3BHWnllR0xSRnVBTFItQ2F3MU1zVHhjVG1wNnhMY1d0YWh6Um1YTVByanhoYjk3Q0o1TUs5UWJRQ3N0SkluZEdmRWZTQUZxQlFpR3lqYnZaMV82ZVBLNEpjbUFSZ1U4d0Nsek54T2ZMZXZGMA?oc=5>

### JPMorgan Chase Tokenized Stock (Backpack Securities): Funding, Investors, Team and Key Events
- Summary: Launch of tokenized stock introduces new investment avenue and potential liquidity.
- Date: 2026-12-21 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxQMVQ0WXI4ZHJ1b1c2NWx6eXRuY2dWODBoUzlZS0xNVFE4NnJVTnNBTU8xM0RIY080QklCZS1tLTBWY2Nvd1pLQ1lnZDU1M0pHdHNZbTVjdzhzeVdYbnAxZ3dHU3NuWU00cC1DYTRjOWQxOXhHbm8tWnBuN3BWRWV2eEhvZHQ?oc=5>

### JPMorganChase Declares Preferred Stock Dividends
- Summary: JPM declares preferred stock dividends, providing income to shareholders.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQU2pCYVgtZG9udmpMbmlHdFk1ZmlqQTRqaTBEc2psSTdvbU5yUE8xMVZiU3Q4c05JT0dpVmNPeG1rVU1vYU1WQkpBdjVaTVdyTUZ5UnlvVVVhaXB2ZlY0cllvSnJsd0V0cHYxNVpwcG9OVVV5Z0hEa2lraGItamloeEhUaENaTWd4R3pNZWpnNWZvWHdVTlNVX2d6MjkwV3dKc2lQUmZIMUU?oc=5>

### JPM & BAC Get Capital Relief: Can Shareholder Returns Improve?
- Summary: JPM and BAC receive capital relief, potentially boosting shareholder returns.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxPZzhTWjdsU3BJMENYQmhkLU5hUFNtZ1FVS2t3TXBJckZEN1BsZWhDX1Jqb29tQzNXYmcza3hjWjhkWDBpMmEyNEkzSlh0R3RkYi03OW5neHJEOTJXNW5JcXhrMTRDNzhNdU5pZ1E1WlBEb0ZmLVI0SlhrZVFrUUhWSFBJUk1DNk5Fc2hYREFwWGZWbFdwdnpQd0dqVG5SMFpKd2pHdkNiR2k2ZVZRdGNzczVldGk?oc=5>

## RISKS

### How Cybersecurity Risks At JPMorgan Chase (JPM) Have Changed Its Investment Story
- Summary: Elevated cyber risks may increase operational costs and affect investment strategy.
- Date: 2026-12-16 | Impact: high | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPUXlPVEZYblgzdncwT0dvRDlya1I0cXFQN05LRWtpZ1lmdVNRblJ1b3dBS2FyaEZtaUxMX0s3ckZxVzF5Q3NNbjhJSnNlTVdIeHg3V19QaFA1LTRZZ1pWa0RLN1Z1WVVJSnN5UWx0ZDZZajVLZEZOSWlXd0ZOWklGazl2ei1hWXIxUER1RzRiNGFaSjhtMVk1UzBzOVdBd09rVXpjWG53?oc=5>

### JPM: SEC Form FWP filed by JP Morgan Chase & Co.
- Summary: SEC filing indicates potential compliance scrutiny.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQSWJRMjNwQlNLYlpGQlpZMjd6VHAtaG9JNm1RUWVPNGl2MjBHWHhFTGkwX3BCcjhUUUF0RTFSTG9VMVVTNU9BR3NVVWs3ZURLUXR6Tlc3TVpvaWp5VDV5TEhGbEc0dnRHd2VhMUNkWFJFajJxNFEwNjlaRGIybjd6OVIySS14QUU1OXJB?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **JPM** | **12.83** | **2.32** | **N/A** | **10.20** | **816,599,924,736.00 USD** | **-1.70** |
| BAC | 11.11 | 1.19 | N/A | 3.40 | 321,066,729,472.00 USD | -13.20 |
| C | 10.76 | 0.96 | N/A | 8.00 | 182,784,229,376.00 USD | -1.67 |
| WFC | 10.98 | 1.48 | N/A | 0.40 | 235,044,896,768.00 USD | -13.98 |

Peers fetched as_of: 2026-12-22; JPM reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-13
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-22

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 24,246,000,000.00 USD; period 2014-07-01/2014-09-30; fiscal year/reporting period 2014/Q3
- Net income (latest available single quarter): 15,305,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/19617/000162828026069523/jpm-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiogFBVV95cUxNcmN0Q3UxSVZ6dGREMk1jZnUyYnJWMjFkejNCUUx0VGRfbENyZGt1X2l5alhxcUtiTW5NZjdqRF9zVVlsa2luOVIwWnRBVTgycF84VGRRdFB3c2MxSHo5VWk5UjNEcE9XdjM0LTZFTlhlek5oVmR3bk9HRVlzT1Bhd25USHFoa1Z4ZFNNWEFvR2VVQ3FXR01QV2tEemgtZGlKRVE?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxNekdPMDEwLThCVTJ4amZTazBXQ3ZYdi1wSFVweDFMYm5PT3lHSHF2ZG9WZ0p1T3JfWEUyQ2NhVzZCVG9NbjBEOFlBRVAyTVFsMUJMMkd2cTN1dWZqNVBuUXdLNnUzRjh5UlpqMzJsZXI3clFCZ201TFNOb3M2SjRKUzNZbFBoTEFIWk1Oa1d5Tm1idXF6NWhhTk1ONThKZFNteFJkR2lXWmVlVHNBQWM4ZGJoTUtFbzNYeUk3TVVVR2c?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNRnpqay0xYUpZT1FKcDVsclJMN1c0bjRsYkY3N1R1TUxRWGNYdW5yTjZYdGZJR3Atdmh4R3d4LXhKYXpYVjg1MG9ld0Nrdl8yNEY2QzdUS1ZybTJwUGdyMFRVNXRlcnRyY3JvU3R2Zi1UNDZjWDRTV0FfM0RCVDhZVXZmSFdrN0tzQVhENWRKdnQ2ZWUwdUNqamVVd1daYWJBTjZLQTRTMGlRRVFmd3A3Q0xLRUF5UG5ZanZNbXJuT1dWUUZY0gHKAUFVX3lxTE1hUEhfRXBKN3FzUEw1Zzd4Sms5bi1KZGx0ejViSnhlenZNQ2RURVBXUzNTTV8xNzN3ZVBQYjVHWkRTb0lnaExoX3RrR0xLWlNIYlc3bFYzMm9jWDJaZV9ERVRQa0ZES1lkcDNHblBYeUpjZjZQdXBIVFZ1b2t1NlJ6UGctSzFKMmhZaUJidUxzRTY5X0g5SnV1amJqX0x3cF85UmVjci1zY0JwNWQzSHBPNGM1dTZJNy11U0x6RGlZRmtQNl9fcWdoVnc?oc=5
- https://news.google.com/rss/articles/CBMic0FVX3lxTFA2VUVBYW54dVVraFBES0VLMXk3VHV6WUZBZDJJbDRiandUZUxRLU1WaGh6dEQ1ZGxqbmY1UEMxd2NOeHJxU1J6bUtscnhJNTJVZ09Pbm93VUNaTlhSbkw3RGc5dy1CQU5LTFBINFJJWFg1Ulk?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPVUdFcU5NYkNNWGJNSWJydVlZRWtXd3lSZ19KODd0TmtvdFpYdlIxQTB0S2NyZ25nM3FsRFpsejVpcnQyejJEVDhIdEhTcGt5OGs3RmFjZDNkU1JsRDBST2drYjEyUkRDRXdXbW91dGhZeDdSd3pyQ2pLczlKLVIyMXJVZnJ0WVprNnk4SVJn?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxPSzhFdkdDVm1VQksySTRHTGVhYU81bmNQM0UyMDdfX2MtQ05IS2hQMjVJNlJ0SlgxRHVvTHlwejhPNmpuVGo0OE9tMmI5eEtINjJ5YWZ5dUJLb09HUENidEFxZ2VrMkE2NWl1cnZwcTZNaXAzdXMzSWxrMDFrVS1RWldCWE5HMFY3YmF3SzdYM1FjYUtQOFNRbUNDNDdTVVdVT2ZtWEphMXZJTnhibFNTYkJJanFrN3RobWRIUA?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxOQWJxQmZxUHFLY2gxVFRJRi1QR3UxUUdyT3JKZzlaTFlLd1Q1cTIxaGltRTRDN3owOVZSV0pOdVF4R1F3M2QxdThibUFWaXRVcmNMWk12LVRLVDJHck9HSzdpX1dhcjlVb0tYakd5WmRfd0o4ZUdZV3JkMDhFVlVrLWQ3cUtSRmdNTEFLOUlqSzkzbDhOQjBLSlhsbFFueGlLWTJxUS0yTmVOZzRUVXhlTV9YOXFXcmo2V3N1ZURBamh1QmZIVi1n?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQR0VHWkpRZ2U1N2tiWTNjRE1ObDQwSTF2WnNKR2FsSE5XUVFTVjNkM3VZM0xncVVrZUdJRXdNdUNjazI3MWEwa1hjM1ZDVUJGSExMVGt1V2ZjMGxuQjhZRmpkN1ZiU1FtQ2FPaF9CQUN3Ml9HR0U3ZkFibnBwYUMzQm83Vi1DanFiVnhhRTRnRmxFY3EtYzc3UFBDeVJlTDdLbkRnTV9ucmtvQQ?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNTTZUR2pmT0ZjOXplR3Q5Y2dYRThfcnNQVGFoejU5b3VrVElrN0FVMDRlV0VIMTRmRkgzcmtJbG4xRGQxNFpvdlRhZmJ0NzV2SFNyT1JRenExQmR4UVU1SW1qWTRnVGNSRWJwUUkxQnJWVEdnWEpqZlJSSTI5X0VIOWJvam1tTnM2d3JmUGFSb2JEcUp1cHR3RHYtVkQwdml4SmZpRmtn?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNMGtLWGxjU0ZBWTF2RlY3bjloQXBFN3NwMDVocGtHc3N3R3VIcTlhQlJudlRnQU80MGVyYWNHeWRmRkE4TzdHalpsSmF5ME1VNWxSZ3BHWnllR0xSRnVBTFItQ2F3MU1zVHhjVG1wNnhMY1d0YWh6Um1YTVByanhoYjk3Q0o1TUs5UWJRQ3N0SkluZEdmRWZTQUZxQlFpR3lqYnZaMV82ZVBLNEpjbUFSZ1U4d0Nsek54T2ZMZXZGMA?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxQMVQ0WXI4ZHJ1b1c2NWx6eXRuY2dWODBoUzlZS0xNVFE4NnJVTnNBTU8xM0RIY080QklCZS1tLTBWY2Nvd1pLQ1lnZDU1M0pHdHNZbTVjdzhzeVdYbnAxZ3dHU3NuWU00cC1DYTRjOWQxOXhHbm8tWnBuN3BWRWV2eEhvZHQ?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQU2pCYVgtZG9udmpMbmlHdFk1ZmlqQTRqaTBEc2psSTdvbU5yUE8xMVZiU3Q4c05JT0dpVmNPeG1rVU1vYU1WQkpBdjVaTVdyTUZ5UnlvVVVhaXB2ZlY0cllvSnJsd0V0cHYxNVpwcG9OVVV5Z0hEa2lraGItamloeEhUaENaTWd4R3pNZWpnNWZvWHdVTlNVX2d6MjkwV3dKc2lQUmZIMUU?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxPZzhTWjdsU3BJMENYQmhkLU5hUFNtZ1FVS2t3TXBJckZEN1BsZWhDX1Jqb29tQzNXYmcza3hjWjhkWDBpMmEyNEkzSlh0R3RkYi03OW5neHJEOTJXNW5JcXhrMTRDNzhNdU5pZ1E1WlBEb0ZmLVI0SlhrZVFrUUhWSFBJUk1DNk5Fc2hYREFwWGZWbFdwdnpQd0dqVG5SMFpKd2pHdkNiR2k2ZVZRdGNzczVldGk?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPUXlPVEZYblgzdncwT0dvRDlya1I0cXFQN05LRWtpZ1lmdVNRblJ1b3dBS2FyaEZtaUxMX0s3ckZxVzF5Q3NNbjhJSnNlTVdIeHg3V19QaFA1LTRZZ1pWa0RLN1Z1WVVJSnN5UWx0ZDZZajVLZEZOSWlXd0ZOWklGazl2ei1hWXIxUER1RzRiNGFaSjhtMVk1UzBzOVdBd09rVXpjWG53?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQSWJRMjNwQlNLYlpGQlpZMjd6VHAtaG9JNm1RUWVPNGl2MjBHWHhFTGkwX3BCcjhUUUF0RTFSTG9VMVVTNU9BR3NVVWs3ZURLUXR6Tlc3TVpvaWp5VDV5TEhGbEc0dnRHd2VhMUNkWFJFajJxNFEwNjlaRGIybjd6OVIySS14QUU1OXJB?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxNS2NuVW5Vb0ZJRG1NRW5Fel9nWGpJX0d2T1BVQlEzNEl1NGpwc0dleHJxMjBBcVFYdzBDOTRQMUtZeDBSclJueHNmRmx4ZFJqMGZfUzRtWTJTaG80Mko3NUs2eFVYTE5veGVmZjNqS2d4enVwN0Q0VlV3QnVRYTQxWXBlSzBkdmdhbDQ4?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
