# MCK Intelligence Report

- ticker: **MCK**
- Report as_of: **2026-12-08**
- Market data as_of: **2026-12-08**
- Quant sources: https://finance.yahoo.com/quote/MCK/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MCK/key-statistics/
- AI analysis snapshot as_of: **2026-12-08**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-09T09:48:16.119921+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 8, 'rule': 0, 'ai': 2, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/MCK** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 8 unique headlines; 4 named publishers; 0 exact duplicates; 8 HTTPS source links; largest publisher share 37.5%; oldest publication 2026-12-02

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1084.4100 |
| Return 1D (%) | 0.3990 |
| Return 1W (%) | 3.8031 |
| Return 1M (%) | 2.3112 |
| Return YTD (%) | 32.7112 |
| Return 1Y (%) | 36.4301 |
| Annualized volatility (%) | 31.5391 |
| Beta vs SPY | -0.2168 |
| Max drawdown (%) | -27.1691 |
| Sharpe (rf=0) | 1.1422 |
| Downside deviation (rf=0, %) | 17.9599 |
| Sortino (rf=0) | 2.0058 |
| Historical VaR 95% (1D, %) | 2.5316 |
| Historical ES 95% (1D, %) | 3.5520 |
| Correlation vs SPY | -0.1040 |
| Tracking error vs SPY (%) | 36.3689 |
| P/E (trailing) | 27.86 |
| P/B | -31.54 |
| EV/EBITDA | 18.19 |
| Revenue growth (%) | 7.60 |
| Forward P/E (estimate) | 20.67 |
| Gross margin (%) | 3.65 |
| Operating margin (%) | 1.59 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 5.91 |
| MA50 | 1014.4830 |
| Close vs MA50 (%) | 6.8929 |
| MA200 | 884.9768 |
| Close vs MA200 (%) | 22.5354 |
| RSI (14, Wilder) | 60.2807 |
| MACD (12,26) | 14.8477 |
| MACD signal (9) | 18.5133 |
| MACD histogram | -3.6656 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MCK': 298, 'SPY': 298}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1084.4100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.3990 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.8031 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.3112 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 32.7112 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 36.4301 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.5391 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.9599 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.0058 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5316 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.5520 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1040 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.3689 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.2168 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.1691 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1422 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 20.6721 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 3.6530 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 1.5900 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 5.9125 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 27.8625 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 60.2807 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -3.6656 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 6.8929 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 22.5354 -> Clearly above the moving-average trend level.

## TAILWINDS

### McKesson (MCK) Stock May Be 46% Undervalued As Guidance Rises
- Summary: McKesson’s updated guidance suggests stronger future performance, potentially boosting investor confidence and stock valuation.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxPNUdHX3FOdEk1Mm5vTTV4N1Q0RTZTNUFUSG1wbWFLR281d2dPaHA0V1lJZDE3NWV5YVd1eWxudmRJc01HUEZsZGVZaVotcmJaZm5SMDBJbzQ2WHFLelJ2alRRdFJFNjEzMjNDeC0tX25ROXIzTUhURTBqNENVSXI2ajlhR2VYTVFlQmZ6T1hkMjBQNGE4V04xVnJmLVg0OUdOd2RpUjkyaWRUQzJVeUV5dHNzemE0aFc4NHJnUDdDZy0tZ9IBxwFBVV95cUxPV1paRFItNUhfdV9CcXZNa084bXhZdE5oeHYwbmp0QjZydGx2VENoYzlVOTVmQUZXRjNzck1vNGl4YWJVekN0OC1LWTRnempEdmgxLXY4ZlpHM2xDSVktMGcwTk5CT0V2TGRYRzdua3ZhR3pkR1l0YnIwYnJvM3NwMkJKX0VSejcxVjhTNVc0cXZ1ZW5NQ2ktY2tiU2pWNEhXNGJyaWk0R3RBeTBJSHMwRnVETFRULV93aUlVTkZXOTVBc0JvaGhv?oc=5>

### Raised Guidance Might Change The Case For Investing In McKesson Stock (MCK)
- Summary: McKesson may revise its earnings outlook, potentially influencing investor sentiment.
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxONmFGU1paOU9UdEplN2xCUWZUMElLUkhpMDlmR2Q0SGtlQzZrYzRVbWlKRGg1cmZsQWMyeXVQTTJZdHVpZ1RoT0xMakNOWU1IQk5USGN6aGtSdEliYzhYbzBudzZhaFFGQVBrWjRyNlotVzB1MldaQ3VqUW01ZzB0OWFxY1VZY2tFeXNzS0xnM0VNZ3I5WFpjNG9rbTV6SERFYWZwSG40ZF96WGFaOVFTaV9sb282OVRJMHRMNjJfcDJvUk5T0gHKAUFVX3lxTFB5TEthMDMtSVZfWWNQQkRHclpPWVllamlQOFhST1l6aXFoN3ZOa081NzVIVVAxbzFMLUtRSDZ3Qmt0U0tvN3pITTRpOTJ5aW9iWUlUeTYyalA4eWs4ci14U29qa2hqamllaDBqQVNUaGxzUVg4bWRtVzczaE16aTVBVlZheHpDTDBVOHF3TVcxcUh5cDQ3aVNnbzNzYjdwTW9ZVUhNSUNwMlBTYVZxUFRVeVdxbWw4NjFXOGhrOU82QXJ6X0tXdWtKU0E?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

No items in this run

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MCK** | **27.86** | **-31.54** | **18.19** | **7.60** | **125,202,366,464.00 USD** | **36.43** |
| COR | 19.94 | 19.89 | 13.59 | 5.50 | 69,176,393,728.00 USD | 8.41 |
| CAH | 34.85 | -20.66 | 15.04 | 5.50 | 62,265,905,152.00 USD | 36.73 |
| CNC | 21.51 | 1.37 | 4.80 | 0.20 | 30,461,534,208.00 USD | 62.43 |

Peers fetched as_of: 2026-12-08; MCK reuses existing data (market data as_of: 2026-12-08); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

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
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 29,980,000,000.00 USD; period 2011-04-01/2011-06-30; fiscal year/reporting period 2011/Q1
- Net income (latest available single quarter): 1,218,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2027/Q2
- SEC link: https://www.sec.gov/Archives/edgar/data/927653/000092765326000281/mck-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiwgFBVV95cUxPNUdHX3FOdEk1Mm5vTTV4N1Q0RTZTNUFUSG1wbWFLR281d2dPaHA0V1lJZDE3NWV5YVd1eWxudmRJc01HUEZsZGVZaVotcmJaZm5SMDBJbzQ2WHFLelJ2alRRdFJFNjEzMjNDeC0tX25ROXIzTUhURTBqNENVSXI2ajlhR2VYTVFlQmZ6T1hkMjBQNGE4V04xVnJmLVg0OUdOd2RpUjkyaWRUQzJVeUV5dHNzemE0aFc4NHJnUDdDZy0tZ9IBxwFBVV95cUxPV1paRFItNUhfdV9CcXZNa084bXhZdE5oeHYwbmp0QjZydGx2VENoYzlVOTVmQUZXRjNzck1vNGl4YWJVekN0OC1LWTRnempEdmgxLXY4ZlpHM2xDSVktMGcwTk5CT0V2TGRYRzdua3ZhR3pkR1l0YnIwYnJvM3NwMkJKX0VSejcxVjhTNVc0cXZ1ZW5NQ2ktY2tiU2pWNEhXNGJyaWk0R3RBeTBJSHMwRnVETFRULV93aUlVTkZXOTVBc0JvaGhv?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxONmFGU1paOU9UdEplN2xCUWZUMElLUkhpMDlmR2Q0SGtlQzZrYzRVbWlKRGg1cmZsQWMyeXVQTTJZdHVpZ1RoT0xMakNOWU1IQk5USGN6aGtSdEliYzhYbzBudzZhaFFGQVBrWjRyNlotVzB1MldaQ3VqUW01ZzB0OWFxY1VZY2tFeXNzS0xnM0VNZ3I5WFpjNG9rbTV6SERFYWZwSG40ZF96WGFaOVFTaV9sb282OVRJMHRMNjJfcDJvUk5T0gHKAUFVX3lxTFB5TEthMDMtSVZfWWNQQkRHclpPWVllamlQOFhST1l6aXFoN3ZOa081NzVIVVAxbzFMLUtRSDZ3Qmt0U0tvN3pITTRpOTJ5aW9iWUlUeTYyalA4eWs4ci14U29qa2hqamllaDBqQVNUaGxzUVg4bWRtVzczaE16aTVBVlZheHpDTDBVOHF3TVcxcUh5cDQ3aVNnbzNzYjdwTW9ZVUhNSUNwMlBTYVZxUFRVeVdxbWw4NjFXOGhrOU82QXJ6X0tXdWtKU0E?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
