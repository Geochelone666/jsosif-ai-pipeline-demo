# JPM Intelligence Report

- ticker: **JPM**
- Report as_of: **2026-12-18**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/JPM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/JPM/key-statistics/
- AI analysis snapshot as_of: **2026-12-18**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-19T04:01:31.540766+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 2, 'ai': 18, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261218T035148Z-37b580cf/JPM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 1, 'positive_sentiment_in_headwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 14 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 12.5%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 304.2300 |
| Return 1D (%) | 1.1067 |
| Return 1W (%) | 0.4391 |
| Return 1M (%) | -6.1337 |
| Return YTD (%) | -3.7647 |
| Return 1Y (%) | -0.9299 |
| Annualized volatility (%) | 22.8440 |
| Beta vs SPY | 0.7834 |
| Max drawdown (%) | -20.0781 |
| Sharpe (rf=0) | 0.0730 |
| Downside deviation (rf=0, %) | 16.6767 |
| Sortino (rf=0) | 0.0999 |
| Historical VaR 95% (1D, %) | 2.5031 |
| Historical ES 95% (1D, %) | 3.2748 |
| Correlation vs SPY | 0.5434 |
| Tracking error vs SPY (%) | 19.4816 |
| P/E (trailing) | 12.62 |
| P/B | 2.30 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 10.20 |
| Forward P/E (estimate) | 11.87 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 44.79 |
| Return on equity (%) | 18.01 |
| Free cash flow yield (%) | N/A |
| MA50 | 326.4728 |
| Close vs MA50 (%) | -6.8131 |
| MA200 | 323.8091 |
| Close vs MA200 (%) | -6.0465 |
| RSI (14, Wilder) | 40.7883 |
| MACD (12,26) | -8.8438 |
| MACD signal (9) | -7.9836 |
| MACD histogram | -0.8602 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'JPM': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 304.2300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.1067 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.4391 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.1337 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -3.7647 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -0.9299 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.8440 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.6767 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0999 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5031 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.2748 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5434 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 19.4816 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7834 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -20.0781 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0730 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.8725 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 44.7880 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 18.0130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 12.6237 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 40.7883 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.8602 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.8131 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -6.0465 -> Clearly below the moving-average trend level.

## TAILWINDS

### JPMorgan Launches U.S. Analyst ETF With $250 Million Seed
- Summary: JPMorgan introduced a U.S. Analyst ETF, seeded with $250M, expanding its product offerings.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPdU43QzBIMEJMNGRUY3hZdkUyVE5SSTNVLXdTbGswREtDdzl0RjI2T3dfblNfNHM1a3ZIMnpNbGN0MERKTHpjLUh5bFQyQ1dsZk11NWhSOWNmWHF1eXdFdGlKc18tZlY5bFRkRHRHQnJScld2RnlDa3Rjb0pva01WN29HUDZPV1JIVVRBOTB1VDNMbTlqeDVDaEtzanlqZU9CaFpNLXVaRVJxRGhYX21vRDJzU2hmc0JoZ203b0J3?oc=5>

### Jamie Dimon Reportedly Says JPMorgan Chase Is Targeting Post-Quantum Encryption By July 2027
- Summary: JPM plans post-quantum encryption rollout by July 2027, signaling future-proofing strategy.
- Date: 2026-12-18 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNcmN0Q3UxSVZ6dGREMk1jZnUyYnJWMjFkejNCUUx0VGRfbENyZGt1X2l5alhxcUtiTW5NZjdqRF9zVVlsa2luOVIwWnRBVTgycF84VGRRdFB3c2MxSHo5VWk5UjNEcE9XdjM0LTZFTlhlek5oVmR3bk9HRVlzT1Bhd25USHFoa1Z4ZFNNWEFvR2VVQ3FXR01QV2tEemgtZGlKRVE?oc=5>

## HEADWINDS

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

### JPMorganChase Declares Preferred Stock Dividends
- Summary: JPM declares preferred stock dividends, providing income to shareholders.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQU2pCYVgtZG9udmpMbmlHdFk1ZmlqQTRqaTBEc2psSTdvbU5yUE8xMVZiU3Q4c05JT0dpVmNPeG1rVU1vYU1WQkpBdjVaTVdyTUZ5UnlvVVVhaXB2ZlY0cllvSnJsd0V0cHYxNVpwcG9OVVV5Z0hEa2lraGItamloeEhUaENaTWd4R3pNZWpnNWZvWHdVTlNVX2d6MjkwV3dKc2lQUmZIMUU?oc=5>

### JPMorgan Forecasts $140 Billion Of Stock Buying Into Year’s End
- Summary: JPMorgan projects $140B in stock purchases by year-end, signaling confidence in its valuation and a bullish stance on future earnings.
- Date: 2026-12-17 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNMGtLWGxjU0ZBWTF2RlY3bjloQXBFN3NwMDVocGtHc3N3R3VIcTlhQlJudlRnQU80MGVyYWNHeWRmRkE4TzdHalpsSmF5ME1VNWxSZ3BHWnllR0xSRnVBTFItQ2F3MU1zVHhjVG1wNnhMY1d0YWh6Um1YTVByanhoYjk3Q0o1TUs5UWJRQ3N0SkluZEdmRWZTQUZxQlFpR3lqYnZaMV82ZVBLNEpjbUFSZ1U4d0Nsek54T2ZMZXZGMA?oc=5>

### JPMorgan Chase (JPM) Says There’s Still Time for a Santa Claus Rally
- Summary: Management believes a Santa Claus rally remains possible, suggesting bullish outlook.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOMGZ2eWhheVA1UzBMZ2pKcVJhcVRrZFRNOUhmcUgwUWc1NDZNa3ZaZ1lsMi1VZWJUU3NMMDROT1F1ZmNnREhObDZicy00eTVRVzlhT0ExQnZOLUhtT0cyWkkwTUo1cEZBYkxjUHZWSjA4cnVTMTNYY3BMZExzVzhJR2U4VDBUdEtPS241bWVLaWFTRVN2V1BFZHFCZw?oc=5>

### JPMorgan, BofA to lend to NY semiconductor plants covered under US-Japan deal - Nikkei (JPM)
- Summary: JPM and BofA will provide loans to semiconductor plants under a US-Japan agreement.
- Date: 2026-12-16 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPd3VfTDFtOGRmb1VkQUlvZm9CZ0k0Nl9MUExVM1F0UFowWUdpMV9TSlgxNmgyOU5wY3VYVnZGMmppOWhtNVVDMUlXeDRRVGNYX2ZVRnRwMUxFN0tDLWRVdG9UMDBsWWJaSS01NndzQnp3RjJSR2NESlVGcjRpSHBCUDFDSU1KeUJSRTIxT1prV1BaUHpaU3FJX2pOY2NSLVJtV3VBMGJKY0JyZEJEdm1YTko3YjNrYURRWlV6SWhEVzg?oc=5>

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

### Dimon pushes JPMorgan toward post-quantum encryption by July: Reuters (JPM)
- Summary: JPM's CEO signals move to post-quantum encryption by July.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxQR0VHWkpRZ2U1N2tiWTNjRE1ObDQwSTF2WnNKR2FsSE5XUVFTVjNkM3VZM0xncVVrZUdJRXdNdUNjazI3MWEwa1hjM1ZDVUJGSExMVGt1V2ZjMGxuQjhZRmpkN1ZiU1FtQ2FPaF9CQUN3Ml9HR0U3ZkFibnBwYUMzQm83Vi1DanFiVnhhRTRnRmxFY3EtYzc3UFBDeVJlTDdLbkRnTV9ucmtvQQ?oc=5>

### JPMorgan Stock Nears a Bear Market After Plunging 19% From Its August High
- Summary: Stock fell 19%, approaching bear market territory.
- Date: 2026-12-18 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiZ0FVX3lxTFBSUVl2Yi04RzNuZ0FBZXE4eF9IdFBhSDcyUzlnQmpGbFl5aTRTaVpLRkxkeDN4ZlZEenJBVGNQRnhwOEZuSXkzLXNGVnMtckxyX1ZGNEJEbEVjZjk1MzV4VnIweU9sVWs?oc=5>

### RBC Capital Sticks to Their Buy Rating for JPMorgan Chase (JPM)
- Summary: RBC maintains buy rating on JPM.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxNVnZzQnlxNElqVEh2ZFpwZEVTanl6anhYTHNqa214VlpuaVZqTHhtVDZuc21jN3hZWGhFd0pJaXVXcHVBVUxnbkNKdkFsNFpTbVpYdG5MNXBlbVNvcnIwZkFqdDRjQWJJV0oxY2ZXd0hOc3BrVkdqNTllUUVwTnJnRkJVX3BQZkt6a210bnBZQnYxT01xNE8xTjBkN3l0RDZRV2tvMWlQTjg0V280UnZtNWRqNzJxVmdXbWt1aWtHSnVGYWFGWHp2OHgxTExzN1hndmdIYXRONFNRS1NCdHc?oc=5>

### ETFs Are Buying JPMorgan Chase (JPM) on Wednesday
- Summary: ETFs increased purchases of JPM shares.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxPUzNRSDJwc0ZjS1RWQ0EySkpQMlNuOGx3bXN4S2k3NHByZU5QVHBHaEVJdkpPakNQc21lVkFrYjdIcUUyMkpicl83UllwWnY5SEEzaTJjMjBtT002aExCVTBmNUJfZmh1QzdfVkppTlFfbmJ5d0Q5SklyMFR2QkVOSnJoV1NnOF9ZSl83eEUzYw?oc=5>

### JPMorgan, Bank of America help finance $21B Japan-backed U.S. chip project
- Summary: JPM and BofA finance $21B U.S. chip project, supporting semiconductor growth.
- Date: 2026-12-18 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxQNXY0aTcxU0t0bGVxT2NWcGFlc3JWU1lTUnZ2eFVWUTU2dFRYR0h1d1FnQkRYRDdnNS1mUlYwd29wSC05RFRJV3dEZjduSVd5bXZYUnVNaG40b0lDUFpqcDN1aVZSYnF3REtFdE5CQTJObDh0NW5UeXh4ODFaV1pOcVpwY2tKczgwQXVEYlVhY0llTURrNXN4ZFZWZkl0RGwzRW9iUDBiNDZKaHhHWXZMODhCZDZaZnlOU0d3cy1hT25Da0VWRXZMeEY0OGswOWc?oc=5>

### JPMorgan Chase & Co. Tokenized Stock (Robinhood): Funding, Investors, Team and Key Events
- Summary: JPM tokenized stock initiative on Robinhood, expanding digital asset offerings.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMie0FVX3lxTE5TU0hrMmZQbHhSU3c1bWZRQklQOWFuV3p5czA1Vms5V05Td0pZT3FDN1NjOXduZ3QxYmNqdUJ0YWVUNWVRbHNtZVdoU1hHaTJoYjBpRnd0Y1B3RnBUck9CNl9YbjhHMk43MnhESEp4dXVQcnZQYXp0N0tzUQ?oc=5>

### J.P. Morgan Asset Management Launches JPMorgan U.S. Analyst ETF (JUSE) on Nasdaq
- Summary: JPM launches JUSE ETF, adding new investment product to lineup.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxOb3RPbG9mYnAtQW5tNEhpdE9vTTJGaXdXYjRUWVA0U0xEeElWc2YwT0pKdFpGWWVtREpSRUFPTGh4dXV4ZGI1ejBpYTMydDhmbnlONDd6Q0hsWnp0WGszazE4dHE4al9mbFdwY0xRU1Bhd3ZvaE5uR1B3SlU4N29yaU1xVmt0Y1RFUTFndkNzSU14cGpPaXpGTUJRaGhKWW5YS09oUWNqcDNfbU0?oc=5>

## RISKS

### JPM: SEC Form FWP filed by JP Morgan Chase & Co.
- Summary: SEC filing may indicate regulatory scrutiny or compliance issues.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxNSUtKbTkwSXVhRUQ4NmUwaXJCSDhKaC1RRk9KWmlRTXZ2alR6WDMtMjFtbE9tcmhMQ0x2b2szdTJRU0p4bWhCaHRJTk5VZkFhd2pCX2ZkU1NlM2NmTTdDVy1wbGJOSVpQdmNQZy1PZm9iVEZ4OXIzanFWUFBINUtEV2VFY3hIMHE0Tlgw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **JPM** | **12.62** | **2.30** | **N/A** | **10.20** | **807,916,142,592.00 USD** | **-0.93** |
| BAC | 11.11 | 1.19 | N/A | 3.40 | 321,273,757,696.00 USD | -12.22 |
| C | 10.76 | 0.96 | N/A | 8.00 | 182,800,793,600.00 USD | -0.09 |
| WFC | 11.00 | 1.48 | N/A | 0.40 | 235,345,068,032.00 USD | -12.37 |

Peers fetched as_of: 2026-12-18; JPM reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-13
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-18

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

- https://news.google.com/rss/articles/CBMivgFBVV95cUxPdU43QzBIMEJMNGRUY3hZdkUyVE5SSTNVLXdTbGswREtDdzl0RjI2T3dfblNfNHM1a3ZIMnpNbGN0MERKTHpjLUh5bFQyQ1dsZk11NWhSOWNmWHF1eXdFdGlKc18tZlY5bFRkRHRHQnJScld2RnlDa3Rjb0pva01WN29HUDZPV1JIVVRBOTB1VDNMbTlqeDVDaEtzanlqZU9CaFpNLXVaRVJxRGhYX21vRDJzU2hmc0JoZ203b0J3?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNcmN0Q3UxSVZ6dGREMk1jZnUyYnJWMjFkejNCUUx0VGRfbENyZGt1X2l5alhxcUtiTW5NZjdqRF9zVVlsa2luOVIwWnRBVTgycF84VGRRdFB3c2MxSHo5VWk5UjNEcE9XdjM0LTZFTlhlek5oVmR3bk9HRVlzT1Bhd25USHFoa1Z4ZFNNWEFvR2VVQ3FXR01QV2tEemgtZGlKRVE?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPVUdFcU5NYkNNWGJNSWJydVlZRWtXd3lSZ19KODd0TmtvdFpYdlIxQTB0S2NyZ25nM3FsRFpsejVpcnQyejJEVDhIdEhTcGt5OGs3RmFjZDNkU1JsRDBST2drYjEyUkRDRXdXbW91dGhZeDdSd3pyQ2pLczlKLVIyMXJVZnJ0WVprNnk4SVJn?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxPSzhFdkdDVm1VQksySTRHTGVhYU81bmNQM0UyMDdfX2MtQ05IS2hQMjVJNlJ0SlgxRHVvTHlwejhPNmpuVGo0OE9tMmI5eEtINjJ5YWZ5dUJLb09HUENidEFxZ2VrMkE2NWl1cnZwcTZNaXAzdXMzSWxrMDFrVS1RWldCWE5HMFY3YmF3SzdYM1FjYUtQOFNRbUNDNDdTVVdVT2ZtWEphMXZJTnhibFNTYkJJanFrN3RobWRIUA?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxOQWJxQmZxUHFLY2gxVFRJRi1QR3UxUUdyT3JKZzlaTFlLd1Q1cTIxaGltRTRDN3owOVZSV0pOdVF4R1F3M2QxdThibUFWaXRVcmNMWk12LVRLVDJHck9HSzdpX1dhcjlVb0tYakd5WmRfd0o4ZUdZV3JkMDhFVlVrLWQ3cUtSRmdNTEFLOUlqSzkzbDhOQjBLSlhsbFFueGlLWTJxUS0yTmVOZzRUVXhlTV9YOXFXcmo2V3N1ZURBamh1QmZIVi1n?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQU2pCYVgtZG9udmpMbmlHdFk1ZmlqQTRqaTBEc2psSTdvbU5yUE8xMVZiU3Q4c05JT0dpVmNPeG1rVU1vYU1WQkpBdjVaTVdyTUZ5UnlvVVVhaXB2ZlY0cllvSnJsd0V0cHYxNVpwcG9OVVV5Z0hEa2lraGItamloeEhUaENaTWd4R3pNZWpnNWZvWHdVTlNVX2d6MjkwV3dKc2lQUmZIMUU?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNMGtLWGxjU0ZBWTF2RlY3bjloQXBFN3NwMDVocGtHc3N3R3VIcTlhQlJudlRnQU80MGVyYWNHeWRmRkE4TzdHalpsSmF5ME1VNWxSZ3BHWnllR0xSRnVBTFItQ2F3MU1zVHhjVG1wNnhMY1d0YWh6Um1YTVByanhoYjk3Q0o1TUs5UWJRQ3N0SkluZEdmRWZTQUZxQlFpR3lqYnZaMV82ZVBLNEpjbUFSZ1U4d0Nsek54T2ZMZXZGMA?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOMGZ2eWhheVA1UzBMZ2pKcVJhcVRrZFRNOUhmcUgwUWc1NDZNa3ZaZ1lsMi1VZWJUU3NMMDROT1F1ZmNnREhObDZicy00eTVRVzlhT0ExQnZOLUhtT0cyWkkwTUo1cEZBYkxjUHZWSjA4cnVTMTNYY3BMZExzVzhJR2U4VDBUdEtPS241bWVLaWFTRVN2V1BFZHFCZw?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPd3VfTDFtOGRmb1VkQUlvZm9CZ0k0Nl9MUExVM1F0UFowWUdpMV9TSlgxNmgyOU5wY3VYVnZGMmppOWhtNVVDMUlXeDRRVGNYX2ZVRnRwMUxFN0tDLWRVdG9UMDBsWWJaSS01NndzQnp3RjJSR2NESlVGcjRpSHBCUDFDSU1KeUJSRTIxT1prV1BaUHpaU3FJX2pOY2NSLVJtV3VBMGJKY0JyZEJEdm1YTko3YjNrYURRWlV6SWhEVzg?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQNjUwX0lQTmpYdGI2RGRWMHZZQ1NkeDBlTVVvWGFlUHpFWmhTNV95OTd1OW9PMWt6MnI3bEM3TllwU1MteEtGcVRLcWlJQWpUQ0VJOGFELUlNTnd3OGlBU3RHbDlCRlB1NVVhbHlaVVR1T1M1Y0F0eExiMktSTWQ1Umx6bzFLY0QzUTBN?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxPV0laSmJOa2NTVnlpY0RKWDVaWmx4bTB1U3FyUnF5dk1SU05LS0JxTjNucm1CRGlPaE03dC1sRF80dVRiMXhncUtLRzFsQVIwLUdoY3Q4UmRFSnROdGRUOHVpaG11ekszdGpIVFRZS1RQcWlMN1BWV0RiWjhtMldsMGtjUWhLSDlhRXhSQmxRQU5adGhlYncyWXVQTkp4eXNpOHhTYmdCaDRjb1Z4VXE2SHVfTTlOdXU5MndQS1BVY2ZKQUVY?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxPNTRKY1pNTFAwSTRQWVJ3aGdWTUMxYzgzcHc0dkJiQmtpTUswTEV1UHFPZkQ5QTdzRnNvNlZvS3dhb3pHbmpyS2FLMzl3NVV5b1Q3SFk3MG5kUmMwQzJxZkd1cWw1Nk5iN0hKUHBBZFVIcGFYU2p4Q3Rtb05GaFVnc1pkY0tqSWs1b2RoRXZYazcwSTZuTVZIdjF4RVZIcHVDekhrTjJFSEpISzFreW1z?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQR0VHWkpRZ2U1N2tiWTNjRE1ObDQwSTF2WnNKR2FsSE5XUVFTVjNkM3VZM0xncVVrZUdJRXdNdUNjazI3MWEwa1hjM1ZDVUJGSExMVGt1V2ZjMGxuQjhZRmpkN1ZiU1FtQ2FPaF9CQUN3Ml9HR0U3ZkFibnBwYUMzQm83Vi1DanFiVnhhRTRnRmxFY3EtYzc3UFBDeVJlTDdLbkRnTV9ucmtvQQ?oc=5
- https://news.google.com/rss/articles/CBMiZ0FVX3lxTFBSUVl2Yi04RzNuZ0FBZXE4eF9IdFBhSDcyUzlnQmpGbFl5aTRTaVpLRkxkeDN4ZlZEenJBVGNQRnhwOEZuSXkzLXNGVnMtckxyX1ZGNEJEbEVjZjk1MzV4VnIweU9sVWs?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxORHVyNXozczZic2dvVi1ISEdId1ZUbDBxUG1sV2F3cnUzSWstMXJmRVlyQUFPWnFOYzZWWmdrR1FjYVp4VWIta3dWRi0xZ1dHcTctckxrTUpYZER0QVRfbzBHemVOem5CeFRfdXhXajZDMHp6YnJNMzl6cEF3RUI4V3BfdHd4c2VuZkFrVjZtdzZESmFUUnhwM3M4ZUFQdw?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxNVnZzQnlxNElqVEh2ZFpwZEVTanl6anhYTHNqa214VlpuaVZqTHhtVDZuc21jN3hZWGhFd0pJaXVXcHVBVUxnbkNKdkFsNFpTbVpYdG5MNXBlbVNvcnIwZkFqdDRjQWJJV0oxY2ZXd0hOc3BrVkdqNTllUUVwTnJnRkJVX3BQZkt6a210bnBZQnYxT01xNE8xTjBkN3l0RDZRV2tvMWlQTjg0V280UnZtNWRqNzJxVmdXbWt1aWtHSnVGYWFGWHp2OHgxTExzN1hndmdIYXRONFNRS1NCdHc?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxPUzNRSDJwc0ZjS1RWQ0EySkpQMlNuOGx3bXN4S2k3NHByZU5QVHBHaEVJdkpPakNQc21lVkFrYjdIcUUyMkpicl83UllwWnY5SEEzaTJjMjBtT002aExCVTBmNUJfZmh1QzdfVkppTlFfbmJ5d0Q5SklyMFR2QkVOSnJoV1NnOF9ZSl83eEUzYw?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxQNXY0aTcxU0t0bGVxT2NWcGFlc3JWU1lTUnZ2eFVWUTU2dFRYR0h1d1FnQkRYRDdnNS1mUlYwd29wSC05RFRJV3dEZjduSVd5bXZYUnVNaG40b0lDUFpqcDN1aVZSYnF3REtFdE5CQTJObDh0NW5UeXh4ODFaV1pOcVpwY2tKczgwQXVEYlVhY0llTURrNXN4ZFZWZkl0RGwzRW9iUDBiNDZKaHhHWXZMODhCZDZaZnlOU0d3cy1hT25Da0VWRXZMeEY0OGswOWc?oc=5
- https://news.google.com/rss/articles/CBMie0FVX3lxTE5TU0hrMmZQbHhSU3c1bWZRQklQOWFuV3p5czA1Vms5V05Td0pZT3FDN1NjOXduZ3QxYmNqdUJ0YWVUNWVRbHNtZVdoU1hHaTJoYjBpRnd0Y1B3RnBUck9CNl9YbjhHMk43MnhESEp4dXVQcnZQYXp0N0tzUQ?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxOb3RPbG9mYnAtQW5tNEhpdE9vTTJGaXdXYjRUWVA0U0xEeElWc2YwT0pKdFpGWWVtREpSRUFPTGh4dXV4ZGI1ejBpYTMydDhmbnlONDd6Q0hsWnp0WGszazE4dHE4al9mbFdwY0xRU1Bhd3ZvaE5uR1B3SlU4N29yaU1xVmt0Y1RFUTFndkNzSU14cGpPaXpGTUJRaGhKWW5YS09oUWNqcDNfbU0?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxNSUtKbTkwSXVhRUQ4NmUwaXJCSDhKaC1RRk9KWmlRTXZ2alR6WDMtMjFtbE9tcmhMQ0x2b2szdTJRU0p4bWhCaHRJTk5VZkFhd2pCX2ZkU1NlM2NmTTdDVy1wbGJOSVpQdmNQZy1PZm9iVEZ4OXIzanFWUFBINUtEV2VFY3hIMHE0Tlgw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
