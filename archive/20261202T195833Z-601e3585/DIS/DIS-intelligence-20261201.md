# DIS Intelligence Report

- ticker: **DIS**
- Report as_of: **2026-12-01**
- Market data as_of: **2026-12-01**
- Quant sources: https://finance.yahoo.com/quote/DIS/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/DIS/key-statistics/
- AI analysis snapshot as_of: **2026-12-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-02T20:21:36.094440+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 1, 'ai': 10, 'unknown': 0, 'irrelevant': 13})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261201T140841Z-f5e3bf44/DIS** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 13 named publishers; 0 exact duplicates; 24 HTTPS source links; largest publisher share 12.5%; oldest publication 2026-11-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 130.9800 |
| Return 1D (%) | 1.8586 |
| Return 1W (%) | 6.9137 |
| Return 1M (%) | 18.0638 |
| Return YTD (%) | 16.0092 |
| Return 1Y (%) | 24.4513 |
| Annualized volatility (%) | 26.5822 |
| Beta vs SPY | 0.5409 |
| Max drawdown (%) | -20.2451 |
| Sharpe (rf=0) | 0.9588 |
| Downside deviation (rf=0, %) | 17.5111 |
| Sortino (rf=0) | 1.4554 |
| Historical VaR 95% (1D, %) | 2.3418 |
| Historical ES 95% (1D, %) | 3.3566 |
| Correlation vs SPY | 0.3056 |
| Tracking error vs SPY (%) | 26.2328 |
| P/E (trailing) | 22.87 |
| P/B | 2.04 |
| EV/EBITDA | 12.06 |
| Revenue growth (%) | 15.50 |
| Forward P/E (estimate) | 15.31 |
| Gross margin (%) | 38.02 |
| Operating margin (%) | 16.57 |
| Return on equity (%) | 9.13 |
| Free cash flow yield (%) | 3.33 |
| MA50 | 113.0054 |
| Close vs MA50 (%) | 15.9060 |
| MA200 | 104.2810 |
| Close vs MA200 (%) | 25.6029 |
| RSI (14, Wilder) | 75.1341 |
| MACD (12,26) | 4.1725 |
| MACD signal (9) | 3.3142 |
| MACD histogram | 0.8583 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'DIS': 293, 'SPY': 293}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 130.9800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.8586 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 6.9137 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 18.0638 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 16.0092 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 24.4513 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 26.5822 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.5111 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.4554 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.3418 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.3566 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3056 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.2328 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5409 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -20.2451 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9588 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.3078 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 38.0230 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.5650 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.1270 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.3284 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.8743 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 75.1341 -> Overbought momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.8583 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 15.9060 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 25.6029 -> Clearly above the moving-average trend level.

## TAILWINDS

### DIS Stock Breaks Above $125 For First Time Since 2022: Disney Retail Bulls Are Talking About A ‘Santa Claus Rally’
- Summary: DIS Stock Breaks Above $125 For First Time Since 2022: Disney Retail Bulls Are Talking About A ‘Santa Claus Rally’
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxPby1uRjFTNUhkdFNyQVA0eHVERC1ldE1XMG1qdlYxcHNNUkNaaXZDaGJ1MXB2QWdGeUN2NUVTZUpMNWdFOVZLU0lSQ0JLbWpHSlNMNDRIM1NuT3hfZGl1cG05UlNmVF93QUJka3l3aDlaQmJtOHd2U015SXZjeFdtOXpGVFVhQTg0cWZMVHJNdkpwdnJXblE?oc=5>

### Disney Stock Hits 52-Week High: What's Happening?
- Summary: Disney shares reach a 52‑week peak, indicating strong investor confidence.
- Date: 2026-11-25 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxOOHcyQU1Vd05lbmZJbkJTSEpJcTdGVDN2WDdhQ2I0anBXUU01eEN2RDBjcXhvcmZQY2l6cml0bnFwQWhiTTRnSTdMR0N2aFBJbWo0bmlGcjJPWS16SHB2Rmk0UkktWDEtcTRzOWw3MU01TEZXZnZkSFo3T0lxNjYxUHdwOWFVZGhiQ3EyMUttMzlHUkZGSnpOZW9jWGRuMlE2ckt4dUtGV1pyYjg?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Walt Disney (DIS) Lifts Dividend On Strong Earnings, Is The Stock Still Cheap?
- Summary: Disney raises its dividend following robust earnings, signaling shareholder value enhancement.
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPU2FOLXhZdG9kUG9WTGFsZ0dGRGhFdndkT3VZUk1WUV9BcVV4X1lhODNkazl4SXdOMjFHam1VWnlTVzVyNk5vWjhvNl81UlFXWVhWNEM1ZlRFOXVtZUt1clh3UENSTUVZUWc0ZnlXeU1SUGtCTkJHQ2hCV0JvTThMSzNyMGR5SW0zeDNsZEdXSC1ockw1bFlPNnJEbw?oc=5>

### Disney: Even After Its 26% Rally, I Am Still Calling It A Strong Buy (NYSE:DIS)
- Summary: Analyst maintains strong buy rating after rally.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQNVFmdkRSTXNKTzltTGNrZ3J5Q0tLWmdBbjVvSXRuM1A4TWswV09qR0M5QXNMdUtPakFfNFdiNnZ1QTMyRUdaY1FvXzRtLUMtTW9BMFBfQzJvT0tha2Z6UTQ1Ymd0WUlGZE93YmJxLUdreHZsTHJKR2xjSXhvWlJHcGdTaHNFVTVhSmEwTmtJVnA5aTUtMS1WNml4aXpnU2tYakU4VlJTdHRGUFBBUmtHZGZnNHM?oc=5>

### Walt Disney (DIS) Could Be 4% Undervalued On Its FCC Court Win
- Summary: Disney may be undervalued by 4% following its FCC court victory, suggesting a potential upside.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQUnBJazEtcUQxVm10Y3VncXFpUks3SmNyTUJ0a09rRG9pRG1fVVlfMU5NYlJkc29FTjNVV3hxWG5laUlzbmhLV0FIRjI1SG11cWxpd0JqNDJ6NlZZdWlkY2VGTk44YU5uRDducTdWRWhZazhLcUF4UTZLQThfN1ZqY3pjX2xrZ2M3WGlpOHRkMnJpOEp6eWU4bUtVTkM1NXlZU2Q5RU0tSjNJRk1VSjRfaHFQbVVXWUFwX1pjNWpELTbSAcYBQVVfeXFMUHNSYjREMGFHOFhqZHZ4T0s4bkZKazJBWlh5SDc1ZUh1ZXdXc0I3amkwa3FyT2dzVTRubXZOc2lfVVpqRmp3NUNqaVowS1hoUmxXaDRFN0dyWGt0eGNEU3BJYVV4UUpJNHM0TTl4cS0xRFdMTDd4SlRpdFpBdmxTLWd5eE1zRDhmZjN4X3o4b1pMWm9iRWl5S3gzSGc1dE9YOVVwUDVUX0x0Rmt4cE82VW5Rc1pLUThLbjIxWW1mVjdRbDduYkd3?oc=5>

### Dividend Increase Might Change The Case For Investing In Disney (DIS)
- Summary: Disney may raise its dividend, potentially boosting investor appeal.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxQdjdXWmF4UzNCRFk3V25OeFVpOThmWTNTV2dSblQ1WkpGcjJ3WHRKUmNSUFZrMlNrdU5EdUM0a0RfRzk4ZzBsRHFOXzRFWjhUQnA5S2QzZW9uLVZ3RkdCc1FWUHVQdWVqTVExaFZNMHNUQTFUd3U4WG4wOHlLUmR0ajBVZmxkRWZ3eElIWVhvYTdMdjhoazVqdGRXMmNfNDRyOHNpSHZVR0FPNnkzZmZpYmNVdU12b1BFQ3NLVlNEcERPUQ?oc=5>

### Walt Disney (NYSE:DIS) Hits New 1-Year High - Should You Buy?
- Summary: Disney shares reach new 1-year high, prompting buy considerations.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxPaUJaUlcyOHpJUUp5ZGdlNTRBM0p1YTZ3VkR1V3ZZWFpQWXR0dDlvSVlTWTlZTXQ5YVRwbkxPZ0N1VTh1Ry0welRid29YcUliSUhYSDF4TTgyM1pqbjJVaTl0WmMxQjlPODdoWFBwR2t0dUNwd3M4SHN5Wnh2UE1nVWZVYjlXcDdwTURMTmhWZG5LdktVSkdMSVl4TTVJMlV1enhBQzItVkhFVGY0aGgzdTBQUmFxYUU?oc=5>

## RISKS

### Brent Woodford exercised Disney (DIS) options at $111.58 a share and sold 2,400 shares on each of two days.
- Summary: Executive option exercise and sale of shares could signal insider confidence or liquidity needs.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQWDBWMmRCdlNraW1KQ01Xd05sTVJOV1pTWlJYQS13NS1OS1JHSVdScFl4bE9oUXFybE91OEdGOHM2d2ZvMnRZWXJSdUtrMDVqU1l1REJZZl9HNVkybF9QTjQ1bG1BTTkyNkRNbXkzRWN2QTlkYU5CcWZ3UG1uaTZvRnR2SXE1Z3k4Q2JhQlkzLXVzSkUzZjdDODlzcGt0aG40YTZVNmNOSXZFbGs?oc=5>

### Walt Disney (NYSE:DIS) EVP Sells $300,216.00 in Stock
- Summary: EVP sold a significant amount of Disney shares, possibly indicating personal portfolio adjustments.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxNS1p4ajAzU0NqLUpMWnhlcW5JN2hCNDRzOHpmZnppcUxUMzE3NG5tNk9ybkI4RXBGU0l4cTloTTNYTUZCUFhhWGZlcVByM2VvUWNNR2loNTltRGtjNTJnRHUwblZTVHdSUkNEMGttU2V2VFcxNnMxeFJfVTVqWHJuWXdLem5ZRHVLM3FoS3l1MFNVandLOGxFU0FGQ3JhOWs5WnN4MmRON09uNVZOUXA4?oc=5>

### Disney (DIS) officer Sonia Coleman proposes selling 3,759 shares valued at about $472,000.
- Summary: Officer proposes selling shares, reflecting personal investment strategy.
- Date: 2026-11-27 | Impact: low | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQeTFPUC1JWUoybHNFNUdyNVdFdDFGaGVpcUNMeGpJWnI1MTZlUmJ0bWdKdW1JWmZVZDFkaGhJU2ZYMDRaeVNqRGhvckZrdHh2SUhvUW1QTmg2ODAtR3FPb3pRR1ptUEZjeFZISGhKNEcwUFRLWV9jR1h5eFk0NEpOVHZhS1NTelJDN2ZnbHpUSTlKYi1E?oc=5>

### Walt Disney (NYSE:DIS) EVP Brent Woodford Sells 2,400 Shares of Stock
- Summary: EVP sold shares, potentially affecting short-term share supply.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxOaUFXOGEzNDNPbWJQSFJ0WFJZTkpWNVU0bU0tREt1cVBMbDF0RWdhM3ViYmgybjQ5VmhGaHAzY0dabE12cURIeWg2YzluQU5BN0R1V0pibnUtSVFtcFRzb2p4S0czcE9OUVh4bTZzTmxlTjIxWU9Pc0hBcDZYMmJpdk9WaFVMNG45ZXp1SlpjZzFrRkRZME9BT2FCUjVvVW5kNTFpRHlNckVOOW1TN1lQUE1sZWtEb3FJZ3dGbVhMaVU0U1pCQldN?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **DIS** | **22.87** | **2.04** | **12.06** | **15.50** | **223,871,467,520.00 USD** | **24.45** |
| NFLX | 17.54 | 8.44 | 16.29 | 11.80 | 247,036,575,744.00 USD | -44.09 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| PSKY | N/A | 0.93 | 7.95 | 0.90 | 10,992,190,464.00 USD | N/A |

Peers fetched as_of: 2026-12-01; DIS reuses existing data (market data as_of: 2026-12-01); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-17
- Revenue (latest available single quarter): 25,248,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 2,638,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1744489/000174448926000066/dis-20261003.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMilgFBVV95cUxPby1uRjFTNUhkdFNyQVA0eHVERC1ldE1XMG1qdlYxcHNNUkNaaXZDaGJ1MXB2QWdGeUN2NUVTZUpMNWdFOVZLU0lSQ0JLbWpHSlNMNDRIM1NuT3hfZGl1cG05UlNmVF93QUJka3l3aDlaQmJtOHd2U015SXZjeFdtOXpGVFVhQTg0cWZMVHJNdkpwdnJXblE?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxOOHcyQU1Vd05lbmZJbkJTSEpJcTdGVDN2WDdhQ2I0anBXUU01eEN2RDBjcXhvcmZQY2l6cml0bnFwQWhiTTRnSTdMR0N2aFBJbWo0bmlGcjJPWS16SHB2Rmk0UkktWDEtcTRzOWw3MU01TEZXZnZkSFo3T0lxNjYxUHdwOWFVZGhiQ3EyMUttMzlHUkZGSnpOZW9jWGRuMlE2ckt4dUtGV1pyYjg?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPU2FOLXhZdG9kUG9WTGFsZ0dGRGhFdndkT3VZUk1WUV9BcVV4X1lhODNkazl4SXdOMjFHam1VWnlTVzVyNk5vWjhvNl81UlFXWVhWNEM1ZlRFOXVtZUt1clh3UENSTUVZUWc0ZnlXeU1SUGtCTkJHQ2hCV0JvTThMSzNyMGR5SW0zeDNsZEdXSC1ockw1bFlPNnJEbw?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQNVFmdkRSTXNKTzltTGNrZ3J5Q0tLWmdBbjVvSXRuM1A4TWswV09qR0M5QXNMdUtPakFfNFdiNnZ1QTMyRUdaY1FvXzRtLUMtTW9BMFBfQzJvT0tha2Z6UTQ1Ymd0WUlGZE93YmJxLUdreHZsTHJKR2xjSXhvWlJHcGdTaHNFVTVhSmEwTmtJVnA5aTUtMS1WNml4aXpnU2tYakU4VlJTdHRGUFBBUmtHZGZnNHM?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQUnBJazEtcUQxVm10Y3VncXFpUks3SmNyTUJ0a09rRG9pRG1fVVlfMU5NYlJkc29FTjNVV3hxWG5laUlzbmhLV0FIRjI1SG11cWxpd0JqNDJ6NlZZdWlkY2VGTk44YU5uRDducTdWRWhZazhLcUF4UTZLQThfN1ZqY3pjX2xrZ2M3WGlpOHRkMnJpOEp6eWU4bUtVTkM1NXlZU2Q5RU0tSjNJRk1VSjRfaHFQbVVXWUFwX1pjNWpELTbSAcYBQVVfeXFMUHNSYjREMGFHOFhqZHZ4T0s4bkZKazJBWlh5SDc1ZUh1ZXdXc0I3amkwa3FyT2dzVTRubXZOc2lfVVpqRmp3NUNqaVowS1hoUmxXaDRFN0dyWGt0eGNEU3BJYVV4UUpJNHM0TTl4cS0xRFdMTDd4SlRpdFpBdmxTLWd5eE1zRDhmZjN4X3o4b1pMWm9iRWl5S3gzSGc1dE9YOVVwUDVUX0x0Rmt4cE82VW5Rc1pLUThLbjIxWW1mVjdRbDduYkd3?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxQdjdXWmF4UzNCRFk3V25OeFVpOThmWTNTV2dSblQ1WkpGcjJ3WHRKUmNSUFZrMlNrdU5EdUM0a0RfRzk4ZzBsRHFOXzRFWjhUQnA5S2QzZW9uLVZ3RkdCc1FWUHVQdWVqTVExaFZNMHNUQTFUd3U4WG4wOHlLUmR0ajBVZmxkRWZ3eElIWVhvYTdMdjhoazVqdGRXMmNfNDRyOHNpSHZVR0FPNnkzZmZpYmNVdU12b1BFQ3NLVlNEcERPUQ?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxPaUJaUlcyOHpJUUp5ZGdlNTRBM0p1YTZ3VkR1V3ZZWFpQWXR0dDlvSVlTWTlZTXQ5YVRwbkxPZ0N1VTh1Ry0welRid29YcUliSUhYSDF4TTgyM1pqbjJVaTl0WmMxQjlPODdoWFBwR2t0dUNwd3M4SHN5Wnh2UE1nVWZVYjlXcDdwTURMTmhWZG5LdktVSkdMSVl4TTVJMlV1enhBQzItVkhFVGY0aGgzdTBQUmFxYUU?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQWDBWMmRCdlNraW1KQ01Xd05sTVJOV1pTWlJYQS13NS1OS1JHSVdScFl4bE9oUXFybE91OEdGOHM2d2ZvMnRZWXJSdUtrMDVqU1l1REJZZl9HNVkybF9QTjQ1bG1BTTkyNkRNbXkzRWN2QTlkYU5CcWZ3UG1uaTZvRnR2SXE1Z3k4Q2JhQlkzLXVzSkUzZjdDODlzcGt0aG40YTZVNmNOSXZFbGs?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxNS1p4ajAzU0NqLUpMWnhlcW5JN2hCNDRzOHpmZnppcUxUMzE3NG5tNk9ybkI4RXBGU0l4cTloTTNYTUZCUFhhWGZlcVByM2VvUWNNR2loNTltRGtjNTJnRHUwblZTVHdSUkNEMGttU2V2VFcxNnMxeFJfVTVqWHJuWXdLem5ZRHVLM3FoS3l1MFNVandLOGxFU0FGQ3JhOWs5WnN4MmRON09uNVZOUXA4?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxQeTFPUC1JWUoybHNFNUdyNVdFdDFGaGVpcUNMeGpJWnI1MTZlUmJ0bWdKdW1JWmZVZDFkaGhJU2ZYMDRaeVNqRGhvckZrdHh2SUhvUW1QTmg2ODAtR3FPb3pRR1ptUEZjeFZISGhKNEcwUFRLWV9jR1h5eFk0NEpOVHZhS1NTelJDN2ZnbHpUSTlKYi1E?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxOaUFXOGEzNDNPbWJQSFJ0WFJZTkpWNVU0bU0tREt1cVBMbDF0RWdhM3ViYmgybjQ5VmhGaHAzY0dabE12cURIeWg2YzluQU5BN0R1V0pibnUtSVFtcFRzb2p4S0czcE9OUVh4bTZzTmxlTjIxWU9Pc0hBcDZYMmJpdk9WaFVMNG45ZXp1SlpjZzFrRkRZME9BT2FCUjVvVW5kNTFpRHlNckVOOW1TN1lQUE1sZWtEb3FJZ3dGbVhMaVU0U1pCQldN?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
