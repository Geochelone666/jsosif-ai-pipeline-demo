# MSFT Intelligence Report

- ticker: **MSFT**
- Report as_of: **2026-12-14**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/MSFT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MSFT/key-statistics/
- AI analysis snapshot as_of: **2026-12-14**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-15T18:29:39.187994+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 16, 'rule': 4, 'ai': 6, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261214T122013Z-e17bea85/MSFT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'positive_sentiment_in_headwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 16 unique headlines; 12 named publishers; 0 exact duplicates; 16 HTTPS source links; largest publisher share 18.75%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 428.1900 |
| Return 1D (%) | -2.6642 |
| Return 1W (%) | -6.6249 |
| Return 1M (%) | -18.1077 |
| Return YTD (%) | -10.7277 |
| Return 1Y (%) | -9.7781 |
| Annualized volatility (%) | 34.9297 |
| Beta vs SPY | 0.9499 |
| Max drawdown (%) | -27.3798 |
| Sharpe (rf=0) | -0.1030 |
| Downside deviation (rf=0, %) | 22.8413 |
| Sortino (rf=0) | -0.1575 |
| Historical VaR 95% (1D, %) | 3.1728 |
| Historical ES 95% (1D, %) | 4.2637 |
| Correlation vs SPY | 0.4197 |
| Tracking error vs SPY (%) | 31.7136 |
| P/E (trailing) | 22.07 |
| P/B | 6.67 |
| EV/EBITDA | 15.80 |
| Revenue growth (%) | 18.80 |
| Forward P/E (estimate) | 17.47 |
| Gross margin (%) | 67.66 |
| Operating margin (%) | 47.10 |
| Return on equity (%) | 34.22 |
| Free cash flow yield (%) | 0.10 |
| MA50 | 508.5776 |
| Close vs MA50 (%) | -15.8064 |
| MA200 | 447.3138 |
| Close vs MA200 (%) | -4.2752 |
| RSI (14, Wilder) | 29.1246 |
| MACD (12,26) | -19.7834 |
| MACD signal (9) | -15.4302 |
| MACD histogram | -4.3533 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MSFT': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 428.1900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.6642 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -6.6249 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -18.1077 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -10.7277 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -9.7781 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.9297 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.8413 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.1575 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1728 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.2637 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4197 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.7136 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.9499 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.3798 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.1030 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 17.4688 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 67.6570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 47.1040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 34.2210 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.0954 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.0673 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 29.1246 -> Oversold momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -4.3533 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -15.8064 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -4.2752 -> Slightly below the moving-average trend level.

## TAILWINDS

### Microsoft (MSFT) Stock Dips While Market Gains: Key Facts
- Summary: Microsoft (MSFT) Stock Dips While Market Gains: Key Facts
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQWkFMUURWU1NkRHQtT3lpM0N5bF9jQWs4QkxiS2hyRUVoU21RdFEtS1lCQkdXUnNrUlVYRkhhbFVPMV9OREduSUQ3UGF3RWdOYzlTczBteGl1U3NPTXhMOEtXeWhXdmVxQS1lQTZZN1I4c2l3WUVRdW9hNGdMTTBGck5DaUV5a0UtR2tucWFyelpINmtLZG9qMG5DRFM?oc=5>

### Microsoft Stock (MSFT) Rises 4.0% After AI Safety Proposal (Dec 8)
- Summary: Microsoft Stock (MSFT) Rises 4.0% After AI Safety Proposal (Dec 8)
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigwFBVV95cUxNdHRCeWpNdHNHRzFkSHNHX19QeDY1QmVCNmxENjBxQ1lDYmx1V3JiN25CZjludUNYRkNVZFBMbWpfUFR4WHFsNFJpTFNEOEl1Z1FjbWJTMjdLdWhSZ0lUSkd5cGRveHAtOEE0ZnFmMkJoSVJFS1ZUYS1JMEtsWGVFZkljdw?oc=5>

### December 23rd Options Now Available For Microsoft (MSFT)
- Summary: Options for MSFT become available starting December 23.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxPTGhlaFg5anNlSktFa2FOQkF4TzJUcVlfRDB3R0NEMmEya3NKblczengxdFZtcm93d3gzZEJWRFVWVk1ONzRNbUtzS2ZnM0VqMWNYVUFLbmJiRkVhUXBTUWo3TlpuR1ZEbDJ0d2x3NHl3dW5VU0FjSzFOWkpCNnhUVjlFOXA5cTE4MVE?oc=5>

### Microsoft Jumps On AI Cloud Safety Roadmap; Is Microsoft A Buy Now?
- Summary: Microsoft unveils AI cloud safety roadmap, signaling strategic growth and potential investment appeal.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxOYVVZWUVxcDIxZkRSN2JWS2FvanUxOWI1RHRNNjZhcTVNVERuUlJIZGlvTmU3WURKcW9JekRsZUtNcU5vbUNYSHgtclFyRnNqQWV5WGlsdC04NmhHTzM4UFVvRllKeTdzV2sxUXNOR2UxRE1pZnlFcThmRGt6WEdyUGJNeTFuRHc?oc=5>

## HEADWINDS

### Microsoft Stock (MSFT) Slips amid a GTA VI Achievement Ban Controversy
- Summary: Microsoft Stock (MSFT) Slips amid a GTA VI Achievement Ban Controversy
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQclRZZXI0YW5wY01WMlBkTFJReVpDXzN3WFlqMDAyeGFmUmJGNnBkNWRtcFFpQkhEQXVXYy1wTE8xRjdtOVd4ZUpqRm1ILThFV3N0YWh1XzBPODJrdUtXZDlLMnF1cTV2TUxfOU5ITXZ2TlRvLXJRWk53NHExZ0V0Y1Q4RURJZnJFX1kzZ2trMkdYcmdoeU93UmVGVlhiTk0?oc=5>

### Microsoft Stock (NASDAQ:MSFT) Slips amid Changes at the UK Atomic Energy Authority
- Summary: Microsoft Stock (NASDAQ:MSFT) Slips amid Changes at the UK Atomic Energy Authority
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPOWhqeFNJalhDc1hvSVotZWkxRzJ5bGVqY3NnbDRHanZKOHZ4T1lvOUY2bzdKb1NWc0xmeG9rUG8wVFpzUTZjLVdySjctaExVelZBVUpyZUVBa1Rya01vY211cDNhem9BMkh4WXAwaks2ZWFETmpZTVdVRlFCeExOa29Kd2tnSjBVbDBaa3Z3RFozYVVCN2RYd1NFLWNPekxMa3dTS2ZIWTdJdHVla0E?oc=5>

### Microsoft Says Azure Services Are Recovering After Storage Bug, Rules Out Cyberattack
- Summary: Azure services recover from storage bug; Microsoft confirms no cyberattack, mitigating security concerns.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxQQXNMMFk5Y1JhY0JkaVBxakg0aVVQdkpJN1BmVmVhVktOVnlQcTMzRkZiNWZSMnRqZTZXQ0dPXzZublJYYWxicHVSYlNyZUMtOXBfVU5uNTZGcHpiallUZlQ0djctdWZ2WVJIc0lFX3FJWDNrZkJxanJMUzl6bmpZNzFqNUIxR1lmM0xSU2lSWjFza1R2NlN0UXNvLUFfTkJqRnhpWk9VV0xrUGxPNUVEeGpZQmktYUl1M1hMZFNKdF80cU5MaFpRcUlOcy1QWHpHUHRJVHd4d0NaXzlLenc?oc=5>

## CATALYSTS

### MSFT Stock Price: Microsoft Azure Outage Disrupts Global Cloud Services As Recovery Efforts Continue
- Summary: Azure outage disrupted global cloud services, impacting Microsoft’s cloud revenue and customer operations.
- Date: 2026-12-14 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxNZG9aWUYzbHhJSndKZUR0WVhkZVBTRnJOWUhKRERiSXl2ZW1pMThlSldacHUxZWV0alh0dUVoN05kLUd4Y1dQWS1OQW1JNFJHcnV3clhfa3loZ3ZNWW5ZQ1FramlkVHBYMGVNZFJOSHZNN3FUc0N6Tm85LWJ3eFRsa3VNRUIxSjhWcGN5dEh6TXFVeFlqUVQyLVg0ZW5KaHVZc1pYMEptb1JzcmNMcUVLZ0QxWXd0aWFjcFpRa2RiUVZxT0Jmd1JSc3JnZUNQZVF0Y0ttQzBIai1FVXNjSUE?oc=5>

## RISKS

### Microsoft’s Brad Smith urges Congress to accelerate AI regulation amid threats (MSFT)
- Summary: MSFT leadership calls for faster AI regulation, indicating potential compliance costs and operational constraints.
- Date: 2026-12-13 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxPaFI5T0tOYk9uRGZaazRMbzBXVXMyb3dEQTNhTV8xVmxUWmRrekhEMXBnSEJ3Y0RIR1F2NTc4akN6endCdFhIc05idGFXVlYwUnpQblFycnJMMk1EUHFxTVIxOTB5b01Rb0ZwN29OWmV2VUlOWXlVNTVRbnM1MlZBTUltVWl2Q0UtcW5vWFJxNXl1ZTJiWkx6X2Qwb1lUeDRnUW0wWnBCZTdrTUY0aG4wS0ZmWDZSWVk?oc=5>

### Microsoft Paid $150M for Apple Stock; in MSFT, $3.68B Now
- Summary: MSFT invested $150M in Apple shares, increasing its cash holdings to $3.68B, a neutral financial move.
- Date: 2026-12-13 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxNaVV5akg0VlM4MEJPdkxMRWZGLUZLc3dqV1dCWHl6SW5ZdGN6U0NmUjRhMk1UZW42SlhiNzVCTzh6Yml5SGJqVXV4UzA0QjFPTndwUjVlWDM5dEphRDhNdk1FbThRcG9Jc3dTT3lENGp1S1RfcHBhVzJVenBqS0FSZzZRYW1QNDRj?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MSFT** | **22.07** | **6.67** | **15.80** | **18.80** | **3,139,869,343,744.00 USD** | **-9.78** |
| ORCL | 18.74 | 4.13 | 11.21 | 37.60 | 342,435,954,688.00 USD | -47.40 |
| GOOGL | 13.78 | 4.92 | 17.14 | 24.70 | 3,245,124,091,904.00 USD | -13.57 |
| AMZN | 20.50 | 4.47 | 15.95 | 12.10 | 2,742,210,789,376.00 USD | 11.98 |

Peers fetched as_of: 2026-12-14; MSFT reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-14

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-28
- Revenue (latest available single quarter): 19,953,000,000.00 USD; period 2010-10-01/2010-12-31; fiscal year/reporting period 2011/Q2
- Net income (latest available single quarter): 36,629,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/789019/000119312526436133/msft-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMinAFBVV95cUxQWkFMUURWU1NkRHQtT3lpM0N5bF9jQWs4QkxiS2hyRUVoU21RdFEtS1lCQkdXUnNrUlVYRkhhbFVPMV9OREduSUQ3UGF3RWdOYzlTczBteGl1U3NPTXhMOEtXeWhXdmVxQS1lQTZZN1I4c2l3WUVRdW9hNGdMTTBGck5DaUV5a0UtR2tucWFyelpINmtLZG9qMG5DRFM?oc=5
- https://news.google.com/rss/articles/CBMigwFBVV95cUxNdHRCeWpNdHNHRzFkSHNHX19QeDY1QmVCNmxENjBxQ1lDYmx1V3JiN25CZjludUNYRkNVZFBMbWpfUFR4WHFsNFJpTFNEOEl1Z1FjbWJTMjdLdWhSZ0lUSkd5cGRveHAtOEE0ZnFmMkJoSVJFS1ZUYS1JMEtsWGVFZkljdw?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxPTGhlaFg5anNlSktFa2FOQkF4TzJUcVlfRDB3R0NEMmEya3NKblczengxdFZtcm93d3gzZEJWRFVWVk1ONzRNbUtzS2ZnM0VqMWNYVUFLbmJiRkVhUXBTUWo3TlpuR1ZEbDJ0d2x3NHl3dW5VU0FjSzFOWkpCNnhUVjlFOXA5cTE4MVE?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxOYVVZWUVxcDIxZkRSN2JWS2FvanUxOWI1RHRNNjZhcTVNVERuUlJIZGlvTmU3WURKcW9JekRsZUtNcU5vbUNYSHgtclFyRnNqQWV5WGlsdC04NmhHTzM4UFVvRllKeTdzV2sxUXNOR2UxRE1pZnlFcThmRGt6WEdyUGJNeTFuRHc?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQclRZZXI0YW5wY01WMlBkTFJReVpDXzN3WFlqMDAyeGFmUmJGNnBkNWRtcFFpQkhEQXVXYy1wTE8xRjdtOVd4ZUpqRm1ILThFV3N0YWh1XzBPODJrdUtXZDlLMnF1cTV2TUxfOU5ITXZ2TlRvLXJRWk53NHExZ0V0Y1Q4RURJZnJFX1kzZ2trMkdYcmdoeU93UmVGVlhiTk0?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPOWhqeFNJalhDc1hvSVotZWkxRzJ5bGVqY3NnbDRHanZKOHZ4T1lvOUY2bzdKb1NWc0xmeG9rUG8wVFpzUTZjLVdySjctaExVelZBVUpyZUVBa1Rya01vY211cDNhem9BMkh4WXAwaks2ZWFETmpZTVdVRlFCeExOa29Kd2tnSjBVbDBaa3Z3RFozYVVCN2RYd1NFLWNPekxMa3dTS2ZIWTdJdHVla0E?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxQQXNMMFk5Y1JhY0JkaVBxakg0aVVQdkpJN1BmVmVhVktOVnlQcTMzRkZiNWZSMnRqZTZXQ0dPXzZublJYYWxicHVSYlNyZUMtOXBfVU5uNTZGcHpiallUZlQ0djctdWZ2WVJIc0lFX3FJWDNrZkJxanJMUzl6bmpZNzFqNUIxR1lmM0xSU2lSWjFza1R2NlN0UXNvLUFfTkJqRnhpWk9VV0xrUGxPNUVEeGpZQmktYUl1M1hMZFNKdF80cU5MaFpRcUlOcy1QWHpHUHRJVHd4d0NaXzlLenc?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxNZG9aWUYzbHhJSndKZUR0WVhkZVBTRnJOWUhKRERiSXl2ZW1pMThlSldacHUxZWV0alh0dUVoN05kLUd4Y1dQWS1OQW1JNFJHcnV3clhfa3loZ3ZNWW5ZQ1FramlkVHBYMGVNZFJOSHZNN3FUc0N6Tm85LWJ3eFRsa3VNRUIxSjhWcGN5dEh6TXFVeFlqUVQyLVg0ZW5KaHVZc1pYMEptb1JzcmNMcUVLZ0QxWXd0aWFjcFpRa2RiUVZxT0Jmd1JSc3JnZUNQZVF0Y0ttQzBIai1FVXNjSUE?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxPaFI5T0tOYk9uRGZaazRMbzBXVXMyb3dEQTNhTV8xVmxUWmRrekhEMXBnSEJ3Y0RIR1F2NTc4akN6endCdFhIc05idGFXVlYwUnpQblFycnJMMk1EUHFxTVIxOTB5b01Rb0ZwN29OWmV2VUlOWXlVNTVRbnM1MlZBTUltVWl2Q0UtcW5vWFJxNXl1ZTJiWkx6X2Qwb1lUeDRnUW0wWnBCZTdrTUY0aG4wS0ZmWDZSWVk?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxNaVV5akg0VlM4MEJPdkxMRWZGLUZLc3dqV1dCWHl6SW5ZdGN6U0NmUjRhMk1UZW42SlhiNzVCTzh6Yml5SGJqVXV4UzA0QjFPTndwUjVlWDM5dEphRDhNdk1FbThRcG9Jc3dTT3lENGp1S1RfcHBhVzJVenBqS0FSZzZRYW1QNDRj?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
