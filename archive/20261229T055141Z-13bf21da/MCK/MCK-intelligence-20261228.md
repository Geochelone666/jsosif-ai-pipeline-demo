# MCK Intelligence Report

- ticker: **MCK**
- Report as_of: **2026-12-28**
- Market data as_of: **2026-12-28**
- Quant sources: https://finance.yahoo.com/quote/MCK/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MCK/key-statistics/
- AI analysis snapshot as_of: **2026-12-28**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-29T06:11:00.265487+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 12, 'rule': 2, 'ai': 3, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261228T044133Z-a31ac896/MCK** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 12 unique headlines; 9 named publishers; 0 exact duplicates; 12 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-21

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1098.5000 |
| Return 1D (%) | 0.5161 |
| Return 1W (%) | 3.7260 |
| Return 1M (%) | 2.2126 |
| Return YTD (%) | 34.4355 |
| Return 1Y (%) | 33.1419 |
| Annualized volatility (%) | 31.7267 |
| Beta vs SPY | -0.2066 |
| Max drawdown (%) | -27.1691 |
| Sharpe (rf=0) | 1.0553 |
| Downside deviation (rf=0, %) | 18.0870 |
| Sortino (rf=0) | 1.8511 |
| Historical VaR 95% (1D, %) | 2.5339 |
| Historical ES 95% (1D, %) | 3.5520 |
| Correlation vs SPY | -0.1034 |
| Tracking error vs SPY (%) | 36.9194 |
| P/E (trailing) | 28.33 |
| P/B | -31.95 |
| EV/EBITDA | 18.41 |
| Revenue growth (%) | 7.60 |
| Forward P/E (estimate) | 20.90 |
| Gross margin (%) | 3.65 |
| Operating margin (%) | 1.59 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 5.84 |
| MA50 | 1051.4649 |
| Close vs MA50 (%) | 4.4733 |
| MA200 | 892.2810 |
| Close vs MA200 (%) | 23.1114 |
| RSI (14, Wilder) | 62.5379 |
| MACD (12,26) | 9.2556 |
| MACD signal (9) | 7.0343 |
| MACD histogram | 2.2214 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MCK': 311, 'SPY': 311}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1098.5000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.5161 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.7260 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.2126 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 34.4355 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 33.1419 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.7267 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 18.0870 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.8511 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5339 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.5520 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1034 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.9194 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.2066 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.1691 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0553 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 20.9020 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 3.6530 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 1.5900 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 5.8367 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 28.3338 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 62.5379 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.2214 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 4.4733 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 23.1114 -> Clearly above the moving-average trend level.

## TAILWINDS

### McKesson Stock Climbs Over 33% YTD: What's Driving the Rally?
- Summary: McKesson Stock Climbs Over 33% YTD: What's Driving the Rally?
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQTmZQd1NVRWJWQlBlekN3LXlvYzNzRC1FSEV1QThkbFZpZVlTMDYzSTN1QlNTaDRmc3d4RTlmZ3V6UHhUR2RTWDRhTTJfVkp1YmVXSm4yLUs2TTFRZXdQdGlfeDRKSkNYS2twQ25jU0E5RGx4Y1pXT1JkaU9UV2JZQkY3alpqVGxfVkZFWUdB?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### McKesson Sets Fiscal Q3 2027 Earnings Release for Feb. 3
- Summary: McKesson Sets Fiscal Q3 2027 Earnings Release for Feb. 3
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxNVVNyaXRHVWt3T01LNTBHZzVsSmlycWxiNDIteXJtWlkzQktiWUJncGZ0LVJTbC1uOHI4MzBzdHh0Z2lDSmdEV1JwaC1OcXVnUV9mLWc3RURGeXpQUmJFUXBvUnlDZW5rY0dFS1BBbUJWNUdZQklOQUtrY1RnS1Y4dkp2NlZKRlJDYk9ibGtGZGtOdUFDXzBMRHFuM01UZFpQZ0JCeGI5akNqWVZTSnp0TEJ3dExDdngxMVY0SA?oc=5>

### McKesson Corporation (MCK) is Attracting Investor Attention: Here is What You Should Know
- Summary: McKesson draws investor interest, highlighting key company insights and potential opportunities.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxNeWxlVmdhaklhazI5R3RJZUFvZDR2Z1dZenBlLXVDc0F3YUVmYW82aUhKZWo4RFBuRXJmT1hIV1BnYWJuOGhodW5DM3FLdFU5dWdaZy1TWFAtX0lpaHAyRnlob0ZBUVB4VDV3TmdwektDbWxSTHFVU0FrV2xJamFQSzVtSkpnYWtvMVlwYmxpcTFnVThrWDZUeFgxNTM5ekxhRndUcnBWQ0pSejdHZ1E?oc=5>

### McKesson (MCK) Gains As Market Dips: What You Should Know
- Summary: McKesson shares rise as broader market falls.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNcGxYMnYxaWd2dVZCcU02VW5SZm83ajN3X3BhY2NWQTk3T19TS1FqY0hZZE9LWVo0dlBuNldTQlNUOVJlTVRGVmV3eDNBRTQtU2gxTThNd3FDVVl0bnNzU09tM3RWQXJheGt3N1E1cUVhUDYxRWpvVlpLbmdJV1ZQTzlLMU1hTnJqWjRzN19TUkd3REN4aWRseFRqdw?oc=5>

## RISKS

### Antitrust Lawsuit Might Change The Case For Investing In McKesson Stock (MCK)
- Summary: An antitrust lawsuit could alter investment prospects for McKesson, potentially affecting its market position and shareholder value.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxOT1c2NU9NV0ZkVUttblV1VVB3eDhhV0oyanJZaVJvYThkNU5QcGt6SWNBRWFSblNzaWtVNk4tUG96VXd0Skl0R3FsQldyTHVHNHZKM2UtbTZNUC0wRTg4UjgtTXVnX0dzXzFZdlpYOVFmV3lieGZJQ2lJeXJBckIwTUFpeWJpdVNqbXgyQnhYbXpkeVk2ZjJWRWFSRVctcVpkWWRLMDhCYVBxd1N4anZyZFd3d3JBWHQ3cnFEMW1KTGd6RWRD0gHKAUFVX3lxTE9rS3JldWpRUGtCRUNmTF9PYTA3MjdxS1YxRVphSUl6WFdKb1RRSUZWU0MxeThTeXY4Tm5qSTFFbTJ0a3RmZXdFMGJYbGVMMDdrSU1CTFdzUldramdmS3ZYRmJ1STE1REVPSUdMd18ySGJuUkJmalU5RF9adC12ZVV4eUxBOWVUby1YS29LRm5pWWdUblNDOHVHZ1hRUlVfQVJlZDFIOUNNMmNMZEVpTjNESTU1V3A3STBuRHRlYU5YYlNxejlsclJkTWc?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MCK** | **28.33** | **-31.95** | **18.41** | **7.60** | **126,829,142,016.00 USD** | **33.14** |
| COR | 20.35 | 19.99 | 13.66 | 5.50 | 69,557,149,696.00 USD | 7.97 |
| CAH | 36.19 | -21.46 | 15.58 | 5.50 | 64,665,100,288.00 USD | 35.59 |
| CNC | 22.11 | 1.43 | 5.10 | 0.20 | 31,857,625,088.00 USD | 58.85 |

Peers fetched as_of: 2026-12-28; MCK reuses existing data (market data as_of: 2026-12-28); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-28

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 29,980,000,000.00 USD; period 2011-04-01/2011-06-30; fiscal year/reporting period 2011/Q1
- Net income (latest available single quarter): 1,218,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2027/Q2
- SEC link: https://www.sec.gov/Archives/edgar/data/927653/000092765326000281/mck-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMijgFBVV95cUxQTmZQd1NVRWJWQlBlekN3LXlvYzNzRC1FSEV1QThkbFZpZVlTMDYzSTN1QlNTaDRmc3d4RTlmZ3V6UHhUR2RTWDRhTTJfVkp1YmVXSm4yLUs2TTFRZXdQdGlfeDRKSkNYS2twQ25jU0E5RGx4Y1pXT1JkaU9UV2JZQkY3alpqVGxfVkZFWUdB?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxNVVNyaXRHVWt3T01LNTBHZzVsSmlycWxiNDIteXJtWlkzQktiWUJncGZ0LVJTbC1uOHI4MzBzdHh0Z2lDSmdEV1JwaC1OcXVnUV9mLWc3RURGeXpQUmJFUXBvUnlDZW5rY0dFS1BBbUJWNUdZQklOQUtrY1RnS1Y4dkp2NlZKRlJDYk9ibGtGZGtOdUFDXzBMRHFuM01UZFpQZ0JCeGI5akNqWVZTSnp0TEJ3dExDdngxMVY0SA?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxNeWxlVmdhaklhazI5R3RJZUFvZDR2Z1dZenBlLXVDc0F3YUVmYW82aUhKZWo4RFBuRXJmT1hIV1BnYWJuOGhodW5DM3FLdFU5dWdaZy1TWFAtX0lpaHAyRnlob0ZBUVB4VDV3TmdwektDbWxSTHFVU0FrV2xJamFQSzVtSkpnYWtvMVlwYmxpcTFnVThrWDZUeFgxNTM5ekxhRndUcnBWQ0pSejdHZ1E?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNcGxYMnYxaWd2dVZCcU02VW5SZm83ajN3X3BhY2NWQTk3T19TS1FqY0hZZE9LWVo0dlBuNldTQlNUOVJlTVRGVmV3eDNBRTQtU2gxTThNd3FDVVl0bnNzU09tM3RWQXJheGt3N1E1cUVhUDYxRWpvVlpLbmdJV1ZQTzlLMU1hTnJqWjRzN19TUkd3REN4aWRseFRqdw?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxOT1c2NU9NV0ZkVUttblV1VVB3eDhhV0oyanJZaVJvYThkNU5QcGt6SWNBRWFSblNzaWtVNk4tUG96VXd0Skl0R3FsQldyTHVHNHZKM2UtbTZNUC0wRTg4UjgtTXVnX0dzXzFZdlpYOVFmV3lieGZJQ2lJeXJBckIwTUFpeWJpdVNqbXgyQnhYbXpkeVk2ZjJWRWFSRVctcVpkWWRLMDhCYVBxd1N4anZyZFd3d3JBWHQ3cnFEMW1KTGd6RWRD0gHKAUFVX3lxTE9rS3JldWpRUGtCRUNmTF9PYTA3MjdxS1YxRVphSUl6WFdKb1RRSUZWU0MxeThTeXY4Tm5qSTFFbTJ0a3RmZXdFMGJYbGVMMDdrSU1CTFdzUldramdmS3ZYRmJ1STE1REVPSUdMd18ySGJuUkJmalU5RF9adC12ZVV4eUxBOWVUby1YS29LRm5pWWdUblNDOHVHZ1hRUlVfQVJlZDFIOUNNMmNMZEVpTjNESTU1V3A3STBuRHRlYU5YYlNxejlsclJkTWc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
