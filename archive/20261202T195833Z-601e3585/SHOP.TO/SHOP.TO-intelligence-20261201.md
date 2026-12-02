# SHOP.TO Intelligence Report

- ticker: **SHOP.TO**
- Report as_of: **2026-12-01**
- Market data as_of: **2026-12-01**
- Quant sources: https://finance.yahoo.com/quote/SHOP.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SHOP.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-02T20:11:06.135495+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 2, 'rule': 2, 'ai': 0, 'unknown': 0})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **0** exact headline/source/date matches; prior report **N/A** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 2 unique headlines; 2 named publishers; 0 exact duplicates; 2 HTTPS source links; largest publisher share 50.0%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 201.2900 |
| Return 1D (%) | 2.6885 |
| Return 1W (%) | 6.5872 |
| Return 1M (%) | -8.6582 |
| Return YTD (%) | -8.9186 |
| Return 1Y (%) | -3.7397 |
| Annualized volatility (%) | 58.9619 |
| Beta vs SPY | 1.6394 |
| Max drawdown (%) | -44.0932 |
| Sharpe (rf=0) | 0.2288 |
| Downside deviation (rf=0, %) | 40.9232 |
| Sortino (rf=0) | 0.3297 |
| Historical VaR 95% (1D, %) | 5.8360 |
| Historical ES 95% (1D, %) | 7.8058 |
| Correlation vs SPY | 0.4164 |
| Tracking error vs SPY (%) | 54.9170 |
| P/E (trailing) | 87.93 |
| P/B | 14.66 |
| EV/EBITDA | 98.31 |
| Revenue growth (%) | 31.60 |
| Forward P/E (estimate) | 59.09 |
| Gross margin (%) | 47.49 |
| Operating margin (%) | 18.07 |
| Return on equity (%) | 16.83 |
| Free cash flow yield (%) | N/A |
| MA50 | 216.7424 |
| Close vs MA50 (%) | -7.1294 |
| MA200 | 182.6770 |
| Close vs MA200 (%) | 10.1890 |
| RSI (14, Wilder) | 47.8825 |
| MACD (12,26) | -6.2805 |
| MACD signal (9) | -6.9731 |
| MACD histogram | 0.6926 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SHOP.TO': 293, 'SPY': 293}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 201.2900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.6885 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 6.5872 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -8.6582 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -8.9186 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -3.7397 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 58.9619 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 40.9232 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3297 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 5.8360 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 7.8058 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4164 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 54.9170 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.6394 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -44.0932 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2288 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 59.0870 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 47.4910 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 18.0700 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 16.8330 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 87.9310 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.8825 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.6926 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -7.1294 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 10.1890 -> Clearly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### Shopify Stock Falls On Black Friday Shopping Data
- Summary: Shopify Stock Falls On Black Friday Shopping Data
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPMTdGbUo1TTdKM29Zel96cHQ1RU5KLUlldllpMEZuczdkZHd5eDhESzR2b05Ga01QY2ZMcUlXb29jbVlrYXhHS1J4RlJPUlVwVHJjeksweXp2U0V5eWNnVzdMOTRvdndnaC1vaTlnVUxGWUhNN1lvX0dNWFB0elgwdnhTOTdYZ2dYV0JJMV9ISEZyWmVjYk5EVw?oc=5>

### Shopify Inc Stock (SHOP) Moved Down by 3.18% on Nov 30: Facts Behind the Movement
- Summary: Shopify Inc Stock (SHOP) Moved Down by 3.18% on Nov 30: Facts Behind the Movement
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPdklfQU1XaUhkMmxlUkJBMXhqLUs4Z3JJUm5ZWVlDd2p3RC1rU2o2OUJZR0hVQ0NqVmZGY19TMTFzQ2VZS256UWlqY3ZwSzlsbWJPQzVEMV8tUUlzTnhfNm5OalU1R0p6eTRfcFZhUzVLaUJjc1lKSlc4Tml4dWN6LWpqRDRKalJ6VkQw?oc=5>

## CATALYSTS

No items in this run

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SHOP.TO** | **87.93** | **14.66** | **98.31** | **31.60** | **262,450,479,104.00 CAD** | **-3.74** |
| WIX | N/A | -1.67 | -24.31 | 12.90 | 2,871,466,752.00 USD | -29.84 |
| CRM | 17.62 | 4.15 | 14.81 | 10.80 | 159,382,175,744.00 USD | -15.76 |
| GDDY | 14.41 | -92.29 | 10.51 | 6.00 | 12,702,919,680.00 USD | -20.67 |

Peers fetched as_of: 2026-12-01; SHOP.TO reuses existing data (market data as_of: 2026-12-01); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: N/A
- Filing date: N/A
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: N/A

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimAFBVV95cUxPMTdGbUo1TTdKM29Zel96cHQ1RU5KLUlldllpMEZuczdkZHd5eDhESzR2b05Ga01QY2ZMcUlXb29jbVlrYXhHS1J4RlJPUlVwVHJjeksweXp2U0V5eWNnVzdMOTRvdndnaC1vaTlnVUxGWUhNN1lvX0dNWFB0elgwdnhTOTdYZ2dYV0JJMV9ISEZyWmVjYk5EVw?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPdklfQU1XaUhkMmxlUkJBMXhqLUs4Z3JJUm5ZWVlDd2p3RC1rU2o2OUJZR0hVQ0NqVmZGY19TMTFzQ2VZS256UWlqY3ZwSzlsbWJPQzVEMV8tUUlzTnhfNm5OalU1R0p6eTRfcFZhUzVLaUJjc1lKSlc4Tml4dWN6LWpqRDRKalJ6VkQw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
