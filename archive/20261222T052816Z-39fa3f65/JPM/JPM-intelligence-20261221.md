# JPM Intelligence Report

- ticker: **JPM**
- Report as_of: **2026-12-21**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/JPM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/JPM/key-statistics/
- AI analysis snapshot as_of: **2026-12-21**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-22T05:35:32.724303+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 2, 'ai': 16, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **14** exact headline/source/date matches; prior report **20261221T035307Z-c291ab13/JPM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 1, 'positive_sentiment_in_headwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 12 named publishers; 0 exact duplicates; 24 HTTPS source links; largest publisher share 20.83%; oldest publication 2026-12-14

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
| Historical VaR 95% (1D, %) | 2.5063 |
| Historical ES 95% (1D, %) | 3.2748 |
| Correlation vs SPY | 0.5414 |
| Tracking error vs SPY (%) | 19.4731 |
| P/E (trailing) | N/A |
| P/B | N/A |
| EV/EBITDA | N/A |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | N/A |
| Operating margin (%) | N/A |
| Return on equity (%) | N/A |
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
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5063 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.2748 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5414 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 19.4731 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7781 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -20.0781 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0434 -> Negative risk-adjusted return.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.6007 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0927 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.1367 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -5.5516 -> Clearly below the moving-average trend level.

## TAILWINDS

### Jamie Dimon Reportedly Says JPMorgan Chase Is Targeting Post-Quantum Encryption By July 2027
- Summary: JPM plans post-quantum encryption rollout by July 2027, signaling future-proofing strategy.
- Date: 2026-12-18 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNcmN0Q3UxSVZ6dGREMk1jZnUyYnJWMjFkejNCUUx0VGRfbENyZGt1X2l5alhxcUtiTW5NZjdqRF9zVVlsa2luOVIwWnRBVTgycF84VGRRdFB3c2MxSHo5VWk5UjNEcE9XdjM0LTZFTlhlek5oVmR3bk9HRVlzT1Bhd25USHFoa1Z4ZFNNWEFvR2VVQ3FXR01QV2tEemgtZGlKRVE?oc=5>

### JPMorgan Launches U.S. Analyst ETF With $250 Million Seed
- Summary: JPMorgan introduced a U.S. Analyst ETF, seeded with $250M, expanding its product offerings.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPdU43QzBIMEJMNGRUY3hZdkUyVE5SSTNVLXdTbGswREtDdzl0RjI2T3dfblNfNHM1a3ZIMnpNbGN0MERKTHpjLUh5bFQyQ1dsZk11NWhSOWNmWHF1eXdFdGlKc18tZlY5bFRkRHRHQnJScld2RnlDa3Rjb0pva01WN29HUDZPV1JIVVRBOTB1VDNMbTlqeDVDaEtzanlqZU9CaFpNLXVaRVJxRGhYX21vRDJzU2hmc0JoZ203b0J3?oc=5>

### JPMorgan Chase’s $32 Billion Cushion Against Bad Loans
- Summary: JPMorgan’s sizable loan cushion strengthens its balance sheet, reducing default risk.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQT1BiWFNnZ09SWHNIYUFXTlFBdkliWF9iLTBMR3Axb3Z3eWVZZFBKd2JWUTNMRW1ibE1LdVA0YlFJZGZSQUV1YXhDS0FFdjBZQTBjdlpaSXRzR0d4Z2ZUMjBldENucG5NWU1UN2J3SnVwUTBEVzRxYjhDU25hNW5fRVNzbW9XaDgxaWVWM08wendOT00zOXA2c1h0TEduZlpo?oc=5>

## HEADWINDS

### JPMorgan Chase (JPM) Up 3.0% and Still Undervalued
- Summary: Stock rose 3%, yet analysts view it as undervalued, indicating potential upside.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxPVUdFcU5NYkNNWGJNSWJydVlZRWtXd3lSZ19KODd0TmtvdFpYdlIxQTB0S2NyZ25nM3FsRFpsejVpcnQyejJEVDhIdEhTcGt5OGs3RmFjZDNkU1JsRDBST2drYjEyUkRDRXdXbW91dGhZeDdSd3pyQ2pLczlKLVIyMXJVZnJ0WVprNnk4SVJn?oc=5>

### JPMorgan Stock Loses Over 100% of Its Post-Election Rally. But Why?
- Summary: Stock decline reflects market uncertainty post-election, weighing on investor sentiment.
- Date: 2026-12-19 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMic0FVX3lxTFA2VUVBYW54dVVraFBES0VLMXk3VHV6WUZBZDJJbDRiandUZUxRLU1WaGh6dEQ1ZGxqbmY1UEMxd2NOeHJxU1J6bUtscnhJNTJVZ09Pbm93VUNaTlhSbkw3RGc5dy1CQU5LTFBINFJJWFg1Ulk?oc=5>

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

### JPMorgan Forecasts $140 Billion Of Stock Buying Into Year’s End
- Summary: JPMorgan projects $140B in stock purchases by year-end, signaling confidence in its valuation and a bullish stance on future earnings.
- Date: 2026-12-17 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNMGtLWGxjU0ZBWTF2RlY3bjloQXBFN3NwMDVocGtHc3N3R3VIcTlhQlJudlRnQU80MGVyYWNHeWRmRkE4TzdHalpsSmF5ME1VNWxSZ3BHWnllR0xSRnVBTFItQ2F3MU1zVHhjVG1wNnhMY1d0YWh6Um1YTVByanhoYjk3Q0o1TUs5UWJRQ3N0SkluZEdmRWZTQUZxQlFpR3lqYnZaMV82ZVBLNEpjbUFSZ1U4d0Nsek54T2ZMZXZGMA?oc=5>

### JPMorganChase Declares Preferred Stock Dividends
- Summary: JPM declares preferred stock dividends, providing income to shareholders.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQU2pCYVgtZG9udmpMbmlHdFk1ZmlqQTRqaTBEc2psSTdvbU5yUE8xMVZiU3Q4c05JT0dpVmNPeG1rVU1vYU1WQkpBdjVaTVdyTUZ5UnlvVVVhaXB2ZlY0cllvSnJsd0V0cHYxNVpwcG9OVVV5Z0hEa2lraGItamloeEhUaENaTWd4R3pNZWpnNWZvWHdVTlNVX2d6MjkwV3dKc2lQUmZIMUU?oc=5>

### JP Morgan Chase & (JPM): Trigger PLUS notes tied to Broadcom stock, 2-year term
- Summary: JPM issues Trigger PLUS notes linked to Broadcom stock for a two‑year term.
- Date: 2026-12-16 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQNjUwX0lQTmpYdGI2RGRWMHZZQ1NkeDBlTVVvWGFlUHpFWmhTNV95OTd1OW9PMWt6MnI3bEM3TllwU1MteEtGcVRLcWlJQWpUQ0VJOGFELUlNTnd3OGlBU3RHbDlCRlB1NVVhbHlaVVR1T1M1Y0F0eExiMktSTWQ1Umx6bzFLY0QzUTBN?oc=5>

### JPMorgan Chase (JPM) Could Be 21% Undervalued Following Recent Debt Issuance
- Summary: JPM may be undervalued after recent debt issuance, suggesting potential upside for investors.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxPV0laSmJOa2NTVnlpY0RKWDVaWmx4bTB1U3FyUnF5dk1SU05LS0JxTjNucm1CRGlPaE03dC1sRF80dVRiMXhncUtLRzFsQVIwLUdoY3Q4UmRFSnROdGRUOHVpaG11ekszdGpIVFRZS1RQcWlMN1BWV0RiWjhtMldsMGtjUWhLSDlhRXhSQmxRQU5adGhlYncyWXVQTkp4eXNpOHhTYmdCaDRjb1Z4VXE2SHVfTTlOdXU5MndQS1BVY2ZKQUVY?oc=5>

### JPMorgan Stock Forecast 2027: Could AI Agents Drive the Bank's Next Wave of Growth?
- Summary: Analysts forecast AI agents could boost JPM's growth by 2027, indicating future earnings potential.
- Date: 2026-12-17 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxPNTRKY1pNTFAwSTRQWVJ3aGdWTUMxYzgzcHc0dkJiQmtpTUswTEV1UHFPZkQ5QTdzRnNvNlZvS3dhb3pHbmpyS2FLMzl3NVV5b1Q3SFk3MG5kUmMwQzJxZkd1cWw1Nk5iN0hKUHBBZFVIcGFYU2p4Q3Rtb05GaFVnc1pkY0tqSWs1b2RoRXZYazcwSTZuTVZIdjF4RVZIcHVDekhrTjJFSEpISzFreW1z?oc=5>

### JPMorgan Chase Tokenized Stock (Backpack Securities): Funding, Investors, Team and Key Events
- Summary: Launch of tokenized stock introduces new investment avenue and potential liquidity.
- Date: 2026-12-21 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxQMVQ0WXI4ZHJ1b1c2NWx6eXRuY2dWODBoUzlZS0xNVFE4NnJVTnNBTU8xM0RIY080QklCZS1tLTBWY2Nvd1pLQ1lnZDU1M0pHdHNZbTVjdzhzeVdYbnAxZ3dHU3NuWU00cC1DYTRjOWQxOXhHbm8tWnBuN3BWRWV2eEhvZHQ?oc=5>

### Large banks defy Iran war concerns with expansion in UAE - report (JPM)
- Summary: JPM expands operations in UAE amid Iran war concerns, signaling growth potential.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNTTZUR2pmT0ZjOXplR3Q5Y2dYRThfcnNQVGFoejU5b3VrVElrN0FVMDRlV0VIMTRmRkgzcmtJbG4xRGQxNFpvdlRhZmJ0NzV2SFNyT1JRenExQmR4UVU1SW1qWTRnVGNSRWJwUUkxQnJWVEdnWEpqZlJSSTI5X0VIOWJvam1tTnM2d3JmUGFSb2JEcUp1cHR3RHYtVkQwdml4SmZpRmtn?oc=5>

### JP Morgan Chase & (JPM): Disney-linked notes pay quarterly coupons, can auto-call early
- Summary: JPM issues Disney-linked notes offering quarterly coupons with early auto-call feature.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxNYWxUWTNsM1VrZWMyaDZTRFJxOEpmRmZWWFZ0S240X1NVVVlFelhfVzF5bkVLeTBQWVZ5NHExNU5TRTFORkRTblA0XzFQMWVYNTdIUkFnZWZrbWVLRXRpc3pZZVR6VXdLS1FZOHFDV3dYWTU4LU5zSmFoX2hCVWFPRnB4c210Rjhia0E4?oc=5>

## RISKS

### JPM: SEC Form FWP filed by JP Morgan Chase & Co.
- Summary: Form FWP filing signals potential regulatory scrutiny and compliance concerns.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxNS2NuVW5Vb0ZJRG1NRW5Fel9nWGpJX0d2T1BVQlEzNEl1NGpwc0dleHJxMjBBcVFYdzBDOTRQMUtZeDBSclJueHNmRmx4ZFJqMGZfUzRtWTJTaG80Mko3NUs2eFVYTE5veGVmZjNqS2d4enVwN0Q0VlV3QnVRYTQxWXBlSzBkdmdhbDQ4?oc=5>

### How Cybersecurity Risks At JPMorgan Chase (JPM) Have Changed Its Investment Story
- Summary: Elevated cyber risks may increase operational costs and affect investment strategy.
- Date: 2026-12-16 | Impact: high | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPUXlPVEZYblgzdncwT0dvRDlya1I0cXFQN05LRWtpZ1lmdVNRblJ1b3dBS2FyaEZtaUxMX0s3ckZxVzF5Q3NNbjhJSnNlTVdIeHg3V19QaFA1LTRZZ1pWa0RLN1Z1WVVJSnN5UWx0ZDZZajVLZEZOSWlXd0ZOWklGazl2ei1hWXIxUER1RzRiNGFaSjhtMVk1UzBzOVdBd09rVXpjWG53?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **JPM** | **N/A** | **N/A** | **N/A** | **N/A** | **N/A unknown currency** | **-1.70** |
| BAC | N/A | N/A | N/A | N/A | N/A unknown currency | -13.20 |
| C | N/A | N/A | N/A | N/A | N/A unknown currency | -1.67 |
| WFC | N/A | N/A | N/A | N/A | N/A unknown currency | -13.98 |

Peers fetched as_of: 2026-12-21; JPM reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-13
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-21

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
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPdU43QzBIMEJMNGRUY3hZdkUyVE5SSTNVLXdTbGswREtDdzl0RjI2T3dfblNfNHM1a3ZIMnpNbGN0MERKTHpjLUh5bFQyQ1dsZk11NWhSOWNmWHF1eXdFdGlKc18tZlY5bFRkRHRHQnJScld2RnlDa3Rjb0pva01WN29HUDZPV1JIVVRBOTB1VDNMbTlqeDVDaEtzanlqZU9CaFpNLXVaRVJxRGhYX21vRDJzU2hmc0JoZ203b0J3?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQT1BiWFNnZ09SWHNIYUFXTlFBdkliWF9iLTBMR3Axb3Z3eWVZZFBKd2JWUTNMRW1ibE1LdVA0YlFJZGZSQUV1YXhDS0FFdjBZQTBjdlpaSXRzR0d4Z2ZUMjBldENucG5NWU1UN2J3SnVwUTBEVzRxYjhDU25hNW5fRVNzbW9XaDgxaWVWM08wendOT00zOXA2c1h0TEduZlpo?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPVUdFcU5NYkNNWGJNSWJydVlZRWtXd3lSZ19KODd0TmtvdFpYdlIxQTB0S2NyZ25nM3FsRFpsejVpcnQyejJEVDhIdEhTcGt5OGs3RmFjZDNkU1JsRDBST2drYjEyUkRDRXdXbW91dGhZeDdSd3pyQ2pLczlKLVIyMXJVZnJ0WVprNnk4SVJn?oc=5
- https://news.google.com/rss/articles/CBMic0FVX3lxTFA2VUVBYW54dVVraFBES0VLMXk3VHV6WUZBZDJJbDRiandUZUxRLU1WaGh6dEQ1ZGxqbmY1UEMxd2NOeHJxU1J6bUtscnhJNTJVZ09Pbm93VUNaTlhSbkw3RGc5dy1CQU5LTFBINFJJWFg1Ulk?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxPSzhFdkdDVm1VQksySTRHTGVhYU81bmNQM0UyMDdfX2MtQ05IS2hQMjVJNlJ0SlgxRHVvTHlwejhPNmpuVGo0OE9tMmI5eEtINjJ5YWZ5dUJLb09HUENidEFxZ2VrMkE2NWl1cnZwcTZNaXAzdXMzSWxrMDFrVS1RWldCWE5HMFY3YmF3SzdYM1FjYUtQOFNRbUNDNDdTVVdVT2ZtWEphMXZJTnhibFNTYkJJanFrN3RobWRIUA?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxOQWJxQmZxUHFLY2gxVFRJRi1QR3UxUUdyT3JKZzlaTFlLd1Q1cTIxaGltRTRDN3owOVZSV0pOdVF4R1F3M2QxdThibUFWaXRVcmNMWk12LVRLVDJHck9HSzdpX1dhcjlVb0tYakd5WmRfd0o4ZUdZV3JkMDhFVlVrLWQ3cUtSRmdNTEFLOUlqSzkzbDhOQjBLSlhsbFFueGlLWTJxUS0yTmVOZzRUVXhlTV9YOXFXcmo2V3N1ZURBamh1QmZIVi1n?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQR0VHWkpRZ2U1N2tiWTNjRE1ObDQwSTF2WnNKR2FsSE5XUVFTVjNkM3VZM0xncVVrZUdJRXdNdUNjazI3MWEwa1hjM1ZDVUJGSExMVGt1V2ZjMGxuQjhZRmpkN1ZiU1FtQ2FPaF9CQUN3Ml9HR0U3ZkFibnBwYUMzQm83Vi1DanFiVnhhRTRnRmxFY3EtYzc3UFBDeVJlTDdLbkRnTV9ucmtvQQ?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNMGtLWGxjU0ZBWTF2RlY3bjloQXBFN3NwMDVocGtHc3N3R3VIcTlhQlJudlRnQU80MGVyYWNHeWRmRkE4TzdHalpsSmF5ME1VNWxSZ3BHWnllR0xSRnVBTFItQ2F3MU1zVHhjVG1wNnhMY1d0YWh6Um1YTVByanhoYjk3Q0o1TUs5UWJRQ3N0SkluZEdmRWZTQUZxQlFpR3lqYnZaMV82ZVBLNEpjbUFSZ1U4d0Nsek54T2ZMZXZGMA?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQU2pCYVgtZG9udmpMbmlHdFk1ZmlqQTRqaTBEc2psSTdvbU5yUE8xMVZiU3Q4c05JT0dpVmNPeG1rVU1vYU1WQkpBdjVaTVdyTUZ5UnlvVVVhaXB2ZlY0cllvSnJsd0V0cHYxNVpwcG9OVVV5Z0hEa2lraGItamloeEhUaENaTWd4R3pNZWpnNWZvWHdVTlNVX2d6MjkwV3dKc2lQUmZIMUU?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQNjUwX0lQTmpYdGI2RGRWMHZZQ1NkeDBlTVVvWGFlUHpFWmhTNV95OTd1OW9PMWt6MnI3bEM3TllwU1MteEtGcVRLcWlJQWpUQ0VJOGFELUlNTnd3OGlBU3RHbDlCRlB1NVVhbHlaVVR1T1M1Y0F0eExiMktSTWQ1Umx6bzFLY0QzUTBN?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxPV0laSmJOa2NTVnlpY0RKWDVaWmx4bTB1U3FyUnF5dk1SU05LS0JxTjNucm1CRGlPaE03dC1sRF80dVRiMXhncUtLRzFsQVIwLUdoY3Q4UmRFSnROdGRUOHVpaG11ekszdGpIVFRZS1RQcWlMN1BWV0RiWjhtMldsMGtjUWhLSDlhRXhSQmxRQU5adGhlYncyWXVQTkp4eXNpOHhTYmdCaDRjb1Z4VXE2SHVfTTlOdXU5MndQS1BVY2ZKQUVY?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxPNTRKY1pNTFAwSTRQWVJ3aGdWTUMxYzgzcHc0dkJiQmtpTUswTEV1UHFPZkQ5QTdzRnNvNlZvS3dhb3pHbmpyS2FLMzl3NVV5b1Q3SFk3MG5kUmMwQzJxZkd1cWw1Nk5iN0hKUHBBZFVIcGFYU2p4Q3Rtb05GaFVnc1pkY0tqSWs1b2RoRXZYazcwSTZuTVZIdjF4RVZIcHVDekhrTjJFSEpISzFreW1z?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxQMVQ0WXI4ZHJ1b1c2NWx6eXRuY2dWODBoUzlZS0xNVFE4NnJVTnNBTU8xM0RIY080QklCZS1tLTBWY2Nvd1pLQ1lnZDU1M0pHdHNZbTVjdzhzeVdYbnAxZ3dHU3NuWU00cC1DYTRjOWQxOXhHbm8tWnBuN3BWRWV2eEhvZHQ?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNTTZUR2pmT0ZjOXplR3Q5Y2dYRThfcnNQVGFoejU5b3VrVElrN0FVMDRlV0VIMTRmRkgzcmtJbG4xRGQxNFpvdlRhZmJ0NzV2SFNyT1JRenExQmR4UVU1SW1qWTRnVGNSRWJwUUkxQnJWVEdnWEpqZlJSSTI5X0VIOWJvam1tTnM2d3JmUGFSb2JEcUp1cHR3RHYtVkQwdml4SmZpRmtn?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxNYWxUWTNsM1VrZWMyaDZTRFJxOEpmRmZWWFZ0S240X1NVVVlFelhfVzF5bkVLeTBQWVZ5NHExNU5TRTFORkRTblA0XzFQMWVYNTdIUkFnZWZrbWVLRXRpc3pZZVR6VXdLS1FZOHFDV3dYWTU4LU5zSmFoX2hCVWFPRnB4c210Rjhia0E4?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxNS2NuVW5Vb0ZJRG1NRW5Fel9nWGpJX0d2T1BVQlEzNEl1NGpwc0dleHJxMjBBcVFYdzBDOTRQMUtZeDBSclJueHNmRmx4ZFJqMGZfUzRtWTJTaG80Mko3NUs2eFVYTE5veGVmZjNqS2d4enVwN0Q0VlV3QnVRYTQxWXBlSzBkdmdhbDQ4?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPUXlPVEZYblgzdncwT0dvRDlya1I0cXFQN05LRWtpZ1lmdVNRblJ1b3dBS2FyaEZtaUxMX0s3ckZxVzF5Q3NNbjhJSnNlTVdIeHg3V19QaFA1LTRZZ1pWa0RLN1Z1WVVJSnN5UWx0ZDZZajVLZEZOSWlXd0ZOWklGazl2ei1hWXIxUER1RzRiNGFaSjhtMVk1UzBzOVdBd09rVXpjWG53?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
