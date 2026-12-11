# PFE Intelligence Report

- ticker: **PFE**
- Report as_of: **2026-12-10**
- Market data as_of: **2026-12-10**
- Quant sources: https://finance.yahoo.com/quote/PFE/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PFE/key-statistics/
- AI analysis snapshot as_of: **2026-12-10**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-11T13:46:37.446975+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 12, 'rule': 5, 'ai': 4, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261210T125231Z-f6e71cad/PFE** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 12 unique headlines; 10 named publishers; 0 exact duplicates; 12 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-04

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 28.0500 |
| Return 1D (%) | -1.1280 |
| Return 1W (%) | -0.9534 |
| Return 1M (%) | -4.4619 |
| Return YTD (%) | 20.1947 |
| Return 1Y (%) | 16.0919 |
| Annualized volatility (%) | 21.0029 |
| Beta vs SPY | 0.1880 |
| Max drawdown (%) | -15.7243 |
| Sharpe (rf=0) | 0.8179 |
| Downside deviation (rf=0, %) | 13.8347 |
| Sortino (rf=0) | 1.2416 |
| Historical VaR 95% (1D, %) | 2.0116 |
| Historical ES 95% (1D, %) | 2.6076 |
| Correlation vs SPY | 0.1378 |
| Tracking error vs SPY (%) | 24.2721 |
| P/E (trailing) | 40.65 |
| P/B | 1.80 |
| EV/EBITDA | 8.39 |
| Revenue growth (%) | -0.40 |
| Forward P/E (estimate) | 9.53 |
| Gross margin (%) | 74.90 |
| Operating margin (%) | 29.07 |
| Return on equity (%) | 4.47 |
| Free cash flow yield (%) | 8.14 |
| MA50 | 28.6945 |
| Close vs MA50 (%) | -2.2460 |
| MA200 | 26.4297 |
| Close vs MA200 (%) | 6.1308 |
| RSI (14, Wilder) | 43.2574 |
| MACD (12,26) | -0.0908 |
| MACD signal (9) | -0.0926 |
| MACD histogram | 0.0018 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PFE': 300, 'SPY': 300}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 28.0500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.1280 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.9534 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.4619 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 20.1947 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 16.0919 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 21.0029 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.8347 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.2416 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0116 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6076 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1378 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.2721 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1880 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.7243 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.8179 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 9.5269 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.8980 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 29.0660 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 4.4680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 8.1354 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 40.6522 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 43.2574 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0018 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.2460 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 6.1308 -> Clearly above the moving-average trend level.

## TAILWINDS

### Pfizer, GSK, Astra, Novartis upgraded as HSBC previews healthcare in 2027
- Summary: Pfizer, GSK, Astra, Novartis upgraded as HSBC previews healthcare in 2027
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxOOTY0bkRGdHNCWEFPS2JHMWxjSXNzaG5INzlLWTNUWDJrME96ZGE1TjVwWnlndUQtWTFUN2syXzlNbUwySlNqS3FJbWVtRTN2WV9TZnlXdmxuSlltS2tjVHkyZ3RDelhtMWEwU1dPNF9UMERrNUR5cV9tc3BCTEVIZE4tdXlTbHFT?oc=5>

### Pfizer Is Up 12% in a Year After Raising Its Guidance. Is It a Buy Before Its 2027 Outlook?
- Summary: Pfizer Is Up 12% in a Year After Raising Its Guidance. Is It a Buy Before Its 2027 Outlook?
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxOa2cyUGVRYmJnSy1acEx5T1k1ZzdPZnZPX2ZSZm1fQ2o5cDlRLThKUU9SR1RGRlBkQ2cxZHR1UUhYYmR4ZElOTmJMQk5XWmtjNTZXWDZBa3lBZ29DT2FDMnVYUldGT3hTWHlGbkJrdGtnazFUQlhnTWJpVk5hckxfSWV5WXVpOXNZN0hwellQY3pHU3Y2aG9xTy0tT3Q0OUh0dWg5MkpUYlZBaDFCYUY5SUw3Z2o?oc=5>

### Pfizer (PFE) Stock on Friday: Rises 1.91%, Up 1.2% in Five Sessions
- Summary: Pfizer (PFE) Stock on Friday: Rises 1.91%, Up 1.2% in Five Sessions
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxPbDhFMGNsRWlmRFV6QmlQVmhQX0NPV0FzdjhwTkdGZ3U3OWVmN1QwYktTUjlXQnByT0Z6ZjhtNjRBVHU3SXRzWmRRLU9hQ0d3UzFhcXA2T2o0dlBQUHR4TjlNc2F1WUNORGZic3FUWmxjNjBIcUxqMktfSlU4dU0xS1BNTS0xRzA1V2hvODhCYWhXWlpwd0t6ZkNyc1RCTVpPaUE?oc=5>

### Pfizer upgraded by HSBC Securities with a new price target
- Summary: Pfizer upgraded by HSBC Securities with a new price target
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNQTc4RUF6YThLZEY3OW5VZ0o1QXpGemk5NTB4N0hLT1lZZjM5ZWh6MFlfSzB0WkZhS3c0ZUhubGY3ZDFvMmU4eEhZNzh2bW5GSC1mcC14U0tyR2hTLXNUQVV1YVNjbm1FWkhFOUpuUGhudUd2OWJoN3RTRkVua3BCXzBjWFoxazlXRmt4MngwOW1DZEdhT2lpejU1YlBRdk9sT2d3?oc=5>

### Pfizer Stock in Focus After Analyst Upgrade: What’s Happening?
- Summary: Analyst upgrade boosts investor confidence, potentially lifting Pfizer shares.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxNbDNnbVlWS1d3Y01ZalZEWVZ3SkhSV2NYakpCcWc4RjdQSUJjR0E2eTNqMlowcUZXVDdPdzhIamQyQUpwWDVXOHV1OUM0Z2V6THJuR3QtYS1WenppUk1MbUNFdTViTjRhcWNMdHRHUTdXN1ZIY0xZbkE2QkRDYzFROE5GbzJzbzk1OGs0RDYyYVJGNkVUUXYzMGpEU1ZLTmtvYkEwdVhoOERxU0Nhcjh2TGJ5MWpHeXZ5UGpIdA?oc=5>

## HEADWINDS

### Pfizer (PFE) Stock Slides as Market Rises: Facts to Know Before You Trade
- Summary: Despite market gains, Pfizer shares fell, raising concerns about company performance.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3wFBVV95cUxPZXNUYWJxZ2RsVTJXN0JqSFdPQmw0VV91ZHpOSmJEbjBTYm9RdWhqWlR3NzFLWmZ3Q25mcDV0d19NamJ5NmltQkhPWW0tNHFwSEVPcm41V0lualFNTkxkNk9qVmR2UWlqMWlTbS16V3EzWW13Uzl2VE1xR2VVdTVmWjlLVVlhbTNWWjZKWVh1R1FqbjhUWmIxWHpnQ2hYamVPWDFhRzhEb29hMWJydGdZTmJDc1VXTnRtTlFxQWZsNFVqRGlXa2o0ZVNtWEVHMFNrZzBSQVRkcnJXNlBzaWlj?oc=5>

## CATALYSTS

### Pfizer Declares $0.43 per Share Q1 2027 Dividend
- Summary: Pfizer Declares $0.43 per Share Q1 2027 Dividend
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQejk0SV9TbGRsb2lMQUpuM2xLWjd5VUxJQWYzc2REOVRvNWVHLTIzdjc3OEUzRm1WTmp0bi1uTjFxdENlMFZXc05aWU9VVDd3bnZtVEVfZHdyVUtwVC1aRXhpZS1PdjF5WFpnQ01qZmZmN25GQXlON0VMTm5mbWhmc2lIaVRkaFl1UmxjQkx5dGNlQQ?oc=5>

### The public can tune in as Pfizer discusses its 2027 financial outlook
- Summary: Pfizer will present its 2027 financial outlook, providing guidance on future earnings and strategic direction.
- Date: 2026-12-08 | Impact: medium | Horizon: long | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxQT2VUUi1Qb1VPQVdvaFFLNkFJRnVETDF6dW5RWUxSbm1wdDJULWJwdElwTnBkUWN5LVZvOUxKcUZwdmw4a3hyOTc0dlJMTXliTkw1cnZ3ZnoyeTlhaGhUcmVRTXk3bm01TXp1ZF9SZ1dmSWtYNzBMT1d6VE41TVNOX25rLUx4eHhRWWlYZWZsY1F1aXdWNHBpbUs1dW1OV3prci05TW5YZ0JkTi1hTlFhNm1wZ25INUdjcFVDTA?oc=5>

### Will FDA Vitiligo Filing Change Pfizer (PFE) Stock Narrative
- Summary: Pfizer’s FDA filing for a vitiligo treatment could alter investor perception of its drug pipeline and market potential.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxONmE0M1d1WGM1T3NHcEZiOFItZTI4RHZvNkdfell5LXZSUVRFTWwyMkpZdVFOaDg4VDNLOU1ldHcyNFhhSmx0Tzd4Tk84TmJsUHFqN3ZTVnAtWFFMR1dDZEhwRFR0WTNHa0N0WDRva013NG44dnJucTBWb2FlajMyT0tiMUw1Qko0TlM2a2c5bUkwMVdocjVJUTNjeWh3N2pNS0JNdEZTbHdGekVNekpOdERHbXpWZDVMSm5WcExKTDJyeEh5TXl2WGdGQXM4a04z0gHWAUFVX3lxTE0tVy15N0w3emh4eWhzdzY3VW1pU0NRdHJYWXdELUd6QUhnMkpvNVFfejJHNkFYYnhsZThnMGdfbHVzS3F2aFZWdXc5NVFsNGc4eTZZYWxWdHFJcVZNX3F0dExKQnNmeFJMb0N3V3pTeFg5dUV0dU5tZF9fTDdWR0puUm1VNlJIUHlXTUV2YU95cUJEamR6VWJuR0xJYm9jZlo4TElkdmRud2I1cHJITDcwckxFMUdwMWtLNHBNS3JOZUxwc05NTzZiTGFrSTRDbnlYQlJpNHc?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PFE** | **40.65** | **1.80** | **8.39** | **-0.40** | **159,880,888,320.00 USD** | **16.09** |
| MRK | 139.48 | 7.66 | 13.16 | 4.70 | 343,852,449,792.00 USD | 47.08 |
| JNJ | 39.03 | 7.59 | 18.74 | 5.90 | 619,136,155,648.00 USD | 27.16 |
| LLY | 44.47 | 30.32 | 27.21 | 38.60 | 1,220,302,864,384.00 USD | 38.71 |

Peers fetched as_of: 2026-12-10; PFE reuses existing data (market data as_of: 2026-12-10); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-10

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 16,583,000,000.00 USD; period 2026-06-29/2026-09-27; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,242,000,000.00 USD; period 2026-06-29/2026-09-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/78003/000007800326000127/pfe-20260927.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiiAFBVV95cUxOOTY0bkRGdHNCWEFPS2JHMWxjSXNzaG5INzlLWTNUWDJrME96ZGE1TjVwWnlndUQtWTFUN2syXzlNbUwySlNqS3FJbWVtRTN2WV9TZnlXdmxuSlltS2tjVHkyZ3RDelhtMWEwU1dPNF9UMERrNUR5cV9tc3BCTEVIZE4tdXlTbHFT?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxOa2cyUGVRYmJnSy1acEx5T1k1ZzdPZnZPX2ZSZm1fQ2o5cDlRLThKUU9SR1RGRlBkQ2cxZHR1UUhYYmR4ZElOTmJMQk5XWmtjNTZXWDZBa3lBZ29DT2FDMnVYUldGT3hTWHlGbkJrdGtnazFUQlhnTWJpVk5hckxfSWV5WXVpOXNZN0hwellQY3pHU3Y2aG9xTy0tT3Q0OUh0dWg5MkpUYlZBaDFCYUY5SUw3Z2o?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxPbDhFMGNsRWlmRFV6QmlQVmhQX0NPV0FzdjhwTkdGZ3U3OWVmN1QwYktTUjlXQnByT0Z6ZjhtNjRBVHU3SXRzWmRRLU9hQ0d3UzFhcXA2T2o0dlBQUHR4TjlNc2F1WUNORGZic3FUWmxjNjBIcUxqMktfSlU4dU0xS1BNTS0xRzA1V2hvODhCYWhXWlpwd0t6ZkNyc1RCTVpPaUE?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNQTc4RUF6YThLZEY3OW5VZ0o1QXpGemk5NTB4N0hLT1lZZjM5ZWh6MFlfSzB0WkZhS3c0ZUhubGY3ZDFvMmU4eEhZNzh2bW5GSC1mcC14U0tyR2hTLXNUQVV1YVNjbm1FWkhFOUpuUGhudUd2OWJoN3RTRkVua3BCXzBjWFoxazlXRmt4MngwOW1DZEdhT2lpejU1YlBRdk9sT2d3?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxNbDNnbVlWS1d3Y01ZalZEWVZ3SkhSV2NYakpCcWc4RjdQSUJjR0E2eTNqMlowcUZXVDdPdzhIamQyQUpwWDVXOHV1OUM0Z2V6THJuR3QtYS1WenppUk1MbUNFdTViTjRhcWNMdHRHUTdXN1ZIY0xZbkE2QkRDYzFROE5GbzJzbzk1OGs0RDYyYVJGNkVUUXYzMGpEU1ZLTmtvYkEwdVhoOERxU0Nhcjh2TGJ5MWpHeXZ5UGpIdA?oc=5
- https://news.google.com/rss/articles/CBMi3wFBVV95cUxPZXNUYWJxZ2RsVTJXN0JqSFdPQmw0VV91ZHpOSmJEbjBTYm9RdWhqWlR3NzFLWmZ3Q25mcDV0d19NamJ5NmltQkhPWW0tNHFwSEVPcm41V0lualFNTkxkNk9qVmR2UWlqMWlTbS16V3EzWW13Uzl2VE1xR2VVdTVmWjlLVVlhbTNWWjZKWVh1R1FqbjhUWmIxWHpnQ2hYamVPWDFhRzhEb29hMWJydGdZTmJDc1VXTnRtTlFxQWZsNFVqRGlXa2o0ZVNtWEVHMFNrZzBSQVRkcnJXNlBzaWlj?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQejk0SV9TbGRsb2lMQUpuM2xLWjd5VUxJQWYzc2REOVRvNWVHLTIzdjc3OEUzRm1WTmp0bi1uTjFxdENlMFZXc05aWU9VVDd3bnZtVEVfZHdyVUtwVC1aRXhpZS1PdjF5WFpnQ01qZmZmN25GQXlON0VMTm5mbWhmc2lIaVRkaFl1UmxjQkx5dGNlQQ?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxQT2VUUi1Qb1VPQVdvaFFLNkFJRnVETDF6dW5RWUxSbm1wdDJULWJwdElwTnBkUWN5LVZvOUxKcUZwdmw4a3hyOTc0dlJMTXliTkw1cnZ3ZnoyeTlhaGhUcmVRTXk3bm01TXp1ZF9SZ1dmSWtYNzBMT1d6VE41TVNOX25rLUx4eHhRWWlYZWZsY1F1aXdWNHBpbUs1dW1OV3prci05TW5YZ0JkTi1hTlFhNm1wZ25INUdjcFVDTA?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxONmE0M1d1WGM1T3NHcEZiOFItZTI4RHZvNkdfell5LXZSUVRFTWwyMkpZdVFOaDg4VDNLOU1ldHcyNFhhSmx0Tzd4Tk84TmJsUHFqN3ZTVnAtWFFMR1dDZEhwRFR0WTNHa0N0WDRva013NG44dnJucTBWb2FlajMyT0tiMUw1Qko0TlM2a2c5bUkwMVdocjVJUTNjeWh3N2pNS0JNdEZTbHdGekVNekpOdERHbXpWZDVMSm5WcExKTDJyeEh5TXl2WGdGQXM4a04z0gHWAUFVX3lxTE0tVy15N0w3emh4eWhzdzY3VW1pU0NRdHJYWXdELUd6QUhnMkpvNVFfejJHNkFYYnhsZThnMGdfbHVzS3F2aFZWdXc5NVFsNGc4eTZZYWxWdHFJcVZNX3F0dExKQnNmeFJMb0N3V3pTeFg5dUV0dU5tZF9fTDdWR0puUm1VNlJIUHlXTUV2YU95cUJEamR6VWJuR0xJYm9jZlo4TElkdmRud2I1cHJITDcwckxFMUdwMWtLNHBNS3JOZUxwc05NTzZiTGFrSTRDbnlYQlJpNHc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
