# VRTX Intelligence Report

- ticker: **VRTX**
- Report as_of: **2026-12-08**
- Market data as_of: **2026-12-08**
- Quant sources: https://finance.yahoo.com/quote/VRTX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/VRTX/key-statistics/
- AI analysis snapshot as_of: **2026-12-08**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-09T09:36:12.072190+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 9, 'rule': 0, 'ai': 5, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/VRTX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 9 unique headlines; 7 named publishers; 0 exact duplicates; 9 HTTPS source links; largest publisher share 22.22%; oldest publication 2026-12-01

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 540.0000 |
| Return 1D (%) | -1.1080 |
| Return 1W (%) | 3.9001 |
| Return 1M (%) | -1.2960 |
| Return YTD (%) | 19.1106 |
| Return 1Y (%) | 22.1609 |
| Annualized volatility (%) | 30.2354 |
| Beta vs SPY | 0.3993 |
| Max drawdown (%) | -15.2113 |
| Sharpe (rf=0) | 0.8144 |
| Downside deviation (rf=0, %) | 18.9430 |
| Sortino (rf=0) | 1.2998 |
| Historical VaR 95% (1D, %) | 2.9188 |
| Historical ES 95% (1D, %) | 3.6618 |
| Correlation vs SPY | 0.1997 |
| Tracking error vs SPY (%) | 30.9882 |
| P/E (trailing) | 35.13 |
| P/B | 6.55 |
| EV/EBITDA | 26.88 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 27.11 |
| Gross margin (%) | 54.81 |
| Operating margin (%) | 37.79 |
| Return on equity (%) | 20.80 |
| Free cash flow yield (%) | 1.71 |
| MA50 | 527.8120 |
| Close vs MA50 (%) | 2.3092 |
| MA200 | 488.5778 |
| Close vs MA200 (%) | 10.5249 |
| RSI (14, Wilder) | 51.4807 |
| MACD (12,26) | 2.2689 |
| MACD signal (9) | 2.3653 |
| MACD histogram | -0.0964 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'VRTX': 298, 'SPY': 298}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 540.0000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.1080 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.9001 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.2960 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 19.1106 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 22.1609 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 30.2354 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 18.9430 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.2998 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9188 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.6618 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1997 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 30.9882 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3993 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.2113 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.8144 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 27.1123 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.8090 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7920 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 20.8020 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.7075 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 35.1334 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 51.4807 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0964 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.3092 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 10.5249 -> Clearly above the moving-average trend level.

## TAILWINDS

### Brokers Suggest Investing in Vertex (VRTX): Read This Before Placing a Bet
- Summary: Brokers recommend investing in Vertex, suggesting potential upside.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQRVV3M1lDOWJVX3FmWVJEcjZxUDNuNTM3YlBRV0hQbWc5SkEtUXJ3cTV1ejl1UW4wOE1ZVUpMUFZ5bHFkNl84V2VDNUVlQTNYaGtOajFtaVNhdjhzNVlqOG8xUjdSOVl6U0o0cVkwM1hSQlgyQ2NYeXNpWmJmUmZDVTZBUk9tdkhNNjhMZ0xmSQ?oc=5>

### 5 Big Funds Bought Vertex Pharmaceuticals Last Quarter, While 6 Sold. Who’s Right?
- Summary: Large funds bought and sold Vertex shares, indicating market activity.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOUXoxQnUwZXBxYjU1ZkktUHFzWWZsMXd5Qzc2MDBXMDRRQktiaDBSb3ZWNDdjZ2g0QUhnaDhRUlNQa2hkVDcyZktCVWdOV1RmdHVXanBOemVYemhtQ1h4ZlV6ZEhhdXE5dTZucXM0OE8tZWRScHJNQjZKV2Ixb2tWZlpGRG1SdHo0MTk5QXRveHhjNVpfX2xTNjNhbFRtVHRRUUF1N1NSYw?oc=5>

### Vertex Pharmaceuticals Stocks Climb 3.02% as CEO Calls FDA Questions Addressable
- Summary: Vertex shares rise after CEO says FDA questions are addressable.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxPUWlsb1RMeGliN0xTVkRKc1lVM3JVLV9LczZzNVhkazFRLV9VdGFRMnp1cGdUT2tkYlY4TmgzVnBLU0FLcWphYUFlUDRkTkI0b0lyUkxPQTMxbk56MUwxS2RhT0MyamdBZE9oeTUwZF9DMmVLMjNlSXVVWHlhenlvZ1ZwTGlWMERyeWM2TmNVRDRFVUZtRzg1cDRGSEM4eUdCeEpXb05MeEZ2M1ppMGh5bHM0SkplejlGUGtnQURoNWZzTzZmQWl2bzdCU00zcVFnZ0poVFdn?oc=5>

## HEADWINDS

### Vertex (VRTX) Down 2.1% Since Last Earnings Report: Can It Rebound?
- Summary: Stock fell 2.1% post-earnings, questioning rebound potential.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxPZ0MwX1RCcjdHNzF4cVVxa1BkVDZ5V1ZXVTR5UE9ON1Fyd1dvWVNHUWU4NnJialkwWG84dUZGVnoyYTl2a0dkQmpMcGxJQ0pkRzZqUTRzeWY2RzZUTGpjYjJjN2I2VnNzNE5EcFpkWmV3RVpMdjBYcFR2Q3FrRFpDYTFnZVpFajVRUTYxS1B1cG8?oc=5>

## CATALYSTS

### Analysts Are Bullish on Top Healthcare Stocks: Palvella Therapeutics (PVLA), Vertex Pharmaceuticals (VRTX)
- Summary: Analysts express positive outlook for Vertex, indicating potential upside.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgJBVV95cUxOSTFDcC1VOVc3S0laNU5rRnNVLVo4U1c5UnN6TjZ2VjlmRC1uZFY3M3RVanp6ekpKRTBYLTdUVUVvUFBFUk1rd0xMallPcU5WbTBNZ1lNLU4wblJULWxYTDE5bXNhdFYzdmJmZGhQTUZ0aEstdk92M3pUaEFyV1B5Si1oNUU4eG5HTGdUYVZTc01fUFZYQ2ViRVhyendvVW9RNm5sQWJYUXZid3AwYzVoS3M2XzVmTUNWb2duODFKNzZ5QVA3VWoyTUVYX0xRVDBZd2dtRUpCQXlHSzExQlE5dGFCTGp6U2MyMUZVcG8wQnZQdXJVa0oyWUhDZnBGSkRSSjdYMElEcXBpSlUzWVZpRzNPNUsxZw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **VRTX** | **35.13** | **6.55** | **26.88** | **11.80** | **136,910,348,288.00 USD** | **22.16** |
| REGN | 22.88 | 3.18 | 17.68 | 36.30 | 109,704,380,416.00 USD | 51.53 |
| BIIB | 129.90 | 2.34 | 15.40 | 10.60 | 44,354,936,832.00 USD | 66.29 |
| AMGN | 27.91 | 18.13 | 17.07 | 8.50 | 260,243,324,928.00 USD | 53.72 |

Peers fetched as_of: 2026-12-08; VRTX reuses existing data (market data as_of: 2026-12-08); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-02-11 (yfinance; expected dates may change)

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
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 640,799,000.00 USD; period 2018-01-01/2018-03-31; fiscal year/reporting period 2018/Q1
- Net income (latest available single quarter): 653,600,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/875320/000087532026000291/vrtx-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMijwFBVV95cUxQRVV3M1lDOWJVX3FmWVJEcjZxUDNuNTM3YlBRV0hQbWc5SkEtUXJ3cTV1ejl1UW4wOE1ZVUpMUFZ5bHFkNl84V2VDNUVlQTNYaGtOajFtaVNhdjhzNVlqOG8xUjdSOVl6U0o0cVkwM1hSQlgyQ2NYeXNpWmJmUmZDVTZBUk9tdkhNNjhMZ0xmSQ?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOUXoxQnUwZXBxYjU1ZkktUHFzWWZsMXd5Qzc2MDBXMDRRQktiaDBSb3ZWNDdjZ2g0QUhnaDhRUlNQa2hkVDcyZktCVWdOV1RmdHVXanBOemVYemhtQ1h4ZlV6ZEhhdXE5dTZucXM0OE8tZWRScHJNQjZKV2Ixb2tWZlpGRG1SdHo0MTk5QXRveHhjNVpfX2xTNjNhbFRtVHRRUUF1N1NSYw?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxPUWlsb1RMeGliN0xTVkRKc1lVM3JVLV9LczZzNVhkazFRLV9VdGFRMnp1cGdUT2tkYlY4TmgzVnBLU0FLcWphYUFlUDRkTkI0b0lyUkxPQTMxbk56MUwxS2RhT0MyamdBZE9oeTUwZF9DMmVLMjNlSXVVWHlhenlvZ1ZwTGlWMERyeWM2TmNVRDRFVUZtRzg1cDRGSEM4eUdCeEpXb05MeEZ2M1ppMGh5bHM0SkplejlGUGtnQURoNWZzTzZmQWl2bzdCU00zcVFnZ0poVFdn?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPZ0MwX1RCcjdHNzF4cVVxa1BkVDZ5V1ZXVTR5UE9ON1Fyd1dvWVNHUWU4NnJialkwWG84dUZGVnoyYTl2a0dkQmpMcGxJQ0pkRzZqUTRzeWY2RzZUTGpjYjJjN2I2VnNzNE5EcFpkWmV3RVpMdjBYcFR2Q3FrRFpDYTFnZVpFajVRUTYxS1B1cG8?oc=5
- https://news.google.com/rss/articles/CBMilgJBVV95cUxOSTFDcC1VOVc3S0laNU5rRnNVLVo4U1c5UnN6TjZ2VjlmRC1uZFY3M3RVanp6ekpKRTBYLTdUVUVvUFBFUk1rd0xMallPcU5WbTBNZ1lNLU4wblJULWxYTDE5bXNhdFYzdmJmZGhQTUZ0aEstdk92M3pUaEFyV1B5Si1oNUU4eG5HTGdUYVZTc01fUFZYQ2ViRVhyendvVW9RNm5sQWJYUXZid3AwYzVoS3M2XzVmTUNWb2duODFKNzZ5QVA3VWoyTUVYX0xRVDBZd2dtRUpCQXlHSzExQlE5dGFCTGp6U2MyMUZVcG8wQnZQdXJVa0oyWUhDZnBGSkRSSjdYMElEcXBpSlUzWVZpRzNPNUsxZw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
