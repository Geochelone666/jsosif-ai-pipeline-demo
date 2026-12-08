# MCK Intelligence Report

- ticker: **MCK**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/MCK/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MCK/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T09:45:53.394133+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 15, 'rule': 0, 'ai': 3, 'unknown': 0, 'irrelevant': 12})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/MCK** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 15 unique headlines; 6 named publishers; 0 exact duplicates; 15 HTTPS source links; largest publisher share 40.0%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1080.1000 |
| Return 1D (%) | 0.5867 |
| Return 1W (%) | 0.4090 |
| Return 1M (%) | 1.9045 |
| Return YTD (%) | 32.1837 |
| Return 1Y (%) | 34.0914 |
| Annualized volatility (%) | 31.6013 |
| Beta vs SPY | -0.2174 |
| Max drawdown (%) | -27.1691 |
| Sharpe (rf=0) | 1.1318 |
| Downside deviation (rf=0, %) | 17.9958 |
| Sortino (rf=0) | 1.9874 |
| Historical VaR 95% (1D, %) | 2.5339 |
| Historical ES 95% (1D, %) | 3.5520 |
| Correlation vs SPY | -0.1042 |
| Tracking error vs SPY (%) | 36.4415 |
| P/E (trailing) | 27.86 |
| P/B | -31.41 |
| EV/EBITDA | 18.12 |
| Revenue growth (%) | 7.60 |
| Forward P/E (estimate) | 20.59 |
| Gross margin (%) | 3.65 |
| Operating margin (%) | 1.59 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 5.94 |
| MA50 | 1009.9057 |
| Close vs MA50 (%) | 6.9506 |
| MA200 | 884.2827 |
| Close vs MA200 (%) | 22.1442 |
| RSI (14, Wilder) | 59.1951 |
| MACD (12,26) | 14.5423 |
| MACD signal (9) | 19.4297 |
| MACD histogram | -4.8873 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MCK': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1080.1000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.5867 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.4090 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.9045 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 32.1837 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 34.0914 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.6013 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.9958 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.9874 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5339 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.5520 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1042 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.4415 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.2174 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.1691 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1318 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 20.5900 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 3.6530 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 1.5900 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 5.9361 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 27.8592 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 59.1951 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -4.8873 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 6.9506 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 22.1442 -> Clearly above the moving-average trend level.

## TAILWINDS

### McKesson (MCK) Stock May Be 46% Undervalued As Guidance Rises
- Summary: McKesson’s updated guidance suggests stronger future performance, potentially boosting investor confidence and stock valuation.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxPNUdHX3FOdEk1Mm5vTTV4N1Q0RTZTNUFUSG1wbWFLR281d2dPaHA0V1lJZDE3NWV5YVd1eWxudmRJc01HUEZsZGVZaVotcmJaZm5SMDBJbzQ2WHFLelJ2alRRdFJFNjEzMjNDeC0tX25ROXIzTUhURTBqNENVSXI2ajlhR2VYTVFlQmZ6T1hkMjBQNGE4V04xVnJmLVg0OUdOd2RpUjkyaWRUQzJVeUV5dHNzemE0aFc4NHJnUDdDZy0tZ9IBxwFBVV95cUxPV1paRFItNUhfdV9CcXZNa084bXhZdE5oeHYwbmp0QjZydGx2VENoYzlVOTVmQUZXRjNzck1vNGl4YWJVekN0OC1LWTRnempEdmgxLXY4ZlpHM2xDSVktMGcwTk5CT0V2TGRYRzdua3ZhR3pkR1l0YnIwYnJvM3NwMkJKX0VSejcxVjhTNVc0cXZ1ZW5NQ2ktY2tiU2pWNEhXNGJyaWk0R3RBeTBJSHMwRnVETFRULV93aUlVTkZXOTVBc0JvaGhv?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Raised Guidance Might Change The Case For Investing In McKesson Stock (MCK)
- Summary: Guidance raised, potentially boosting investment appeal.
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxQeUxLYTAzLUlWX1ljUEJER3JaT1lZZWppUDhYUk9ZemlxaDd2TmtPNTc1SFVQMW8xTC1LUUg2d0JrdFNLbzd6SE00aTkyeWlvYllJVHk2MmpQOHlrOHIteFNvamtoamppZWgwakFTVGhsc1FYOG1kbVc3M2hNemk1QVZWYXh6Q0wwVThxd01XMXFIeXA0N2lTZ28zc2I3cE1vWVVITUlDcDJQU2FWcVBUVXlXcW1sODYxVzhoazlPNkFyel9LV3VrSlNB0gHKAUFVX3lxTFB5TEthMDMtSVZfWWNQQkRHclpPWVllamlQOFhST1l6aXFoN3ZOa081NzVIVVAxbzFMLUtRSDZ3Qmt0U0tvN3pITTRpOTJ5aW9iWUlUeTYyalA4eWs4ci14U29qa2hqamllaDBqQVNUaGxzUVg4bWRtVzczaE16aTVBVlZheHpDTDBVOHF3TVcxcUh5cDQ3aVNnbzNzYjdwTW9ZVUhNSUNwMlBTYVZxUFRVeVdxbWw4NjFXOGhrOU82QXJ6X0tXdWtKU0E?oc=5>

### Is McKesson (MCK) a Buy as Wall Street Analysts Look Optimistic?
- Summary: Wall Street analysts view McKesson favorably, suggesting a potential buy recommendation.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQOHVZWDFOTW5heDF1eEZfMTU4enFrVzZkTlVmb3c2TVoyX2pxQjVqUjU5LThQeEdUdVFFVld4QnRfb3UyenduSHR4OEo1T2locC1EdzRDMUtDc0pYWG53dXg4NU5icTFSNDd6V3QyVk9raFlaV1N0bWlWTjdGV3VNNy1HaVczQ2h6WE5iTllVeUJjMTFpRl9MSQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MCK** | **27.86** | **-31.41** | **18.12** | **7.60** | **124,704,743,424.00 USD** | **34.09** |
| COR | 19.94 | 19.59 | 13.41 | 5.50 | 68,133,113,856.00 USD | 6.19 |
| CAH | 34.67 | -20.55 | 14.96 | 5.50 | 61,946,937,344.00 USD | 36.07 |
| CNC | 21.53 | 1.40 | 4.92 | 0.20 | 31,016,011,776.00 USD | 63.41 |

Peers fetched as_of: 2026-12-07; MCK reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-07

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
- https://news.google.com/rss/articles/CBMiygFBVV95cUxQeUxLYTAzLUlWX1ljUEJER3JaT1lZZWppUDhYUk9ZemlxaDd2TmtPNTc1SFVQMW8xTC1LUUg2d0JrdFNLbzd6SE00aTkyeWlvYllJVHk2MmpQOHlrOHIteFNvamtoamppZWgwakFTVGhsc1FYOG1kbVc3M2hNemk1QVZWYXh6Q0wwVThxd01XMXFIeXA0N2lTZ28zc2I3cE1vWVVITUlDcDJQU2FWcVBUVXlXcW1sODYxVzhoazlPNkFyel9LV3VrSlNB0gHKAUFVX3lxTFB5TEthMDMtSVZfWWNQQkRHclpPWVllamlQOFhST1l6aXFoN3ZOa081NzVIVVAxbzFMLUtRSDZ3Qmt0U0tvN3pITTRpOTJ5aW9iWUlUeTYyalA4eWs4ci14U29qa2hqamllaDBqQVNUaGxzUVg4bWRtVzczaE16aTVBVlZheHpDTDBVOHF3TVcxcUh5cDQ3aVNnbzNzYjdwTW9ZVUhNSUNwMlBTYVZxUFRVeVdxbWw4NjFXOGhrOU82QXJ6X0tXdWtKU0E?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQOHVZWDFOTW5heDF1eEZfMTU4enFrVzZkTlVmb3c2TVoyX2pxQjVqUjU5LThQeEdUdVFFVld4QnRfb3UyenduSHR4OEo1T2locC1EdzRDMUtDc0pYWG53dXg4NU5icTFSNDd6V3QyVk9raFlaV1N0bWlWTjdGV3VNNy1HaVczQ2h6WE5iTllVeUJjMTFpRl9MSQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
