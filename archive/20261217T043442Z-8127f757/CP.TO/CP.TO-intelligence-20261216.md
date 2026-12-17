# CP.TO Intelligence Report

- ticker: **CP.TO**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/CP.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CP.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:56:34.359485+00:00**
- AI status: **N/A: AI unavailable: Groq retry deferred by server or application pacing**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 18, 'rule': 3, 'ai': 10, 'unknown': 3, 'irrelevant': 2})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/CP.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 18 unique headlines; 9 named publishers; 0 exact duplicates; 18 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-09

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 125.5500 |
| Return 1D (%) | -1.0248 |
| Return 1W (%) | -5.1522 |
| Return 1M (%) | -7.2747 |
| Return YTD (%) | 25.0465 |
| Return 1Y (%) | 25.4887 |
| Annualized volatility (%) | 22.1518 |
| Beta vs SPY | 0.3512 |
| Max drawdown (%) | -11.9692 |
| Sharpe (rf=0) | 1.1397 |
| Downside deviation (rf=0, %) | 14.8941 |
| Sortino (rf=0) | 1.6951 |
| Historical VaR 95% (1D, %) | 1.8884 |
| Historical ES 95% (1D, %) | 3.0271 |
| Correlation vs SPY | 0.2451 |
| Tracking error vs SPY (%) | 23.8946 |
| P/E (trailing) | 28.73 |
| P/B | 2.39 |
| EV/EBITDA | 16.05 |
| Revenue growth (%) | 15.20 |
| Forward P/E (estimate) | 21.25 |
| Gross margin (%) | 52.76 |
| Operating margin (%) | 39.78 |
| Return on equity (%) | 8.27 |
| Free cash flow yield (%) | 2.51 |
| MA50 | 129.1916 |
| Close vs MA50 (%) | -2.8188 |
| MA200 | 122.9188 |
| Close vs MA200 (%) | 2.1406 |
| RSI (14, Wilder) | 34.8823 |
| MACD (12,26) | -0.6367 |
| MACD signal (9) | 0.5715 |
| MACD histogram | -1.2082 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CP.TO': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 125.5500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.0248 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -5.1522 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -7.2747 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 25.0465 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 25.4887 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.1518 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.8941 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.6951 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8884 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.0271 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2451 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 23.8946 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3512 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -11.9692 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1397 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 21.2516 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 52.7640 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 39.7760 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 8.2680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.5071 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 28.7300 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 34.8823 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.2082 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.8188 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 2.1406 -> Slightly above the moving-average trend level.

## TAILWINDS

### Canadian Pacific Kansas City Limited Stock 12‑Month Price Target Raised to $100.88, Implies 9% Upside
- Summary: Canadian Pacific Kansas City Limited Stock 12‑Month Price Target Raised to $100.88, Implies 9% Upside
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi8gFBVV95cUxQQk5jYjIySGtYVEZ1TXplRHNfSHllQXR6QzA4X1U5TXJLWHk2Yzl0Mng2R1JEZmdJVlRoRWpyVkNrbThvM3FQUEloRFBjQVMzclpqWWM0cm4tYmtxMnBBb0gzS011VmdrT3JjN0tNaXpzNExFX3NpOVUxUVFjTmF2ZjRRSnFVRFFnYWNJWFhUYWU3eDRQMXBZYU15VVRac1JfZ3VvWnY4cjV3bmdoQy1iV1F5Nk9Tc1VsZ0l2YTNTYzF5N19qbjVJbDlTMmZQMmpKWUFzNUowS1hXemxmbUt0dFREc0FtVmZxV1FCdnN2MWpUUQ?oc=5>

### CPKC Stock Watch: Cross-Border Freight and Network Synergies Under the Microscope (TSX:CP)
- Summary: Analyst highlights potential freight and network synergies, suggesting positive outlook for CP.TO.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNUUpObWd6aDdHZzE1aXFldXNFSnJGNFJDVTl6MkZ3dENaWlMwbjZpZG9sakE3NUc3N09HU3hIekRTLUhmM3RSSFNxbTJsbDluSWxZaWg1YUt4cThTQ0Z5QTlFclpHTWlzenNSeThwemplV3M2MmpyTnc3S0phNTY1djZJQWdab0F1ckNlZms5T0ZNVDZyeks5N2oxcmxfcnFjd05hdWpyTGFybm80MmRYQUg4cGFFcktfTWtGNzJBNA?oc=5>

### Canadian Pacific Kansas City shares deliver 10.66% annualized return
- Summary: Shares posted a strong 10.66% annualized return, indicating robust performance.
- Date: 2026-12-12 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxQT19tU0RFUU40d1BKWUtReHpUSi1wLXpvR29BZ25BaGprVkpXajFrRUh4LUZmSksxdFN3NFVHM1hmUTdCTzFRS0N3dlBsc0ZxSUh1eEM5MVhEWmplcXNtdF9LMENzbWhOVjNxd2cyUm01RzU0WTNUQWd5MTdyMWNWY1JRUjJWdE1hOURzSzY4STk4M3lpVWcxUWJVTVZfSWs1U3BxNUlHVnZqM29aNVpvMHhNVW4zQndaZ2hkNzVwc1ZSdw?oc=5>

### Record Grain, Rising Earnings: Where Could Canadian Pacific Kansas City (TSX:CP) Go According to Analysts in the S&P/TSX 60?
- Summary: Analysts highlight record grain and rising earnings, suggesting potential upside.
- Date: 2026-12-09 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxNUm1pcFNxVWlRclNkMFhLaTE2RjNzUXlOUmlKQkJCUlNtX0JEZDlYaVFqeXBjTFFzU3M4NFdCTkdXQjhZNFpnaldHYXphQ21OUWFUUnQ3OFJYYnNpV0JGY2JFNnRRZndGZFJBZFFtdTdEOERPSl9UU3YyR2VvVTRiRmZEUGZkSmNzRGVSbzJHTk9XS0tCaWcyaDF0a0FPUmRxVGlrLWtWUFo1M3ZQcUhRa21TZ21STVBGcHo3b2NLOFNzSlRmdmptLUltVm9DcUhhbzRVakxPMmdaVUtMbE5LZ2Nn?oc=5>

### Canadian Pacific Kansas City (TSX:CP) Advances Labour Relations Across Its Network
- Summary: CP reports progress in labour negotiations across its network, potentially improving operational stability.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQNU83bFdOUTQ5emN2RVVqdFpkbFlvNjF3SVE2RS1FeDBIUmM4VFFwYXB2R3NqbEJTT3JfcTBaQ0FoT3NVQUdUamswZG5YVkw5RUtxV01EV0FIMGdrelVFWjBzcGkxMjljX3dWOExjWlh4a01IZ0MyT05Kc21DZVBJV2NPV2J0dURSbDQ1RnVSQUlKZjFZbTV4dHlrdHFaVHBkVUFCNkNvNUhzWWRxRDJ5WGRKT1lQRVUtbFlsQVNGd0M?oc=5>

## HEADWINDS

### Canadian Pacific Kansas City stock consolidates near C$130.75 resistance amid seller pressure
- Summary: Canadian Pacific Kansas City stock consolidates near C$130.75 resistance amid seller pressure
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQN1Fsb1ZPeGl5RDI1M1RfcV83MlI4UzctNFNELWJ5NVNaZEZ0RjBzdS13Vmx1Q3g1RUUtSkRaMWNvVTZWbXdJRUU2UUJnbF9BeDZBeVNETWlZODdvNmo3MlZyNkJja1BYMUhnS1Z4ZmM2V2lmSmtEOU93Y3haSkdhWkpsSTNnZnlMZlhlN21vSXliQQ?oc=5>

### Canadian Pacific Kansas City stock trades lower as seller pressure weighs and weak momentum persists
- Summary: Canadian Pacific Kansas City stock trades lower as seller pressure weighs and weak momentum persists
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQMm5yTDU5U2podG5WSFhCRXJUbjBYbEFOaFBjLWtNcXpjcDZ5VEtzRkVEZ1pkUnBiaEloT1kyZGNYTW11cjN2X3psOEVrbVVUU25oVDNwa0taMUFHY2JjOFlRZFpRM2dpV1E5d3VHVlNiYWxyYTluc1Z1dlQtN2dtZHg2Z09Ja3Z1RldDSnp3?oc=5>

### Why Did Canadian Pacific Kansas City (TSX:CP) Slip 0.378% on December 14, 2026?
- Summary: Shares fell 0.378% on Dec 14, 2026, reflecting a short‑term market move.
- Date: 2026-12-15 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxOMHAyWjlNUndhV3NxSGJrajR5T3dpRUdHbXU2ZklaUkN0R2tDMnZURWFiakh6VXhoTm1Bc3dvdE9iMmt6MlEtM3g2c2h1ZGJqM2NZSWYyWXE1MzJJT0dlcVZhN250eEZKcjVKcU1XM3J4TFUwM0FNMDV0ZWJIWHpIY3pJQzg0R0trQ0pVeEdKZFFacUcyMVREYkpRLXRlcmFlX2JISUR5d05IUWpr?oc=5>

### What Do Canadian Pacific Kansas City's (TSX:CP) 25 New Union Deals Mean?
- Summary: New union deals may increase labor costs and operational constraints for CP.TO.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPaXl4YmVwbzUtTUtDb09PUXhKcUpUUC1WcTJKbHktUDUzVDkxQ3lMbTA1SW5pUlY4VmhQeWMxUzRzLXFsTGg1cXZ3Y3NEZHVxZFVXakVQZDRSOUtBSGFCdXI3YTdMS0VNT05QM09SbnFUbnhJQlY4bjllVHdfTmpkeUxnR3FKSUxtdXNBZGV3MDNXT2NKLWhBZThDWUhfMlE?oc=5>

### Will Canadian Pacific Kansas City stock break C$132.61 resistance amid oversold indicators?
- Summary: Technical resistance level could hinder short-term price rally for CP.TO.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQbl9DNjdVRUhJb3lkMHRZVWh5Z2xXUUJhOEVqSFZJWm01NUU5MDNhYnV4TTRRNEE5RGFVbVhQeENMQzA2VmtCVGdJQlJnbVg5eGlfTVNETy1RUzk4VFM1NDFwNFhDUS00cTdNd24xejljT1IybXdoWnphR2dOUnFVa2tzdmRiallGYXlucm9pWGNRQQ?oc=5>

### Canadian Pacific Kansas City (TSX:CP) Stock Forecast & Analyst Predictions
- Summary: Analysts provide CP stock forecasts and predictions.
- Date: 2026-12-10 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNNXBsU3BYZzNKem5sOHY2WGNkUnRlb2RvX0ZNQWNGamZQQ0JEcVZSYTJPa3R3QkQ0SmFNV2JmUkFaQllRMzFvRDUyckVzQzFJaXlKNGpnQmxZak1pcHVuN2swcEl4NzlPSk9iU21YMXdEaENEUmM3dFoxam9UVm11eWNiUjNpcDFqd19Zd3NmNGt2MG9hMUpGTzRaeTc?oc=5>

## CATALYSTS

### Where Could Canadian Pacific Kansas City (TSX:CP) Go? Analysts' Price Targets Point to C$142.77
- Summary: Analysts project a C$142.77 price target, indicating potential upside.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxONFgyS2x4MWQ0M0t2ZXJJUzZ5ajFPOFN4SW5ja2MxYVp6WGtuV3I0RGZUUDZFTzVubmZNUXRJYUpmTlp0NERhY0pCVnZVWURLX3lSX0pFT25tTlFSWEpYdkZLMWVpS1N5T1dsOHZ3WXZKd3YyNmV1SVlNLVFyTXJyWS1oR0RmX25xcXhnMWVseUdxMXJNeTl3RHptZnU3LU1nVmxrU0IxaFBJbTMyQ3FQVW5hd3p2b2xLalZjMw?oc=5>

### Backlog and Capital Spending Put Canadian Pacific Kansas City Limited in Focus (TSX:CP)
- Summary: Highlights increased backlog and capital spending, signaling potential growth and investment focus for CP.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxPNlZVNk9FVXEyVktlQmZmdVBiSDlTNVdkUm4zaHdLYXJlX2hXQzQzUkFVV3NZQmI3dC1oTWVmcXhTQUVKUHQwTVhjMFprcTBHRXgyUndxdmtVY0k3SXBhU2dCNEJveFlYVjJMX0laQkt0bjQ4Z1JqR0luT0hOMUJIdFhVRThDbWJJSUdKSGxBaDdpR2NCZDV4R0N0bzlMamRheURRYzdabk4yNG1xWmhqVlZYTHdMMGJQMHlEZg?oc=5>

## RISKS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CP.TO** | **28.73** | **2.39** | **16.05** | **15.20** | **109,276,020,736.00 CAD** | **25.49** |
| CNR.TO | 21.18 | 4.62 | 13.23 | 14.60 | 101,109,415,936.00 CAD | 29.21 |
| UNP | 22.17 | 7.44 | 14.45 | 15.30 | 163,864,559,616.00 USD | 19.23 |
| NSC | 25.90 | 4.15 | 14.67 | 13.60 | 69,397,569,536.00 USD | 6.87 |

Peers fetched as_of: 2026-12-16; CP.TO reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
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

- https://news.google.com/rss/articles/CBMi8gFBVV95cUxQQk5jYjIySGtYVEZ1TXplRHNfSHllQXR6QzA4X1U5TXJLWHk2Yzl0Mng2R1JEZmdJVlRoRWpyVkNrbThvM3FQUEloRFBjQVMzclpqWWM0cm4tYmtxMnBBb0gzS011VmdrT3JjN0tNaXpzNExFX3NpOVUxUVFjTmF2ZjRRSnFVRFFnYWNJWFhUYWU3eDRQMXBZYU15VVRac1JfZ3VvWnY4cjV3bmdoQy1iV1F5Nk9Tc1VsZ0l2YTNTYzF5N19qbjVJbDlTMmZQMmpKWUFzNUowS1hXemxmbUt0dFREc0FtVmZxV1FCdnN2MWpUUQ?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNUUpObWd6aDdHZzE1aXFldXNFSnJGNFJDVTl6MkZ3dENaWlMwbjZpZG9sakE3NUc3N09HU3hIekRTLUhmM3RSSFNxbTJsbDluSWxZaWg1YUt4cThTQ0Z5QTlFclpHTWlzenNSeThwemplV3M2MmpyTnc3S0phNTY1djZJQWdab0F1ckNlZms5T0ZNVDZyeks5N2oxcmxfcnFjd05hdWpyTGFybm80MmRYQUg4cGFFcktfTWtGNzJBNA?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxQT19tU0RFUU40d1BKWUtReHpUSi1wLXpvR29BZ25BaGprVkpXajFrRUh4LUZmSksxdFN3NFVHM1hmUTdCTzFRS0N3dlBsc0ZxSUh1eEM5MVhEWmplcXNtdF9LMENzbWhOVjNxd2cyUm01RzU0WTNUQWd5MTdyMWNWY1JRUjJWdE1hOURzSzY4STk4M3lpVWcxUWJVTVZfSWs1U3BxNUlHVnZqM29aNVpvMHhNVW4zQndaZ2hkNzVwc1ZSdw?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxNUm1pcFNxVWlRclNkMFhLaTE2RjNzUXlOUmlKQkJCUlNtX0JEZDlYaVFqeXBjTFFzU3M4NFdCTkdXQjhZNFpnaldHYXphQ21OUWFUUnQ3OFJYYnNpV0JGY2JFNnRRZndGZFJBZFFtdTdEOERPSl9UU3YyR2VvVTRiRmZEUGZkSmNzRGVSbzJHTk9XS0tCaWcyaDF0a0FPUmRxVGlrLWtWUFo1M3ZQcUhRa21TZ21STVBGcHo3b2NLOFNzSlRmdmptLUltVm9DcUhhbzRVakxPMmdaVUtMbE5LZ2Nn?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQNU83bFdOUTQ5emN2RVVqdFpkbFlvNjF3SVE2RS1FeDBIUmM4VFFwYXB2R3NqbEJTT3JfcTBaQ0FoT3NVQUdUamswZG5YVkw5RUtxV01EV0FIMGdrelVFWjBzcGkxMjljX3dWOExjWlh4a01IZ0MyT05Kc21DZVBJV2NPV2J0dURSbDQ1RnVSQUlKZjFZbTV4dHlrdHFaVHBkVUFCNkNvNUhzWWRxRDJ5WGRKT1lQRVUtbFlsQVNGd0M?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQN1Fsb1ZPeGl5RDI1M1RfcV83MlI4UzctNFNELWJ5NVNaZEZ0RjBzdS13Vmx1Q3g1RUUtSkRaMWNvVTZWbXdJRUU2UUJnbF9BeDZBeVNETWlZODdvNmo3MlZyNkJja1BYMUhnS1Z4ZmM2V2lmSmtEOU93Y3haSkdhWkpsSTNnZnlMZlhlN21vSXliQQ?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxQMm5yTDU5U2podG5WSFhCRXJUbjBYbEFOaFBjLWtNcXpjcDZ5VEtzRkVEZ1pkUnBiaEloT1kyZGNYTW11cjN2X3psOEVrbVVUU25oVDNwa0taMUFHY2JjOFlRZFpRM2dpV1E5d3VHVlNiYWxyYTluc1Z1dlQtN2dtZHg2Z09Ja3Z1RldDSnp3?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOMHAyWjlNUndhV3NxSGJrajR5T3dpRUdHbXU2ZklaUkN0R2tDMnZURWFiakh6VXhoTm1Bc3dvdE9iMmt6MlEtM3g2c2h1ZGJqM2NZSWYyWXE1MzJJT0dlcVZhN250eEZKcjVKcU1XM3J4TFUwM0FNMDV0ZWJIWHpIY3pJQzg0R0trQ0pVeEdKZFFacUcyMVREYkpRLXRlcmFlX2JISUR5d05IUWpr?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPaXl4YmVwbzUtTUtDb09PUXhKcUpUUC1WcTJKbHktUDUzVDkxQ3lMbTA1SW5pUlY4VmhQeWMxUzRzLXFsTGg1cXZ3Y3NEZHVxZFVXakVQZDRSOUtBSGFCdXI3YTdMS0VNT05QM09SbnFUbnhJQlY4bjllVHdfTmpkeUxnR3FKSUxtdXNBZGV3MDNXT2NKLWhBZThDWUhfMlE?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQbl9DNjdVRUhJb3lkMHRZVWh5Z2xXUUJhOEVqSFZJWm01NUU5MDNhYnV4TTRRNEE5RGFVbVhQeENMQzA2VmtCVGdJQlJnbVg5eGlfTVNETy1RUzk4VFM1NDFwNFhDUS00cTdNd24xejljT1IybXdoWnphR2dOUnFVa2tzdmRiallGYXlucm9pWGNRQQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNNXBsU3BYZzNKem5sOHY2WGNkUnRlb2RvX0ZNQWNGamZQQ0JEcVZSYTJPa3R3QkQ0SmFNV2JmUkFaQllRMzFvRDUyckVzQzFJaXlKNGpnQmxZak1pcHVuN2swcEl4NzlPSk9iU21YMXdEaENEUmM3dFoxam9UVm11eWNiUjNpcDFqd19Zd3NmNGt2MG9hMUpGTzRaeTc?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxONFgyS2x4MWQ0M0t2ZXJJUzZ5ajFPOFN4SW5ja2MxYVp6WGtuV3I0RGZUUDZFTzVubmZNUXRJYUpmTlp0NERhY0pCVnZVWURLX3lSX0pFT25tTlFSWEpYdkZLMWVpS1N5T1dsOHZ3WXZKd3YyNmV1SVlNLVFyTXJyWS1oR0RmX25xcXhnMWVseUdxMXJNeTl3RHptZnU3LU1nVmxrU0IxaFBJbTMyQ3FQVW5hd3p2b2xLalZjMw?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxPNlZVNk9FVXEyVktlQmZmdVBiSDlTNVdkUm4zaHdLYXJlX2hXQzQzUkFVV3NZQmI3dC1oTWVmcXhTQUVKUHQwTVhjMFprcTBHRXgyUndxdmtVY0k3SXBhU2dCNEJveFlYVjJMX0laQkt0bjQ4Z1JqR0luT0hOMUJIdFhVRThDbWJJSUdKSGxBaDdpR2NCZDV4R0N0bzlMamRheURRYzdabk4yNG1xWmhqVlZYTHdMMGJQMHlEZg?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
