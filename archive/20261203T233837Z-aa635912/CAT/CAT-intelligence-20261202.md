# CAT Intelligence Report

- ticker: **CAT**
- Report as_of: **2026-12-02**
- Market data as_of: **2026-12-02**
- Quant sources: https://finance.yahoo.com/quote/CAT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CAT/key-statistics/
- AI analysis snapshot as_of: **2026-12-02**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-03T23:51:41.709772+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 12, 'rule': 3, 'ai': 1, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/CAT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'directional_claim_without_event_type': 1}
- RSS source audit (metadata only, not article fact-checking): 12 unique headlines; 7 named publishers; 0 exact duplicates; 12 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 586.1600 |
| Return 1D (%) | -0.6525 |
| Return 1W (%) | 7.8114 |
| Return 1M (%) | -4.4751 |
| Return YTD (%) | 3.1900 |
| Return 1Y (%) | 1.4893 |
| Annualized volatility (%) | 42.8932 |
| Beta vs SPY | 1.8193 |
| Max drawdown (%) | -51.8628 |
| Sharpe (rf=0) | 0.2484 |
| Downside deviation (rf=0, %) | 30.2564 |
| Sortino (rf=0) | 0.3522 |
| Historical VaR 95% (1D, %) | 4.5111 |
| Historical ES 95% (1D, %) | 5.8851 |
| Correlation vs SPY | 0.6369 |
| Tracking error vs SPY (%) | 35.2822 |
| P/E (trailing) | 23.40 |
| P/B | 12.70 |
| EV/EBITDA | 18.34 |
| Revenue growth (%) | 17.30 |
| Forward P/E (estimate) | 18.54 |
| Gross margin (%) | 29.54 |
| Operating margin (%) | 18.76 |
| Return on equity (%) | 56.14 |
| Free cash flow yield (%) | 1.46 |
| MA50 | 680.5416 |
| Close vs MA50 (%) | -13.8686 |
| MA200 | 794.5597 |
| Close vs MA200 (%) | -26.2283 |
| RSI (14, Wilder) | 45.9562 |
| MACD (12,26) | -29.4759 |
| MACD signal (9) | -39.9341 |
| MACD histogram | 10.4583 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CAT': 294, 'SPY': 294}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 586.1600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.6525 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 7.8114 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.4751 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 3.1900 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 1.4893 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 42.8932 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 30.2564 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3522 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.5111 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8851 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6369 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 35.2822 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.8193 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -51.8628 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2484 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.5354 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 29.5420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 18.7610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 56.1350 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.4566 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.3952 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 45.9562 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 10.4583 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -13.8686 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -26.2283 -> Clearly below the moving-average trend level.

## TAILWINDS

### Caterpillar Inc Stock (CAT) Moved Up by 3.17% on Dec 1: What Investors Need To Know
- Summary: Caterpillar Inc Stock (CAT) Moved Up by 3.17% on Dec 1: What Investors Need To Know
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxOUTZXdWs2TzhuNEdvTmNlRnBhNjZJU1JKWjN4d09TZ25vZHRFREsyRUxBd0ZyU2p1NldRenpzdy1oeGp6STh2NU9UYk5MYmU0WHlLM2JhT0lMMTRaWDF2bG9WTEpqLXMtWGEyN2wyRk4zNS14X2RLcDV6aVc4Z1JRSzJjNFR2dzZXb3c?oc=5>

### Caterpillar Inc Stock (CAT) Moved Up by 3.20% on Nov 30: Facts Behind the Movement
- Summary: Caterpillar Inc Stock (CAT) Moved Up by 3.20% on Nov 30: Facts Behind the Movement
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxONk54cHFsUVlEQ2U4ZlVBQUpuWlFleEZsWkNuQTJJbkM2SlM4MEtKVkJmeXJpX1lSNnEwRTRnUTVWWXY0UUFuMlp2cTBiajlXWm53enZDdjVGVjdaek5nbWNPbmdnNFgtdXdtWkZuVjZ2VjRma0dFaW9uU29HMkZ2ZjZBZlBxQzhnMEE?oc=5>

### Caterpillar Inc Stock (CAT) Moved Up by 3.12% on Nov 27: A Full Analysis
- Summary: Caterpillar Inc Stock (CAT) Moved Up by 3.12% on Nov 27: A Full Analysis
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxPeXBtOXZOUDBHNG1oNENSZzhwRXlScHdCeko0QjU1RzNDMDg1U3VaQW9INEFqMHQ3SUYwTXkwQkdmYzU3SFVMR2l3X1d0UTlzQlVjMmE5alNxTnFkRmt3VnEyQlp2V1VOcUs2MlhlZ3YwZ21QNDBDcE9jaG9VUFRlNXZ4Tzc3aTVzNXc?oc=5>

### Caterpillar Stock: Is CAT Underperforming the Industrials Sector?
- Summary: Questioning CAT's performance relative to industrial peers.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxOWVpHMzMyazV5VFZ0M2RjMzI0RWwwbXlRZ1JyYzFja2NsRnFKUVJiZTJ3bFlOSU16eENWSGZrS2JfUm55d3dDRmhKOXpReDQ4YWtPcVdwVWVvM1YtX1hNV296b3JRMThxZXUyR193M0FlX2t2RV9vOEVYdkxVdlRqZ3FuUDROLTJNSjhMUlFyMzJOOGNnaDRCWFlFNFdlVHpkQ0drS0RnYjk3SHc?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

No items in this run

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CAT** | **23.40** | **12.70** | **18.34** | **17.30** | **272,776,462,336.00 USD** | **1.49** |
| DE | 36.34 | 6.35 | 25.67 | -1.80 | 179,513,901,056.00 USD | 39.16 |
| CNH | 58.86 | 1.96 | 36.18 | -1.00 | 19,848,261,632.00 USD | 31.32 |
| CMI | 19.05 | 4.69 | 12.41 | 13.50 | 62,541,873,152.00 USD | -9.03 |

Peers fetched as_of: 2026-12-02; CAT reuses existing data (market data as_of: 2026-12-02); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-02

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 20,682,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 1,141,000,000.00 USD; period 2011-07-01/2011-09-30; fiscal year/reporting period 2011/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/18230/000001823026000057/cat-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiigFBVV95cUxOUTZXdWs2TzhuNEdvTmNlRnBhNjZJU1JKWjN4d09TZ25vZHRFREsyRUxBd0ZyU2p1NldRenpzdy1oeGp6STh2NU9UYk5MYmU0WHlLM2JhT0lMMTRaWDF2bG9WTEpqLXMtWGEyN2wyRk4zNS14X2RLcDV6aVc4Z1JRSzJjNFR2dzZXb3c?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxONk54cHFsUVlEQ2U4ZlVBQUpuWlFleEZsWkNuQTJJbkM2SlM4MEtKVkJmeXJpX1lSNnEwRTRnUTVWWXY0UUFuMlp2cTBiajlXWm53enZDdjVGVjdaek5nbWNPbmdnNFgtdXdtWkZuVjZ2VjRma0dFaW9uU29HMkZ2ZjZBZlBxQzhnMEE?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxPeXBtOXZOUDBHNG1oNENSZzhwRXlScHdCeko0QjU1RzNDMDg1U3VaQW9INEFqMHQ3SUYwTXkwQkdmYzU3SFVMR2l3X1d0UTlzQlVjMmE5alNxTnFkRmt3VnEyQlp2V1VOcUs2MlhlZ3YwZ21QNDBDcE9jaG9VUFRlNXZ4Tzc3aTVzNXc?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxOWVpHMzMyazV5VFZ0M2RjMzI0RWwwbXlRZ1JyYzFja2NsRnFKUVJiZTJ3bFlOSU16eENWSGZrS2JfUm55d3dDRmhKOXpReDQ4YWtPcVdwVWVvM1YtX1hNV296b3JRMThxZXUyR193M0FlX2t2RV9vOEVYdkxVdlRqZ3FuUDROLTJNSjhMUlFyMzJOOGNnaDRCWFlFNFdlVHpkQ0drS0RnYjk3SHc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
