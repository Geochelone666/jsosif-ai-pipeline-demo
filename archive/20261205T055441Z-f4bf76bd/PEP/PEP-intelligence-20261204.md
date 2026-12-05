# PEP Intelligence Report

- ticker: **PEP**
- Report as_of: **2026-12-04**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/PEP/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PEP/key-statistics/
- AI analysis snapshot as_of: **2026-12-04**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-05T06:04:03.424531+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 0, 'ai': 12, 'unknown': 0, 'irrelevant': 13})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **13** exact headline/source/date matches; prior report **20261204T125203Z-1528874f/PEP** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 11 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 16.0%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 138.1700 |
| Return 1D (%) | 0.1014 |
| Return 1W (%) | -3.4222 |
| Return 1M (%) | -1.9439 |
| Return YTD (%) | 0.2666 |
| Return 1Y (%) | -1.0890 |
| Annualized volatility (%) | 22.0810 |
| Beta vs SPY | -0.1628 |
| Max drawdown (%) | -25.2176 |
| Sharpe (rf=0) | 0.0599 |
| Downside deviation (rf=0, %) | 14.8589 |
| Sortino (rf=0) | 0.0890 |
| Historical VaR 95% (1D, %) | 2.2237 |
| Historical ES 95% (1D, %) | 2.7033 |
| Correlation vs SPY | -0.1113 |
| Tracking error vs SPY (%) | 28.0987 |
| P/E (trailing) | 17.56 |
| P/B | 8.45 |
| EV/EBITDA | 11.96 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 16.08 |
| Gross margin (%) | 54.33 |
| Operating margin (%) | 16.05 |
| Return on equity (%) | 52.19 |
| Free cash flow yield (%) | 4.80 |
| MA50 | 134.4134 |
| Close vs MA50 (%) | 2.7948 |
| MA200 | 140.9350 |
| Close vs MA200 (%) | -1.9619 |
| RSI (14, Wilder) | 48.5266 |
| MACD (12,26) | 0.9634 |
| MACD signal (9) | 1.6531 |
| MACD histogram | -0.6896 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PEP': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 138.1700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.1014 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -3.4222 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.9439 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 0.2666 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -1.0890 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.0810 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.8589 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0890 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.2237 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.7033 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1113 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 28.0987 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1628 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -25.2176 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0599 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.0824 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3270 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.0460 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 52.1870 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.8034 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.5565 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.5266 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.6896 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.7948 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -1.9619 -> Slightly below the moving-average trend level.

## TAILWINDS

### Is PepsiCo Stock Ready For Rising Input Costs?
- Summary: Analysis of PepsiCo’s resilience to increasing input costs.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNVU5pYkYxSEJwZFZIc2tCSWJaUVBZeEJBbXlORDdEY3RxajNINVI3aUdRZkcyYUlmZTlVRUczckNQNS1ZQ29PUlRZM0xOYjRPMDJ4Xy1fVS1qWG02bXk4S0lIZ3JoUmZycHc4NFpDbk04aGR0OTg3SzJHU3dBSEdGQmo4S2cwRnI1RGZpNGhsel9JalZMbTZib1d6bXNHYTFVLUV3MGFUdW4?oc=5>

### PepsiCo: A 4% Dividend Yield, Discounted Valuation, And Early Signs Of Recovery
- Summary: PepsiCo offers attractive dividend yield and shows recovery signs.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxQZVB0N1MtMXFRbXNRUUlMd0lwUXozRmg5Y2tubmtocnVhaDF1MHB3MjRfWWlhem5ob0lKc09FcFJtWnJIS0hkcW53NmlaX2IzSWh0VGZsZjhIUGNsMnBjdy1veHU4ZkNUU1lIN25aSDd1T2RycmJDeGdvWGU1R0ktQnI5anBCdDhTQ1pJeGJ5aGNLNFJ5aFdmUkJ4MnVtQ1o4cURqUVJRNGJYODBDSmIyekc5X1FCelZ4SHFmQnlrdFlwZw?oc=5>

### How Is PepsiCo’s Stock Performance Compared to Other Consumer Stocks
- Summary: Comparison of PepsiCo’s stock performance with peers.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxPRjgyNjdOQUlscVQ1bVh3TWlKZjVQTUh2ZzBIUE9uZlJfNnRnOG13LW9FT0RqSHFEODJCaE1MbHZndmJvcVlhclFlVVFOclhJd1ZOREJQUUc5NjNNSjdfTXFFTmlJYkV4MVRjVzhwaG1uY1NjQ0dvUzNubjBGa2NuVkJoeFhXR2NUSmpJbUNaV2tod2dIN3IxLTlzMlVtN0c4bk9OMU9fdmQ?oc=5>

### Here's How Many PepsiCo Shares You'd Need for $1,000 a Year in Dividends
- Summary: Calculates shares required for $1,000 annual dividend income.
- Date: 2026-11-29 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxNM0V6dl85WkpxbVgweHpVaEtvQWRLR1NFLWtQTjNpU29yM2xfMTZvUmRVQXZrcmpPcll6QXBFbkwtZWNVaXgxYXNyUFd4b1pobFdWTUVlbDJ1ZGFDSkFiSGJmMEtYa2J0UXZOT2h6WUtualNUWUg1U1FpRkJXWmdKY1B2UE5VcG5FQ1NCMjZRcVpzbGxvbTdxZFFfVkRrbzR3bV9DVW81OHZFcHpLeC1YYjdFT25BUTRs?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Director Susan M. Diamond acquires 566 PepsiCo (PEP) shares after electing to defer cash pay.
- Summary: Director Susan M. Diamond acquires 566 shares of PepsiCo by deferring cash payment, increasing her ownership stake.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPUUJ1b0ZMWUU0TnVTbzVhV2NWcnIwMzF6ZVc1bEQwZTVzRGR0NXlpMENVVkMzUmVWMm9yaTU2V1NCN095NnltZjlpYUFYSDFmUDI4WDFBNld2RUFUdXd1YXhiRmc4YjRRX21hN1lyaDZRZzFEbXQwNlg5VEo5RDdxVEFaNWFDMGNZWE1NcWlGbllOdXRMXy12dEFzMkVyTmV5MlBzUWVvRQ?oc=5>

### Director Jennifer Bailey elected to defer cash pay at PepsiCo (PEP), acquiring 425 shares.
- Summary: Director Jennifer Bailey defers cash payment to acquire 425 PepsiCo shares, increasing her ownership position.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPZDBtaE1Ub3ctcXlJNlowZ1pfZEszU1RmWUNkZVhYb0I3Y0RSTEZab2JUaWFaWjYzbkZSaWx4TGlGLW9MRkp3MTF2bWJzWWdPbEUyaDQ0NWd1eFVSVWtxeHFvVWRQcFhKQnAzVXhydGk5YV85cm9vUG5IdGk2MWQzUm0zRjhNRVVfd1U4N3FwY0lPcjhLbTVuWXlxdXVqSHRqa2dPcERCYw?oc=5>

### PepsiCo (PEP) director Daniel Vasella receives 425 shares for a cash payment he chose to defer.
- Summary: Director receives deferred share payment, indicating compensation event.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPdE9LLWNaSjg4MTRDZERIUTdNMi1KZnRSM1VHaU82R1IxT0tzY2FaMV9GQ1lyN2V3YXB5czl5YXVwRjFvTlc2ZUllNGlIS3I0NjlucVhwdnBod3gzQU5HXzZRUERzbTlqUnowcnkwWnlhTmF2WjJjZnNBZm9qU3RyQ2RMMVVPNFROcldUblo2cHFXV2JUUUJoVG81UjdELVdRVTJNcmFmZw?oc=5>

## RISKS

### PepsiCo vs. Monster Beverage: Which Stock Has the Winning Edge?
- Summary: Analysis comparing PepsiCo and Monster Beverage performance and prospects.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxNWjFyWTdyalVLa2xnblRTUUVac19CYzBVWXdGZDJ3RzRWY24teU95VFdFYmFWWXJnMmpLUk9DWWlNeFJETVUwdl9HTkZyWmFVZmEtVGo1Yk05YXpYeFVGWmJsazhqT0Z3ZHVGZ3dRQkQyQkdQQnVmZXF2OTc2akhFVGVXN3RsbjdZQ2dwZnpRT3VuY0pKZm1seVlWRUxVRUNvUHZtbFFQRTRNRFY2cWJqb2dfcnBuQ00?oc=5>

### PepsiCo (PEP): Elliott’s Turnaround Push Faces a Profitability Test
- Summary: Examines challenges in PepsiCo’s turnaround strategy and profitability outlook.
- Date: 2026-12-04 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNQTVjb1NpRi1LSFFyeV9CNjNLTEtsZW9iMHVpenpKSk5PQWRfTjJVYmlUQ1RyT20zVl9Wdl91V25hQmE3YkYwTDVMTUw2SjNXTlFOR2xLTHdkcXZfV1VCT0YxMk5WbG9ZRXg4QWdEYWhuMDVjcklJbjF1ZmFJQW4zcDFTNTlFVEtzb19wR0hHQUYxeHE5YU5wZ3FrSHRsakVWREE?oc=5>

### Can PepsiCo's Cost-Cutting Drive Revive Stalled Profit Growth?
- Summary: Questions effectiveness of PepsiCo’s cost-cutting on profit growth.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxNZm1GSklNeFFWVFFrX1A5VkRKbC1WRllKUlA4cXVkdHNUMXBndnNYakFTb3NnQUhxTWZ6M1hyamhsY2owRmEtWmxtVmRiSG1iVnlsV3plNmxiWnVKSnluYkhGaVVYSWxvMENoR1BaNjNXUjBMVmMxN2R6UFU4R2pKSkxfTlRKdFFZZDQ2dGxjWnVnVG1YY2RscVFxOW1wemlaNXVCVzBGRTBaWlJQVm5KT1ZKTExSMGM?oc=5>

### PepsiCo (NASDAQ:PEP) Stock Unloaded by Rep. William R. Keating
- Summary: Reports a rep selling PepsiCo shares, indicating potential concerns.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxQN0wzR2sxdU9DdmlrT1hwYWd4V0plLTkyc2FyS0ljaTdCR19tRTVPblU0ZnhBd1pScnkwMlI1Y3VZblMxZVY2Z291cE56aWh6Y3FOZ0ZQSzJkZ0kxdDVLLThqejA5dzBmMlBidzlRbGYtT1V2OC1Qb016Z01CZGwyNDVSN0RFMXBWaW1wcnd0RjdYeFRyamI4Y2JfSWlKZjd5eXZ1Q0w3LW5KYlBrazZ1dGNydWJSeXUtNnNBNV9n?oc=5>

### Has PepsiCo Become A Different Stock To Own?
- Summary: Explores changes in PepsiCo’s stock characteristics and investor appeal.
- Date: 2026-11-27 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxOWkcyU2kzR01pZzZRUUc5VFRWdkpPay1zSFpPQnlfNElQQUlrUVhHREJLQlViV2FqWHlaYTA3Q1FvYmVYZTQ4TjJjN2ZBMU5ORGhSWmFuUmxvYXFJYlZVRnpIbTh2TWdZNnRrZWw1ZGg2QWZ6UUd0amxpMkN5eUttdWVOUy14N1NGaW5aWktUazBKc1hHbDNSTFBMZGdzbGdlQVFVdXV3?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PEP** | **17.56** | **8.45** | **11.96** | **5.60** | **188,289,941,504.00 USD** | **-1.09** |
| KO | 28.24 | 11.02 | 25.21 | 7.40 | 411,778,088,960.00 USD | 39.28 |
| MNST | 41.05 | 8.98 | 28.46 | 16.70 | 88,381,669,376.00 USD | 23.26 |
| KDP | 31.39 | 1.88 | 16.33 | 70.60 | 50,194,944,000.00 USD | 26.94 |

Peers fetched as_of: 2026-12-04; PEP reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-08
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-04

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-08
- Revenue (latest available single quarter): 25,274,000,000.00 USD; period 2026-06-14/2026-09-05; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,048,000,000.00 USD; period 2026-06-14/2026-09-05; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/77476/000007747626000048/pep-20260905.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNVU5pYkYxSEJwZFZIc2tCSWJaUVBZeEJBbXlORDdEY3RxajNINVI3aUdRZkcyYUlmZTlVRUczckNQNS1ZQ29PUlRZM0xOYjRPMDJ4Xy1fVS1qWG02bXk4S0lIZ3JoUmZycHc4NFpDbk04aGR0OTg3SzJHU3dBSEdGQmo4S2cwRnI1RGZpNGhsel9JalZMbTZib1d6bXNHYTFVLUV3MGFUdW4?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxQZVB0N1MtMXFRbXNRUUlMd0lwUXozRmg5Y2tubmtocnVhaDF1MHB3MjRfWWlhem5ob0lKc09FcFJtWnJIS0hkcW53NmlaX2IzSWh0VGZsZjhIUGNsMnBjdy1veHU4ZkNUU1lIN25aSDd1T2RycmJDeGdvWGU1R0ktQnI5anBCdDhTQ1pJeGJ5aGNLNFJ5aFdmUkJ4MnVtQ1o4cURqUVJRNGJYODBDSmIyekc5X1FCelZ4SHFmQnlrdFlwZw?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPRjgyNjdOQUlscVQ1bVh3TWlKZjVQTUh2ZzBIUE9uZlJfNnRnOG13LW9FT0RqSHFEODJCaE1MbHZndmJvcVlhclFlVVFOclhJd1ZOREJQUUc5NjNNSjdfTXFFTmlJYkV4MVRjVzhwaG1uY1NjQ0dvUzNubjBGa2NuVkJoeFhXR2NUSmpJbUNaV2tod2dIN3IxLTlzMlVtN0c4bk9OMU9fdmQ?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNM0V6dl85WkpxbVgweHpVaEtvQWRLR1NFLWtQTjNpU29yM2xfMTZvUmRVQXZrcmpPcll6QXBFbkwtZWNVaXgxYXNyUFd4b1pobFdWTUVlbDJ1ZGFDSkFiSGJmMEtYa2J0UXZOT2h6WUtualNUWUg1U1FpRkJXWmdKY1B2UE5VcG5FQ1NCMjZRcVpzbGxvbTdxZFFfVkRrbzR3bV9DVW81OHZFcHpLeC1YYjdFT25BUTRs?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPUUJ1b0ZMWUU0TnVTbzVhV2NWcnIwMzF6ZVc1bEQwZTVzRGR0NXlpMENVVkMzUmVWMm9yaTU2V1NCN095NnltZjlpYUFYSDFmUDI4WDFBNld2RUFUdXd1YXhiRmc4YjRRX21hN1lyaDZRZzFEbXQwNlg5VEo5RDdxVEFaNWFDMGNZWE1NcWlGbllOdXRMXy12dEFzMkVyTmV5MlBzUWVvRQ?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPZDBtaE1Ub3ctcXlJNlowZ1pfZEszU1RmWUNkZVhYb0I3Y0RSTEZab2JUaWFaWjYzbkZSaWx4TGlGLW9MRkp3MTF2bWJzWWdPbEUyaDQ0NWd1eFVSVWtxeHFvVWRQcFhKQnAzVXhydGk5YV85cm9vUG5IdGk2MWQzUm0zRjhNRVVfd1U4N3FwY0lPcjhLbTVuWXlxdXVqSHRqa2dPcERCYw?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPdE9LLWNaSjg4MTRDZERIUTdNMi1KZnRSM1VHaU82R1IxT0tzY2FaMV9GQ1lyN2V3YXB5czl5YXVwRjFvTlc2ZUllNGlIS3I0NjlucVhwdnBod3gzQU5HXzZRUERzbTlqUnowcnkwWnlhTmF2WjJjZnNBZm9qU3RyQ2RMMVVPNFROcldUblo2cHFXV2JUUUJoVG81UjdELVdRVTJNcmFmZw?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxNWjFyWTdyalVLa2xnblRTUUVac19CYzBVWXdGZDJ3RzRWY24teU95VFdFYmFWWXJnMmpLUk9DWWlNeFJETVUwdl9HTkZyWmFVZmEtVGo1Yk05YXpYeFVGWmJsazhqT0Z3ZHVGZ3dRQkQyQkdQQnVmZXF2OTc2akhFVGVXN3RsbjdZQ2dwZnpRT3VuY0pKZm1seVlWRUxVRUNvUHZtbFFQRTRNRFY2cWJqb2dfcnBuQ00?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNQTVjb1NpRi1LSFFyeV9CNjNLTEtsZW9iMHVpenpKSk5PQWRfTjJVYmlUQ1RyT20zVl9Wdl91V25hQmE3YkYwTDVMTUw2SjNXTlFOR2xLTHdkcXZfV1VCT0YxMk5WbG9ZRXg4QWdEYWhuMDVjcklJbjF1ZmFJQW4zcDFTNTlFVEtzb19wR0hHQUYxeHE5YU5wZ3FrSHRsakVWREE?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxNZm1GSklNeFFWVFFrX1A5VkRKbC1WRllKUlA4cXVkdHNUMXBndnNYakFTb3NnQUhxTWZ6M1hyamhsY2owRmEtWmxtVmRiSG1iVnlsV3plNmxiWnVKSnluYkhGaVVYSWxvMENoR1BaNjNXUjBMVmMxN2R6UFU4R2pKSkxfTlRKdFFZZDQ2dGxjWnVnVG1YY2RscVFxOW1wemlaNXVCVzBGRTBaWlJQVm5KT1ZKTExSMGM?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxQN0wzR2sxdU9DdmlrT1hwYWd4V0plLTkyc2FyS0ljaTdCR19tRTVPblU0ZnhBd1pScnkwMlI1Y3VZblMxZVY2Z291cE56aWh6Y3FOZ0ZQSzJkZ0kxdDVLLThqejA5dzBmMlBidzlRbGYtT1V2OC1Qb016Z01CZGwyNDVSN0RFMXBWaW1wcnd0RjdYeFRyamI4Y2JfSWlKZjd5eXZ1Q0w3LW5KYlBrazZ1dGNydWJSeXUtNnNBNV9n?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxOWkcyU2kzR01pZzZRUUc5VFRWdkpPay1zSFpPQnlfNElQQUlrUVhHREJLQlViV2FqWHlaYTA3Q1FvYmVYZTQ4TjJjN2ZBMU5ORGhSWmFuUmxvYXFJYlZVRnpIbTh2TWdZNnRrZWw1ZGg2QWZ6UUd0amxpMkN5eUttdWVOUy14N1NGaW5aWktUazBKc1hHbDNSTFBMZGdzbGdlQVFVdXV3?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
