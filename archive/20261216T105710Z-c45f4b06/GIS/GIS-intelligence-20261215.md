# GIS Intelligence Report

- ticker: **GIS**
- Report as_of: **2026-12-15**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/GIS/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/GIS/key-statistics/
- AI analysis snapshot as_of: **2026-12-15**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-16T11:04:51.956606+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 14, 'rule': 0, 'ai': 12, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261215T181208Z-367edbe2/GIS** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **8**; {'directional_claim_without_event_type': 3, 'low_uncalibrated_model_confidence': 5}
- RSS source audit (metadata only, not article fact-checking): 14 unique headlines; 9 named publishers; 0 exact duplicates; 14 HTTPS source links; largest publisher share 21.43%; oldest publication 2026-12-08

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 31.4200 |
| Return 1D (%) | -0.3805 |
| Return 1W (%) | -5.3614 |
| Return 1M (%) | -8.4499 |
| Return YTD (%) | -27.7683 |
| Return 1Y (%) | -28.0622 |
| Annualized volatility (%) | 31.6413 |
| Beta vs SPY | -0.4118 |
| Max drawdown (%) | -33.2524 |
| Sharpe (rf=0) | -0.9169 |
| Downside deviation (rf=0, %) | 22.2273 |
| Sortino (rf=0) | -1.3052 |
| Historical VaR 95% (1D, %) | 3.0361 |
| Historical ES 95% (1D, %) | 3.9673 |
| Correlation vs SPY | -0.2009 |
| Tracking error vs SPY (%) | 37.8887 |
| P/E (trailing) | N/A |
| P/B | 2.20 |
| EV/EBITDA | 8.67 |
| Revenue growth (%) | -2.80 |
| Forward P/E (estimate) | 9.84 |
| Gross margin (%) | 33.73 |
| Operating margin (%) | 15.62 |
| Return on equity (%) | -10.49 |
| Free cash flow yield (%) | 7.94 |
| MA50 | 33.6507 |
| Close vs MA50 (%) | -6.6290 |
| MA200 | 34.8694 |
| Close vs MA200 (%) | -9.8923 |
| RSI (14, Wilder) | 33.7111 |
| MACD (12,26) | -0.7064 |
| MACD signal (9) | -0.3378 |
| MACD histogram | -0.3686 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'GIS': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 31.4200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.3805 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -5.3614 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -8.4499 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -27.7683 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -28.0622 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.6413 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.2273 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.3052 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.0361 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9673 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.2009 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 37.8887 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.4118 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -33.2524 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.9169 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 9.8442 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 33.7280 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 15.6240 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: -10.4950 -> Adjusted price fell over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.9407 -> No interpretation rule is available for this metric.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 33.7111 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.3686 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.6290 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -9.8923 -> Clearly below the moving-average trend level.

## TAILWINDS

### Better Dividend Stock: General Mills vs. Amdocs
- Summary: Comparison of dividend yields between General Mills and Amdocs.
- Date: 2026-12-12 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMie0FVX3lxTE52azUyMmdIRXgxUXFwUlozM3lPTG16aHFFUWh5ZXNVRDZKNlFDRDVXRDRhSW1kYWpVNExiUlItQXNiS18yR3Yya19WTkQ4UHQyV0duVEFxUzExY3lTMFRTU0ZpWU9IM3FOdmF2Q0U2SnJXLW5ocHFnLTViQQ?oc=5>

### General Mills vs. Chevron: Which Dividend Stock Pays You More in 10 Years?
- Summary: Long‑term dividend comparison between General Mills and Chevron.
- Date: 2026-12-12 | Impact: low | Horizon: long | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNY1gzbXp2QU1FNEV4dmowUW9pX0Z4RktwMlVHVVEzMXJfRXgwQm9pUXg0aG9jVk1WUWJGUXlYc1h5VEtZeTF0eE4yaGdxajJyQUVIRTY3RC1ILVg4R0ZRZW5MSHJvWERGVGRaN0tJeEtxUTdMUTlZc01vdHF5Ql9MdHVMaDUtQUZGZldRODdiTUdyRFBTNFBJVHhfVkJpdw?oc=5>

### General Mills (GIS) Names A New CMO, Is The Stock Below Fair Value?
- Summary: New CMO appointment may signal strategic shift, potentially boosting brand performance.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxOMHRtLTVxUUYtT0M2YnBYN2lRa1kzallwVTNzNkhYRThhdTRtcDdySGhDRmRXbHY4dXJQMG83dnlLaklHSkhsYWZyNGpWcjlDbWVkWU9FR1Y1Q3RNWFhaeGZkbTBaV0RjTWpFSmtvc3dFck0ycWZYbXNEd01SQTFrZl9QNkZrVUptUkpjR05pLVNkWU9seEd6aV9sVFJMcW1uc05md25sMXppeDJCaVIxOS1mZ3ZqNjlQUW1adHRIcDllTXk5eFdJM2pWTXY2Y2dicEd5QWVEYnhYZ9IB3wFBVV95cUxNMU1zWmp0M1pWcnl1RFFhT1dwX0xkMWNEbWFlMS15RVVMaWRtT1RydUdydFdweFh3MlRJcG9VdFlBTENTTUZ3VkNKYzM5aVRMbGNJZ3lXLTlQbDh4WUdES0Z2RS1DVVFwQXZKYzY0SjNZR19ZXzFlN1VseHJtdUNxRU5wTGZqR3pnVkEtdnJjcDdZVzBSRG5nRDJIeUs1ZVBiOEQzTTlPOTdCc296WFNwVWMtM1d5OGNiNU00MmxWUGhGcEJEdm5nTUVFLVZTZHdRZHU4emItLXBJQ1NwVWc4?oc=5>

### Shaquille O’Neal Teams Up with General Mills Again to Go BIG for Game Day
- Summary: General Mills partners with Shaquille O'Neal for a game‑day marketing campaign, boosting brand visibility and consumer engagement.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNQUVCU1JUSTZzUWwzNmk0dFJselQtR1Zfa0Vic0lsSWdJWkpyd29aYloxdC1NMzM3YTBmVnphalp0RE5IdzJhUjNhTk8wUXBsbXVibXcxOC1uWDlGYzBSZXZIdlRBUTktZFJhN25PNnJvVzN0dm03SXZ2ZXhpXzl1VjBpVXM5N05hNU5tN3U3VDc4ZDdzYWF6dGZRaV9zXzA?oc=5>

## HEADWINDS

### General Mills Stock: Is GIS Underperforming the Consumer Staples Sector?
- Summary: Questioning General Mills' performance relative to sector.
- Date: 2026-12-10 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxNdVNFQmxoUEdHVHhKQS1VOFVZLTI4eS1ZTWttd205dDVNdC1LX3d4ekU0NzU4WnYtZjh3Q2ZCWm9lSWFtdzVRbHRZVWtleno2V2R2SkVsSkdDTHVTMzFyQUVpV2NIT0tYTGR4Ty13WVR3WHJrNC1TSkE1b3otQkRkal9vYjRuUHFlSXctemVBRC02MzJNalVxQkxZM0p6akU3M1FBSEpEdktBS0dFUzY4b0V5YWE?oc=5>

### Is General Mills (GIS) Trading At A Discount After Its New Shake Launch?
- Summary: New shake launch may not lift shares, suggesting a discount persists.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxObnVWNURRbVVYTkVqa2lqQ1VjRFJ4dDdnV2wyRnpTdEZUSTlDR2JEWFV6Ti1ESzA0MzQ2MEc3WGUzWlFuUDVCdDFHbUNLSmRVTDRnMU9MTjIzMllKUk1Gc21QaTZqUklaZnhtOXBDRGtGOWdpUXJ2Z1NENTVJRXJVeXY5ODdNNUFDVFNpcXVMbTZDSlRrMGtnOUxRUklkbTQxX21MMmFxb2Etd01VNTVOVlA1MWpydjZsZGppOXFqNGtwU2d4WGRuX0tFcWo2T2hrZkYwOGpXTk5UZ9IB3wFBVV95cUxOYXRyU05mbElrTnVrZHVhVENEZWRudHplNFV6dFJpQ2wwRVZpbF9BVWVIakFvSV9rX0hnTmU0bmg1ZFRHQnlqSVhFcXJRTHY2VWx0d196V3F3WmM3U29UUjdkMXM1QnNFN0hVc254bkJhSWswNER4ZXBGLXNadXBEelBaREhCbUJhVjFHVXJKaVNjRGRJUWFVRVZNWDRoRGxmNGU3Q2VPbkx5TFlCVHpNZTU0Qzg4aWY4VE13X3Jzdkc4OEQtbXJqM2t0MDg5djFLSzFNNEpBaHZHUF9xYm9Z?oc=5>

### Has General Mills (GIS) Fallen Into A Discount After Its 44% Drop?
- Summary: Stock fell 44%, indicating possible valuation concerns and market skepticism.
- Date: 2026-12-11 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxON0JLMUEwNElTeU9CTkNqWDVRSGtfTTVOTFdabFBNRDFEMVFsZVF4WjJ2cWVua3ZwYzJKSmMybUhoR09HWWdZSS0zcHRWdzBGSmpBQ0poRi12UkhkenNlTzJXc012X1JtUldQTHBoNDI1UThEdW9wdTQ1RmlnVmRNcERKRkZTVlY2dUpTdW9HREVHVFBwWHoyM3ZhLXh3cWc?oc=5>

## CATALYSTS

### General Mills (GIS) Launches Harry Potter Cereal, Is It Still 13% Below Fair Value?
- Summary: New Harry Potter cereal launch could boost sales, but shares remain 13% below fair value.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPXzQxMEpPQWJYemM0UUVoNkt2cVN4bHJvbGVTelFCQ3hva3hmeHFiSTVTa0dMWFliU2FpemZhdjg0ejM5Q2gydTEtZ2J3WV9haEJfdkxVWmZRZm01dlZNMS1JQm5QVHdicExXTzdYdVFrY0Jjd1ZEMnFhcHRQUEhKbENTN1phZkgyQ29tekhaMzJiQlFtY1diVGl5aFJJQQ?oc=5>

### Can General Mills or Nike Stock Rebound as Q2 Earnings Approach?
- Summary: Upcoming Q2 earnings could lift stock if results exceed expectations.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQVzZBbU1peUpWWmlvSlZYV0o4eXd3XzNQTS0tZVF3UG5Na05lOU1mVkFhdGttVlFJby13aU5PNllfRjNiQTVsSFJOTHZCTmtLSUs1U0lqLXhEanR2c0tXRnB1cGt5eUJzRkJFR3NZNDg0ZXp5MkN0ajFaUmFRM0c1dWU0U1dFNlRuOG5hRVJhT1RMRUdkUlBZ?oc=5>

### General Mills to Report Q2 Earnings: What to Expect From the Stock?
- Summary: Q2 earnings release expected to influence stock performance.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxQa1hMSjEzRWJhZEs3Nnl6SXZ2TFpWbXkwWmxjSUZjdEZlTWVVUXZ5d1Zyeml6WUhESFNoVDlOSGt6U0VJaE1NN3JQYmw5eWZ3ZHVnWFJGUXJ1Vk1hNDZaYjJFbWtUYjhJMlA2TloxN3RWOWZaOF9nNlgtNVVTTkdEMjVyWHlQVEtuUFFMZW9scGR0Yk5ndE5wc1RMRGx6bjJNeHVjOFlMbEQtbXEyRENqQUlDSmRNdDJBR2hibjltemJvMkxvYTJUbk5kRTFCX2dsSHQzMW41eE00SUpuNjl3SVdUVHM?oc=5>

### Which Stock Among CarMax (NYSE:KMX), General Mills (NYSE:GIS), Micron (NASDAQ:MU), Lennar (NYSE:LEN) and Jabil (NYSE:JBL) Has the Sharpest Earnings Per Share Move?
- Summary: Earnings per share movement highlights potential earnings strength.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMijgJBVV95cUxPS2RIYjdfTHJQNmRPdTVTemtGQ1FXelpfekZqOFVOQ2t2SXRYa25XZW5JWTd5TGVGckFkbGY5Q0QyNG9TdzFERnNtS0NZcXRFd1NwM1ZwOTNGd1Bud0h0a0pWdFdaaDhvWl93YXUtYTF3TmlOMGRkeWpvVjRMSUZtMXBQN1lIUVgyMWllTTFxZEhUelMzWmFpWVlhVjlSVVNJLUp0SkVvR0JpR0NINmg3NGgyU0lNMWdsM25TMXFpVElKelhCeGl0RFhIVm1UemRzUFNPMlUzRW9RdUlTS1FKODhjb2FKTzdXWjZHcWFZQTJXMkZqa0NzZ2RXTVdaa3habGQ5bXFIbmlDbVo0bHc?oc=5>

### Seeking Clues to General Mills (GIS) Q2 Earnings? A Peek Into Wall Street Projections for Key Metrics
- Summary: Wall Street analysts project key metrics for General Mills' Q2 earnings, providing insight into expected performance.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxNSHU5a3N4eXFBaEQzSmwzaWFWdFkyRDJrU014Slg2Y2M0MXlxUVBhMlMzdW5NNDd4ZXFWMVhfb2FJa0FGTFJPeno3c255YnlKWG9oT1ZQbG5HMDF0TU1TcG0wb3BzQl9WLVgyMWVOSEMwandMTDhxNFJDdUVIeU1LRHFiVk84ckRYUnJnVlVDVVkybTg3U1ltVnpoUnJLWUppallzc1AyX2xsVDc2cFk0TEU3ZkZqXzA?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **GIS** | **N/A** | **2.20** | **8.67** | **-2.80** | **16,404,201,472.00 USD** | **-28.06** |
| KHC | N/A | 0.78 | 8.19 | -2.00 | 27,985,717,248.00 USD | 6.64 |
| CPB | 21.23 | 1.58 | 9.01 | -1.30 | 6,094,536,704.00 USD | -21.70 |
| SJM | 57.01 | 2.27 | 9.33 | -2.00 | 13,414,907,904.00 USD | 30.48 |

Peers fetched as_of: 2026-12-15; GIS reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-09-23
- Next expected earnings: 2026-12-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-15

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-09-23
- Revenue (latest available single quarter): 4,389,500,000.00 USD; period 2026-06-01/2026-08-30; fiscal year/reporting period 2027/Q1
- Net income (latest available single quarter): 397,000,000.00 USD; period 2026-06-01/2026-08-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/40704/000162828026063201/gis-20260830.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMie0FVX3lxTE52azUyMmdIRXgxUXFwUlozM3lPTG16aHFFUWh5ZXNVRDZKNlFDRDVXRDRhSW1kYWpVNExiUlItQXNiS18yR3Yya19WTkQ4UHQyV0duVEFxUzExY3lTMFRTU0ZpWU9IM3FOdmF2Q0U2SnJXLW5ocHFnLTViQQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNY1gzbXp2QU1FNEV4dmowUW9pX0Z4RktwMlVHVVEzMXJfRXgwQm9pUXg0aG9jVk1WUWJGUXlYc1h5VEtZeTF0eE4yaGdxajJyQUVIRTY3RC1ILVg4R0ZRZW5MSHJvWERGVGRaN0tJeEtxUTdMUTlZc01vdHF5Ql9MdHVMaDUtQUZGZldRODdiTUdyRFBTNFBJVHhfVkJpdw?oc=5
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxOMHRtLTVxUUYtT0M2YnBYN2lRa1kzallwVTNzNkhYRThhdTRtcDdySGhDRmRXbHY4dXJQMG83dnlLaklHSkhsYWZyNGpWcjlDbWVkWU9FR1Y1Q3RNWFhaeGZkbTBaV0RjTWpFSmtvc3dFck0ycWZYbXNEd01SQTFrZl9QNkZrVUptUkpjR05pLVNkWU9seEd6aV9sVFJMcW1uc05md25sMXppeDJCaVIxOS1mZ3ZqNjlQUW1adHRIcDllTXk5eFdJM2pWTXY2Y2dicEd5QWVEYnhYZ9IB3wFBVV95cUxNMU1zWmp0M1pWcnl1RFFhT1dwX0xkMWNEbWFlMS15RVVMaWRtT1RydUdydFdweFh3MlRJcG9VdFlBTENTTUZ3VkNKYzM5aVRMbGNJZ3lXLTlQbDh4WUdES0Z2RS1DVVFwQXZKYzY0SjNZR19ZXzFlN1VseHJtdUNxRU5wTGZqR3pnVkEtdnJjcDdZVzBSRG5nRDJIeUs1ZVBiOEQzTTlPOTdCc296WFNwVWMtM1d5OGNiNU00MmxWUGhGcEJEdm5nTUVFLVZTZHdRZHU4emItLXBJQ1NwVWc4?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNQUVCU1JUSTZzUWwzNmk0dFJselQtR1Zfa0Vic0lsSWdJWkpyd29aYloxdC1NMzM3YTBmVnphalp0RE5IdzJhUjNhTk8wUXBsbXVibXcxOC1uWDlGYzBSZXZIdlRBUTktZFJhN25PNnJvVzN0dm03SXZ2ZXhpXzl1VjBpVXM5N05hNU5tN3U3VDc4ZDdzYWF6dGZRaV9zXzA?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxNdVNFQmxoUEdHVHhKQS1VOFVZLTI4eS1ZTWttd205dDVNdC1LX3d4ekU0NzU4WnYtZjh3Q2ZCWm9lSWFtdzVRbHRZVWtleno2V2R2SkVsSkdDTHVTMzFyQUVpV2NIT0tYTGR4Ty13WVR3WHJrNC1TSkE1b3otQkRkal9vYjRuUHFlSXctemVBRC02MzJNalVxQkxZM0p6akU3M1FBSEpEdktBS0dFUzY4b0V5YWE?oc=5
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxObnVWNURRbVVYTkVqa2lqQ1VjRFJ4dDdnV2wyRnpTdEZUSTlDR2JEWFV6Ti1ESzA0MzQ2MEc3WGUzWlFuUDVCdDFHbUNLSmRVTDRnMU9MTjIzMllKUk1Gc21QaTZqUklaZnhtOXBDRGtGOWdpUXJ2Z1NENTVJRXJVeXY5ODdNNUFDVFNpcXVMbTZDSlRrMGtnOUxRUklkbTQxX21MMmFxb2Etd01VNTVOVlA1MWpydjZsZGppOXFqNGtwU2d4WGRuX0tFcWo2T2hrZkYwOGpXTk5UZ9IB3wFBVV95cUxOYXRyU05mbElrTnVrZHVhVENEZWRudHplNFV6dFJpQ2wwRVZpbF9BVWVIakFvSV9rX0hnTmU0bmg1ZFRHQnlqSVhFcXJRTHY2VWx0d196V3F3WmM3U29UUjdkMXM1QnNFN0hVc254bkJhSWswNER4ZXBGLXNadXBEelBaREhCbUJhVjFHVXJKaVNjRGRJUWFVRVZNWDRoRGxmNGU3Q2VPbkx5TFlCVHpNZTU0Qzg4aWY4VE13X3Jzdkc4OEQtbXJqM2t0MDg5djFLSzFNNEpBaHZHUF9xYm9Z?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxON0JLMUEwNElTeU9CTkNqWDVRSGtfTTVOTFdabFBNRDFEMVFsZVF4WjJ2cWVua3ZwYzJKSmMybUhoR09HWWdZSS0zcHRWdzBGSmpBQ0poRi12UkhkenNlTzJXc012X1JtUldQTHBoNDI1UThEdW9wdTQ1RmlnVmRNcERKRkZTVlY2dUpTdW9HREVHVFBwWHoyM3ZhLXh3cWc?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPXzQxMEpPQWJYemM0UUVoNkt2cVN4bHJvbGVTelFCQ3hva3hmeHFiSTVTa0dMWFliU2FpemZhdjg0ejM5Q2gydTEtZ2J3WV9haEJfdkxVWmZRZm01dlZNMS1JQm5QVHdicExXTzdYdVFrY0Jjd1ZEMnFhcHRQUEhKbENTN1phZkgyQ29tekhaMzJiQlFtY1diVGl5aFJJQQ?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQVzZBbU1peUpWWmlvSlZYV0o4eXd3XzNQTS0tZVF3UG5Na05lOU1mVkFhdGttVlFJby13aU5PNllfRjNiQTVsSFJOTHZCTmtLSUs1U0lqLXhEanR2c0tXRnB1cGt5eUJzRkJFR3NZNDg0ZXp5MkN0ajFaUmFRM0c1dWU0U1dFNlRuOG5hRVJhT1RMRUdkUlBZ?oc=5
- https://news.google.com/rss/articles/CBMi5AFBVV95cUxQa1hMSjEzRWJhZEs3Nnl6SXZ2TFpWbXkwWmxjSUZjdEZlTWVVUXZ5d1Zyeml6WUhESFNoVDlOSGt6U0VJaE1NN3JQYmw5eWZ3ZHVnWFJGUXJ1Vk1hNDZaYjJFbWtUYjhJMlA2TloxN3RWOWZaOF9nNlgtNVVTTkdEMjVyWHlQVEtuUFFMZW9scGR0Yk5ndE5wc1RMRGx6bjJNeHVjOFlMbEQtbXEyRENqQUlDSmRNdDJBR2hibjltemJvMkxvYTJUbk5kRTFCX2dsSHQzMW41eE00SUpuNjl3SVdUVHM?oc=5
- https://news.google.com/rss/articles/CBMijgJBVV95cUxPS2RIYjdfTHJQNmRPdTVTemtGQ1FXelpfekZqOFVOQ2t2SXRYa25XZW5JWTd5TGVGckFkbGY5Q0QyNG9TdzFERnNtS0NZcXRFd1NwM1ZwOTNGd1Bud0h0a0pWdFdaaDhvWl93YXUtYTF3TmlOMGRkeWpvVjRMSUZtMXBQN1lIUVgyMWllTTFxZEhUelMzWmFpWVlhVjlSVVNJLUp0SkVvR0JpR0NINmg3NGgyU0lNMWdsM25TMXFpVElKelhCeGl0RFhIVm1UemRzUFNPMlUzRW9RdUlTS1FKODhjb2FKTzdXWjZHcWFZQTJXMkZqa0NzZ2RXTVdaa3habGQ5bXFIbmlDbVo0bHc?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxNSHU5a3N4eXFBaEQzSmwzaWFWdFkyRDJrU014Slg2Y2M0MXlxUVBhMlMzdW5NNDd4ZXFWMVhfb2FJa0FGTFJPeno3c255YnlKWG9oT1ZQbG5HMDF0TU1TcG0wb3BzQl9WLVgyMWVOSEMwandMTDhxNFJDdUVIeU1LRHFiVk84ckRYUnJnVlVDVVkybTg3U1ltVnpoUnJLWUppallzc1AyX2xsVDc2cFk0TEU3ZkZqXzA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
