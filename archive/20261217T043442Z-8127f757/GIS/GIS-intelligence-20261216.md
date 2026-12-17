# GIS Intelligence Report

- ticker: **GIS**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/GIS/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/GIS/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:57:42.591507+00:00**
- AI status: **N/A: AI unavailable: Groq retry deferred by server or application pacing**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 14, 'rule': 2, 'ai': 9, 'unknown': 2, 'irrelevant': 1})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/GIS** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **4**; {'directional_claim_without_event_type': 1, 'low_uncalibrated_model_confidence': 3}
- RSS source audit (metadata only, not article fact-checking): 14 unique headlines; 10 named publishers; 0 exact duplicates; 14 HTTPS source links; largest publisher share 21.43%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 30.2900 |
| Return 1D (%) | -1.2712 |
| Return 1W (%) | -5.4914 |
| Return 1M (%) | -14.0465 |
| Return YTD (%) | -30.3661 |
| Return 1Y (%) | -31.1362 |
| Annualized volatility (%) | 31.6785 |
| Beta vs SPY | -0.4001 |
| Max drawdown (%) | -34.8499 |
| Sharpe (rf=0) | -1.0244 |
| Downside deviation (rf=0, %) | 22.3444 |
| Sortino (rf=0) | -1.4523 |
| Historical VaR 95% (1D, %) | 3.0349 |
| Historical ES 95% (1D, %) | 3.9673 |
| Correlation vs SPY | -0.1957 |
| Tracking error vs SPY (%) | 37.8896 |
| P/E (trailing) | N/A |
| P/B | 2.17 |
| EV/EBITDA | 8.61 |
| Revenue growth (%) | -2.80 |
| Forward P/E (estimate) | 9.72 |
| Gross margin (%) | 33.73 |
| Operating margin (%) | 15.62 |
| Return on equity (%) | -10.49 |
| Free cash flow yield (%) | 8.04 |
| MA50 | 33.6167 |
| Close vs MA50 (%) | -9.8961 |
| MA200 | 34.7489 |
| Close vs MA200 (%) | -12.8319 |
| RSI (14, Wilder) | 28.6712 |
| MACD (12,26) | -0.9417 |
| MACD signal (9) | -0.5367 |
| MACD histogram | -0.4050 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'GIS': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 30.2900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.2712 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -5.4914 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -14.0465 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -30.3661 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -31.1362 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.6785 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.3444 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.4523 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.0349 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9673 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1957 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 37.8896 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.4001 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.8499 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -1.0244 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 9.7190 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 33.7280 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 15.6240 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: -10.4950 -> Adjusted price fell over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 8.0430 -> No interpretation rule is available for this metric.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 28.6712 -> Oversold momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.4050 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -9.8961 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -12.8319 -> Clearly below the moving-average trend level.

## TAILWINDS

### Better Dividend Stock: General Mills vs. Amdocs
- Summary: Comparison of dividend yields between General Mills and Amdocs.
- Date: 2026-12-12 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMie0FVX3lxTE52azUyMmdIRXgxUXFwUlozM3lPTG16aHFFUWh5ZXNVRDZKNlFDRDVXRDRhSW1kYWpVNExiUlItQXNiS18yR3Yya19WTkQ4UHQyV0duVEFxUzExY3lTMFRTU0ZpWU9IM3FOdmF2Q0U2SnJXLW5ocHFnLTViQQ?oc=5>

### General Mills (GIS) Names A New CMO, Is The Stock Below Fair Value?
- Summary: New CMO appointment may signal strategic shift, potentially boosting brand performance.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxOMHRtLTVxUUYtT0M2YnBYN2lRa1kzallwVTNzNkhYRThhdTRtcDdySGhDRmRXbHY4dXJQMG83dnlLaklHSkhsYWZyNGpWcjlDbWVkWU9FR1Y1Q3RNWFhaeGZkbTBaV0RjTWpFSmtvc3dFck0ycWZYbXNEd01SQTFrZl9QNkZrVUptUkpjR05pLVNkWU9seEd6aV9sVFJMcW1uc05md25sMXppeDJCaVIxOS1mZ3ZqNjlQUW1adHRIcDllTXk5eFdJM2pWTXY2Y2dicEd5QWVEYnhYZ9IB3wFBVV95cUxNMU1zWmp0M1pWcnl1RFFhT1dwX0xkMWNEbWFlMS15RVVMaWRtT1RydUdydFdweFh3MlRJcG9VdFlBTENTTUZ3VkNKYzM5aVRMbGNJZ3lXLTlQbDh4WUdES0Z2RS1DVVFwQXZKYzY0SjNZR19ZXzFlN1VseHJtdUNxRU5wTGZqR3pnVkEtdnJjcDdZVzBSRG5nRDJIeUs1ZVBiOEQzTTlPOTdCc296WFNwVWMtM1d5OGNiNU00MmxWUGhGcEJEdm5nTUVFLVZTZHdRZHU4emItLXBJQ1NwVWc4?oc=5>

### Shaquille O’Neal Teams Up with General Mills Again to Go BIG for Game Day
- Summary: General Mills partners with Shaquille O'Neal for a game‑day marketing campaign, boosting brand visibility and consumer engagement.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNQUVCU1JUSTZzUWwzNmk0dFJselQtR1Zfa0Vic0lsSWdJWkpyd29aYloxdC1NMzM3YTBmVnphalp0RE5IdzJhUjNhTk8wUXBsbXVibXcxOC1uWDlGYzBSZXZIdlRBUTktZFJhN25PNnJvVzN0dm03SXZ2ZXhpXzl1VjBpVXM5N05hNU5tN3U3VDc4ZDdzYWF6dGZRaV9zXzA?oc=5>

## HEADWINDS

### Has General Mills (GIS) Fallen Into A Discount After Its 44% Drop?
- Summary: Stock fell 44%, indicating possible valuation concerns and market skepticism.
- Date: 2026-12-11 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxON0JLMUEwNElTeU9CTkNqWDVRSGtfTTVOTFdabFBNRDFEMVFsZVF4WjJ2cWVua3ZwYzJKSmMybUhoR09HWWdZSS0zcHRWdzBGSmpBQ0poRi12UkhkenNlTzJXc012X1JtUldQTHBoNDI1UThEdW9wdTQ1RmlnVmRNcERKRkZTVlY2dUpTdW9HREVHVFBwWHoyM3ZhLXh3cWc?oc=5>

### Is General Mills (GIS) Trading At A Discount After Its New Shake Launch?
- Summary: New shake launch may not lift shares, suggesting a discount persists.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxObnVWNURRbVVYTkVqa2lqQ1VjRFJ4dDdnV2wyRnpTdEZUSTlDR2JEWFV6Ti1ESzA0MzQ2MEc3WGUzWlFuUDVCdDFHbUNLSmRVTDRnMU9MTjIzMllKUk1Gc21QaTZqUklaZnhtOXBDRGtGOWdpUXJ2Z1NENTVJRXJVeXY5ODdNNUFDVFNpcXVMbTZDSlRrMGtnOUxRUklkbTQxX21MMmFxb2Etd01VNTVOVlA1MWpydjZsZGppOXFqNGtwU2d4WGRuX0tFcWo2T2hrZkYwOGpXTk5UZ9IB3wFBVV95cUxOYXRyU05mbElrTnVrZHVhVENEZWRudHplNFV6dFJpQ2wwRVZpbF9BVWVIakFvSV9rX0hnTmU0bmg1ZFRHQnlqSVhFcXJRTHY2VWx0d196V3F3WmM3U29UUjdkMXM1QnNFN0hVc254bkJhSWswNER4ZXBGLXNadXBEelBaREhCbUJhVjFHVXJKaVNjRGRJUWFVRVZNWDRoRGxmNGU3Q2VPbkx5TFlCVHpNZTU0Qzg4aWY4VE13X3Jzdkc4OEQtbXJqM2t0MDg5djFLSzFNNEpBaHZHUF9xYm9Z?oc=5>

## CATALYSTS

### General Mills Just Hit a New 52-Week Low, Down 11% in a Month. Is the Selling Overdone Before Earnings?
- Summary: General Mills Just Hit a New 52-Week Low, Down 11% in a Month. Is the Selling Overdone Before Earnings?
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxOVjVLWjROTUlEOXRYakxLM0FFb0ppeF9FVXVyeGVaZ1VGX1VKbTAzeUZJWUZ1ZWxWOHdSZUQ3ZWNTYVhSd01JU284T3I4RlJ3ZlNaVjZiTWlfQVA2ZWFJZExFWnE5VXNJa055c3A3OUdhbjMxYm5wb1FOVXo3WXVCcXhybFhHaFdFaWFXRHhxbG1Ga054YW1wMUJoNHA1YWJ3dXFDSGxUR2pvR3F0OHhZSmtidXdsR19hdVRHU1hvMjU2TEk?oc=5>

### General Mills (NYSE:GIS) Now Covered by Analysts at BMO Capital Markets
- Summary: General Mills (NYSE:GIS) Now Covered by Analysts at BMO Capital Markets
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxQTTJMLXJsNTdMY3pzV25sbG9ZX1BPd0xaUU1RY1FXZUsxanMzNkNYX2tqYmVJU1prSEFXMUpOdk9tMTJ6MFBuQkk0QUdZREJPekkzeVVkajVLN1dUVGVrZ09pdUFFU1psQlFCd1ctdjF6TzNWNXJ5SUV2WnRhQnBwd0JJS2JtZ3FiZFMwVS05M1ozZUl1cHVyYmk3ZlRIVHZETUV3T0RwazYyck51N1pydC14c3BHMUU3MDRqU0VtTmFjZk4tY2UtaEpNOA?oc=5>

### Seeking Clues to General Mills (GIS) Q2 Earnings? A Peek Into Wall Street Projections for Key Metrics
- Summary: Wall Street analysts project key metrics for General Mills' Q2 earnings, providing insight into expected performance.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxNSHU5a3N4eXFBaEQzSmwzaWFWdFkyRDJrU014Slg2Y2M0MXlxUVBhMlMzdW5NNDd4ZXFWMVhfb2FJa0FGTFJPeno3c255YnlKWG9oT1ZQbG5HMDF0TU1TcG0wb3BzQl9WLVgyMWVOSEMwandMTDhxNFJDdUVIeU1LRHFiVk84ckRYUnJnVlVDVVkybTg3U1ltVnpoUnJLWUppallzc1AyX2xsVDc2cFk0TEU3ZkZqXzA?oc=5>

### Which Stock Among CarMax (NYSE:KMX), General Mills (NYSE:GIS), Micron (NASDAQ:MU), Lennar (NYSE:LEN) and Jabil (NYSE:JBL) Has the Sharpest Earnings Per Share Move?
- Summary: Earnings per share movement highlights potential earnings strength.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMijgJBVV95cUxPS2RIYjdfTHJQNmRPdTVTemtGQ1FXelpfekZqOFVOQ2t2SXRYa25XZW5JWTd5TGVGckFkbGY5Q0QyNG9TdzFERnNtS0NZcXRFd1NwM1ZwOTNGd1Bud0h0a0pWdFdaaDhvWl93YXUtYTF3TmlOMGRkeWpvVjRMSUZtMXBQN1lIUVgyMWllTTFxZEhUelMzWmFpWVlhVjlSVVNJLUp0SkVvR0JpR0NINmg3NGgyU0lNMWdsM25TMXFpVElKelhCeGl0RFhIVm1UemRzUFNPMlUzRW9RdUlTS1FKODhjb2FKTzdXWjZHcWFZQTJXMkZqa0NzZ2RXTVdaa3habGQ5bXFIbmlDbVo0bHc?oc=5>

### General Mills to Report Q2 Earnings: What to Expect From the Stock?
- Summary: Q2 earnings release expected to influence stock performance.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxQa1hMSjEzRWJhZEs3Nnl6SXZ2TFpWbXkwWmxjSUZjdEZlTWVVUXZ5d1Zyeml6WUhESFNoVDlOSGt6U0VJaE1NN3JQYmw5eWZ3ZHVnWFJGUXJ1Vk1hNDZaYjJFbWtUYjhJMlA2TloxN3RWOWZaOF9nNlgtNVVTTkdEMjVyWHlQVEtuUFFMZW9scGR0Yk5ndE5wc1RMRGx6bjJNeHVjOFlMbEQtbXEyRENqQUlDSmRNdDJBR2hibjltemJvMkxvYTJUbk5kRTFCX2dsSHQzMW41eE00SUpuNjl3SVdUVHM?oc=5>

### General Mills (GIS) Launches Harry Potter Cereal, Is It Still 13% Below Fair Value?
- Summary: New Harry Potter cereal launch could boost sales, but shares remain 13% below fair value.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPXzQxMEpPQWJYemM0UUVoNkt2cVN4bHJvbGVTelFCQ3hva3hmeHFiSTVTa0dMWFliU2FpemZhdjg0ejM5Q2gydTEtZ2J3WV9haEJfdkxVWmZRZm01dlZNMS1JQm5QVHdicExXTzdYdVFrY0Jjd1ZEMnFhcHRQUEhKbENTN1phZkgyQ29tekhaMzJiQlFtY1diVGl5aFJJQQ?oc=5>

## RISKS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **GIS** | **N/A** | **2.17** | **8.61** | **-2.80** | **16,195,674,112.00 USD** | **-31.14** |
| KHC | N/A | 0.77 | 8.11 | -2.00 | 27,595,053,056.00 USD | 0.92 |
| CPB | 21.00 | 1.56 | 8.97 | -1.30 | 6,027,267,584.00 USD | -25.21 |
| SJM | 56.52 | 2.25 | 9.28 | -2.00 | 13,298,330,624.00 USD | 29.66 |

Peers fetched as_of: 2026-12-16; GIS reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-09-23
- Next expected earnings: 2026-12-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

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
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxOMHRtLTVxUUYtT0M2YnBYN2lRa1kzallwVTNzNkhYRThhdTRtcDdySGhDRmRXbHY4dXJQMG83dnlLaklHSkhsYWZyNGpWcjlDbWVkWU9FR1Y1Q3RNWFhaeGZkbTBaV0RjTWpFSmtvc3dFck0ycWZYbXNEd01SQTFrZl9QNkZrVUptUkpjR05pLVNkWU9seEd6aV9sVFJMcW1uc05md25sMXppeDJCaVIxOS1mZ3ZqNjlQUW1adHRIcDllTXk5eFdJM2pWTXY2Y2dicEd5QWVEYnhYZ9IB3wFBVV95cUxNMU1zWmp0M1pWcnl1RFFhT1dwX0xkMWNEbWFlMS15RVVMaWRtT1RydUdydFdweFh3MlRJcG9VdFlBTENTTUZ3VkNKYzM5aVRMbGNJZ3lXLTlQbDh4WUdES0Z2RS1DVVFwQXZKYzY0SjNZR19ZXzFlN1VseHJtdUNxRU5wTGZqR3pnVkEtdnJjcDdZVzBSRG5nRDJIeUs1ZVBiOEQzTTlPOTdCc296WFNwVWMtM1d5OGNiNU00MmxWUGhGcEJEdm5nTUVFLVZTZHdRZHU4emItLXBJQ1NwVWc4?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNQUVCU1JUSTZzUWwzNmk0dFJselQtR1Zfa0Vic0lsSWdJWkpyd29aYloxdC1NMzM3YTBmVnphalp0RE5IdzJhUjNhTk8wUXBsbXVibXcxOC1uWDlGYzBSZXZIdlRBUTktZFJhN25PNnJvVzN0dm03SXZ2ZXhpXzl1VjBpVXM5N05hNU5tN3U3VDc4ZDdzYWF6dGZRaV9zXzA?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxON0JLMUEwNElTeU9CTkNqWDVRSGtfTTVOTFdabFBNRDFEMVFsZVF4WjJ2cWVua3ZwYzJKSmMybUhoR09HWWdZSS0zcHRWdzBGSmpBQ0poRi12UkhkenNlTzJXc012X1JtUldQTHBoNDI1UThEdW9wdTQ1RmlnVmRNcERKRkZTVlY2dUpTdW9HREVHVFBwWHoyM3ZhLXh3cWc?oc=5
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxObnVWNURRbVVYTkVqa2lqQ1VjRFJ4dDdnV2wyRnpTdEZUSTlDR2JEWFV6Ti1ESzA0MzQ2MEc3WGUzWlFuUDVCdDFHbUNLSmRVTDRnMU9MTjIzMllKUk1Gc21QaTZqUklaZnhtOXBDRGtGOWdpUXJ2Z1NENTVJRXJVeXY5ODdNNUFDVFNpcXVMbTZDSlRrMGtnOUxRUklkbTQxX21MMmFxb2Etd01VNTVOVlA1MWpydjZsZGppOXFqNGtwU2d4WGRuX0tFcWo2T2hrZkYwOGpXTk5UZ9IB3wFBVV95cUxOYXRyU05mbElrTnVrZHVhVENEZWRudHplNFV6dFJpQ2wwRVZpbF9BVWVIakFvSV9rX0hnTmU0bmg1ZFRHQnlqSVhFcXJRTHY2VWx0d196V3F3WmM3U29UUjdkMXM1QnNFN0hVc254bkJhSWswNER4ZXBGLXNadXBEelBaREhCbUJhVjFHVXJKaVNjRGRJUWFVRVZNWDRoRGxmNGU3Q2VPbkx5TFlCVHpNZTU0Qzg4aWY4VE13X3Jzdkc4OEQtbXJqM2t0MDg5djFLSzFNNEpBaHZHUF9xYm9Z?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxOVjVLWjROTUlEOXRYakxLM0FFb0ppeF9FVXVyeGVaZ1VGX1VKbTAzeUZJWUZ1ZWxWOHdSZUQ3ZWNTYVhSd01JU284T3I4RlJ3ZlNaVjZiTWlfQVA2ZWFJZExFWnE5VXNJa055c3A3OUdhbjMxYm5wb1FOVXo3WXVCcXhybFhHaFdFaWFXRHhxbG1Ga054YW1wMUJoNHA1YWJ3dXFDSGxUR2pvR3F0OHhZSmtidXdsR19hdVRHU1hvMjU2TEk?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxQTTJMLXJsNTdMY3pzV25sbG9ZX1BPd0xaUU1RY1FXZUsxanMzNkNYX2tqYmVJU1prSEFXMUpOdk9tMTJ6MFBuQkk0QUdZREJPekkzeVVkajVLN1dUVGVrZ09pdUFFU1psQlFCd1ctdjF6TzNWNXJ5SUV2WnRhQnBwd0JJS2JtZ3FiZFMwVS05M1ozZUl1cHVyYmk3ZlRIVHZETUV3T0RwazYyck51N1pydC14c3BHMUU3MDRqU0VtTmFjZk4tY2UtaEpNOA?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxNSHU5a3N4eXFBaEQzSmwzaWFWdFkyRDJrU014Slg2Y2M0MXlxUVBhMlMzdW5NNDd4ZXFWMVhfb2FJa0FGTFJPeno3c255YnlKWG9oT1ZQbG5HMDF0TU1TcG0wb3BzQl9WLVgyMWVOSEMwandMTDhxNFJDdUVIeU1LRHFiVk84ckRYUnJnVlVDVVkybTg3U1ltVnpoUnJLWUppallzc1AyX2xsVDc2cFk0TEU3ZkZqXzA?oc=5
- https://news.google.com/rss/articles/CBMijgJBVV95cUxPS2RIYjdfTHJQNmRPdTVTemtGQ1FXelpfekZqOFVOQ2t2SXRYa25XZW5JWTd5TGVGckFkbGY5Q0QyNG9TdzFERnNtS0NZcXRFd1NwM1ZwOTNGd1Bud0h0a0pWdFdaaDhvWl93YXUtYTF3TmlOMGRkeWpvVjRMSUZtMXBQN1lIUVgyMWllTTFxZEhUelMzWmFpWVlhVjlSVVNJLUp0SkVvR0JpR0NINmg3NGgyU0lNMWdsM25TMXFpVElKelhCeGl0RFhIVm1UemRzUFNPMlUzRW9RdUlTS1FKODhjb2FKTzdXWjZHcWFZQTJXMkZqa0NzZ2RXTVdaa3habGQ5bXFIbmlDbVo0bHc?oc=5
- https://news.google.com/rss/articles/CBMi5AFBVV95cUxQa1hMSjEzRWJhZEs3Nnl6SXZ2TFpWbXkwWmxjSUZjdEZlTWVVUXZ5d1Zyeml6WUhESFNoVDlOSGt6U0VJaE1NN3JQYmw5eWZ3ZHVnWFJGUXJ1Vk1hNDZaYjJFbWtUYjhJMlA2TloxN3RWOWZaOF9nNlgtNVVTTkdEMjVyWHlQVEtuUFFMZW9scGR0Yk5ndE5wc1RMRGx6bjJNeHVjOFlMbEQtbXEyRENqQUlDSmRNdDJBR2hibjltemJvMkxvYTJUbk5kRTFCX2dsSHQzMW41eE00SUpuNjl3SVdUVHM?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPXzQxMEpPQWJYemM0UUVoNkt2cVN4bHJvbGVTelFCQ3hva3hmeHFiSTVTa0dMWFliU2FpemZhdjg0ejM5Q2gydTEtZ2J3WV9haEJfdkxVWmZRZm01dlZNMS1JQm5QVHdicExXTzdYdVFrY0Jjd1ZEMnFhcHRQUEhKbENTN1phZkgyQ29tekhaMzJiQlFtY1diVGl5aFJJQQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
