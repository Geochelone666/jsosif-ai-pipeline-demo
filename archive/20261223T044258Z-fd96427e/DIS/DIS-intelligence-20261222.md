# DIS Intelligence Report

- ticker: **DIS**
- Report as_of: **2026-12-22**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/DIS/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/DIS/key-statistics/
- AI analysis snapshot as_of: **2026-12-22**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-23T05:05:50.917969+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 1, 'ai': 16, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/DIS** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **4**; {'directional_claim_without_event_type': 3, 'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 10 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 45.83%; oldest publication 2026-12-15

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 130.7300 |
| Return 1D (%) | 1.2469 |
| Return 1W (%) | -0.3513 |
| Return 1M (%) | 11.6677 |
| Return YTD (%) | 16.6873 |
| Return 1Y (%) | 19.3412 |
| Annualized volatility (%) | 26.6139 |
| Beta vs SPY | 0.4921 |
| Max drawdown (%) | -20.2451 |
| Sharpe (rf=0) | 0.7637 |
| Downside deviation (rf=0, %) | 17.6630 |
| Sortino (rf=0) | 1.1507 |
| Historical VaR 95% (1D, %) | 2.3432 |
| Historical ES 95% (1D, %) | 3.3566 |
| Correlation vs SPY | 0.2931 |
| Tracking error vs SPY (%) | 26.6887 |
| P/E (trailing) | 23.22 |
| P/B | 2.05 |
| EV/EBITDA | 12.15 |
| Revenue growth (%) | 15.50 |
| Forward P/E (estimate) | 15.40 |
| Gross margin (%) | 38.02 |
| Operating margin (%) | 16.57 |
| Return on equity (%) | 9.13 |
| Free cash flow yield (%) | 3.30 |
| MA50 | 119.4201 |
| Close vs MA50 (%) | 9.4707 |
| MA200 | 105.3541 |
| Close vs MA200 (%) | 24.0863 |
| RSI (14, Wilder) | 63.3221 |
| MACD (12,26) | 2.8914 |
| MACD signal (9) | 3.5970 |
| MACD histogram | -0.7056 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'DIS': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 130.7300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.2469 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.3513 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 11.6677 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 16.6873 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 19.3412 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 26.6139 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.6630 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.1507 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.3432 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.3566 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2931 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.6887 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4921 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -20.2451 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.7637 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.4030 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 38.0230 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.5650 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.1270 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.3012 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.2250 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 63.3221 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.7056 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 9.4707 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 24.0863 -> Clearly above the moving-average trend level.

## TAILWINDS

### Better Entertainment Stock for 2027: Comcast vs. Walt Disney
- Summary: Disney considered a stronger entertainment investment for 2027 compared to Comcast.
- Date: 2026-12-18 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQNmtEWDZSOC1uem84QkhPMVlnRF8wSkpQeWtpYWpSY0lmSzlEa0tQdkVjMWlPV3doMWFvTG56YnhjMTM3QXF5bUpDblJIRVR1alZONng2YzFoaENKUVpvNW5iRVNXeWdwa2M1b1FBcnZLdUFXMzQyQ0RrNXdpT1BZZGI2S3Z6LUREUHA2Y0RZeWhaYnE4MnRSX0ZCcll3Z2tudlpIb1VKWHdNaFRqUmRaWA?oc=5>

### Disney (DIS) Stock Looks Reasonable Despite Fresh Character AI News
- Summary: Disney stock appears fair amid new AI-driven character initiatives, suggesting potential upside.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOZEJJMExJX0hhbHByVTZLWm9hY2pvaTNUZDJ1Vm4wOVFZbWhWWmRHeHBLUXZrVUprcWJsMFR5eGh2cGItM01NX1YwZWR2RVhSM1VjV2RBc2lIRWtIc0VOZ29JR1N0RUhITzJ1cU9FZTZIbWkzcVNUWTVIWExmS0RFN3RTUU52aGFBVllua09yeDZScmJNOXlsQVVBc1FZSW8?oc=5>

### Walt Disney (DIS): Irreplaceable IP Library Drives Multi-Channel Monetization Flywheel
- Summary: Disney’s IP library fuels multi‑channel revenue growth, boosting future earnings.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNMDhUTU9xMnk2YjlvVTVISG5idE84VXdTVm5KRENVdlpXT0R3SHJUeDBCcDRYdkRxSXZfQmtmbWE1b2FwN1lHd1hrVmVza0lCYXlrdWUyNnFiUmdHWTRXaDhTd1NwVHNDa3dUcy1xUUU4UXlaUjl0RF9wSjJHVHRCcmpzaDktb3hDWkpCYmJPcHMxRXNNeVpmRzBpVTh0dw?oc=5>

### Disney Stock Price Brightens. This Trade Offers A Way Toward Discounted Shares.
- Summary: Stock price improvement suggests potential buying opportunity at lower valuation.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQbkxOWllXQ2JGbWZ4NWF6a3BKeEMwRHBjS2dIMHZKUzdrUW1hOVZMWkpUWEhOUy1FN0hRSnIyV1BUVkpaa2dwV2F0SEluWk12WGw2dnk2R2tOX2lHUExZckVmUXF1N1FnV2cyb1hPV2lNQXQtTGZTcmJOZE9lb2d6UWlxdDFDS0RUYTYxYUtRSnhTelBteDA5WTIyWVdMZDFL?oc=5>

### Walt Disney (DIS) Crossed Above the 20-Day Moving Average: What That Means for Investors
- Summary: Crossing above 20‑day MA signals bullish momentum for Disney shares.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQSG5paHpwYW5PTHhXSmZ3cHF4TDRYOVNuTWl0Y0pZejF5cXFRSnROcXRaUmVTT2hYU0lDRERraFNZMFdETko1T0s3UWpqcXN6ZDhTeHVWTVVTcTUzOG0xZnhZUmR0aWJ2Mktud0o2emxJemM4Vk9RWDEwcGtaUDZKLWxGZ2tIYUw0X3VBaU9xYVdndkt1YVRnVkxn?oc=5>

### Why the Market Dipped But Walt Disney (DIS) Gained Today
- Summary: Disney shares rose while the broader market fell, indicating a positive market move for the company.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxOczQzSUF5UkZjM2puTDdvZU51ZDRvbmNnOG1nWHBLbWs0d2cydzR3eXNMQTZhT1cxTW5XRzFfbExTLTlCckQtNm1UcVIyTjVtV1Z2UlJZLTN6dThhZFlDZEl4eHlXcXI4V0ZtNFhpOVAyZEs5blM3TVFBMnJ1NnpmbTlsTUs?oc=5>

### Can Disney's Experiences Segment Keep Powering the Stock's Upside Run?
- Summary: Questioning whether Disney's experiences segment will sustain its contribution to stock growth.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNVXl4d1lvVWo0SGV4Wl9DU2V1UUFwczExWGRRTS1PV3NrR0xIWjBmSjZObHFnRXotaVpIcWEzUUtKMzRMQ0RyTjg5UzRxX1ZYeGVGMU1RNW53NEFKLWNTbnZVVGV4R0JiRmZXYTJFS3pINFFhYnlralhNQlotUzZWWVMxaDhiZ0swWFpsZHJxTG8tbDN4R1FrQ2Y2b3Z2T3FOMWxSYkNkRzQ4NFNrZ0tsVDEyOVpWNDNUVEo0TXZ1Uy1XMEE?oc=5>

## HEADWINDS

### Disney stock drops after 'Avengers: Doomsday' scores a record low on Rotten Tomatoes
- Summary: Poor film rating led to a sharp decline in Disney shares.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOSElqd2lhc1NoWWlmMWFpNkFIN3A3ZXZ3OXRWRnVYVDhRM3FvUHJVOGY1ckZOREJkblFfVFpDMzNyZEdoblF1ZEVyUURmUnk5TDhzWmtqZHJ6RjR5WXgtQXZjSTFmZ21TYTYwN2RnVmdaRjh3VWVucnhTa1hIb0Jhd1kteE9JNkNpLW9JRjZSSWRtemdSNXd6S3ZvUk9pYXhMTTQw?oc=5>

### Rotten 'Avengers: Doomsday' Reviews Lash Disney Stock; Skydance Jumps
- Summary: Poor reviews hurt Disney’s film reputation, pressuring stock performance.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxQczRmNWVJODBmeWM4QmdDSkN0amdoRVg0bXZwQTBXaWpFYzY4RTJlQUJncjBtUzgtejhFVHAyR2tyZ1JHRnBuR3JhM2NUUHUwV084cTczcHQydXpFM1lWVy1JNlVKUFY0Q1otcWhSTjNBWktfUXZlblJUSURJa3V4Nk5rSjA1Z09kQmY2b1J3REFCWmpFTUFyMlBkTTBIakpiNTl6cGFseE9kSkgxVnc?oc=5>

### 'Avengers: Doomsday' hits record-low 42% on Rotten Tomatoes — Disney stock drops nearly 6% in 48 hours as analysts weigh in
- Summary: Low ratings trigger stock decline, signaling weak market reception.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxOU3hsaERQR2lzYm9lLWJWV0VLM1BCb2dBY2RMRExzTk5lV3loM3otSjhnUmtKN3FjbzhGc2JQOVpFRW5RZEhJaEhLNGo3WU9FZjl6RDFJTUlFVFFWM1NTcU53NFdDdElLLVd6dHAxYl9WdC05QWhDQ2xwcjlaUnFwcTFOVTNfeEdaajdHeQ?oc=5>

### Investors Heavily Search The Walt Disney Company (DIS): Here is What You Need to Know
- Summary: High investor search activity indicates growing interest in Disney.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQLU5fX3VJdHc5RlR5OVNETEM4ZEdWUjZvbEtkNnZNdzlqUHBmTENNNW43M1pLRDRmRTZiOHFKWHpQRllyU1hYbGJCWU1nRXJUM2dTMlA1LWZIUEIyNzRKdGZJVkRQYlR5UE9nTG5xOTFTQnZNNlVEbkdGVmUtX3lWZThuMFNxdjFHeTNjR2N6YzJNZEJiWjJGYVRFeHJtTHg1d1lF?oc=5>

## CATALYSTS

### Walt Disney (DIS) Expands Shanghai Disney Resort Digital Push With New China Partnership
- Summary: Walt Disney (DIS) Expands Shanghai Disney Resort Digital Push With New China Partnership
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPNHRRT0ljY2Utc0xTbTJ1VjY5dHg0bV9WOUNiejNYYktXejY1ZmNvVkw1czVfVVlKWTlPSm9memhXanItdjAtU0RMTzF3ckRyNGdIaFRieU55NGhzUEVad2hSTVdTWFNDcE1yS0hlTG5vVmhsSzVXek0wb1VZNWYzMmJacWh0TlFlb2RRT2pjYjhGUHBHTG9SaWZOMW1Gdw?oc=5>

### Is Walt Disney (DIS) Cheap On Its New Partnerships Push?
- Summary: Disney’s new partnership initiatives may be undervalued, suggesting potential upside for investors.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOSk5TZ1laUlh6ZU05LWdQTFV1M3FKSXBZOENZeTQzZzdpS05Yd1ppaVNmRktMdTVjX25YZzQ5UXo2TVZ5SHNIc052d2doMGN4dDNFOHUtMmRuV1dVcDZIZFROVWwxa2NiWkFyX19nT3pGZUIzTmlUb29uSXQtZDlZR2ttRS1tX1M4aE1RN2hvQmM5cTlxa0RNeWVqRWNtZnh5?oc=5>

### Wall Street Forgot About Disney’s $60 Billion Parks Plan. 2027 Is When It Starts to Matter.
- Summary: Disney plans a $60B parks expansion starting 2027, potentially boosting long‑term revenue.
- Date: 2026-12-19 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxObGpDU1p4QmJUQktkYkljNkFXZFBHT053b2FmYUwzVlZVQnJrZnZrc2M4aUlHMkxHY0RiZEJ4QTRwUlJXYU10TUI1Vy1Rc2FYT0E2RVlnMGtNbURnTEFYWW5TejFaT09iTnV2WnFjTllBNlJGR2dmLTgzLW1aM3FUY2g0WUp5SVVBWmVuOEtPakFXeDVlU0lYMw?oc=5>

### Disney Stock: Can Avengers: Doomsday Break the Opening Weekend Record?
- Summary: Potential record opening could drive stock higher.
- Date: 2026-12-19 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQSXd0TTBKX21rUVlJZDBLWW1JWEFDYlp3TTExdGJscVNfNEdEZVNEQk1Wd09FWVNxV3hCVURlcFFTUUo3OF9Bd1BZbzZRTFkxaFF4a3dXbTA1YjlBM3BWTUFLOUdEQTlBcTFJVHkxWERQZEY5TDNKOGZLOTgtUmk0dGI0bE9xNzA3aXNfLUxVckZuWjlxaGlLM3dxOTNMRTdBZ1VmbW40MGxZNElZdFR6ZA?oc=5>

### Morgan Stanley: Want an AI-Safe Bet? Try Disney Stock (NYSE:DIS)
- Summary: Morgan Stanley recommends Disney as a safe AI investment.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQWHd1cDN4cHhXaE5td0ZwNi1DaEVlOVJqQnBrSU1kX2FXYlRkT2FsVGlVb2hHYzIxaU96NmZFcEpfSlNXekZVZnB3bExEd1VvVk95SGlPc1lRVmcyVUg4MDJzWjhQR2F3U0FlcnZYMXR0YUwwczNaLTZ2NURnZjB0UHZIaGpiQzFxRmM0WERqamEtdzQ?oc=5>

## RISKS

### Walt Disney (DIS) Uses UK Loophole To Keep Avengers Budget Private After 15 Years
- Summary: Disney's use of a UK loophole to conceal Avengers budget poses a potential risk.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNSU51TmJGVmdXWElOSkVSS1psc09uTmhRcE5ucmZlN0RiRHB2M0FoZExpN2ZLZmpiU3kzcTZVUklNUzRZSkhVQVZBZ2I3STlYYUp5QjBuQWRNM2tORzRUdVZGS0djMXp2bTVsMjJRdVMwUFN3MXFrb2owdVowZ1plZ3MtdGx1b0VvQXdrVFV0SFFvQQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **DIS** | **23.22** | **2.05** | **12.15** | **15.50** | **225,716,109,312.00 USD** | **19.34** |
| NFLX | 18.21 | 8.86 | 16.85 | 11.80 | 259,519,807,488.00 USD | -33.18 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| PSKY | N/A | 0.93 | 7.95 | 0.90 | 10,992,190,464.00 USD | N/A |

Peers fetched as_of: 2026-12-22; DIS reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-22

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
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

- https://news.google.com/rss/articles/CBMisAFBVV95cUxQNmtEWDZSOC1uem84QkhPMVlnRF8wSkpQeWtpYWpSY0lmSzlEa0tQdkVjMWlPV3doMWFvTG56YnhjMTM3QXF5bUpDblJIRVR1alZONng2YzFoaENKUVpvNW5iRVNXeWdwa2M1b1FBcnZLdUFXMzQyQ0RrNXdpT1BZZGI2S3Z6LUREUHA2Y0RZeWhaYnE4MnRSX0ZCcll3Z2tudlpIb1VKWHdNaFRqUmRaWA?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOZEJJMExJX0hhbHByVTZLWm9hY2pvaTNUZDJ1Vm4wOVFZbWhWWmRHeHBLUXZrVUprcWJsMFR5eGh2cGItM01NX1YwZWR2RVhSM1VjV2RBc2lIRWtIc0VOZ29JR1N0RUhITzJ1cU9FZTZIbWkzcVNUWTVIWExmS0RFN3RTUU52aGFBVllua09yeDZScmJNOXlsQVVBc1FZSW8?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNMDhUTU9xMnk2YjlvVTVISG5idE84VXdTVm5KRENVdlpXT0R3SHJUeDBCcDRYdkRxSXZfQmtmbWE1b2FwN1lHd1hrVmVza0lCYXlrdWUyNnFiUmdHWTRXaDhTd1NwVHNDa3dUcy1xUUU4UXlaUjl0RF9wSjJHVHRCcmpzaDktb3hDWkpCYmJPcHMxRXNNeVpmRzBpVTh0dw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQbkxOWllXQ2JGbWZ4NWF6a3BKeEMwRHBjS2dIMHZKUzdrUW1hOVZMWkpUWEhOUy1FN0hRSnIyV1BUVkpaa2dwV2F0SEluWk12WGw2dnk2R2tOX2lHUExZckVmUXF1N1FnV2cyb1hPV2lNQXQtTGZTcmJOZE9lb2d6UWlxdDFDS0RUYTYxYUtRSnhTelBteDA5WTIyWVdMZDFL?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQSG5paHpwYW5PTHhXSmZ3cHF4TDRYOVNuTWl0Y0pZejF5cXFRSnROcXRaUmVTT2hYU0lDRERraFNZMFdETko1T0s3UWpqcXN6ZDhTeHVWTVVTcTUzOG0xZnhZUmR0aWJ2Mktud0o2emxJemM4Vk9RWDEwcGtaUDZKLWxGZ2tIYUw0X3VBaU9xYVdndkt1YVRnVkxn?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxOczQzSUF5UkZjM2puTDdvZU51ZDRvbmNnOG1nWHBLbWs0d2cydzR3eXNMQTZhT1cxTW5XRzFfbExTLTlCckQtNm1UcVIyTjVtV1Z2UlJZLTN6dThhZFlDZEl4eHlXcXI4V0ZtNFhpOVAyZEs5blM3TVFBMnJ1NnpmbTlsTUs?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNVXl4d1lvVWo0SGV4Wl9DU2V1UUFwczExWGRRTS1PV3NrR0xIWjBmSjZObHFnRXotaVpIcWEzUUtKMzRMQ0RyTjg5UzRxX1ZYeGVGMU1RNW53NEFKLWNTbnZVVGV4R0JiRmZXYTJFS3pINFFhYnlralhNQlotUzZWWVMxaDhiZ0swWFpsZHJxTG8tbDN4R1FrQ2Y2b3Z2T3FOMWxSYkNkRzQ4NFNrZ0tsVDEyOVpWNDNUVEo0TXZ1Uy1XMEE?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOSElqd2lhc1NoWWlmMWFpNkFIN3A3ZXZ3OXRWRnVYVDhRM3FvUHJVOGY1ckZOREJkblFfVFpDMzNyZEdoblF1ZEVyUURmUnk5TDhzWmtqZHJ6RjR5WXgtQXZjSTFmZ21TYTYwN2RnVmdaRjh3VWVucnhTa1hIb0Jhd1kteE9JNkNpLW9JRjZSSWRtemdSNXd6S3ZvUk9pYXhMTTQw?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxQczRmNWVJODBmeWM4QmdDSkN0amdoRVg0bXZwQTBXaWpFYzY4RTJlQUJncjBtUzgtejhFVHAyR2tyZ1JHRnBuR3JhM2NUUHUwV084cTczcHQydXpFM1lWVy1JNlVKUFY0Q1otcWhSTjNBWktfUXZlblJUSURJa3V4Nk5rSjA1Z09kQmY2b1J3REFCWmpFTUFyMlBkTTBIakpiNTl6cGFseE9kSkgxVnc?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxOU3hsaERQR2lzYm9lLWJWV0VLM1BCb2dBY2RMRExzTk5lV3loM3otSjhnUmtKN3FjbzhGc2JQOVpFRW5RZEhJaEhLNGo3WU9FZjl6RDFJTUlFVFFWM1NTcU53NFdDdElLLVd6dHAxYl9WdC05QWhDQ2xwcjlaUnFwcTFOVTNfeEdaajdHeQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQLU5fX3VJdHc5RlR5OVNETEM4ZEdWUjZvbEtkNnZNdzlqUHBmTENNNW43M1pLRDRmRTZiOHFKWHpQRllyU1hYbGJCWU1nRXJUM2dTMlA1LWZIUEIyNzRKdGZJVkRQYlR5UE9nTG5xOTFTQnZNNlVEbkdGVmUtX3lWZThuMFNxdjFHeTNjR2N6YzJNZEJiWjJGYVRFeHJtTHg1d1lF?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPNHRRT0ljY2Utc0xTbTJ1VjY5dHg0bV9WOUNiejNYYktXejY1ZmNvVkw1czVfVVlKWTlPSm9memhXanItdjAtU0RMTzF3ckRyNGdIaFRieU55NGhzUEVad2hSTVdTWFNDcE1yS0hlTG5vVmhsSzVXek0wb1VZNWYzMmJacWh0TlFlb2RRT2pjYjhGUHBHTG9SaWZOMW1Gdw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOSk5TZ1laUlh6ZU05LWdQTFV1M3FKSXBZOENZeTQzZzdpS05Yd1ppaVNmRktMdTVjX25YZzQ5UXo2TVZ5SHNIc052d2doMGN4dDNFOHUtMmRuV1dVcDZIZFROVWwxa2NiWkFyX19nT3pGZUIzTmlUb29uSXQtZDlZR2ttRS1tX1M4aE1RN2hvQmM5cTlxa0RNeWVqRWNtZnh5?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxObGpDU1p4QmJUQktkYkljNkFXZFBHT053b2FmYUwzVlZVQnJrZnZrc2M4aUlHMkxHY0RiZEJ4QTRwUlJXYU10TUI1Vy1Rc2FYT0E2RVlnMGtNbURnTEFYWW5TejFaT09iTnV2WnFjTllBNlJGR2dmLTgzLW1aM3FUY2g0WUp5SVVBWmVuOEtPakFXeDVlU0lYMw?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQSXd0TTBKX21rUVlJZDBLWW1JWEFDYlp3TTExdGJscVNfNEdEZVNEQk1Wd09FWVNxV3hCVURlcFFTUUo3OF9Bd1BZbzZRTFkxaFF4a3dXbTA1YjlBM3BWTUFLOUdEQTlBcTFJVHkxWERQZEY5TDNKOGZLOTgtUmk0dGI0bE9xNzA3aXNfLUxVckZuWjlxaGlLM3dxOTNMRTdBZ1VmbW40MGxZNElZdFR6ZA?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQWHd1cDN4cHhXaE5td0ZwNi1DaEVlOVJqQnBrSU1kX2FXYlRkT2FsVGlVb2hHYzIxaU96NmZFcEpfSlNXekZVZnB3bExEd1VvVk95SGlPc1lRVmcyVUg4MDJzWjhQR2F3U0FlcnZYMXR0YUwwczNaLTZ2NURnZjB0UHZIaGpiQzFxRmM0WERqamEtdzQ?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNSU51TmJGVmdXWElOSkVSS1psc09uTmhRcE5ucmZlN0RiRHB2M0FoZExpN2ZLZmpiU3kzcTZVUklNUzRZSkhVQVZBZ2I3STlYYUp5QjBuQWRNM2tORzRUdVZGS0djMXp2bTVsMjJRdVMwUFN3MXFrb2owdVowZ1plZ3MtdGx1b0VvQXdrVFV0SFFvQQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
