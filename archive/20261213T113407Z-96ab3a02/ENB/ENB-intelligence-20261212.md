# ENB Intelligence Report

- ticker: **ENB**
- Report as_of: **2026-12-12**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/ENB/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ENB/key-statistics/
- AI analysis snapshot as_of: **2026-12-12**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-13T11:38:24.871008+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 7, 'rule': 2, 'ai': 2, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261212T133627Z-f4c1c8fd/ENB** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 7 unique headlines; 6 named publishers; 1 exact duplicates; 7 HTTPS source links; largest publisher share 28.57%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 46.7000 |
| Return 1D (%) | -2.3217 |
| Return 1W (%) | -4.1265 |
| Return 1M (%) | -1.1281 |
| Return YTD (%) | 3.0400 |
| Return 1Y (%) | 3.9528 |
| Annualized volatility (%) | 18.4832 |
| Beta vs SPY | -0.0537 |
| Max drawdown (%) | -19.8462 |
| Sharpe (rf=0) | 0.3027 |
| Downside deviation (rf=0, %) | 13.0706 |
| Sortino (rf=0) | 0.4281 |
| Historical VaR 95% (1D, %) | 1.8638 |
| Historical ES 95% (1D, %) | 2.5499 |
| Correlation vs SPY | -0.0447 |
| Tracking error vs SPY (%) | 24.5822 |
| P/E (trailing) | 22.56 |
| P/B | 2.41 |
| EV/EBITDA | 12.98 |
| Revenue growth (%) | 44.00 |
| Forward P/E (estimate) | 21.11 |
| Gross margin (%) | 30.20 |
| Operating margin (%) | 12.82 |
| Return on equity (%) | 9.85 |
| Free cash flow yield (%) | N/A |
| MA50 | 47.1624 |
| Close vs MA50 (%) | -0.9805 |
| MA200 | 50.6152 |
| Close vs MA200 (%) | -7.7353 |
| RSI (14, Wilder) | 42.6030 |
| MACD (12,26) | 0.2171 |
| MACD signal (9) | 0.2159 |
| MACD histogram | 0.0012 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ENB': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 46.7000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.3217 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.1265 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.1281 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 3.0400 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 3.9528 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 18.4832 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.0706 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.4281 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8638 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.5499 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0447 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.5822 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.0537 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.8462 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.3027 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 21.1064 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 30.1950 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 12.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.8490 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.5604 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.6030 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0012 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.9805 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -7.7353 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### Enbridge Inc (NYSE:ENB) Stock Short Interest Drops 73.3%
- Summary: Enbridge Inc (NYSE:ENB) Stock Short Interest Drops 73.3%
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQVUswUkp3ZWJja0RZQ0taMUFkS0s0Z2o5RGRQVHdHaUpTQ1lFNkJldlBjdmFWaVdvcnJmZldLWFl2YWxGRVF1STZiR3lISnlIUjJhQ2p2YVh6WEtXZUh0RHNwbi0walRBNEZSaFlHekVnSVZsUDEtbFVPUng2MXBUNXNKTjI5WUpObnNDNDdCSTliZmJIVlg1djBNV2VGMllrVG10a0xPMVVjLWR2SDFwTzNKTnc?oc=5>

## CATALYSTS

### Enbridge Just Raised Its Dividend for the 32nd Year in a Row. Here's What $10,000 Invested Will Pay You in 2027.
- Summary: Enbridge Just Raised Its Dividend for the 32nd Year in a Row. Here's What $10,000 Invested Will Pay You in 2027.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxPOFZLMUhoeTNKR0RJTXhZM3Y1Y0l4ZnVrT2U1RG8zQkRCMVd4RWVtbVBUb3BPRl8tQmVuUEtDU2Ftd29QSllGeVl4aGFLckZmOWEzdVhxT2kxcFVXMXg0QktUZ1VHRGlZY1Q4ak9GN3VKVG9wZGRnalRRTkFpN1dscjRZaGRsQmdkMHRlZVYwVXozNXJKMlpUb1pKMXBOV282U0VVX1VBejg0Ql80ckh4dFYyY0s3eVpOZFhOOUs5b1pZU1FDYlZnUHFYRjZlLUYwQUk1Z0oxQmJ1SGMzclI3cmtIb1Y?oc=5>

### Enbridge Says Westcoast Debt Exchange Wins Approval
- Summary: Enbridge secured approval for a Westcoast debt exchange, potentially improving its capital structure.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxNMUpDRGFCcmQ5cVNhckEtQzF2QjBTZDdKQnVWOGhubUVldmYzWkJNbEJ0Tml4UjZOc3NUZ20xVXQwVVdWTFFIbXpxNElOckIxbnFJUHBXdDNRYXdEbWpzNE9UWXpDTGRjS0RiTEp5R3ZNam96WTNjU2N6Ykp1UlNqRnFidEw5WFZTdWtyeElWbmNvcFBoMllSUVMxNDhHcVlHNzlPMURVekFHcmQ1NXZZWkczOWFNMy1ObEtsRw?oc=5>

## RISKS

### Enbridge Inc. and Westcoast Energy Inc. Announce Noteholder Approval of Proposed Debt Exchange Transaction
- Summary: Enbridge and Westcoast Energy received noteholder approval for a debt exchange, potentially restructuring debt obligations.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQZy1WbFBMRldHYVUxLWU1aUNacWNlWW9TbllqZi1ORHBYeHI2T2stZzExZjdSVVV2MXBpQ2FTeWlOMHIzd2ZUM1ZBTmRVdFlRZ0Q1eHJlbmJIZWNvTTZCdFFOdUIwanpod2x6SUF2Z09uZFBzem5OS3hFcjZ4MnA1cjJnV3FqYVFfSzMzbFRKbTBWQzREY056M3NYdll0TGZveTZQZ2txUXduZF9jQ3JLLVpR?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ENB** | **22.56** | **2.41** | **12.98** | **44.00** | **104,187,707,392.00 USD** | **3.95** |
| TRP.TO | 24.84 | 3.75 | 16.74 | 8.80 | 96,019,652,608.00 CAD | 28.34 |
| KMI | 19.15 | 2.19 | 13.39 | 9.30 | 69,126,004,736.00 USD | 20.06 |
| EPD | 11.77 | 2.56 | 10.57 | 49.30 | 77,680,910,336.00 USD | 18.72 |

Peers fetched as_of: 2026-12-12; ENB reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-06
- Next expected earnings: 2027-02-12 (yfinance; expected dates may change)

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
- Filing date: 2026-11-06
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: https://www.sec.gov/Archives/edgar/data/895728/000119312526450714/enb-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMitAFBVV95cUxQVUswUkp3ZWJja0RZQ0taMUFkS0s0Z2o5RGRQVHdHaUpTQ1lFNkJldlBjdmFWaVdvcnJmZldLWFl2YWxGRVF1STZiR3lISnlIUjJhQ2p2YVh6WEtXZUh0RHNwbi0walRBNEZSaFlHekVnSVZsUDEtbFVPUng2MXBUNXNKTjI5WUpObnNDNDdCSTliZmJIVlg1djBNV2VGMllrVG10a0xPMVVjLWR2SDFwTzNKTnc?oc=5
- https://news.google.com/rss/articles/CBMi5AFBVV95cUxPOFZLMUhoeTNKR0RJTXhZM3Y1Y0l4ZnVrT2U1RG8zQkRCMVd4RWVtbVBUb3BPRl8tQmVuUEtDU2Ftd29QSllGeVl4aGFLckZmOWEzdVhxT2kxcFVXMXg0QktUZ1VHRGlZY1Q4ak9GN3VKVG9wZGRnalRRTkFpN1dscjRZaGRsQmdkMHRlZVYwVXozNXJKMlpUb1pKMXBOV282U0VVX1VBejg0Ql80ckh4dFYyY0s3eVpOZFhOOUs5b1pZU1FDYlZnUHFYRjZlLUYwQUk1Z0oxQmJ1SGMzclI3cmtIb1Y?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPbGt0RGI1S3VQQTd6OW81dzd3dXN5b3B1TTk4NXBuc3hLQXlDUDBVQmJ6MHA3UVhqZjk0Rm9DTEF5TURsNnNOemZJQjZUSzdKTzZOLUdPVkJEcEZiNUtDRVFmSVpHeDlPbTE1QUJKTlNmVkVFODVEVTdIX1FXc1RLSUlxY0c0YXY0MWVKek45bTEtQTdRNGFpM3JZdVA4Y1B1?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxNMUpDRGFCcmQ5cVNhckEtQzF2QjBTZDdKQnVWOGhubUVldmYzWkJNbEJ0Tml4UjZOc3NUZ20xVXQwVVdWTFFIbXpxNElOckIxbnFJUHBXdDNRYXdEbWpzNE9UWXpDTGRjS0RiTEp5R3ZNam96WTNjU2N6Ykp1UlNqRnFidEw5WFZTdWtyeElWbmNvcFBoMllSUVMxNDhHcVlHNzlPMURVekFHcmQ1NXZZWkczOWFNMy1ObEtsRw?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQZy1WbFBMRldHYVUxLWU1aUNacWNlWW9TbllqZi1ORHBYeHI2T2stZzExZjdSVVV2MXBpQ2FTeWlOMHIzd2ZUM1ZBTmRVdFlRZ0Q1eHJlbmJIZWNvTTZCdFFOdUIwanpod2x6SUF2Z09uZFBzem5OS3hFcjZ4MnA1cjJnV3FqYVFfSzMzbFRKbTBWQzREY056M3NYdll0TGZveTZQZ2txUXduZF9jQ3JLLVpR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
