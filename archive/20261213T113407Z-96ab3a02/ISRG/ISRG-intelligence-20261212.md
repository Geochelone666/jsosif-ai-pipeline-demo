# ISRG Intelligence Report

- ticker: **ISRG**
- Report as_of: **2026-12-12**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/ISRG/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ISRG/key-statistics/
- AI analysis snapshot as_of: **2026-12-12**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-13T11:40:01.737232+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 19, 'rule': 1, 'ai': 8, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **15** exact headline/source/date matches; prior report **20261212T133627Z-f4c1c8fd/ISRG** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 19 unique headlines; 10 named publishers; 0 exact duplicates; 19 HTTPS source links; largest publisher share 21.05%; oldest publication 2026-12-06

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 402.6700 |
| Return 1D (%) | 1.7769 |
| Return 1W (%) | -4.4968 |
| Return 1M (%) | -10.4242 |
| Return YTD (%) | -28.9021 |
| Return 1Y (%) | -26.4342 |
| Annualized volatility (%) | 36.3995 |
| Beta vs SPY | 0.8714 |
| Max drawdown (%) | -43.9960 |
| Sharpe (rf=0) | -0.6629 |
| Downside deviation (rf=0, %) | 27.0284 |
| Sortino (rf=0) | -0.8927 |
| Historical VaR 95% (1D, %) | 3.3733 |
| Historical ES 95% (1D, %) | 5.1883 |
| Correlation vs SPY | 0.3687 |
| Tracking error vs SPY (%) | 33.8930 |
| P/E (trailing) | 49.65 |
| P/B | 8.73 |
| EV/EBITDA | 30.35 |
| Revenue growth (%) | 21.70 |
| Forward P/E (estimate) | 32.29 |
| Gross margin (%) | 66.64 |
| Operating margin (%) | 31.70 |
| Return on equity (%) | 17.93 |
| Free cash flow yield (%) | 2.46 |
| MA50 | 429.7516 |
| Close vs MA50 (%) | -6.3017 |
| MA200 | 422.3569 |
| Close vs MA200 (%) | -4.6612 |
| RSI (14, Wilder) | 40.4738 |
| MACD (12,26) | -6.6829 |
| MACD signal (9) | -4.1918 |
| MACD histogram | -2.4911 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ISRG': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 402.6700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.7769 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.4968 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -10.4242 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -28.9021 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -26.4342 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 36.3995 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 27.0284 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.8927 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.3733 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.1883 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3687 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 33.8930 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.8714 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -43.9960 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.6629 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 32.2923 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 66.6420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.7020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 17.9320 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.4608 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 49.6510 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 40.4738 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.4911 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.3017 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -4.6612 -> Slightly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### Intuitive Surgical Inc Stock (ISRG) Moved Down by 3.61% on Dec 9: What Investors Need To Know
- Summary: Intuitive Surgical Inc Stock (ISRG) Moved Down by 3.61% on Dec 9: What Investors Need To Know
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOMFRSaU1UcmJ3ZHBFUEEwYmx2WmNzcEIxWUFiYV82TmxsR2x4cEd0Z3BwZkpYQVZVc0FRN0s3bXhrT1JaTHpfWVZHRVpvbE8tc3hQWDQwTXBlQ1dOR3FiRUotaW8yd01zZzdsUXlESzFfQjNWTkJhbzA1WS1uV1lPU0ZFVmtfVkljU21r?oc=5>

## CATALYSTS

### Intuitive Surgical (ISRG) Faces A Valuation Test After Instrument Price Cuts
- Summary: ISRG cuts instrument prices, prompting valuation scrutiny and potential revenue impact.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPMkI3RzFMbl8tOTgxTGxvUGRsbjgwcTB0bUlhVGZrV1RqRDJ5RmwyY1ZHcVpESTYtOEk5NnFPMUJuZk1tV09lZlpLSGRxTTdOYzYtcWlqQlBuc2hYdnNqZzFBMk11REJWb3d5SHR6MUpIRThiaDZaM3V0N0FEZlY2OFh6SGg3aTUyaGVMWUxlTHItSXJlQjlqWWhxd2lDUzhtRHFmZW4zSQ?oc=5>

### How Investors May Respond To Intuitive Surgical (ISRG) Instrument Price Cuts
- Summary: Investor reactions to ISRG's price cuts could influence stock performance.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxOa0hBRTVrU2hCaWljSWhfNTJKSFpybkFNdkcyelZsc2wyQ3BReDZyTHJ2LXdWSzQ1YkdYeFBvbE9NUG9jUWtYMGhkTjhTU05Xd09hSUYyTG9QQlUxVkVQbjdkakd5cGZFZ0tVa1lQUW02ZWVXUlY0N0ZvOFJXaU5DMExuX1dadjJSUHFDMkVTLVVaSXlhVXZfMXRwZW9TLU1oSFIwZG9oTGQ?oc=5>

### Intuitive Surgical: Da Vinci Paints A Healthy Outlook, Shares Too Cheap (Rating Upgrade)
- Summary: Analyst upgrades rating, citing strong outlook and undervaluation of shares.
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxOcUZJRzgtWkxhZi03eURIbDJXTU5tU1EzUmhDY3BUSzROVDV4VDFhWlRwbXNweEV4WUxqNW45UEVQQlBsVV9hMXFGZGdRVUxIN2plQWhmVDd1LUNzRVBlS0w3OUoyVHI4Q2x5cUEyNG9GcFZoVV9qalV2dXlVa3lHWk1sZEJ0aXBWN2lJWnBEanRSbzlja296VjNHRS1BckV4bjRzdmhIa1NLMzVQV2pV?oc=5>

### Intuitive Surgical (ISRG) Cuts Instrument Prices, Is The Upside Still Worth The Premium?
- Summary: Price cuts may affect ISRG's premium valuation and upside potential.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi2wFBVV95cUxNQ2xIcGxZQjlSY3p2eEVJbTkxSm9PbXhfVEJuYjBSejQ4c3JJcUFaMm1RV0M2ckI2T215SVpMRGUzXzk4N2NrQlg1SmpHQWlaeW9nVl83MDFlT1pPSUFxX1JBbC1KME5RMlNuSEdLaENmcUROdVE4LWZsWk1ZbE5BenJRTFhHejkyTjk5ZjBhYUI5V2NrXzVPYTZHOXdpOHlFQVduR3E0eEVQblFkWkRXcUlvemZNRTVBZjJGem9kdWRRVjBPRlhBSzRRR3k3SjE0MnpjdXBpOFNXdjDSAdsBQVVfeXFMTUNsSHBsWUI5UmN6dnhFSW05MUpvT214X1RCbmIwUno0OHNySXFBWjJtUVdDNnJCNk9teUlaTERlM185ODdja0JYNUpqR0FpWnlvZ1ZfNzAxZU9aT0lBcV9SQWwtSjBOUTJTbkhHS2hDZnFETnVROC1mbFpNWWxOQXpyUUxYR3o5Mk45OWYwYWFCOVdja181T2E2Rzl3aTh5RUFXbkdxNHhFUG5RZFpEV3FJb3pmTUU1QWYyRnpvZHVkUVYwT0ZYQUs0UUd5N0oxNDJ6Y3VwaThTV3Yw?oc=5>

### Intuitive Surgical (ISRG) Stock May Be 10% Undervalued Despite AI Surgery Growth
- Summary: Analysts suggest ISRG stock may be undervalued by 10% amid AI surgery growth, indicating potential upside for investors.
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxNRXNXRlZtSkxDRVU0amRVa1hxNUdvMlRoYzNGZG9RWjYyVEFpMER0bmxzeFg0ekM2OFRJT0VHekFaX3lycXRUU1RzV1d3aHA0cFd6TF84emNtbURuVTRnUGtmSmk0czVGSzRkbnN0NVJ4cHp0X2ptS2hVYmNSWXNmQUFmZHF3S19pZldXNXhnaEdkN0FObkZ5OENhREdFRnR6LTVaazFXd3VKZFdyMEw4ZGJCREtvX1VfV2pYcURwcGJIZ2o2V0ZpX1ZLb3ViVVhEVDVaNNIB2gFBVV95cUxOTUxZYXhUenpwcmZWWU0wN0d0UmdTREVhajduM3VZVTI3YlNvdHltNXNtamE2bDJZbnRoLXdBLWg1T0JHdEstRndPREdibTRsNHNKLWJpLVZCcXNGZTdmTU9OWS1aSjFnTEU2bC02YjVJVmNlWU04NVZHRUdlQ1pFczhsa1lTVFMwdUhxWVZZNm5vbXdyVWNCcEpKYnV3aWRkY2cxd0w4Z3BmTzZyUEZVS0NaVFlKSkhmY1NOWFRWWXVaZE9MMDhXcnI3QW1tSkNSS1l1VTVMMEdLZw?oc=5>

### Intuitive Surgical's Record Cash Flow Gives It an Innovation Advantage
- Summary: Strong cash flow positions ISRG for future innovation.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQTWFCbWRBRnZhVklhWFFzWDc3MEVPSV93RW5nRnM4WkU4aHlJM19ieXQxVk5OSVJ0NlRtdVctdVZrUGk1SnpBVFBEeERudVg4Vi1uTzFNT0MxXzlMOG9fUlRzTndyS2NOZ2h6VkxFbm9XZld4dTVyUDRWN0lTQjBoZFREbG44UXJ3bnBtRTZB?oc=5>

## RISKS

### What Intuitive Surgical (ISRG)'s Instrument Price Cuts Mean For Shareholders
- Summary: Price reductions may erode margins and shareholder value.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxOR3BGc1Y0d3BaaWd3NlRnZHBzWXBHN1d6cUJmMkdXenJfdTh6ei0yQ29nU2NkTS1GUUFjald3a3F5ODVodU9rbXI0dXJzNkpmOTNiUDAwSjJpZGVuUk1qNnRrMFpwbk91SEFIQnpaNWs1QjJzREV2TDV3MjJlbEc1Sy1DS0VaYmR5bzhmX1Mza3VTY3l1cjlyb3Fra1IwaXY1QUVnYk50enhxYzZCVDRVQjRtczN6WF9qeU9xWmx0YzdZN3NlZkh6WTZuTktoMUUtdHVPUE5R0gHbAUFVX3lxTE9JQWJ4enIxbXdEMGFPWFk0YTRQSS1wTmJqUnAtakJ3YkFPS1N2WTdXdDU4MGFYZVA4VExrMi1RdkFXM1htcElvRVJYMkRnb2tvNWw2OXdwTktvMFNYWk9IRFdMWXJSc0JTMnJDVGJIc3dXOXVpU1lJTTZYcnB3c0dpSXRJbzBvX3ptQUtCdFMzWUI3N1YtLVYyU0JnN3pLX1hHMkRjRFBaOE9KVnNUU3JNc3hDcGFfWnNXSzM3M2VzWFdNNzYxS2ZZYTR1cko1dUoydWJPUGpLNGdCTQ?oc=5>

### Intuitive Surgical (ISRG) Down 30% This Year; Can Tonight’s Q2 Earnings Reverse the Bearish Channel?
- Summary: Stock decline raises concerns about near-term performance.
- Date: 2026-12-12 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxQZTVzVTNjbnlwcWhybkVTU2tnbEZlU1haWVJnQVBSYmdPSFQtV0FJU3d6V3pwV1pKa2k3TzVCUDcyNFpvTUlqTFFmVXZlNUNScFRjZGlXUW5nMU55cnoySUV6WWtyYlNkSjRLYkRVTkFOUFk5QUc0b1FldUd6MnIxY2pTTnpEMnN6dzE1TGFld29tV1lBUVVtSGdqQVlsZzRyaUdGZGxMN0ZhdHBHVGVLZGpvd0dEUndFaFppRXdLV0RhVktFVTl1YzJHaG9qSWNRLWEwUw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ISRG** | **49.65** | **8.73** | **30.35** | **21.70** | **139,583,029,248.00 USD** | **-26.43** |
| MDT | 22.43 | 2.33 | 12.83 | 4.50 | 111,969,902,592.00 USD | -5.44 |
| SYK | 32.01 | 4.88 | 16.86 | 7.60 | 114,439,520,256.00 USD | -13.89 |
| BSX | 19.11 | 2.49 | 13.52 | 1.40 | 63,718,842,368.00 USD | -52.09 |

Peers fetched as_of: 2026-12-12; ISRG reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-12

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 3,048,700,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 522,800,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1035267/000103526726000071/isrg-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOMFRSaU1UcmJ3ZHBFUEEwYmx2WmNzcEIxWUFiYV82TmxsR2x4cEd0Z3BwZkpYQVZVc0FRN0s3bXhrT1JaTHpfWVZHRVpvbE8tc3hQWDQwTXBlQ1dOR3FiRUotaW8yd01zZzdsUXlESzFfQjNWTkJhbzA1WS1uV1lPU0ZFVmtfVkljU21r?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPMkI3RzFMbl8tOTgxTGxvUGRsbjgwcTB0bUlhVGZrV1RqRDJ5RmwyY1ZHcVpESTYtOEk5NnFPMUJuZk1tV09lZlpLSGRxTTdOYzYtcWlqQlBuc2hYdnNqZzFBMk11REJWb3d5SHR6MUpIRThiaDZaM3V0N0FEZlY2OFh6SGg3aTUyaGVMWUxlTHItSXJlQjlqWWhxd2lDUzhtRHFmZW4zSQ?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxOa0hBRTVrU2hCaWljSWhfNTJKSFpybkFNdkcyelZsc2wyQ3BReDZyTHJ2LXdWSzQ1YkdYeFBvbE9NUG9jUWtYMGhkTjhTU05Xd09hSUYyTG9QQlUxVkVQbjdkakd5cGZFZ0tVa1lQUW02ZWVXUlY0N0ZvOFJXaU5DMExuX1dadjJSUHFDMkVTLVVaSXlhVXZfMXRwZW9TLU1oSFIwZG9oTGQ?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxOcUZJRzgtWkxhZi03eURIbDJXTU5tU1EzUmhDY3BUSzROVDV4VDFhWlRwbXNweEV4WUxqNW45UEVQQlBsVV9hMXFGZGdRVUxIN2plQWhmVDd1LUNzRVBlS0w3OUoyVHI4Q2x5cUEyNG9GcFZoVV9qalV2dXlVa3lHWk1sZEJ0aXBWN2lJWnBEanRSbzlja296VjNHRS1BckV4bjRzdmhIa1NLMzVQV2pV?oc=5
- https://news.google.com/rss/articles/CBMi2wFBVV95cUxNQ2xIcGxZQjlSY3p2eEVJbTkxSm9PbXhfVEJuYjBSejQ4c3JJcUFaMm1RV0M2ckI2T215SVpMRGUzXzk4N2NrQlg1SmpHQWlaeW9nVl83MDFlT1pPSUFxX1JBbC1KME5RMlNuSEdLaENmcUROdVE4LWZsWk1ZbE5BenJRTFhHejkyTjk5ZjBhYUI5V2NrXzVPYTZHOXdpOHlFQVduR3E0eEVQblFkWkRXcUlvemZNRTVBZjJGem9kdWRRVjBPRlhBSzRRR3k3SjE0MnpjdXBpOFNXdjDSAdsBQVVfeXFMTUNsSHBsWUI5UmN6dnhFSW05MUpvT214X1RCbmIwUno0OHNySXFBWjJtUVdDNnJCNk9teUlaTERlM185ODdja0JYNUpqR0FpWnlvZ1ZfNzAxZU9aT0lBcV9SQWwtSjBOUTJTbkhHS2hDZnFETnVROC1mbFpNWWxOQXpyUUxYR3o5Mk45OWYwYWFCOVdja181T2E2Rzl3aTh5RUFXbkdxNHhFUG5RZFpEV3FJb3pmTUU1QWYyRnpvZHVkUVYwT0ZYQUs0UUd5N0oxNDJ6Y3VwaThTV3Yw?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxNRXNXRlZtSkxDRVU0amRVa1hxNUdvMlRoYzNGZG9RWjYyVEFpMER0bmxzeFg0ekM2OFRJT0VHekFaX3lycXRUU1RzV1d3aHA0cFd6TF84emNtbURuVTRnUGtmSmk0czVGSzRkbnN0NVJ4cHp0X2ptS2hVYmNSWXNmQUFmZHF3S19pZldXNXhnaEdkN0FObkZ5OENhREdFRnR6LTVaazFXd3VKZFdyMEw4ZGJCREtvX1VfV2pYcURwcGJIZ2o2V0ZpX1ZLb3ViVVhEVDVaNNIB2gFBVV95cUxOTUxZYXhUenpwcmZWWU0wN0d0UmdTREVhajduM3VZVTI3YlNvdHltNXNtamE2bDJZbnRoLXdBLWg1T0JHdEstRndPREdibTRsNHNKLWJpLVZCcXNGZTdmTU9OWS1aSjFnTEU2bC02YjVJVmNlWU04NVZHRUdlQ1pFczhsa1lTVFMwdUhxWVZZNm5vbXdyVWNCcEpKYnV3aWRkY2cxd0w4Z3BmTzZyUEZVS0NaVFlKSkhmY1NOWFRWWXVaZE9MMDhXcnI3QW1tSkNSS1l1VTVMMEdLZw?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxQTWFCbWRBRnZhVklhWFFzWDc3MEVPSV93RW5nRnM4WkU4aHlJM19ieXQxVk5OSVJ0NlRtdVctdVZrUGk1SnpBVFBEeERudVg4Vi1uTzFNT0MxXzlMOG9fUlRzTndyS2NOZ2h6VkxFbm9XZld4dTVyUDRWN0lTQjBoZFREbG44UXJ3bnBtRTZB?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxOR3BGc1Y0d3BaaWd3NlRnZHBzWXBHN1d6cUJmMkdXenJfdTh6ei0yQ29nU2NkTS1GUUFjald3a3F5ODVodU9rbXI0dXJzNkpmOTNiUDAwSjJpZGVuUk1qNnRrMFpwbk91SEFIQnpaNWs1QjJzREV2TDV3MjJlbEc1Sy1DS0VaYmR5bzhmX1Mza3VTY3l1cjlyb3Fra1IwaXY1QUVnYk50enhxYzZCVDRVQjRtczN6WF9qeU9xWmx0YzdZN3NlZkh6WTZuTktoMUUtdHVPUE5R0gHbAUFVX3lxTE9JQWJ4enIxbXdEMGFPWFk0YTRQSS1wTmJqUnAtakJ3YkFPS1N2WTdXdDU4MGFYZVA4VExrMi1RdkFXM1htcElvRVJYMkRnb2tvNWw2OXdwTktvMFNYWk9IRFdMWXJSc0JTMnJDVGJIc3dXOXVpU1lJTTZYcnB3c0dpSXRJbzBvX3ptQUtCdFMzWUI3N1YtLVYyU0JnN3pLX1hHMkRjRFBaOE9KVnNUU3JNc3hDcGFfWnNXSzM3M2VzWFdNNzYxS2ZZYTR1cko1dUoydWJPUGpLNGdCTQ?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxQZTVzVTNjbnlwcWhybkVTU2tnbEZlU1haWVJnQVBSYmdPSFQtV0FJU3d6V3pwV1pKa2k3TzVCUDcyNFpvTUlqTFFmVXZlNUNScFRjZGlXUW5nMU55cnoySUV6WWtyYlNkSjRLYkRVTkFOUFk5QUc0b1FldUd6MnIxY2pTTnpEMnN6dzE1TGFld29tV1lBUVVtSGdqQVlsZzRyaUdGZGxMN0ZhdHBHVGVLZGpvd0dEUndFaFppRXdLV0RhVktFVTl1YzJHaG9qSWNRLWEwUw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
