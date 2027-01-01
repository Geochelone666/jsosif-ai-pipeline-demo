# PFE Intelligence Report

- ticker: **PFE**
- Report as_of: **2026-12-31**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/PFE/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PFE/key-statistics/
- AI analysis snapshot as_of: **2026-12-31**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-01T05:25:30.274614+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 8, 'rule': 2, 'ai': 5, 'unknown': 0, 'irrelevant': 1})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261231T045607Z-fd6afa06/PFE** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **6**; {'directional_claim_without_event_type': 5, 'negative_sentiment_in_tailwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 8 unique headlines; 6 named publishers; 0 exact duplicates; 8 HTTPS source links; largest publisher share 37.5%; oldest publication 2026-12-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 26.4100 |
| Return 1D (%) | -0.5273 |
| Return 1W (%) | -1.1232 |
| Return 1M (%) | -7.6250 |
| Return YTD (%) | 13.1673 |
| Return 1Y (%) | 13.1673 |
| Annualized volatility (%) | 21.6530 |
| Beta vs SPY | 0.1994 |
| Max drawdown (%) | -15.9717 |
| Sharpe (rf=0) | 0.6815 |
| Downside deviation (rf=0, %) | 14.7297 |
| Sortino (rf=0) | 1.0019 |
| Historical VaR 95% (1D, %) | 2.1031 |
| Historical ES 95% (1D, %) | 2.8763 |
| Correlation vs SPY | 0.1463 |
| Tracking error vs SPY (%) | 24.9120 |
| P/E (trailing) | 38.28 |
| P/B | 1.69 |
| EV/EBITDA | 8.02 |
| Revenue growth (%) | -0.40 |
| Forward P/E (estimate) | 8.97 |
| Gross margin (%) | 74.90 |
| Operating margin (%) | 29.07 |
| Return on equity (%) | 4.47 |
| Free cash flow yield (%) | 8.64 |
| MA50 | 28.2511 |
| Close vs MA50 (%) | -6.5168 |
| MA200 | 26.4881 |
| Close vs MA200 (%) | -0.2949 |
| RSI (14, Wilder) | 38.9663 |
| MACD (12,26) | -0.5203 |
| MACD signal (9) | -0.5421 |
| MACD histogram | 0.0218 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PFE': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 26.4100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.5273 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.1232 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -7.6250 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 13.1673 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 13.1673 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 21.6530 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.7297 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.0019 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1031 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.8763 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1463 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.9120 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1994 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.9717 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6815 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.9699 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.8980 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 29.0660 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 4.4680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 8.6406 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 38.2754 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 38.9663 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0218 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.5168 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -0.2949 -> Slightly below the moving-average trend level.

## TAILWINDS

### Is Trending Stock Pfizer Inc. (PFE) a Buy Now?
- Summary: Opinion piece questioning if Pfizer stock is a good buy.
- Date: 2026-12-28 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOelFNSzZwNEJJYU16RC1ScDVUb2N3WFdSN3hGNWhoZnNhQUw1NHdQejE5V0IwSjdhMGJNaHR2S1gyOUIzWXoxYW9neXZEUVFwN1JQNklLc2pfZWNteUVNNktFUEQ2RzRCYng5VXQxUXV5YVM1Vm81N2tMbEhLUzdhblhfLVZSdGt6bXQ1MDRTUkdqOGRwV01IT1l3?oc=5>

### Pfizer: Pointless To Fight Against The Market (Rating Downgrade)
- Summary: Article claims Pfizer's efforts are futile amid market downgrade.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOeVhLaGdkdXh4VmVfQVJCODZ4VV80X0JMTU12WjZidUNlZ2w5bFd6YzJxYWhmNWJpR0RmeHZwQUlXTWtNQjNkVGd1Wkh4dDhaOXNJMFhUcmlabVNOWUVscmVhaU0walk5ZFh5eHFkLUNnWF9PWWtQdnFyOU5vdWdUOUh2aUo2YlJhY2FsdmJzRkJHOXdmUV9FOHVReU9MLVBzQjZhcA?oc=5>

### Should Expanded Cancer Drug Approval Require Action From Pfizer (PFE) Investors?
- Summary: Questioning investor response to expanded cancer drug approval.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOOVQ0UzBJbW9MZzEyWG11aFJ4eFJfOWtmaUU1aFNQV2R2SmEyb2NHVlJYM21Namc4SGJGazZwaG9RNlZPTWNERXU0cWtxYWo3eWRHa0ExdEYtbWNqd0VYVlJhbWdyMEFudk1LaENFV3hpSXdEaUNhNlQ2aWEyekYtN0JENFJwSDVWRWljTDZfYzA2QTc2cXEzdXd1TzJFNjg?oc=5>

### PFE Stock Price Prediction 2026-2027 | Pfizer Forecast
- Summary: Forecasting Pfizer stock price for 2026-2027.
- Date: 2026-12-27 | Impact: low | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxQTUJPYTlsQlljbXN0V2YxbzN0eUhJVk5ZaHZLeDR5cVBSb1VtbXA2bng2eDgxSkRiUklNWDRmazI0U3R1TGh2aTFOVi1PZUhIb0xjcGlPNG1yZEhzT1FiaDBzNllqbzZQVzFyOGhTUFEzRV9nbHNhMVlOb005M2p3cUhRdDI4MUpNeUtSN29tcVg?oc=5>

### Is Pfizer (PFE) Fully Valued After Its Recent Oncology Moves?
- Summary: Analysis of Pfizer's valuation post oncology developments.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxQWURNVldLOUJhRUZiREdmamlaMGtKWUVYcFcwNlY2RFd0bGlkZ1lDZGJkelo2OEM0SXZ1QmtxWElWcHNrRHk5Z3RiTEg2NnN2UVhGQVBTRExadS1ONERhMnNKYzNvY3YzbHBXTm5VMzdOZEVVOGJDTXpQVEFwOEszQ0xlcHZaZW0wbG02MV9DM0MwY0JIcGtzYl9Ka2NfM0RaUXZORFU1RVlTdHVQMmlGU3VxR2JUX2YxZmhCNTNKVE9ZS0tXVnNwU2pqTXhJcElz0gHWAUFVX3lxTE9wYmdGLTNtN2RmaFAxVXhEM1dIdHVCNXJpeTVocVJMQ0ZxSnlHdTJkdTFQeFdWcS1GMTlTdF9fclBiSm1UdkpzWUI5TVFYb3dCYTBmVWZjVUQ3Qzg1U29OMVVDV1Q0am8xMDRINTJFSTdaOUJuZnBHMEZRSDNrNlNxRXZpSElPOWltblBydzFBUS15ZXhkc2FDSngwLWlEb2RNR21WVWNacl9wQWU4SU1TMXE1OTY0YWtBeTRIN1AwNkhmdTM5VGlYVzk3X2o5cnRMVnN2UlE?oc=5>

## HEADWINDS

### Pfizer (NYSE:PFE) Stock Is Little Changed Premarket as Futures Slip on Final Day of 2026
- Summary: Pfizer (NYSE:PFE) Stock Is Little Changed Premarket as Futures Slip on Final Day of 2026
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxOSHBIUVZ1QnBWUF9TdGQyckh5WlR2N09Uek14S2FCbkNvTE1CaG5sOWRoN044c3B1Vk83LWZQTWM3LWJWdVg3Vkpfd1ZLTE4tRk9nNmVyb2U0THlDRDd2dVZTZ3hsa1RnRE5LVnMwU2dULXFpeUFsQkZrRFRtVVg4eEFzNzV5R0M4ZktibGV3dUU4dFhJaWFYMUttM2RObHBscEdlMkhxVW1lTm9KR1dsNk1PLWk4QkJIaWtuYWFR?oc=5>

## CATALYSTS

### Pfizer (PFE) On Its HitGen Deal And The Case For An Undervalued Pipeline
- Summary: Pfizer (PFE) On Its HitGen Deal And The Case For An Undervalued Pipeline
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxPcXlHVGtBbEpJMWZDdFRWT3JmcENBX0N1Q3hFVm1zYkR0RFdQQTY5ZVI3TGprTkxTSjI1UnBUSmt5dUtZNi1BVm1wZzRKMlhsVWs5S2xkc3FMNVF5Zm5aU1A4elBuYm0yQnVPREIxNmkwcUQ1ZFVKVVFGV05MU0FLZ01Wd1gyVFpFTGhiUER4QXFBZw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PFE** | **38.28** | **1.69** | **8.02** | **-0.40** | **150,533,144,576.00 USD** | **13.17** |
| MRK | 137.39 | 7.55 | 12.99 | 4.70 | 338,700,107,776.00 USD | 34.07 |
| JNJ | 39.01 | 7.59 | 18.73 | 5.90 | 618,895,376,384.00 USD | 26.86 |
| LLY | 43.06 | 29.36 | 26.38 | 38.60 | 1,181,778,182,144.00 USD | 24.20 |

Peers fetched as_of: 2026-12-31; PFE reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-31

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

- https://news.google.com/rss/articles/CBMimgFBVV95cUxOelFNSzZwNEJJYU16RC1ScDVUb2N3WFdSN3hGNWhoZnNhQUw1NHdQejE5V0IwSjdhMGJNaHR2S1gyOUIzWXoxYW9neXZEUVFwN1JQNklLc2pfZWNteUVNNktFUEQ2RzRCYng5VXQxUXV5YVM1Vm81N2tMbEhLUzdhblhfLVZSdGt6bXQ1MDRTUkdqOGRwV01IT1l3?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxOeVhLaGdkdXh4VmVfQVJCODZ4VV80X0JMTU12WjZidUNlZ2w5bFd6YzJxYWhmNWJpR0RmeHZwQUlXTWtNQjNkVGd1Wkh4dDhaOXNJMFhUcmlabVNOWUVscmVhaU0walk5ZFh5eHFkLUNnWF9PWWtQdnFyOU5vdWdUOUh2aUo2YlJhY2FsdmJzRkJHOXdmUV9FOHVReU9MLVBzQjZhcA?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOOVQ0UzBJbW9MZzEyWG11aFJ4eFJfOWtmaUU1aFNQV2R2SmEyb2NHVlJYM21Namc4SGJGazZwaG9RNlZPTWNERXU0cWtxYWo3eWRHa0ExdEYtbWNqd0VYVlJhbWdyMEFudk1LaENFV3hpSXdEaUNhNlQ2aWEyekYtN0JENFJwSDVWRWljTDZfYzA2QTc2cXEzdXd1TzJFNjg?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxQTUJPYTlsQlljbXN0V2YxbzN0eUhJVk5ZaHZLeDR5cVBSb1VtbXA2bng2eDgxSkRiUklNWDRmazI0U3R1TGh2aTFOVi1PZUhIb0xjcGlPNG1yZEhzT1FiaDBzNllqbzZQVzFyOGhTUFEzRV9nbHNhMVlOb005M2p3cUhRdDI4MUpNeUtSN29tcVg?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxQWURNVldLOUJhRUZiREdmamlaMGtKWUVYcFcwNlY2RFd0bGlkZ1lDZGJkelo2OEM0SXZ1QmtxWElWcHNrRHk5Z3RiTEg2NnN2UVhGQVBTRExadS1ONERhMnNKYzNvY3YzbHBXTm5VMzdOZEVVOGJDTXpQVEFwOEszQ0xlcHZaZW0wbG02MV9DM0MwY0JIcGtzYl9Ka2NfM0RaUXZORFU1RVlTdHVQMmlGU3VxR2JUX2YxZmhCNTNKVE9ZS0tXVnNwU2pqTXhJcElz0gHWAUFVX3lxTE9wYmdGLTNtN2RmaFAxVXhEM1dIdHVCNXJpeTVocVJMQ0ZxSnlHdTJkdTFQeFdWcS1GMTlTdF9fclBiSm1UdkpzWUI5TVFYb3dCYTBmVWZjVUQ3Qzg1U29OMVVDV1Q0am8xMDRINTJFSTdaOUJuZnBHMEZRSDNrNlNxRXZpSElPOWltblBydzFBUS15ZXhkc2FDSngwLWlEb2RNR21WVWNacl9wQWU4SU1TMXE1OTY0YWtBeTRIN1AwNkhmdTM5VGlYVzk3X2o5cnRMVnN2UlE?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxOSHBIUVZ1QnBWUF9TdGQyckh5WlR2N09Uek14S2FCbkNvTE1CaG5sOWRoN044c3B1Vk83LWZQTWM3LWJWdVg3Vkpfd1ZLTE4tRk9nNmVyb2U0THlDRDd2dVZTZ3hsa1RnRE5LVnMwU2dULXFpeUFsQkZrRFRtVVg4eEFzNzV5R0M4ZktibGV3dUU4dFhJaWFYMUttM2RObHBscEdlMkhxVW1lTm9KR1dsNk1PLWk4QkJIaWtuYWFR?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxPcXlHVGtBbEpJMWZDdFRWT3JmcENBX0N1Q3hFVm1zYkR0RFdQQTY5ZVI3TGprTkxTSjI1UnBUSmt5dUtZNi1BVm1wZzRKMlhsVWs5S2xkc3FMNVF5Zm5aU1A4elBuYm0yQnVPREIxNmkwcUQ1ZFVKVVFGV05MU0FLZ01Wd1gyVFpFTGhiUER4QXFBZw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
