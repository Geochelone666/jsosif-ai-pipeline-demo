# CP.TO Intelligence Report

- ticker: **CP.TO**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/CP.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CP.TO/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:19:14.217075+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 15, 'rule': 2, 'ai': 10, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/CP.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 15 unique headlines; 8 named publishers; 0 exact duplicates; 15 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-11-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 133.4500 |
| Return 1D (%) | -0.3286 |
| Return 1W (%) | 2.4568 |
| Return 1M (%) | 6.4789 |
| Return YTD (%) | 32.9148 |
| Return 1Y (%) | 32.9764 |
| Annualized volatility (%) | 22.1046 |
| Beta vs SPY | 0.3371 |
| Max drawdown (%) | -11.9692 |
| Sharpe (rf=0) | 1.4081 |
| Downside deviation (rf=0, %) | 14.5584 |
| Sortino (rf=0) | 2.1379 |
| Historical VaR 95% (1D, %) | 1.8634 |
| Historical ES 95% (1D, %) | 2.9374 |
| Correlation vs SPY | 0.2286 |
| Tracking error vs SPY (%) | 23.8957 |
| P/E (trailing) | 30.82 |
| P/B | 2.54 |
| EV/EBITDA | 16.87 |
| Revenue growth (%) | 15.20 |
| Forward P/E (estimate) | 22.57 |
| Gross margin (%) | 52.76 |
| Operating margin (%) | 39.78 |
| Return on equity (%) | 8.27 |
| Free cash flow yield (%) | 2.36 |
| MA50 | 126.8850 |
| Close vs MA50 (%) | 5.1740 |
| MA200 | 121.9940 |
| Close vs MA200 (%) | 9.3907 |
| RSI (14, Wilder) | 58.6926 |
| MACD (12,26) | 1.6239 |
| MACD signal (9) | 1.8086 |
| MACD histogram | -0.1847 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CP.TO': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 133.4500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.3286 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.4568 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 6.4789 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 32.9148 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 32.9764 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.1046 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.5584 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.1379 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8634 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.9374 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2286 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 23.8957 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3371 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -11.9692 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.4081 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.5668 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 52.7640 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 39.7760 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 8.2680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.3609 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 30.8199 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 58.6926 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.1847 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 5.1740 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 9.3907 -> Clearly above the moving-average trend level.

## TAILWINDS

### Canadian Pacific Kansas City (TSX:CP) Won An S&P Credit Upgrade To A Minus
- Summary: Canadian Pacific Kansas City (TSX:CP) Won An S&P Credit Upgrade To A Minus
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNbHY1NGNSN1dHeE9qZmtOc3hTdDJVNTY2TVljQ19Ob0tHcFpUUE5taG9SaTcyQ0wzVGxWaEdxT3BOTUpNNkp3dVg0SlIyamU0bzJsT3BRNy1wclFiSml2Q1FLaDBUdDd6d2ZoR29EWGQ2ZUtwOXBPYWh0dVQ0X0MtSHJybnJDbTVqOUVva19YaHIxbFNkVE9wTF9uYWgwZw?oc=5>

### Canadian Pacific Kansas City stock moves sideways as buyers dominate intraday price action
- Summary: Buyers dominate intraday action, keeping price stable.
- Date: 2026-11-27 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxQUkpHOHNLczMzVV9wanVLOUhLWWQ5eVEyZHJvT1pEakIzSnY3Z2Z4bVZIQVh2RS1tZHNKcVJaZmZ0YndycGNiTnk1N1lIc25jNXlqODVtWHpZN2Q1bG1nalIwdWdsX0xPbG9yUXVhMHBrZV91aHdnb3FaZTBOTU5LRE1sanlRZHNDWUE?oc=5>

### Canadian Pacific Kansas City (TSX:CP) Stock Looks Fully Priced Following Its 48% Run
- Summary: Stock appears fully priced after a 48% rally.
- Date: 2026-11-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQX3gyVkdfTVJNOUlla2VlOFVqVG94Smw4YmpFcFBYRUxoQVhrRExDbU9KSFhOOEtlXzhUVFk5dEJ3b0NfRWdGWl9lUU5qVzgyZTVLN3R6WHpNREpSOTlwQU1SQWF3NnM0SC1rdFg1WEp6RlBtaUZSWlhzRFc4c1ZLUU9LbkdZYUpBcFRPLVNZemg3UVRfY0FwSnU1MDBsdw?oc=5>

### S&P upgrades CPKC to A- on diversified growth, Mexico-US corridor
- Summary: S&P raises CPKC rating to A- citing diversified growth and Mexico-US corridor expansion.
- Date: 2026-11-25 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPU2dwamdiVGlFRXhBSThvR3NuRG9YcUYwTk9SbjQybERNRDBGelRCc1JPYm85Tjc2SDJUQWtUVHpvVktIUEpqTzNLWHp4WkJaWENoZ1Z4Z0d0NUtQWUNoTkZLbmh4Q0ZHeGRDZG5ZVzdRSFlMNDJIWkxTZ2hCTm53TEhXRGVKbHQ4cTdOakl3OEZLTGNkOTkzR2RyOVByZW1r?oc=5>

## HEADWINDS

### Canadian Pacific Kansas City stock falls as sellers dominate following recent technical signals
- Summary: Canadian Pacific Kansas City stock falls as sellers dominate following recent technical signals
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxOZlVKdVNPRlBBa095RUxOdFRRWnRxWU5ydW96ME1sSTkzdnJ1QVl2NXB0R25yS3VCUHV0a0p3alg3M21XUXVUaFlDZmE5SDdOUkFvZXBwbHBGTURUVnVveHotZlFNTzhQYm1kbWtXZldBX1R2Vm9FUDA4b05TT0NzbmNYOG5TXzdpYTc2UFZfZ0R1Zw?oc=5>

### Still Avoiding Canadian Pacific Kansas City (NYSE:CP)
- Summary: Investors are avoiding the stock, indicating negative sentiment.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxOSTRPdm9sRDZWamNnTHMtUWJGcmZGMlVPZm9mQkpnd0F5X095X3hGVHI0Y1lfMFVBTUpEWkd6R2pYbHZqczExbTBvMldmRzlNakVyeTNNVHJ3ZHgzQnlTZUJCLVN0NWVjaFduOUVrd1dvZm9Ia1pLSmhPUHJZaDk4X0hEYnlUZHNJTmJqdw?oc=5>

## CATALYSTS

### Canadian Pacific Kansas City Stock And 2 Cross Border Logistics Picks
- Summary: Analyst highlights two cross-border logistics opportunities for CP.TO.
- Date: 2026-11-29 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQdThyWFhwdm53SXgwTlEzaEJTcmo0OWhVb2h4TDhjRkRPcjI0QUVCS0hwNXlZNnNwQklQb2ppSklXUFZHcE12OGVoUDE0R3RvT19KQlNyTW94N1R6dHYzcFNSSVNhNEMwTzhOSy13WklIbE9LRXlhTmxQNE1PeHJRSW83Mlk5VmRKMGdQT1RWXzJjOHA2NkluWkc1YlJhbXJC?oc=5>

### Canadian Pacific Kansas City stock holds C$132.05 support amid subdued volatility and mixed signals
- Summary: Technical support level noted for CP.TO shares.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxOWEQxaXNBM3JBMlZXN2dXY1Z5TnUyZjAtYkI2dmVHV2FzWTRlZU1HYTNqcmZZdG9jSlJUUXJnQkFRTXJRa2xGTUhWWmJEd0lkTXZKSHozWXhoSVlvekhzUl9adXIyb0VxT0ZSZDEzT2xkVDI5N1RGbkNPOTJaenZCZjZZTllqMndJa0FGNnpR?oc=5>

### Canadian Pacific Kansas City (CP) Stock Forecast and Price Target 2026 $CP
- Summary: Forecast and 2026 price target released for CP.TO.
- Date: 2026-11-27 | Impact: low | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiYEFVX3lxTE0xbk84NjVMX1ZDWENSeDZoYzVYb0xkRHh1bHppV2l6STBLMFNkeTlHR1gwdUY3NUIwcFFsVUxhZUtZbnZkLWRiWnBSb0RkNjNycTRMTGprN0NfdnRGOW1jSA?oc=5>

### S&P upgrades Canadian Pacific Kansas City to A- on cross-border growth momentum
- Summary: S&P upgrades CP.TO to A- rating.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxPaHRkSk4wak82RF9LUmlKeVBxa3dlc2M5Q2x1aV9wQ1Fwd1JOc3pldXNNTVhsVHp5UjV4elZzSlFSaHhvdHRodkFqRHBvQlZNSG5fWjJsRjZySTl3MTBqZG5TeFlGdzE1ZmQ4Z2xWZDUyZEtMX1E5aDZYRExQUHVRZFlpMTFEeGY4V1lfUVp3ckxMZTFSeU5ubTBlRFlrNTJ3MUhfeTVYTXh5Y0pZSk1leTBWd21RaUp2SllvYnhyaDFCSWtsNjV2SGdlWGw?oc=5>

### Canadian Pacific Kansas City (TSX:CP) Stock Forecast & Analyst Predictions
- Summary: Analyst predictions for CP.TO shares.
- Date: 2026-11-26 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNNXBsU3BYZzNKem5sOHY2WGNkUnRlb2RvX0ZNQWNGamZQQ0JEcVZSYTJPa3R3QkQ0SmFNV2JmUkFaQllRMzFvRDUyckVzQzFJaXlKNGpnQmxZak1pcHVuN2swcEl4NzlPSk9iU21YMXdEaENEUmM3dFoxam9UVm11eWNiUjNpcDFqd19Zd3NmNGt2MG9hMUpGTzRaeTc?oc=5>

## RISKS

### Canadian Pacific Kansas City reports volume surge: CP faces an upside barrier
- Summary: Volume surge noted, but an upside barrier limits upside potential.
- Date: 2026-11-23 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxOQWo0V2NnWEotVDAzUGJxWkc2YkxkUWoycFB5LTVvMDVFZ1hCeVFUVWg0Z1BGMFA0Nlg1eklEMi1QYTFkN2hodjhOa0lha2hPSmtjSG5oQkR4SVBQMFhlaTRoTmY3NHNGVWR5c3hlcW9yTXdRVGxmMlMwaU5PaU1ub1VIbmtpTXR5QkE?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CP.TO** | **30.82** | **2.54** | **16.87** | **15.20** | **116,042,080,256.00 CAD** | **32.98** |
| CNR.TO | 22.77 | 4.96 | 14.03 | 14.60 | 108,689,629,184.00 CAD | 38.66 |
| UNP | 23.33 | 8.07 | 15.49 | 15.30 | 177,716,527,104.00 USD | 31.72 |
| NSC | 27.40 | 4.39 | 15.36 | 13.60 | 73,431,687,168.00 USD | 13.82 |

Peers fetched as_of: 2026-11-30; CP.TO reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-29
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: https://www.sec.gov/Archives/edgar/data/16875/000001687526000033/cp-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMingFBVV95cUxNbHY1NGNSN1dHeE9qZmtOc3hTdDJVNTY2TVljQ19Ob0tHcFpUUE5taG9SaTcyQ0wzVGxWaEdxT3BOTUpNNkp3dVg0SlIyamU0bzJsT3BRNy1wclFiSml2Q1FLaDBUdDd6d2ZoR29EWGQ2ZUtwOXBPYWh0dVQ0X0MtSHJybnJDbTVqOUVva19YaHIxbFNkVE9wTF9uYWgwZw?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxQUkpHOHNLczMzVV9wanVLOUhLWWQ5eVEyZHJvT1pEakIzSnY3Z2Z4bVZIQVh2RS1tZHNKcVJaZmZ0YndycGNiTnk1N1lIc25jNXlqODVtWHpZN2Q1bG1nalIwdWdsX0xPbG9yUXVhMHBrZV91aHdnb3FaZTBOTU5LRE1sanlRZHNDWUE?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQX3gyVkdfTVJNOUlla2VlOFVqVG94Smw4YmpFcFBYRUxoQVhrRExDbU9KSFhOOEtlXzhUVFk5dEJ3b0NfRWdGWl9lUU5qVzgyZTVLN3R6WHpNREpSOTlwQU1SQWF3NnM0SC1rdFg1WEp6RlBtaUZSWlhzRFc4c1ZLUU9LbkdZYUpBcFRPLVNZemg3UVRfY0FwSnU1MDBsdw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPU2dwamdiVGlFRXhBSThvR3NuRG9YcUYwTk9SbjQybERNRDBGelRCc1JPYm85Tjc2SDJUQWtUVHpvVktIUEpqTzNLWHp4WkJaWENoZ1Z4Z0d0NUtQWUNoTkZLbmh4Q0ZHeGRDZG5ZVzdRSFlMNDJIWkxTZ2hCTm53TEhXRGVKbHQ4cTdOakl3OEZLTGNkOTkzR2RyOVByZW1r?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxOZlVKdVNPRlBBa095RUxOdFRRWnRxWU5ydW96ME1sSTkzdnJ1QVl2NXB0R25yS3VCUHV0a0p3alg3M21XUXVUaFlDZmE5SDdOUkFvZXBwbHBGTURUVnVveHotZlFNTzhQYm1kbWtXZldBX1R2Vm9FUDA4b05TT0NzbmNYOG5TXzdpYTc2UFZfZ0R1Zw?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxOSTRPdm9sRDZWamNnTHMtUWJGcmZGMlVPZm9mQkpnd0F5X095X3hGVHI0Y1lfMFVBTUpEWkd6R2pYbHZqczExbTBvMldmRzlNakVyeTNNVHJ3ZHgzQnlTZUJCLVN0NWVjaFduOUVrd1dvZm9Ia1pLSmhPUHJZaDk4X0hEYnlUZHNJTmJqdw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQdThyWFhwdm53SXgwTlEzaEJTcmo0OWhVb2h4TDhjRkRPcjI0QUVCS0hwNXlZNnNwQklQb2ppSklXUFZHcE12OGVoUDE0R3RvT19KQlNyTW94N1R6dHYzcFNSSVNhNEMwTzhOSy13WklIbE9LRXlhTmxQNE1PeHJRSW83Mlk5VmRKMGdQT1RWXzJjOHA2NkluWkc1YlJhbXJC?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxOWEQxaXNBM3JBMlZXN2dXY1Z5TnUyZjAtYkI2dmVHV2FzWTRlZU1HYTNqcmZZdG9jSlJUUXJnQkFRTXJRa2xGTUhWWmJEd0lkTXZKSHozWXhoSVlvekhzUl9adXIyb0VxT0ZSZDEzT2xkVDI5N1RGbkNPOTJaenZCZjZZTllqMndJa0FGNnpR?oc=5
- https://news.google.com/rss/articles/CBMiYEFVX3lxTE0xbk84NjVMX1ZDWENSeDZoYzVYb0xkRHh1bHppV2l6STBLMFNkeTlHR1gwdUY3NUIwcFFsVUxhZUtZbnZkLWRiWnBSb0RkNjNycTRMTGprN0NfdnRGOW1jSA?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxPaHRkSk4wak82RF9LUmlKeVBxa3dlc2M5Q2x1aV9wQ1Fwd1JOc3pldXNNTVhsVHp5UjV4elZzSlFSaHhvdHRodkFqRHBvQlZNSG5fWjJsRjZySTl3MTBqZG5TeFlGdzE1ZmQ4Z2xWZDUyZEtMX1E5aDZYRExQUHVRZFlpMTFEeGY4V1lfUVp3ckxMZTFSeU5ubTBlRFlrNTJ3MUhfeTVYTXh5Y0pZSk1leTBWd21RaUp2SllvYnhyaDFCSWtsNjV2SGdlWGw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNNXBsU3BYZzNKem5sOHY2WGNkUnRlb2RvX0ZNQWNGamZQQ0JEcVZSYTJPa3R3QkQ0SmFNV2JmUkFaQllRMzFvRDUyckVzQzFJaXlKNGpnQmxZak1pcHVuN2swcEl4NzlPSk9iU21YMXdEaENEUmM3dFoxam9UVm11eWNiUjNpcDFqd19Zd3NmNGt2MG9hMUpGTzRaeTc?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxOQWo0V2NnWEotVDAzUGJxWkc2YkxkUWoycFB5LTVvMDVFZ1hCeVFUVWg0Z1BGMFA0Nlg1eklEMi1QYTFkN2hodjhOa0lha2hPSmtjSG5oQkR4SVBQMFhlaTRoTmY3NHNGVWR5c3hlcW9yTXdRVGxmMlMwaU5PaU1ub1VIbmtpTXR5QkE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
