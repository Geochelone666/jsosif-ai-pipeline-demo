# COST Intelligence Report

- ticker: **COST**
- Report as_of: **2026-12-29**
- Market data as_of: **2026-12-29**
- Quant sources: https://finance.yahoo.com/quote/COST/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/COST/key-statistics/
- AI analysis snapshot as_of: **2026-12-29**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-30T05:02:51.673870+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 15, 'rule': 1, 'ai': 7, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261229T055141Z-13bf21da/COST** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 15 unique headlines; 10 named publishers; 1 exact duplicates; 15 HTTPS source links; largest publisher share 26.67%; oldest publication 2026-12-22

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1056.8300 |
| Return 1D (%) | 0.3561 |
| Return 1W (%) | 0.8714 |
| Return 1M (%) | -3.7329 |
| Return YTD (%) | 26.7397 |
| Return 1Y (%) | 25.9364 |
| Annualized volatility (%) | 20.3295 |
| Beta vs SPY | -0.1058 |
| Max drawdown (%) | -18.1993 |
| Sharpe (rf=0) | 1.2406 |
| Downside deviation (rf=0, %) | 13.4917 |
| Sortino (rf=0) | 1.8694 |
| Historical VaR 95% (1D, %) | 2.0425 |
| Historical ES 95% (1D, %) | 2.6503 |
| Correlation vs SPY | -0.0825 |
| Tracking error vs SPY (%) | 26.7927 |
| P/E (trailing) | 48.21 |
| P/B | 19.65 |
| EV/EBITDA | 31.51 |
| Revenue growth (%) | 12.60 |
| Forward P/E (estimate) | 42.16 |
| Gross margin (%) | 12.64 |
| Operating margin (%) | 3.75 |
| Return on equity (%) | 35.96 |
| Free cash flow yield (%) | 4.20 |
| MA50 | 1040.2140 |
| Close vs MA50 (%) | 1.5974 |
| MA200 | 961.8936 |
| Close vs MA200 (%) | 9.8697 |
| RSI (14, Wilder) | 53.2855 |
| MACD (12,26) | -0.1970 |
| MACD signal (9) | 1.2548 |
| MACD histogram | -1.4518 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'COST': 312, 'SPY': 312}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1056.8300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.3561 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.8714 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.7329 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 26.7397 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 25.9364 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 20.3295 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.4917 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.8694 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0425 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6503 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0825 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.7927 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1058 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -18.1993 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.2406 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 42.1648 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 12.6370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 3.7480 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 35.9580 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.2050 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 48.2130 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 53.2855 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.4518 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.5974 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 9.8697 -> Clearly above the moving-average trend level.

## TAILWINDS

### The tariff payback: Costco plans to selectively lower prices (COST)
- Summary: Costco to reduce prices selectively after tariff changes.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPM2loZHZrMHFGODhpM0hXUGZqUXRMU25hWjFLa1NVcC00NGhVOHdxT0FCQkpLRk9vNlktMFdPRWFaUG92d2FSMVhJaG5ZZkM1WGRuZU1DMVZlVjl6bEl4NWZFX3dUS3BaZllwd3llRXlXMjg5UklTWkpjclY1dHl5UXhyOTEzZ09faEtOVkFSd01QSFNTdVI2azNpVl9OUQ?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Costco Shares Gain in Overnight Trading After Insider Sale Filing - Costco Wholesale (NASDAQ:COST)
- Summary: Costco Shares Gain in Overnight Trading After Insider Sale Filing - Costco Wholesale (NASDAQ:COST)
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxPLXhmalAxVUZsWmY2N3FwX0lSRzAzWm1GZl90Q09wTVdPbTZYdGd3dnUzOXBkdWNNanl6aFY0VXRmaWxKT2lHX0lVTFp5Vy1lclVpOEVPd3k1TUJfd2xDWE84cVJ0ZVpjTWVtRUIwdkQ2Q0EyQWlKMFVWZ1A2OXVOVjVaMnR5cjFnREM2dlpxcFNDRXM4S1ozSzNwaFEyek9sMDBnZjl4cEpRc0ZZNmQ4MktzWQ?oc=5>

### Is It Too Late To Buy Costco Stock?
- Summary: Questions the timing of investing in Costco stock, reflecting market sentiment.
- Date: 2026-12-28 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOWEhvd1UyREVITHYtci1FRjVES1pRdUVOVXY0QlRCTHZTOVFub05aS2FZWjNDNXpfcGNJRGlUMndhRWw2Rkp4bVMycW1sSkhfWWtPS05jdE9UNkF6M3lLQ1dhdjNiT0xwYk5FalJNa0N5OXhYejFMLWdzb185NGxaNkFtYTJtcUYyaldhbmFGRVp5T2w2NllpZkZLcw?oc=5>

### COST Stock Investors — And Costco Shoppers — Get a Surprise From Tariff Refunds
- Summary: Tariff refunds benefit investors and shoppers, boosting Costco’s financial position.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOdU1lT1B0YWVBVkExLVdMMHdDa1htbEFJSEMxYWJUWThGYUZELTdmaG11N0wwLVVnYWhUVWZuWFUwUFdtdG1RQmxwY3BWUTdxNFhkbFIxQXZnckhuRkROcEdLTUZpV1JUX3VLdlRIS21uZWMyTW1HaHBKOFZZZHMtOEg1Z1pKTUFfX3dTWXBUWXlWZ1VMam14TjdwMElpdW5aZmZj?oc=5>

### Costco's Membership Fee Growth Just Slowed Sharply. Should Investors Worry?
- Summary: Membership fee growth slowdown may signal weaker revenue growth, potentially impacting future earnings.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxONVhlQnlyVnduTEVVMUlEdW44bDhMTm5SN1lqeGtlbFI3WXE4ZmxJODdfMEZ3Smo1VWpWcEs2U0JkNmlzYzAxd0NHQ1JCaEZpN2hLV19neHJ2bmxTSlVoY3N0Z2EwTm5FdURaVXRXMGVGRUNudjJkOHJDM3NSalhLN0RPbmdJOU9IRU4ya004SlhKWlFESWRNVDZBbWZnSUhQV3NidW1JcTl4TGxyRXBSOHlReDI?oc=5>

### Costco says it’s slashing prices after tariff refunds to help strapped consumers. Which items can you snag on the cheap?
- Summary: Costco cuts prices post-tariff refunds to aid consumers, potentially driving sales.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPa2d6QTIwV01VQWxwbmI5SEd4ZGxUSlo1Vk9xdFdUVDAzWTJRVGUzXzVRZzVISzN2eVoydUxLbnRZUGMyWE9PcGQtX09fUTBwREpLdXBscXVVVXIxTjJJdGRWS1V3cEZRcXJKY2x1N2o2VTJkRkc4RG9YQ25sRzdWalJpejkwaVBESGJaeFdFc0g1c19GZmdVdGV1Mzc1dDdN?oc=5>

### Costco uses tariff refunds to lower prices on ground beef, toilet paper
- Summary: Costco applies tariff refunds to reduce prices on ground beef and toilet paper, enhancing value for shoppers.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxQeUs5UFlMTkxoWU5fb0NSdEpvWXRDaUJvVlYzVnJYSk5jSEZ0Z2FDeWtDdXV2NTBoZnY0LXlrSjdhSHVXVkZGU2ZlVW96WEZid2w1VG4zX09Pd2pTRl84eUszTWpmYWdaRjdxT0dkX1VkSjV1QzdwajNqQkJERXpwaktyODJIR2N5MEFRR3Vublp2emIzd3JyT1J5Mno2N0UtZHoxTXBLMFk5anhkbERpY1JlOWtvaDUtX0hwSjdpRE1PVTBYcExnVnAwZ1FKYWM?oc=5>

### Costco Cuts Prices After Receiving $305 Million in Tariff Refunds
- Summary: Costco lowers prices following tariff refund, potentially boosting sales.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNaEptc1BhYjYtZjMteTVFeXduem81eVRvbElCUzRHM0hTSVI4NlRmaVZTQm5senlRZnJSSzl6RDJMV1JPYkxkblFudnY0LS1ycmROUWtyckxBbWlJZnF0aVl6RGlZODlaUVdqUEw2ZEpwM2NDRk9LTnRpLTdyYUJZd2JRajFOMnp5QjJkeEhUZTh0WmFCUXZjUkRRYm03QQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **COST** | **48.21** | **19.65** | **31.51** | **12.60** | **468,992,851,968.00 USD** | **25.94** |
| WMT | 47.56 | 9.85 | 23.17 | 5.20 | 986,720,567,296.00 USD | 11.66 |
| TGT | 14.72 | 3.99 | 9.92 | 7.10 | 73,326,116,864.00 USD | 70.84 |
| BJ | 18.13 | 4.89 | 14.09 | 17.50 | 11,791,422,464.00 USD | 2.08 |

Peers fetched as_of: 2026-12-29; COST reuses existing data (market data as_of: 2026-12-29); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-10
- Next expected earnings: 2027-03-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-29

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-12-16
- Revenue (latest available single quarter): 69,597,000,000.00 USD; period 2025-11-24/2026-02-15; fiscal year/reporting period 2026/Q2
- Net income (latest available single quarter): 2,514,000,000.00 USD; period 2026-08-31/2026-11-22; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/909832/000090983226000185/cost-20261122.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMingFBVV95cUxPM2loZHZrMHFGODhpM0hXUGZqUXRMU25hWjFLa1NVcC00NGhVOHdxT0FCQkpLRk9vNlktMFdPRWFaUG92d2FSMVhJaG5ZZkM1WGRuZU1DMVZlVjl6bEl4NWZFX3dUS3BaZllwd3llRXlXMjg5UklTWkpjclY1dHl5UXhyOTEzZ09faEtOVkFSd01QSFNTdVI2azNpVl9OUQ?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxPLXhmalAxVUZsWmY2N3FwX0lSRzAzWm1GZl90Q09wTVdPbTZYdGd3dnUzOXBkdWNNanl6aFY0VXRmaWxKT2lHX0lVTFp5Vy1lclVpOEVPd3k1TUJfd2xDWE84cVJ0ZVpjTWVtRUIwdkQ2Q0EyQWlKMFVWZ1A2OXVOVjVaMnR5cjFnREM2dlpxcFNDRXM4S1ozSzNwaFEyek9sMDBnZjl4cEpRc0ZZNmQ4MktzWQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOWEhvd1UyREVITHYtci1FRjVES1pRdUVOVXY0QlRCTHZTOVFub05aS2FZWjNDNXpfcGNJRGlUMndhRWw2Rkp4bVMycW1sSkhfWWtPS05jdE9UNkF6M3lLQ1dhdjNiT0xwYk5FalJNa0N5OXhYejFMLWdzb185NGxaNkFtYTJtcUYyaldhbmFGRVp5T2w2NllpZkZLcw?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOdU1lT1B0YWVBVkExLVdMMHdDa1htbEFJSEMxYWJUWThGYUZELTdmaG11N0wwLVVnYWhUVWZuWFUwUFdtdG1RQmxwY3BWUTdxNFhkbFIxQXZnckhuRkROcEdLTUZpV1JUX3VLdlRIS21uZWMyTW1HaHBKOFZZZHMtOEg1Z1pKTUFfX3dTWXBUWXlWZ1VMam14TjdwMElpdW5aZmZj?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxONVhlQnlyVnduTEVVMUlEdW44bDhMTm5SN1lqeGtlbFI3WXE4ZmxJODdfMEZ3Smo1VWpWcEs2U0JkNmlzYzAxd0NHQ1JCaEZpN2hLV19neHJ2bmxTSlVoY3N0Z2EwTm5FdURaVXRXMGVGRUNudjJkOHJDM3NSalhLN0RPbmdJOU9IRU4ya004SlhKWlFESWRNVDZBbWZnSUhQV3NidW1JcTl4TGxyRXBSOHlReDI?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPa2d6QTIwV01VQWxwbmI5SEd4ZGxUSlo1Vk9xdFdUVDAzWTJRVGUzXzVRZzVISzN2eVoydUxLbnRZUGMyWE9PcGQtX09fUTBwREpLdXBscXVVVXIxTjJJdGRWS1V3cEZRcXJKY2x1N2o2VTJkRkc4RG9YQ25sRzdWalJpejkwaVBESGJaeFdFc0g1c19GZmdVdGV1Mzc1dDdN?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxQeUs5UFlMTkxoWU5fb0NSdEpvWXRDaUJvVlYzVnJYSk5jSEZ0Z2FDeWtDdXV2NTBoZnY0LXlrSjdhSHVXVkZGU2ZlVW96WEZid2w1VG4zX09Pd2pTRl84eUszTWpmYWdaRjdxT0dkX1VkSjV1QzdwajNqQkJERXpwaktyODJIR2N5MEFRR3Vublp2emIzd3JyT1J5Mno2N0UtZHoxTXBLMFk5anhkbERpY1JlOWtvaDUtX0hwSjdpRE1PVTBYcExnVnAwZ1FKYWM?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNaEptc1BhYjYtZjMteTVFeXduem81eVRvbElCUzRHM0hTSVI4NlRmaVZTQm5senlRZnJSSzl6RDJMV1JPYkxkblFudnY0LS1ycmROUWtyckxBbWlJZnF0aVl6RGlZODlaUVdqUEw2ZEpwM2NDRk9LTnRpLTdyYUJZd2JRajFOMnp5QjJkeEhUZTh0WmFCUXZjUkRRYm03QQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
