# CAT Intelligence Report

- ticker: **CAT**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/CAT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CAT/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:17:57.058426+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 16, 'rule': 1, 'ai': 10, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/CAT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **5**; {'directional_claim_without_event_type': 5}
- RSS source audit (metadata only, not article fact-checking): 16 unique headlines; 11 named publishers; 1 exact duplicates; 16 HTTPS source links; largest publisher share 18.75%; oldest publication 2026-11-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 572.2800 |
| Return 1D (%) | 1.8763 |
| Return 1W (%) | 4.6139 |
| Return 1M (%) | -8.1044 |
| Return YTD (%) | 0.7465 |
| Return 1Y (%) | 0.2408 |
| Annualized volatility (%) | 42.9369 |
| Beta vs SPY | 1.8149 |
| Max drawdown (%) | -51.8628 |
| Sharpe (rf=0) | 0.2513 |
| Downside deviation (rf=0, %) | 30.3098 |
| Sortino (rf=0) | 0.3560 |
| Historical VaR 95% (1D, %) | 4.5192 |
| Historical ES 95% (1D, %) | 5.8851 |
| Correlation vs SPY | 0.6351 |
| Tracking error vs SPY (%) | 35.3532 |
| P/E (trailing) | 22.46 |
| P/B | 12.19 |
| EV/EBITDA | 17.70 |
| Revenue growth (%) | 17.30 |
| Forward P/E (estimate) | 17.79 |
| Gross margin (%) | 29.54 |
| Operating margin (%) | 18.76 |
| Return on equity (%) | 56.14 |
| Free cash flow yield (%) | 1.52 |
| MA50 | 689.4313 |
| Close vs MA50 (%) | -16.9925 |
| MA200 | 796.3266 |
| Close vs MA200 (%) | -28.1350 |
| RSI (14, Wilder) | 42.3788 |
| MACD (12,26) | -38.3429 |
| MACD signal (9) | -44.8328 |
| MACD histogram | 6.4898 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CAT': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 572.2800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.8763 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.6139 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -8.1044 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 0.7465 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 0.2408 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 42.9369 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 30.3098 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3560 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.5192 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8851 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6351 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 35.3532 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.8149 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -51.8628 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2513 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 17.7945 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 29.5420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 18.7610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 56.1350 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.5172 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.4600 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.3788 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 6.4898 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -16.9925 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -28.1350 -> Clearly below the moving-average trend level.

## TAILWINDS

### Will Caterpillar stock break $604.01 resistance amid short-term buyer control?
- Summary: Speculation on short-term price movement toward $604.01 resistance.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPTlR5NV9Lc2hxamdzSFhhMEZfcE1McExzMUVCY1VpakdmalFsRjZ3cG1LaHBwZ2d6MjJkNXpTUGFPZjVRRzVBWXNxbEgwWnl4bmtpZHJta2RPelB6UklFcGQ0TW9ndnhVbWdSY2VfVHpiTWRqOXFQT2tSOEdySFJBcmxSOVBZVVNGSkNzWGFMX0twb0dtcE9yMw?oc=5>

### Caterpillar Stock: Is CAT Underperforming the Industrials Sector?
- Summary: Questioning CAT's performance relative to industrial peers.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxOWVpHMzMyazV5VFZ0M2RjMzI0RWwwbXlRZ1JyYzFja2NsRnFKUVJiZTJ3bFlOSU16eENWSGZrS2JfUm55d3dDRmhKOXpReDQ4YWtPcVdwVWVvM1YtX1hNV296b3JRMThxZXUyR193M0FlX2t2RV9vOEVYdkxVdlRqZ3FuUDROLTJNSjhMUlFyMzJOOGNnaDRCWFlFNFdlVHpkQ0drS0RnYjk3SHc?oc=5>

### Caterpillar(CAT) Stock Price Today | Quotes & News
- Summary: Current price snapshot and news updates for CAT.
- Date: 2026-11-27 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgJBVV95cUxQdktXbzI2T1VQLW41bGFkb2dOUkMzSlRFM25kZjVjVERlbGlTYzgtZlo4Q1M1dWJhMDBKLXJfbnVoczlmb0ZDV3pCaDNpSUpPUUtJbXlqVXp3Q2xNQ1BxSXJ6R3kxbGlTZHFFRDRmR08wUE0ydHRST0djeGc5Y2lleHpIN0VHakRlUlgtaEFnMEhoOVpkRFJsek1HWkp4VmlyWkY3RXNJOWpodmdjaDVneEdadFJtaUJvQ0RJTkY1R21GMk1RQ0l4MnBUMG5sRGFfZTF3ZjFCUnYxczhEcWtvbm5IZFc1SHBVNXlkRUtUUW4tLTI1UnFaU2xIZGxubUczdHpMYkp1TTllNG9XTkJXeXE1c2NyMDB1eDlrVDhBWHZHQVBDRV8tOFhR?oc=5>

### Caterpillar, Inc. (CAT) Stock Forecasts
- Summary: Future price predictions for CAT stock.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxQcXlXZ0VqdHRzalNUc1hiZ2xZU0lKZnJUeG93cS00NVFkVEdlTUZtYU4xVE81UWV5ekJhaXVNYU9XYWFsMnB1WWpZRWRRckFyWjFTQ1NsWG80anRqbkFvQ0JQNHg1UkJaQ0FYX2pxSFAwVjJ1QWd2REpuLXlSbVF3S3RYUnNSUHBRd1Iza2FEdW0?oc=5>

### The AI Stock Slump Is Crushing Caterpillar. Here’s Why I Like the Stock More Than Ever.
- Summary: Contrasting AI slump impact with personal bullish view on CAT.
- Date: 2026-11-25 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxPUk1ncE81aHFrSUZ4UXNpT1pLc180OHRCNW9TbnpvWEsyb21UVzJ2dkU3QUctWmw1NHNXajF4TTZuMnRHRHBHbVV0UFNLbE9URG1uTXhiZlRybjZBNnJIWndQd09vS0o2RVViWEFQTEJzZWNDaDZiOUVobktmNFg5SGtKUGNzbnh1VjdQakRuWlgxVl95VVd1OExYZkIwWnJidWc?oc=5>

## HEADWINDS

### Caterpillar Stock Today: CAT Drops 3% Toward 52-Week Low
- Summary: Caterpillar Stock Today: CAT Drops 3% Toward 52-Week Low
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOeHVmQzNoRWwySzR1UTUxTHdPMDY1M1J4UVBta3JqVWpjbmNqRGZKUF85UHA1dXhmNTFKcV9fTjZRY3JuVlhieE10QVRULTdqRDJkOVdFREsyelZ4OTduYWtOTDZUM2RHNDl5RER6SGZWZWljQ1V4MDNmMEh3ZWZ4WmNLQVlYYkRXQ05RSVloU09UNnVKdllBU3pB0gGfAUFVX3lxTFBpcEV5UGZpZjVzeldZbDAzcXlKb1dkLTBpT1lYOEJPemxtX3RhdUt0a2M1RWs1LXJxMzljbDVSSE5rME9YWWlDc3N4THB0Y0RfV1J2a1FrVThBTGpJZUgwemZoYU9YajF4U0ZXWXZaZzV0eU16UktMdDVNQWFnbDUxVmpzcWlZdWIzMG5KOTNlZjRjVkIzQ29YMVNYUDVIcw?oc=5>

## CATALYSTS

### 2027 Industrial Divide: Caterpillar Monetizes AI Power While Deere Chases an Ag Bottom
- Summary: CAT monetizes AI power, indicating product advancement.
- Date: 2026-11-25 | Impact: medium | Horizon: medium | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxOdWhrbzhuU25abzhCRGpxQ0ZNYkRxaUI2dkFhUWNKX2JpRXRLcGc4dDItU3FFRGdWQ1pzSGZrdjVNMGtsT0VkZjVoZHZ6cmg4cWdEbWRlM0FPSEdmY1R6QjZCZVNjM2lPN3dBTG5NUkN4Ym9KaEl2UGRQM21FZW85Vnl5Q01GRkhCS3R1RFVFODU4eTV1TnkzZHBPSkgyeGJPd1hOSFpNTHJrVnlBTXJRZGRzUTZWaG1LMThHaFE4ZlRWVjlhSGNOOQ?oc=5>

### All 29 new phantom stock units for Caterpillar (CAT) CEO Creed will pay out in cash when he leaves.
- Summary: CEO Creed’s 29 phantom stock units will be paid in cash upon departure.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQTlc2ODJvcE9uNVk2S0RETW45TEMwUmZuVDRZZVhlbF9UVWZZVDZBN1h3RlFzTzVYYnc4ZnhVWGpydkd2dmZ4VTg4R2FkNkJfa2cwazZEZFhzbWtMNm9nTTN2ZkJmZEZCNmRBMTAyVG9aQjZiajMtTXgzc2MxZ3ppcWZUaUktRFBCRTdHUkVhMGJOXzJrR3BpZ20wRlJndkVHS3VVSEpLNzdGWVdH?oc=5>

### The 16 phantom stock units Caterpillar (CAT) group president Jason Kaiser acquired settle in cash.
- Summary: Group president Jason Kaiser’s 16 phantom stock units will be settled in cash.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPR3c0Mm13NGV3UkR6ZWdyaDhLeVdScFhfek1XVS13RG9JNEtrbDZnUHhCNXVBZmVObmJ1ZTUwUmtRS05HNzM0M1plNkxFUkZPTUZfeEtXekRfekl0X2pqTVJPMWY0YktkY1psc3ZfWThlSm5KZUp5TlNzR1FmeDBDZUE3QUozY2NLY0tiM0h6THBKTkpQZXhERFpuaEtYczVKZWJYZUNnRlREN3Rn?oc=5>

### Cash is the only payout for the 16 and 10 share-linked units Caterpillar (CAT) CFO Epley acquired.
- Summary: CFO Epley’s 16 and 10 share-linked units will be paid in cash only.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPZ2Y3VXpKTXFPQldqSVJUODg0WXJWNmFOM3Jtc2xkYUtFbk1kRDFXZVpmUl9iYnNOZGJFYVlmV0pRNWN2QWlFN0tsQWdXMldUcWN4N0I2S01JYVVMeFVlRHhpbGtkUC0wNnhEMjNITTVWcWozczRhX3FQczlxM0pmTUxXb19Sc3d4VlA2cm1vSW1KQkpoY1BNRXF4UGxpUFJZUkRoUzBub3BmTVQ1?oc=5>

### Does Record Order Backlog Change The Bull Case For Caterpillar Stock (CAT)?
- Summary: Analyst question on whether record backlog alters bullish outlook.
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxOTFcwWWJ4aGRUNUQ5THJqM3lEeXZkY2NIVGV6UkNSU2RmcHRRUHg0UFRhVTdRR21HSmJwSVNnQXBaSWZlVWprWWRRYzQ2Y3lrY2dKM2tZRE1ack4yd25RRDVKaUxxa0phS0xHQVZ3WmxIVENSWUVBS3BfTWNjaXNTbjViOE9zM05MbUU1blk4MExER0NEVVRjMUs0VVI3SndmWEJ0X1VWMjhUMHdVSGR3alJkVUtCTjMyM0pYTjBNdzR4N25DOHJDaWRLaHPSAdIBQVVfeXFMTzhwUkhHOTNIQ3otaFE4YUhuVVh6N1NHeEN6VE9FV2VjRC1SNlFERHp2c2dZNGhsbTRmakROSWFzU1JObDM3a21LcG9BdUttWl8zcmVKaXNkOF9rS0h3OFktZmF1aDBwRURpbEh3VC1pS3BUWWxSZ3dIMTBnUUlYSFdRNVdZcmcyaWpzNDk1VU1yYTZjSFVrYkVfY19xNl9Vb3RjUmRVM0FCLXByTzFpMk13ejVuYWx5NmF4VGF4eHVIdHgwWmNZZWFWRktXd3JRZURR?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CAT** | **22.46** | **12.19** | **17.70** | **17.30** | **261,872,009,216.00 USD** | **0.24** |
| DE | 36.63 | 6.35 | 26.07 | -1.80 | 177,672,372,224.00 USD | 43.49 |
| CNH | 59.14 | 1.97 | 36.57 | -1.00 | 19,944,613,888.00 USD | 32.98 |
| CMI | 18.15 | 4.47 | 12.05 | 13.50 | 59,592,261,632.00 USD | -11.29 |

Peers fetched as_of: 2026-11-30; CAT reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMimAFBVV95cUxPTlR5NV9Lc2hxamdzSFhhMEZfcE1McExzMUVCY1VpakdmalFsRjZ3cG1LaHBwZ2d6MjJkNXpTUGFPZjVRRzVBWXNxbEgwWnl4bmtpZHJta2RPelB6UklFcGQ0TW9ndnhVbWdSY2VfVHpiTWRqOXFQT2tSOEdySFJBcmxSOVBZVVNGSkNzWGFMX0twb0dtcE9yMw?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxOWVpHMzMyazV5VFZ0M2RjMzI0RWwwbXlRZ1JyYzFja2NsRnFKUVJiZTJ3bFlOSU16eENWSGZrS2JfUm55d3dDRmhKOXpReDQ4YWtPcVdwVWVvM1YtX1hNV296b3JRMThxZXUyR193M0FlX2t2RV9vOEVYdkxVdlRqZ3FuUDROLTJNSjhMUlFyMzJOOGNnaDRCWFlFNFdlVHpkQ0drS0RnYjk3SHc?oc=5
- https://news.google.com/rss/articles/CBMiqgJBVV95cUxQdktXbzI2T1VQLW41bGFkb2dOUkMzSlRFM25kZjVjVERlbGlTYzgtZlo4Q1M1dWJhMDBKLXJfbnVoczlmb0ZDV3pCaDNpSUpPUUtJbXlqVXp3Q2xNQ1BxSXJ6R3kxbGlTZHFFRDRmR08wUE0ydHRST0djeGc5Y2lleHpIN0VHakRlUlgtaEFnMEhoOVpkRFJsek1HWkp4VmlyWkY3RXNJOWpodmdjaDVneEdadFJtaUJvQ0RJTkY1R21GMk1RQ0l4MnBUMG5sRGFfZTF3ZjFCUnYxczhEcWtvbm5IZFc1SHBVNXlkRUtUUW4tLTI1UnFaU2xIZGxubUczdHpMYkp1TTllNG9XTkJXeXE1c2NyMDB1eDlrVDhBWHZHQVBDRV8tOFhR?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxQcXlXZ0VqdHRzalNUc1hiZ2xZU0lKZnJUeG93cS00NVFkVEdlTUZtYU4xVE81UWV5ekJhaXVNYU9XYWFsMnB1WWpZRWRRckFyWjFTQ1NsWG80anRqbkFvQ0JQNHg1UkJaQ0FYX2pxSFAwVjJ1QWd2REpuLXlSbVF3S3RYUnNSUHBRd1Iza2FEdW0?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxPUk1ncE81aHFrSUZ4UXNpT1pLc180OHRCNW9TbnpvWEsyb21UVzJ2dkU3QUctWmw1NHNXajF4TTZuMnRHRHBHbVV0UFNLbE9URG1uTXhiZlRybjZBNnJIWndQd09vS0o2RVViWEFQTEJzZWNDaDZiOUVobktmNFg5SGtKUGNzbnh1VjdQakRuWlgxVl95VVd1OExYZkIwWnJidWc?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxPazU3MkhkenE2OV8yOGFLb1pEN04wMmRWMFMzLVZoTnN2N2w4V0IzMmlZdXVFejZZT2tqOVNOLW5XMU5iWFZ1WEFwM3dzSnNDbE1wQWlkaGk4NTFfZy10UEJ0MzhrbWVRRl9pcnRHUGZjQU1XVlAzUkMtMGRXajVjVUsxMzNWSmlnd09nR2lya1JabU14Q0E2N0gtcjNzd0N1UGNTUEVMOFZUSEUzUHNiSWNJOTE0blNFc3MyVlB6bXdYSUhnd0VZ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOeHVmQzNoRWwySzR1UTUxTHdPMDY1M1J4UVBta3JqVWpjbmNqRGZKUF85UHA1dXhmNTFKcV9fTjZRY3JuVlhieE10QVRULTdqRDJkOVdFREsyelZ4OTduYWtOTDZUM2RHNDl5RER6SGZWZWljQ1V4MDNmMEh3ZWZ4WmNLQVlYYkRXQ05RSVloU09UNnVKdllBU3pB0gGfAUFVX3lxTFBpcEV5UGZpZjVzeldZbDAzcXlKb1dkLTBpT1lYOEJPemxtX3RhdUt0a2M1RWs1LXJxMzljbDVSSE5rME9YWWlDc3N4THB0Y0RfV1J2a1FrVThBTGpJZUgwemZoYU9YajF4U0ZXWXZaZzV0eU16UktMdDVNQWFnbDUxVmpzcWlZdWIzMG5KOTNlZjRjVkIzQ29YMVNYUDVIcw?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxOdWhrbzhuU25abzhCRGpxQ0ZNYkRxaUI2dkFhUWNKX2JpRXRLcGc4dDItU3FFRGdWQ1pzSGZrdjVNMGtsT0VkZjVoZHZ6cmg4cWdEbWRlM0FPSEdmY1R6QjZCZVNjM2lPN3dBTG5NUkN4Ym9KaEl2UGRQM21FZW85Vnl5Q01GRkhCS3R1RFVFODU4eTV1TnkzZHBPSkgyeGJPd1hOSFpNTHJrVnlBTXJRZGRzUTZWaG1LMThHaFE4ZlRWVjlhSGNOOQ?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQTlc2ODJvcE9uNVk2S0RETW45TEMwUmZuVDRZZVhlbF9UVWZZVDZBN1h3RlFzTzVYYnc4ZnhVWGpydkd2dmZ4VTg4R2FkNkJfa2cwazZEZFhzbWtMNm9nTTN2ZkJmZEZCNmRBMTAyVG9aQjZiajMtTXgzc2MxZ3ppcWZUaUktRFBCRTdHUkVhMGJOXzJrR3BpZ20wRlJndkVHS3VVSEpLNzdGWVdH?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPR3c0Mm13NGV3UkR6ZWdyaDhLeVdScFhfek1XVS13RG9JNEtrbDZnUHhCNXVBZmVObmJ1ZTUwUmtRS05HNzM0M1plNkxFUkZPTUZfeEtXekRfekl0X2pqTVJPMWY0YktkY1psc3ZfWThlSm5KZUp5TlNzR1FmeDBDZUE3QUozY2NLY0tiM0h6THBKTkpQZXhERFpuaEtYczVKZWJYZUNnRlREN3Rn?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPZ2Y3VXpKTXFPQldqSVJUODg0WXJWNmFOM3Jtc2xkYUtFbk1kRDFXZVpmUl9iYnNOZGJFYVlmV0pRNWN2QWlFN0tsQWdXMldUcWN4N0I2S01JYVVMeFVlRHhpbGtkUC0wNnhEMjNITTVWcWozczRhX3FQczlxM0pmTUxXb19Sc3d4VlA2cm1vSW1KQkpoY1BNRXF4UGxpUFJZUkRoUzBub3BmTVQ1?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxOTFcwWWJ4aGRUNUQ5THJqM3lEeXZkY2NIVGV6UkNSU2RmcHRRUHg0UFRhVTdRR21HSmJwSVNnQXBaSWZlVWprWWRRYzQ2Y3lrY2dKM2tZRE1ack4yd25RRDVKaUxxa0phS0xHQVZ3WmxIVENSWUVBS3BfTWNjaXNTbjViOE9zM05MbUU1blk4MExER0NEVVRjMUs0VVI3SndmWEJ0X1VWMjhUMHdVSGR3alJkVUtCTjMyM0pYTjBNdzR4N25DOHJDaWRLaHPSAdIBQVVfeXFMTzhwUkhHOTNIQ3otaFE4YUhuVVh6N1NHeEN6VE9FV2VjRC1SNlFERHp2c2dZNGhsbTRmakROSWFzU1JObDM3a21LcG9BdUttWl8zcmVKaXNkOF9rS0h3OFktZmF1aDBwRURpbEh3VC1pS3BUWWxSZ3dIMTBnUUlYSFdRNVdZcmcyaWpzNDk1VU1yYTZjSFVrYkVfY19xNl9Vb3RjUmRVM0FCLXByTzFpMk13ejVuYWx5NmF4VGF4eHVIdHgwWmNZZWFWRktXd3JRZURR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
