# PEP Intelligence Report

- ticker: **PEP**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/PEP/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PEP/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T09:51:36.755784+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 19, 'rule': 0, 'ai': 8, 'unknown': 0, 'irrelevant': 11})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/PEP** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 19 unique headlines; 14 named publishers; 0 exact duplicates; 19 HTTPS source links; largest publisher share 15.79%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 137.6500 |
| Return 1D (%) | -0.3764 |
| Return 1W (%) | -2.1549 |
| Return 1M (%) | -1.5665 |
| Return YTD (%) | -0.1108 |
| Return 1Y (%) | -1.1439 |
| Annualized volatility (%) | 22.1222 |
| Beta vs SPY | -0.1598 |
| Max drawdown (%) | -25.2176 |
| Sharpe (rf=0) | 0.0383 |
| Downside deviation (rf=0, %) | 14.8899 |
| Sortino (rf=0) | 0.0569 |
| Historical VaR 95% (1D, %) | 2.2257 |
| Historical ES 95% (1D, %) | 2.7033 |
| Correlation vs SPY | -0.1094 |
| Tracking error vs SPY (%) | 28.1473 |
| P/E (trailing) | 17.31 |
| P/B | 8.42 |
| EV/EBITDA | 11.92 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 16.02 |
| Gross margin (%) | 54.33 |
| Operating margin (%) | 16.05 |
| Return on equity (%) | 52.19 |
| Free cash flow yield (%) | 4.82 |
| MA50 | 134.6211 |
| Close vs MA50 (%) | 2.2499 |
| MA200 | 140.8314 |
| Close vs MA200 (%) | -2.2590 |
| RSI (14, Wilder) | 47.2378 |
| MACD (12,26) | 0.7212 |
| MACD signal (9) | 1.4667 |
| MACD histogram | -0.7455 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PEP': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 137.6500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.3764 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.1549 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.5665 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -0.1108 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -1.1439 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.1222 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.8899 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0569 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.2257 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.7033 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1094 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 28.1473 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1598 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -25.2176 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0383 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.0219 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3270 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.0460 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 52.1870 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.8215 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.3145 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.2378 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.7455 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.2499 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -2.2590 -> Slightly below the moving-average trend level.

## TAILWINDS

### Is PepsiCo Stock Ready For Rising Input Costs?
- Summary: Analysis of PepsiCo’s resilience to increasing input costs.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNVU5pYkYxSEJwZFZIc2tCSWJaUVBZeEJBbXlORDdEY3RxajNINVI3aUdRZkcyYUlmZTlVRUczckNQNS1ZQ29PUlRZM0xOYjRPMDJ4Xy1fVS1qWG02bXk4S0lIZ3JoUmZycHc4NFpDbk04aGR0OTg3SzJHU3dBSEdGQmo4S2cwRnI1RGZpNGhsel9JalZMbTZib1d6bXNHYTFVLUV3MGFUdW4?oc=5>

### PepsiCo: A 4% Dividend Yield, Discounted Valuation, And Early Signs Of Recovery
- Summary: PepsiCo offers attractive dividend yield and shows recovery signs.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxQZVB0N1MtMXFRbXNRUUlMd0lwUXozRmg5Y2tubmtocnVhaDF1MHB3MjRfWWlhem5ob0lKc09FcFJtWnJIS0hkcW53NmlaX2IzSWh0VGZsZjhIUGNsMnBjdy1veHU4ZkNUU1lIN25aSDd1T2RycmJDeGdvWGU1R0ktQnI5anBCdDhTQ1pJeGJ5aGNLNFJ5aFdmUkJ4MnVtQ1o4cURqUVJRNGJYODBDSmIyekc5X1FCelZ4SHFmQnlrdFlwZw?oc=5>

### Rep. Harriet Hageman Adds To PepsiCo Position Again, Buying Up To $50,000 Of PEP
- Summary: Rep. Hageman increases her PepsiCo stake, signaling confidence in the company.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxQU1ZSLVFTSXRYdEVKMWlKY2E4VDVMUWY5TWdmdjFEZjBQbm9jeHpGOEVKbnNqWkNRbjZ2RHRIMXYxa2VYYS01a3RMVUd2XzZ1MEZTb1lqVjNTWF9hbW92VW5pVjNDTzA1Z1A5ZFlVdXBaUEZ0WUhkVWxvRmNTUWtJYjNONmoybVJjUXBpcmZPWVFnaDk1aUlvMGJaczVvWTdxQldiUWk0Y1NSVENJNE01dDlERFVyQ1N6Y2IyTEFYUHkxUDUwOE1TNlRB?oc=5>

## HEADWINDS

### PepsiCo (PEP) Stock May Look Reasonable On Its Lost Cinema Deal
- Summary: PepsiCo lost a cinema partnership, potentially hurting brand reach.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxQMHR6VWd4Y3BfVjFQZUJ5UHhmanVvd0x1Xzk1TW5qLWtzYlJPTjhYUzc1VlBIaE9HZWg4WUtrWDdFc29CeWEzTjFGVjdVVlZNbzZDMU8yUzJXNXhETGY0RlJWZ3dNZ202aVFxQ1NpM01taFh3Tkt3OFpCLS0zOThpbk5zVXJJbzZXcVlHUkZ3T3FHSmRuN3c?oc=5>

### PepsiCo Trades Near 52-Week Low: Should You Buy Now or Wait?
- Summary: Stock price near 52-week low, indicating possible downside risk.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxPTWNMZmh4dFdlM3pWVjdIMF95YlNvUDJOTVRDNHlBZWtiandVWU1DazU3SjBTTXJiTGVwdVNiQmIwZVpuQUZHWmxFSl9wQW1vdXJRNTM2ZG9OTWFfUUNlSmRObVQzMFY4ZFgwUW5abkdhV3BaZXdhbjdSTG9BeXlUc1hpOU5iU2pfcXg0Nm1xdXVPY3FhVmtMVTZUbzlJRkdoXzRXY0Z1Y0FoT2c2Z3h2bERJU2dkcU4ycTVybEYyTWZoQk1YVzFmdHlmN0dVYzlQa0pFVVNoUQ?oc=5>

## CATALYSTS

### PepsiCo's 2026 results are due Feb. 10; its CEO and CFO will take analysts' questions at 8:15 a.m.
- Summary: Upcoming earnings release may influence future valuation.
- Date: 2026-12-07 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxPd1prTXJBbE1YMWJvUFpNak4tRXlZZXZudS1KbkpnR0VtRVFzcHRmRHdRUEYxbENsWjBMZTJLZjFQc2tnekJHT0hDVVlXM0tSVHlZWWtIQ2kwWW04ckRVZlpPZW1SeHVnZ3BoV2NPSUdIZ2g2al9DUkctMENnUEtTb2ZkNVRiMGF5N1ZuV01kRVM0dFlKNWxNa0ZBOGI0eGFmbVoyR2JZUTJwdmYzdldMdkhFT1hfNlJRdnc?oc=5>

## RISKS

### PepsiCo (NASDAQ:PEP) Stock Unloaded by Rep. William R. Keating
- Summary: Reports a rep selling PepsiCo shares, indicating potential concerns.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxQN0wzR2sxdU9DdmlrT1hwYWd4V0plLTkyc2FyS0ljaTdCR19tRTVPblU0ZnhBd1pScnkwMlI1Y3VZblMxZVY2Z291cE56aWh6Y3FOZ0ZQSzJkZ0kxdDVLLThqejA5dzBmMlBidzlRbGYtT1V2OC1Qb016Z01CZGwyNDVSN0RFMXBWaW1wcnd0RjdYeFRyamI4Y2JfSWlKZjd5eXZ1Q0w3LW5KYlBrazZ1dGNydWJSeXUtNnNBNV9n?oc=5>

### Is PepsiCo’s Dividend Enough To Offset Its Stock?
- Summary: Dividend level may not fully compensate for stock valuation concerns.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPMVN1U2xJMjBScE5Ib05ueFlEaWNXeVdVNU5qNnBvU2hKWTlBajc2endKOHZiZU9UcmVEWDlQOHF3YzJXYUJGSEd4NTNzd2RMNzNfN2dYQ3l3VzBLOHNVTVRCYm5VMzFEa0cwU05zUmh4cGJTajlZc3QyWGtveTY0bnE0akNNXzBTbXpZcDR0OWpXUkR3YWhUaTVVOFZPZklrMlBsVGRGZlhYWjFa?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PEP** | **17.31** | **8.42** | **11.92** | **5.60** | **187,581,300,736.00 USD** | **-1.14** |
| KO | 28.42 | 11.09 | 25.37 | 7.40 | 414,445,240,320.00 USD | 41.08 |
| MNST | 41.08 | 8.99 | 28.48 | 16.70 | 88,459,960,320.00 USD | 22.57 |
| KDP | 31.33 | 1.86 | 16.23 | 70.60 | 49,652,445,184.00 USD | 25.09 |

Peers fetched as_of: 2026-12-07; PEP reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-08
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-07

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
- https://news.google.com/rss/articles/CBMiygFBVV95cUxQU1ZSLVFTSXRYdEVKMWlKY2E4VDVMUWY5TWdmdjFEZjBQbm9jeHpGOEVKbnNqWkNRbjZ2RHRIMXYxa2VYYS01a3RMVUd2XzZ1MEZTb1lqVjNTWF9hbW92VW5pVjNDTzA1Z1A5ZFlVdXBaUEZ0WUhkVWxvRmNTUWtJYjNONmoybVJjUXBpcmZPWVFnaDk1aUlvMGJaczVvWTdxQldiUWk0Y1NSVENJNE01dDlERFVyQ1N6Y2IyTEFYUHkxUDUwOE1TNlRB?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxQMHR6VWd4Y3BfVjFQZUJ5UHhmanVvd0x1Xzk1TW5qLWtzYlJPTjhYUzc1VlBIaE9HZWg4WUtrWDdFc29CeWEzTjFGVjdVVlZNbzZDMU8yUzJXNXhETGY0RlJWZ3dNZ202aVFxQ1NpM01taFh3Tkt3OFpCLS0zOThpbk5zVXJJbzZXcVlHUkZ3T3FHSmRuN3c?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxPTWNMZmh4dFdlM3pWVjdIMF95YlNvUDJOTVRDNHlBZWtiandVWU1DazU3SjBTTXJiTGVwdVNiQmIwZVpuQUZHWmxFSl9wQW1vdXJRNTM2ZG9OTWFfUUNlSmRObVQzMFY4ZFgwUW5abkdhV3BaZXdhbjdSTG9BeXlUc1hpOU5iU2pfcXg0Nm1xdXVPY3FhVmtMVTZUbzlJRkdoXzRXY0Z1Y0FoT2c2Z3h2bERJU2dkcU4ycTVybEYyTWZoQk1YVzFmdHlmN0dVYzlQa0pFVVNoUQ?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxPd1prTXJBbE1YMWJvUFpNak4tRXlZZXZudS1KbkpnR0VtRVFzcHRmRHdRUEYxbENsWjBMZTJLZjFQc2tnekJHT0hDVVlXM0tSVHlZWWtIQ2kwWW04ckRVZlpPZW1SeHVnZ3BoV2NPSUdIZ2g2al9DUkctMENnUEtTb2ZkNVRiMGF5N1ZuV01kRVM0dFlKNWxNa0ZBOGI0eGFmbVoyR2JZUTJwdmYzdldMdkhFT1hfNlJRdnc?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxQN0wzR2sxdU9DdmlrT1hwYWd4V0plLTkyc2FyS0ljaTdCR19tRTVPblU0ZnhBd1pScnkwMlI1Y3VZblMxZVY2Z291cE56aWh6Y3FOZ0ZQSzJkZ0kxdDVLLThqejA5dzBmMlBidzlRbGYtT1V2OC1Qb016Z01CZGwyNDVSN0RFMXBWaW1wcnd0RjdYeFRyamI4Y2JfSWlKZjd5eXZ1Q0w3LW5KYlBrazZ1dGNydWJSeXUtNnNBNV9n?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPMVN1U2xJMjBScE5Ib05ueFlEaWNXeVdVNU5qNnBvU2hKWTlBajc2endKOHZiZU9UcmVEWDlQOHF3YzJXYUJGSEd4NTNzd2RMNzNfN2dYQ3l3VzBLOHNVTVRCYm5VMzFEa0cwU05zUmh4cGJTajlZc3QyWGtveTY0bnE0akNNXzBTbXpZcDR0OWpXUkR3YWhUaTVVOFZPZklrMlBsVGRGZlhYWjFa?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
