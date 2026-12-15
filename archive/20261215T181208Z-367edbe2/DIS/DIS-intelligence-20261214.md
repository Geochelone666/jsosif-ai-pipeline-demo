# DIS Intelligence Report

- ticker: **DIS**
- Report as_of: **2026-12-14**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/DIS/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/DIS/key-statistics/
- AI analysis snapshot as_of: **2026-12-14**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-15T18:24:34.459535+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 15, 'rule': 1, 'ai': 10, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261214T122013Z-e17bea85/DIS** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 15 unique headlines; 8 named publishers; 0 exact duplicates; 15 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 132.2100 |
| Return 1D (%) | 0.3873 |
| Return 1W (%) | -0.5491 |
| Return 1M (%) | 11.1289 |
| Return YTD (%) | 17.0986 |
| Return 1Y (%) | 20.1832 |
| Annualized volatility (%) | 26.4338 |
| Beta vs SPY | 0.5083 |
| Max drawdown (%) | -20.2451 |
| Sharpe (rf=0) | 0.8452 |
| Downside deviation (rf=0, %) | 17.4865 |
| Sortino (rf=0) | 1.2777 |
| Historical VaR 95% (1D, %) | 2.3432 |
| Historical ES 95% (1D, %) | 3.3566 |
| Correlation vs SPY | 0.2968 |
| Tracking error vs SPY (%) | 26.3591 |
| P/E (trailing) | 23.31 |
| P/B | 2.04 |
| EV/EBITDA | 12.15 |
| Revenue growth (%) | 15.50 |
| Forward P/E (estimate) | 15.29 |
| Gross margin (%) | 38.02 |
| Operating margin (%) | 16.57 |
| Return on equity (%) | 9.13 |
| Free cash flow yield (%) | 3.32 |
| MA50 | 117.9738 |
| Close vs MA50 (%) | 12.0673 |
| MA200 | 105.4953 |
| Close vs MA200 (%) | 25.3232 |
| RSI (14, Wilder) | 70.2409 |
| MACD (12,26) | 4.4726 |
| MACD signal (9) | 4.4866 |
| MACD histogram | -0.0140 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'DIS': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 132.2100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.3873 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.5491 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 11.1289 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 17.0986 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 20.1832 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 26.4338 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.4865 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.2777 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.3432 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.3566 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2968 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.3591 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5083 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -20.2451 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.8452 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.2927 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 38.0230 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.5650 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.1270 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.3240 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.3117 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 70.2409 -> Overbought momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0140 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 12.0673 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 25.3232 -> Clearly above the moving-average trend level.

## TAILWINDS

### Walt Disney (DIS) Outpaces Stock Market Gains: What You Should Know
- Summary: Walt Disney (DIS) Outpaces Stock Market Gains: What You Should Know
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQdmhPd2xCc1hnQWVGVUFITXFHdnViVG5QM2Rob2tsb184X2xqRGxsWDVUR0lES1lmc3ktZ1piUE1adHB1Wkg1TnJEUjJuUEE1U2FYbVNkOEhHR0ZoUnBYQkJ2RXhLYzROeU9lM01iLTU0ellDRThxUmQ2VGUzYmJ5eVFGZURqeVQzWlU3dXlqOVV6M3pidURRVk1VMA?oc=5>

### The Walt Disney Company (DIS) Hit a 52 Week High, Can the Run Continue?
- Summary: Disney shares reach a 52‑week peak, prompting speculation on continued momentum.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQZElGVkw2bTBfOW81Y2RDSFp0b1FUV2FCeU1qOGdTVGtQVkVJVUlhbUx4TUc4b0dET1NZR1lTV1B0VDBocUJXdE5ZTlI2cnRtMFJ6cVQ4N1hia1NBaFZmSjJiaUl5ZGQ5T2g1a0FxdEFEZFV2QUpsYlM3VkljWGNSbDhYbmhnUUt3WTI2azFPVk5mSEdJMDNB?oc=5>

### Walt Disney (DIS) Is Up 2.19% in One Week: What You Should Know
- Summary: Disney shares rose 2.19% over a week, indicating short‑term bullish momentum.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxPdXVWaE1qRm9LdXVOUkcwdGhwN2h3dC0tSGxPZUZKUUJrSlhiYkh6ZlhZMC1IajdjZUIxSng5Wk1VREVCakFWbUZIS0YwdDA1UWo5eGJRRFJqV2NVejFvRUlYWWFnc2k4MzdGeE5MNjd0QnhCcUxzYTFHQnRrak1fdkxtMDduY2ZGYU5uMVVn?oc=5>

## HEADWINDS

### Labor Noise, But Strong Fundamentals: Why Disney’s Strike Threat Doesn’t Derail the Bull Case for DIS Stock
- Summary: Disney faces potential labor strike, but fundamentals remain strong, suggesting resilience.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi4AFBVV95cUxOZmx6UXE2YnlPeEJKck95Sjd1N0xQUFhWd2s2UHZ5d3dUaFdkbDFGcjhfeW5SMGRuMzA4VWZxWWpGUlJ3ZXpMUXBHaU5KWng0VnBJT0M1MUxoU2ZFaG9xWlR4SUh2dm54TG9sLXBIUHpoclBOSUxKa0NqY083UlR2U003R3ZxWkc4UnluTGtnQlJSUTExQThJeVR0SEtlWnByel92ZWFOSGozdDNOZ01fcWk3b1lfdVRWa1Zzai13TEtwZWZTWFRJelRLVVVZSmhjbmRxUFVUYTYybFhWUXZZTw?oc=5>

## CATALYSTS

### Disney sees more opportunities in the Fortnite ecosystem (DIS:NYSE)
- Summary: Disney identifies growth prospects within Fortnite, indicating product expansion.
- Date: 2026-12-11 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQUGJmRFJweDRQWEczTnBqMFZZT3A4ZS1lY3NUa01oOUZPZm9BVjRXd2lUWmtUUlNNMlpUUHhIMzkxYUJncjhhcHd3bUx2VlM1b2ptbWpXVUVYbGZDOEtwMS1JY21xaEdQTG9UeEl3VTk1N1J3aGIycE1MOFAxT2lURHJ5WXZiZFBVU1FhS3FpSEhvREM3Ul9xSA?oc=5>

### Disney: The Critical Netflix Lesson (Rating Upgrade)
- Summary: Analyst upgrade highlights Disney's streaming strategy, suggesting growth potential.
- Date: 2026-12-09 | Impact: high | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNckxDd3BGNUFnYUQxSFMtTFJxWkNYcThDanE5YUJOWkFrWTQ1V1ZNMkdZQm4yZUdUcWxITHJZU2pFVGV5aTM3TmM0a3pUanRJd2Z5WjVOUV9lVFZhWjFKMVpVRl9WZ3JfVGVqSHpqUHJQVm95UU4wekZCYjRFcFpTbGUxT2p6RU50dXpFM19FYWdGZ3FZ?oc=5>

### Is Disney (DIS) a Buy as Wall Street Analysts Look Optimistic?
- Summary: Wall Street analysts express optimism about Disney, suggesting a potential buying opportunity.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxQQk1lam5VQUZTLTRqdWlrMWhzQjR6OEUxNGU0eEplZ3ZkRVdYVVh6R1pheGZjX3dmbHlCbDVKbkExYUJsOWQyZGJCZ1ZURUZzb2pWU3FlS3V2NW03S3RDZzJFU19FczQ2emtZVWlKMlpOS2l1eUhaanVrSDNHTnBUMU5RTnFPMHV1X1VhSVZhckJvLWlWbWc?oc=5>

### Disney (DIS) Stock May Look Fully Valued As Streaming App Merger Lands
- Summary: Merger may boost Disney's streaming valuation, indicating potential upside.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxQRzZNWU5pVlFxUlVPVGpZVHRpNzFaSTNWUHczZzlwaXFBZm4zNWxzMk5tdkg0VUtlUndiYmliSFAwWmRibWIyLW1PazIxYjdyYU1fTFdZZU5oMHk3UHF2U2VTQlhEQlJBbzVieXdPclY1RXhqZjhsYUs1SS1Cb1I2YVk1Zkg5MVdsaWRhSldZZlpEay1OSG5sSUdIR002ZjJYUUdMeHhwSHBTS1ZBYnlHYnZXd2pITmN0Uzdkb1RsWVIxd9IBxwFBVV95cUxQQmNabXZkOGFKcndscHFJbEkwaHJvX08xVW1jb2FGaURHX20yMENvSWY5dGRxQzRBbzk2a05jNFN6dWg1Wm9NV1UwVkktbFRWLVlzR0tsdUxCbnp3OVhSVldCQThHdURNTGpmQlhYbG9DM05INzVscHROVXpIa0l4SHpjR1Y3aTV0Unh2ZHBYamNHYmxyNDk4RlBLaHkzUTdHSkNhWVg0TmlwcFdRTlZnUTl2YW96R2JHWDlOM1JRLVJLTlE3M2hB?oc=5>

### The Walt Disney Company Names Jennifer Prince Its First Head of Commercial Partnerships
- Summary: Disney appoints Jennifer Prince as first head of commercial partnerships, signaling a strategic push into new partnership opportunities.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxOUzNMelZVVlp3ay1ERlE1WW5WRWtNLWlaQlRjUzFybU55M1E2aG4yQ0otNTlVNlFqMlljMjY3dlc5TUlQZUMybVVKM2FMUGJDN0ZQbTBqMnl3RjhObVVBNzR4MXBZTVFvbTFkRnZZb0hXTWthTDA0MjcyZVFyTHo2Y09OVEpnRjMzMzdQbWJ3T1AzTGVJNUt0TndwRk81WjJzd2xmZW5n?oc=5>

### Disney's New CEO Is Outrunning Eisner and Iger. Is It Real?
- Summary: Disney announces a new CEO, signaling leadership change and potential strategic shift.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPdEJiR0k0NjVibFNWcG5CUGtqQ0VZZE8wVXJoSjhUVHNlVHlsWnB6R3AxQ2ZQUXlKdlk2akRKU20yZDhTSkhSQVJySnFVTUJBaXlZUVg2UUVONkJWU2JWQ1hobUNvdTFTN25TSW9ONkpRci1RdjRxcjA2TWpDMGp5TXZQcTFUcWd5M3V3cUJ4V3RnNTFaU3hlNDBUMC1VMkt1?oc=5>

### The Walt Disney Company to Host an Investor Event on May 19, 2027
- Summary: Disney will hold an investor event to discuss future plans and financial outlook.
- Date: 2026-12-14 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQUnNuZjd5TDJYMm0yTDNiNUhIWE9BTHFwdXozeGIydnlVaDNLbGtESjZIMnJPaUx3Z0lwWEhVWnhWaVZwcTZYX2hxUE5NOUpIX3N3ME5oc05VMldtRlh3TF8ySEo5TEJDWmRtVFpNRnpBQnJBR3k0ZFBDU2M0RHh1RThwS1BxV0UxNUVwWmNkVWlJblg4Mmx5VldOYw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **DIS** | **23.31** | **2.04** | **12.15** | **15.50** | **224,170,344,448.00 USD** | **20.18** |
| NFLX | 16.85 | 8.18 | 15.87 | 11.80 | 239,419,342,848.00 USD | -37.59 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| PSKY | N/A | 0.93 | 7.95 | 0.90 | 10,992,190,464.00 USD | N/A |

Peers fetched as_of: 2026-12-14; DIS reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-14

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-17
- Revenue (latest available single quarter): 25,248,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 2,638,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1744489/000174448926000066/dis-20261003.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimwFBVV95cUxQdmhPd2xCc1hnQWVGVUFITXFHdnViVG5QM2Rob2tsb184X2xqRGxsWDVUR0lES1lmc3ktZ1piUE1adHB1Wkg1TnJEUjJuUEE1U2FYbVNkOEhHR0ZoUnBYQkJ2RXhLYzROeU9lM01iLTU0ellDRThxUmQ2VGUzYmJ5eVFGZURqeVQzWlU3dXlqOVV6M3pidURRVk1VMA?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQZElGVkw2bTBfOW81Y2RDSFp0b1FUV2FCeU1qOGdTVGtQVkVJVUlhbUx4TUc4b0dET1NZR1lTV1B0VDBocUJXdE5ZTlI2cnRtMFJ6cVQ4N1hia1NBaFZmSjJiaUl5ZGQ5T2g1a0FxdEFEZFV2QUpsYlM3VkljWGNSbDhYbmhnUUt3WTI2azFPVk5mSEdJMDNB?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPdXVWaE1qRm9LdXVOUkcwdGhwN2h3dC0tSGxPZUZKUUJrSlhiYkh6ZlhZMC1IajdjZUIxSng5Wk1VREVCakFWbUZIS0YwdDA1UWo5eGJRRFJqV2NVejFvRUlYWWFnc2k4MzdGeE5MNjd0QnhCcUxzYTFHQnRrak1fdkxtMDduY2ZGYU5uMVVn?oc=5
- https://news.google.com/rss/articles/CBMi4AFBVV95cUxOZmx6UXE2YnlPeEJKck95Sjd1N0xQUFhWd2s2UHZ5d3dUaFdkbDFGcjhfeW5SMGRuMzA4VWZxWWpGUlJ3ZXpMUXBHaU5KWng0VnBJT0M1MUxoU2ZFaG9xWlR4SUh2dm54TG9sLXBIUHpoclBOSUxKa0NqY083UlR2U003R3ZxWkc4UnluTGtnQlJSUTExQThJeVR0SEtlWnByel92ZWFOSGozdDNOZ01fcWk3b1lfdVRWa1Zzai13TEtwZWZTWFRJelRLVVVZSmhjbmRxUFVUYTYybFhWUXZZTw?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQUGJmRFJweDRQWEczTnBqMFZZT3A4ZS1lY3NUa01oOUZPZm9BVjRXd2lUWmtUUlNNMlpUUHhIMzkxYUJncjhhcHd3bUx2VlM1b2ptbWpXVUVYbGZDOEtwMS1JY21xaEdQTG9UeEl3VTk1N1J3aGIycE1MOFAxT2lURHJ5WXZiZFBVU1FhS3FpSEhvREM3Ul9xSA?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNckxDd3BGNUFnYUQxSFMtTFJxWkNYcThDanE5YUJOWkFrWTQ1V1ZNMkdZQm4yZUdUcWxITHJZU2pFVGV5aTM3TmM0a3pUanRJd2Z5WjVOUV9lVFZhWjFKMVpVRl9WZ3JfVGVqSHpqUHJQVm95UU4wekZCYjRFcFpTbGUxT2p6RU50dXpFM19FYWdGZ3FZ?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxQQk1lam5VQUZTLTRqdWlrMWhzQjR6OEUxNGU0eEplZ3ZkRVdYVVh6R1pheGZjX3dmbHlCbDVKbkExYUJsOWQyZGJCZ1ZURUZzb2pWU3FlS3V2NW03S3RDZzJFU19FczQ2emtZVWlKMlpOS2l1eUhaanVrSDNHTnBUMU5RTnFPMHV1X1VhSVZhckJvLWlWbWc?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxQRzZNWU5pVlFxUlVPVGpZVHRpNzFaSTNWUHczZzlwaXFBZm4zNWxzMk5tdkg0VUtlUndiYmliSFAwWmRibWIyLW1PazIxYjdyYU1fTFdZZU5oMHk3UHF2U2VTQlhEQlJBbzVieXdPclY1RXhqZjhsYUs1SS1Cb1I2YVk1Zkg5MVdsaWRhSldZZlpEay1OSG5sSUdIR002ZjJYUUdMeHhwSHBTS1ZBYnlHYnZXd2pITmN0Uzdkb1RsWVIxd9IBxwFBVV95cUxQQmNabXZkOGFKcndscHFJbEkwaHJvX08xVW1jb2FGaURHX20yMENvSWY5dGRxQzRBbzk2a05jNFN6dWg1Wm9NV1UwVkktbFRWLVlzR0tsdUxCbnp3OVhSVldCQThHdURNTGpmQlhYbG9DM05INzVscHROVXpIa0l4SHpjR1Y3aTV0Unh2ZHBYamNHYmxyNDk4RlBLaHkzUTdHSkNhWVg0TmlwcFdRTlZnUTl2YW96R2JHWDlOM1JRLVJLTlE3M2hB?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxOUzNMelZVVlp3ay1ERlE1WW5WRWtNLWlaQlRjUzFybU55M1E2aG4yQ0otNTlVNlFqMlljMjY3dlc5TUlQZUMybVVKM2FMUGJDN0ZQbTBqMnl3RjhObVVBNzR4MXBZTVFvbTFkRnZZb0hXTWthTDA0MjcyZVFyTHo2Y09OVEpnRjMzMzdQbWJ3T1AzTGVJNUt0TndwRk81WjJzd2xmZW5n?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPdEJiR0k0NjVibFNWcG5CUGtqQ0VZZE8wVXJoSjhUVHNlVHlsWnB6R3AxQ2ZQUXlKdlk2akRKU20yZDhTSkhSQVJySnFVTUJBaXlZUVg2UUVONkJWU2JWQ1hobUNvdTFTN25TSW9ONkpRci1RdjRxcjA2TWpDMGp5TXZQcTFUcWd5M3V3cUJ4V3RnNTFaU3hlNDBUMC1VMkt1?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQUnNuZjd5TDJYMm0yTDNiNUhIWE9BTHFwdXozeGIydnlVaDNLbGtESjZIMnJPaUx3Z0lwWEhVWnhWaVZwcTZYX2hxUE5NOUpIX3N3ME5oc05VMldtRlh3TF8ySEo5TEJDWmRtVFpNRnpBQnJBR3k0ZFBDU2M0RHh1RThwS1BxV0UxNUVwWmNkVWlJblg4Mmx5VldOYw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
