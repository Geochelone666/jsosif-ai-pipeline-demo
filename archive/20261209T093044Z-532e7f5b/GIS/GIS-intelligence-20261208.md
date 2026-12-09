# GIS Intelligence Report

- ticker: **GIS**
- Report as_of: **2026-12-08**
- Market data as_of: **2026-12-08**
- Quant sources: https://finance.yahoo.com/quote/GIS/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/GIS/key-statistics/
- AI analysis snapshot as_of: **2026-12-08**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-09T09:46:19.821836+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 11, 'rule': 1, 'ai': 6, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/GIS** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 11 unique headlines; 6 named publishers; 0 exact duplicates; 11 HTTPS source links; largest publisher share 18.18%; oldest publication 2026-12-01

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 32.7200 |
| Return 1D (%) | -1.4458 |
| Return 1W (%) | -2.6190 |
| Return 1M (%) | -7.8569 |
| Return YTD (%) | -24.7797 |
| Return 1Y (%) | -23.8959 |
| Annualized volatility (%) | 31.5599 |
| Beta vs SPY | -0.4353 |
| Max drawdown (%) | -33.2524 |
| Sharpe (rf=0) | -0.7118 |
| Downside deviation (rf=0, %) | 22.0607 |
| Sortino (rf=0) | -1.0182 |
| Historical VaR 95% (1D, %) | 3.0349 |
| Historical ES 95% (1D, %) | 3.9673 |
| Correlation vs SPY | -0.2086 |
| Tracking error vs SPY (%) | 37.7361 |
| P/E (trailing) | N/A |
| P/B | 2.35 |
| EV/EBITDA | 8.99 |
| Revenue growth (%) | -2.80 |
| Forward P/E (estimate) | 10.48 |
| Gross margin (%) | 33.73 |
| Operating margin (%) | 15.62 |
| Return on equity (%) | -10.49 |
| Free cash flow yield (%) | 7.45 |
| MA50 | 33.6571 |
| Close vs MA50 (%) | -2.7844 |
| MA200 | 35.0891 |
| Close vs MA200 (%) | -6.7517 |
| RSI (14, Wilder) | 40.0227 |
| MACD (12,26) | -0.2705 |
| MACD signal (9) | 0.0213 |
| MACD histogram | -0.2918 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'GIS': 298, 'SPY': 298}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 32.7200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.4458 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.6190 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -7.8569 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -24.7797 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -23.8959 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.5599 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.0607 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.0182 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.0349 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9673 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.2086 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 37.7361 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.4353 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -33.2524 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.7118 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 10.4764 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 33.7280 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 15.6240 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: -10.4950 -> Adjusted price fell over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.4456 -> No interpretation rule is available for this metric.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 40.0227 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.2918 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.7844 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -6.7517 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### General Mills: Cheap Enough To Hold, Not Cheap Enough To Buy (NYSE:GIS)
- Summary: Analyst suggests holding GIS shares, not buying.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOY1VoNEhFVWNjeVhubklUX0JhYURvNVZJMWdUMTdWLXBuN194Z1JPVGFzdjhrZGJ0bGtxVk5FdXZnYUp5SGxqbnZhYzhVOENDdVBNN043akJ1MWtwUnJCc0V4dnNqc1J0QjlPRTF0LVlESFhvUG4wV1BRSkl0QVk0dXg2N3k2cUpZdXliTktpbWQ0ekVkM2FBcWJfbEQ3X2Zr?oc=5>

## CATALYSTS

### General Mills (GIS) Stock Looks Below Fair Value As Shares Fell 42%
- Summary: General Mills (GIS) Stock Looks Below Fair Value As Shares Fell 42%
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxQZlBwVUtoaFRYNHhSaV9lMTRKdGNxSTBqRFdJUnBiU1dNNVg5ajBOV3FYVmxSV0RsaXAwZHoxV3ZjZmExVDRxMlhaS29TVmpoZld6UVI2ODhPSEhYOU1fREFOVHhuVVRIWGx6blFJd01nXzdQVUJvTGFfZDVyUjlYX0lFU1NLM0tZVkFoNHllOTE2Vzlqb1BKQ2JMcXBiSEJGVU9fNmx4Y2RXeGw3d2hFRXktSFZVYXFzbEtvT1pmTHZRRVZOSGY3d2FZMjFuSkt3RUg2Q0Mwa0NzZ9IB3wFBVV95cUxNNUx3MzdKMnR2WUZYRlpOYnp2WjRoLXdRZHR2dmlNWGJ6aDNRSHdBaldtcGkwWkpIZFdlY3BLSHNndlB6ZW9xWWVjSDZPbVp3VzdMVXcwZ0ZCRUhJR2ZJNmRZSkFUd0JtYTRVOTc2WFM2OEpMRWFWVFpnLThHNU9raUhlWWRGa1hYTGRqQlYzdi00elF2U2ZwOWlMQmROZlFMbDR3NHV2RTZkWjZOYWo5eVh0aVRoeExlN1VsWjJ2YXBqVnZVUnBuSkVZNjlLOF9VT1lNbDR0MXRsSk5KM0pr?oc=5>

### Why General Mills (NYSE:GIS) Rose as Consumer Staples Rallied
- Summary: GIS shares gained as the consumer staples sector rallied, reflecting positive market sentiment.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQazJNYzVuanhYWmx5UnJ4cDBETU55Y0xBVnZRX0xkY19KN1d5QlQzSEExZ3FjbFY4dlFQYzJoNUs2V29jTGkzUjd2elEzeklONGYzdkxsUHlmVGJyaUZtclc2d1ZGUzNERVVnXzQxSkUtYmx1blpVQXJ4U2tkd3FUYVZrYVUwUDMxMVItZ0dOcEhrZUFjMzhv?oc=5>

### UBS Group Issues Pessimistic Forecast for General Mills (NYSE:GIS) Stock Price
- Summary: UBS issues a negative outlook for GIS stock, highlighting potential downside risks.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxNalNMX0ozZmFjdlJfSVctUDRMbmd3T0lES0xpNzJNR3MtdnBweXRrdDk0d1c2SzF2ZGE3X09VMGs2Y1JacXJBZDBabXlrU0t5UjRBWTNMaTFoX21SNVk5Q19pd244d2RvYU5jRGkzMnR1dGI4RlRzanh3VnRSbGF5dE9YMW9VLVI0WnNDTk80dWxHSlZoSnNvN0hyTHoxMDVIUFFzdlZydU1LMXk3ck5LQzd4TUhyYnJwVGlwRFRpenBtNTYzSjRqVjRORG1RMGx1ZUFUdQ?oc=5>

### Will Protein Shake Launch Change General Mills (GIS) Narrative
- Summary: General Mills plans a protein shake launch, potentially reshaping its product portfolio and market perception.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxNMjdSOFlzdXJBMENmRUtiM3NBVDMwbU03cGI0dlA0STJRN0paSTBneHE0aEg4VFhvNHZQRWpPdjNwMTFMTE93aHJMa3RERFBNVnBLY1NCa0dCUTJpekY2NUhKTTdhQTNjaktpVkY4S3JKU3V0U09UNDFuMm9XTlJrVGFMLVQ4NU5FSzk1UUxBcXBUZmFKdFMtSU9DbjhpRFNySkM2LXJNQjlicFZiWEtCQVpBUFNwRnF1S2tsNGZlMG5iUmJCVEhZem5sZVpWMjZSRUk0eXd5Z1pnUdIB3wFBVV95cUxOTUd3dHBKWjhjZFZNOXREcFNFTHQxcFZJUHNOc19IVVFvWGd3UDR4UktNSjhlYlRMWndWcW5BZm9Cc0J5ekdtS1JHTGhYSW1UMUNKOUZBM2hBV0pFblQtTFE5Q3VKV3RpUmFDSGZVbmZPV1ZvMGNLTGVScEFVNFJfSksyMmxfa3RBdjAxWVJPcE54SkR3Szh4WTZtY2xkY2x2N1JRMjR0UkQ5V3lkbHFCZkVRUGVNTVBGU2t2d0c1MllHbm1BT0g5NW5jRU9mcW5PaWduT3dMeVFkOS1nNWRN?oc=5>

### General Mills, Inc. (GIS) Stock Forecasts
- Summary: Guidance on future performance for GIS.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxOVWM2WFZDNmhGMnFadGdTUXRhaEpjMjlyQk5ha1pvWmg5X3pFU3BlUjlwUkNLRUxwd2dqVU1paHdFSnZsX3d2Vm9vTG1EeEV2VmtLQ2ptcTZQZ3Y3RHQ0NVpWbGZjYzBnTUJGTS13UlRzd2poOEdfb09KMXo4UHhJNTd0cmpzRW9GR1E?oc=5>

### Volume Spotlight on General Mills (NYSE:GIS) Stock: First Quarter Fiscal 2027 Results, Big Squares Launch and Pet Segment
- Summary: Q1 FY2027 earnings and product launches for GIS.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxNQ2RUQVNLYmFTTG5leGxOeU1KZ0NQS1RFc0h2QjFyQWdXb2RLc2dKbnp5RXVZTmpnYlozRzZEVGptN1BrTXd0NE1FU0NGMVg2X2VpaHBHb2RWenVoUEtRYzZGeVdLVkRJeXdEUlBJMVNJWmtOR2s5WHhsWVVvNVY3SVh4cmlBX3V5MTRiMi1tTXdPNVFJQUtidmVVM1R2Y1lINVRDRkgwNkRDaS1fR3F1S2VpVXk2anIycV8yX3JaS3JDUU1vTm5TRlVxWDJSUmRzd0xveWNnQ0xKXzlLb3l1NndQbkw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **GIS** | **N/A** | **2.35** | **8.99** | **-2.80** | **17,494,964,224.00 USD** | **-23.90** |
| KHC | N/A | 0.83 | 8.56 | -2.00 | 29,998,227,456.00 USD | 10.47 |
| CPB | 18.10 | 1.77 | 8.74 | -7.90 | 6,819,196,416.00 USD | -19.21 |
| SJM | 61.53 | 2.45 | 9.82 | -2.00 | 14,476,935,168.00 USD | 39.77 |

Peers fetched as_of: 2026-12-08; GIS reuses existing data (market data as_of: 2026-12-08); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-09-23
- Next expected earnings: 2026-12-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-08

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-09-23
- Revenue (latest available single quarter): 4,389,500,000.00 USD; period 2026-06-01/2026-08-30; fiscal year/reporting period 2027/Q1
- Net income (latest available single quarter): 397,000,000.00 USD; period 2026-06-01/2026-08-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/40704/000162828026063201/gis-20260830.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMioAFBVV95cUxOY1VoNEhFVWNjeVhubklUX0JhYURvNVZJMWdUMTdWLXBuN194Z1JPVGFzdjhrZGJ0bGtxVk5FdXZnYUp5SGxqbnZhYzhVOENDdVBNN043akJ1MWtwUnJCc0V4dnNqc1J0QjlPRTF0LVlESFhvUG4wV1BRSkl0QVk0dXg2N3k2cUpZdXliTktpbWQ0ekVkM2FBcWJfbEQ3X2Zr?oc=5
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxQZlBwVUtoaFRYNHhSaV9lMTRKdGNxSTBqRFdJUnBiU1dNNVg5ajBOV3FYVmxSV0RsaXAwZHoxV3ZjZmExVDRxMlhaS29TVmpoZld6UVI2ODhPSEhYOU1fREFOVHhuVVRIWGx6blFJd01nXzdQVUJvTGFfZDVyUjlYX0lFU1NLM0tZVkFoNHllOTE2Vzlqb1BKQ2JMcXBiSEJGVU9fNmx4Y2RXeGw3d2hFRXktSFZVYXFzbEtvT1pmTHZRRVZOSGY3d2FZMjFuSkt3RUg2Q0Mwa0NzZ9IB3wFBVV95cUxNNUx3MzdKMnR2WUZYRlpOYnp2WjRoLXdRZHR2dmlNWGJ6aDNRSHdBaldtcGkwWkpIZFdlY3BLSHNndlB6ZW9xWWVjSDZPbVp3VzdMVXcwZ0ZCRUhJR2ZJNmRZSkFUd0JtYTRVOTc2WFM2OEpMRWFWVFpnLThHNU9raUhlWWRGa1hYTGRqQlYzdi00elF2U2ZwOWlMQmROZlFMbDR3NHV2RTZkWjZOYWo5eVh0aVRoeExlN1VsWjJ2YXBqVnZVUnBuSkVZNjlLOF9VT1lNbDR0MXRsSk5KM0pr?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQazJNYzVuanhYWmx5UnJ4cDBETU55Y0xBVnZRX0xkY19KN1d5QlQzSEExZ3FjbFY4dlFQYzJoNUs2V29jTGkzUjd2elEzeklONGYzdkxsUHlmVGJyaUZtclc2d1ZGUzNERVVnXzQxSkUtYmx1blpVQXJ4U2tkd3FUYVZrYVUwUDMxMVItZ0dOcEhrZUFjMzhv?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxNalNMX0ozZmFjdlJfSVctUDRMbmd3T0lES0xpNzJNR3MtdnBweXRrdDk0d1c2SzF2ZGE3X09VMGs2Y1JacXJBZDBabXlrU0t5UjRBWTNMaTFoX21SNVk5Q19pd244d2RvYU5jRGkzMnR1dGI4RlRzanh3VnRSbGF5dE9YMW9VLVI0WnNDTk80dWxHSlZoSnNvN0hyTHoxMDVIUFFzdlZydU1LMXk3ck5LQzd4TUhyYnJwVGlwRFRpenBtNTYzSjRqVjRORG1RMGx1ZUFUdQ?oc=5
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxNMjdSOFlzdXJBMENmRUtiM3NBVDMwbU03cGI0dlA0STJRN0paSTBneHE0aEg4VFhvNHZQRWpPdjNwMTFMTE93aHJMa3RERFBNVnBLY1NCa0dCUTJpekY2NUhKTTdhQTNjaktpVkY4S3JKU3V0U09UNDFuMm9XTlJrVGFMLVQ4NU5FSzk1UUxBcXBUZmFKdFMtSU9DbjhpRFNySkM2LXJNQjlicFZiWEtCQVpBUFNwRnF1S2tsNGZlMG5iUmJCVEhZem5sZVpWMjZSRUk0eXd5Z1pnUdIB3wFBVV95cUxOTUd3dHBKWjhjZFZNOXREcFNFTHQxcFZJUHNOc19IVVFvWGd3UDR4UktNSjhlYlRMWndWcW5BZm9Cc0J5ekdtS1JHTGhYSW1UMUNKOUZBM2hBV0pFblQtTFE5Q3VKV3RpUmFDSGZVbmZPV1ZvMGNLTGVScEFVNFJfSksyMmxfa3RBdjAxWVJPcE54SkR3Szh4WTZtY2xkY2x2N1JRMjR0UkQ5V3lkbHFCZkVRUGVNTVBGU2t2d0c1MllHbm1BT0g5NW5jRU9mcW5PaWduT3dMeVFkOS1nNWRN?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxOVWM2WFZDNmhGMnFadGdTUXRhaEpjMjlyQk5ha1pvWmg5X3pFU3BlUjlwUkNLRUxwd2dqVU1paHdFSnZsX3d2Vm9vTG1EeEV2VmtLQ2ptcTZQZ3Y3RHQ0NVpWbGZjYzBnTUJGTS13UlRzd2poOEdfb09KMXo4UHhJNTd0cmpzRW9GR1E?oc=5
- https://news.google.com/rss/articles/CBMi5AFBVV95cUxNQ2RUQVNLYmFTTG5leGxOeU1KZ0NQS1RFc0h2QjFyQWdXb2RLc2dKbnp5RXVZTmpnYlozRzZEVGptN1BrTXd0NE1FU0NGMVg2X2VpaHBHb2RWenVoUEtRYzZGeVdLVkRJeXdEUlBJMVNJWmtOR2s5WHhsWVVvNVY3SVh4cmlBX3V5MTRiMi1tTXdPNVFJQUtidmVVM1R2Y1lINVRDRkgwNkRDaS1fR3F1S2VpVXk2anIycV8yX3JaS3JDUU1vTm5TRlVxWDJSUmRzd0xveWNnQ0xKXzlLb3l1NndQbkw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
