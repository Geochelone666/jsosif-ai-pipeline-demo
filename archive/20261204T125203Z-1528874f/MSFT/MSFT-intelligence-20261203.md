# MSFT Intelligence Report

- ticker: **MSFT**
- Report as_of: **2026-12-03**
- Market data as_of: **2026-12-03**
- Quant sources: https://finance.yahoo.com/quote/MSFT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MSFT/key-statistics/
- AI analysis snapshot as_of: **2026-12-03**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-04T13:07:47.376530+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 3, 'ai': 9, 'unknown': 0, 'irrelevant': 13})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **13** exact headline/source/date matches; prior report **20261203T233837Z-aa635912/MSFT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **3**; {'low_uncalibrated_model_confidence': 2, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 14 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 16.0%; oldest publication 2026-12-01

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 467.1100 |
| Return 1D (%) | -1.9789 |
| Return 1W (%) | -4.6578 |
| Return 1M (%) | -10.1687 |
| Return YTD (%) | -2.6133 |
| Return 1Y (%) | -1.4126 |
| Annualized volatility (%) | 34.0518 |
| Beta vs SPY | 0.9126 |
| Max drawdown (%) | -27.9702 |
| Sharpe (rf=0) | 0.1250 |
| Downside deviation (rf=0, %) | 21.8961 |
| Sortino (rf=0) | 0.1944 |
| Historical VaR 95% (1D, %) | 2.8530 |
| Historical ES 95% (1D, %) | 4.1000 |
| Correlation vs SPY | 0.4023 |
| Tracking error vs SPY (%) | 31.2016 |
| P/E (trailing) | 24.38 |
| P/B | 7.37 |
| EV/EBITDA | 17.20 |
| Revenue growth (%) | 18.80 |
| Forward P/E (estimate) | 19.28 |
| Gross margin (%) | 67.66 |
| Operating margin (%) | 47.10 |
| Return on equity (%) | 34.22 |
| Free cash flow yield (%) | 0.09 |
| MA50 | 516.8891 |
| Close vs MA50 (%) | -9.6305 |
| MA200 | 445.2874 |
| Close vs MA200 (%) | 4.9008 |
| RSI (14, Wilder) | 31.9082 |
| MACD (12,26) | -12.6072 |
| MACD signal (9) | -8.7009 |
| MACD histogram | -3.9063 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MSFT': 295, 'SPY': 295}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 467.1100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.9789 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.6578 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -10.1687 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -2.6133 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -1.4126 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.0518 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.8961 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.1944 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.8530 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1000 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4023 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.2016 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.9126 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.9702 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.1250 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 19.2799 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 67.6570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 47.1040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 34.2210 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.0863 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 24.3794 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 31.9082 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -3.9063 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -9.6305 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 4.9008 -> Slightly above the moving-average trend level.

## TAILWINDS

### Microsoft Stock At Risk Of Giving Up Gains Amid Potential 'AI Winter'. Is Microsoft A Sell Now?
- Summary: Microsoft Stock At Risk Of Giving Up Gains Amid Potential 'AI Winter'. Is Microsoft A Sell Now?
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxOa0gwSU9aQnA0b3NCMy1HS1AtM3F6b0RiUWhYOENucFNWa3Z6M1FEQ05DcG9wSFhqMUtfQktTQmZjd1ZSQmV6VWQ3TnRYbVFKa0d4WmswUnFiM1Juc0pSZWd1N05jRm00S09Kc2hZTm53UWRpUC13UU8xbE1SWEhwcHpuU1M?oc=5>

## HEADWINDS

### Microsoft Stock (MSFT) Falls 1.1% to $487.20 (Nov 30)
- Summary: Microsoft Stock (MSFT) Falls 1.1% to $487.20 (Nov 30)
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigwFBVV95cUxPWjd4bU5EdHZuT3lNSEYycmFhRUF5bnU1cWgzMXkxN1RFTjlLWGw3QXFwSnBtVGtBeE0tY1lzWjFyRF9FOU51QUhuUzJLWnVWVnhJdkoyaGtReTNyRnZnRmtqZS14Rk9QYmJvbEFEU01yOGNmRnNfNFRLRkw4MDZqcVNNZw?oc=5>

### Microsoft Layoffs 2026: 60,000 Eligible, MSFT Stock
- Summary: Microsoft Layoffs 2026: 60,000 Eligible, MSFT Stock
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxPZnFudnRhUkE4TWV3OE9tQVBaeGFnT2gweF93elV5Sm45NkFlYXVLQ2NxdTJBOV9iaGR4Um80Z0tNay1jVk1iS2kxT3QycFo0NGRSTTAyT2tDbGlMc3hkaEhtT0xLOUVkZ0xReC05S0V1Y2dLOWNJcURhWHdsaHk3SkdQb0Jzc04xSEZpeWJFOHcwMmY3UXc?oc=5>

## CATALYSTS

### Microsoft weighs Arkane Lyon sale as Blade development faces delays (MSFT:NASDAQ)
- Summary: Microsoft considers selling Arkane Lyon amid Blade development delays.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxOaUxNOGJPQ1dpWk01NDFvVWl6ZG1VYi1BQnFIN1AtWjg1NDlfNEx4WGxjVWpTaGh4SWFPcHFLRUpTVV9LNzFqdkhpS0dfNlN2UnJkMDNKYjV1UXFWVDZjMlh6d3ZKREhxeXBKR2lnZHlFWlBnWmlXbmlOOFRmbHRQRlpxOWlUSEswemZYZ1BnRFp1TEVEeFpEU1V2a19ER1Rwb0UtN2txT2I?oc=5>

### Microsoft (MSFT) Stock Sinks As Market Gains: What You Should Know
- Summary: MSFT shares fell while the broader market rose, indicating a short‑term sell‑off.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOUmJYN2dpOVhseV8tb1puWHpzUlRkN3hsUUMxZ1FxbkZjcHluVER1Rjh0d2NwTXpVdFZYNGpyVzBQUWhYckRkSGtVTUFsa2ZFdlllWFZVT2tKcjFISDAyMUF1MVg1aU9zNjRqQk0yaktWNGxlUUFxdmtwVDF0eWl1TlRJS25GSmhsTVZkcTYwSldKRDhuRjM1NTBSbXJ6cnc?oc=5>

### Why is Microsoft stock sliding today?
- Summary: MSFT stock is declining today amid market volatility.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQcTJKbnFNU1JTYWc0Z1BvR3BsQ3ZWcldtWkVvNTc1X1V3TGxyUVZLamFjZGVWbkNjLVRJYkl4N3g5UWlCWTNWdnQ2WHo2aGNoUEdlRldibDhmUHV0eTdDVjdJNm5XaVhsc1ZTUDNtOXVNWkJ6cUo1T01OMHhadXpRRUhNOXljRWY2MUQ2NGVNb2I3UkJKeE1DT2Rqa1FZOEk?oc=5>

### Can Microsoft (MSFT) Be Undervalued If AI Spending Keeps Rising?
- Summary: Analysts question if rising AI spend keeps MSFT undervalued.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNbzRRUEhySHlkMHh5OUtWeXlfYjA3S1M2TkZsdF9HSU1aZkN5RzNPaktRU0VNX0swZFcwQUlwV0ZzclNMczVTN1QydEYyWjdrcllxZ0FZMzV3LVdTUElRUnVLMHZ5V0hDNE5FX2M4S1hVRVFvMHllT1I4WjdWZ3VtRkR3dXZHb05NTFZURkppUzF4SE82YXZTemRzeVdFNEVPODJGajNn?oc=5>

### Microsoft: Brace For The Second Wave Of SaaS Apocalypse, Possibly In 2027 (NASDAQ:MSFT)
- Summary: Microsoft signals potential future SaaS downturn around 2027, indicating strategic caution.
- Date: 2026-12-03 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQaXgyT20zVmlQMmt0b25MN3RKY1pkMzViOFVzTlM0ZzhVTXZua05VNDkySmxYY2VVQmxLZGhERklfMUtTQURWT1lXZ2pxckJDRzl6NjhTdmhtbWxCMW5yZXQ2TEZyYS0zV0EySl9EVVpVV2dIakdmMnByVWdCd05wakpSQnYtX25tYzJaT3AtWjlhVWRSNVpLQ1FiVUJoeW9mUVdVR2xWbUpvS1hE?oc=5>

## RISKS

### Microsoft (MSFT) Is Under Fresh Pressure In AI Office Software
- Summary: Microsoft faces pressure in AI office software, indicating potential challenges in product performance.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOcEF2V1R2ZEI3cWc2TUxFTFpPRnVzUkVnR3haSzhwNkxGb1VBZWVhSmxTcEpLLWhKSFZjSXJWaGloU1ZmdFNiV3JHZmVSS1l0Y2hBV3NPVGl1S19YNkpDYWxGbFotZ2F2LUcxQ1dsNlJXNkxnWWlsenRsM1U2dUtqc2RpTnBUbXpJR2ZuWC05WW1MLUF0TngtaVo4WU9PMzg4?oc=5>

### Microsoft Has A $184 Billion Problem Few Are Talking About (NASDAQ:MSFT)
- Summary: Microsoft grapples with a $184B issue, signaling significant risk.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNY1dCNGxnUnZ1RjJDcVQ0Y25wTUdVV0JtSG5IRWtTQVlKbHo3MmdJR0ZiRGo5VGhXX2h2M29lc1NXQlQzN0ZRZGh5clhXM24yWkhJOGQwXzFiSWxnRUJoYnhkc3pxT2JFZWFySG5DR1llcGh0TFA4WTFMcUNQTXc1SmpoR19YblNKdUZXRnhTVnR3ZmtjUDJEblpJelBJVGs?oc=5>

### Microsoft Outlook outage seen costing up to $500M (MSFT:NASDAQ)
- Summary: Outage in Outlook could cost up to $500M, posing high risk.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxOS2JFMHhSQ3lLM0ZNN3F5X0RtVElxMGdWUUNubkRxTThEOXF2S2UtOWtnMWJxWUZJdENUcm1NeURuZUk2MXNyRHVodFRpaWJfY3lBeUFzVkMwUHhMODdkYU1Tcmxwc3dmc1VuR1dLT05Qb1FCaldhakxYLW8xa2FQUHduaGJYNkwta0JneV9Ybw?oc=5>

### Microsoft (NASDAQ:MSFT) Stock: Shares Ease After Backing Post-Quantum Cryptography Statement With Azure Up 48%
- Summary: Shares eased after Microsoft backed post-quantum cryptography, reflecting market reaction to security stance.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxPVWl3LW4ydFZlY3N5LU5yam42MWo4aTN0anR2UFB1RnF1UkVjM2tmSzdMd2wzOFd0UlhQUTdNdVprMjRTTDVHTWd4cTVjdUpSMjZJWmVLUFN3WFdES1NMSXZBeVJQX1p6YllRZ0Y5a0lEM21mZ0l5Y0lrd1V3WVV1MEV6WEJZVFJ0cTd6TE55UzVaZUlwbk5DYnJsLUh6QlVuSDY4T25kaTJucDdTeWthLTZob1BadHFuRDZpNWZEM2lacFBzVkZoM1pCUmV1eTNOb0p1SkVZa0w4UFlW?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MSFT** | **24.38** | **7.37** | **17.20** | **18.80** | **3,468,849,577,984.00 USD** | **-1.41** |
| ORCL | 16.80 | 5.27 | 13.45 | 29.60 | 335,745,974,272.00 USD | -47.47 |
| GOOGL | 15.23 | 5.44 | 18.81 | 24.70 | 3,586,282,487,808.00 USD | -8.50 |
| AMZN | 20.92 | 4.56 | 16.27 | 12.10 | 2,798,223,884,288.00 USD | 11.36 |

Peers fetched as_of: 2026-12-03; MSFT reuses existing data (market data as_of: 2026-12-03); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-03

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-28
- Revenue (latest available single quarter): 19,953,000,000.00 USD; period 2010-10-01/2010-12-31; fiscal year/reporting period 2011/Q2
- Net income (latest available single quarter): 36,629,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/789019/000119312526436133/msft-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMihAFBVV95cUxOa0gwSU9aQnA0b3NCMy1HS1AtM3F6b0RiUWhYOENucFNWa3Z6M1FEQ05DcG9wSFhqMUtfQktTQmZjd1ZSQmV6VWQ3TnRYbVFKa0d4WmswUnFiM1Juc0pSZWd1N05jRm00S09Kc2hZTm53UWRpUC13UU8xbE1SWEhwcHpuU1M?oc=5
- https://news.google.com/rss/articles/CBMigwFBVV95cUxPWjd4bU5EdHZuT3lNSEYycmFhRUF5bnU1cWgzMXkxN1RFTjlLWGw3QXFwSnBtVGtBeE0tY1lzWjFyRF9FOU51QUhuUzJLWnVWVnhJdkoyaGtReTNyRnZnRmtqZS14Rk9QYmJvbEFEU01yOGNmRnNfNFRLRkw4MDZqcVNNZw?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPZnFudnRhUkE4TWV3OE9tQVBaeGFnT2gweF93elV5Sm45NkFlYXVLQ2NxdTJBOV9iaGR4Um80Z0tNay1jVk1iS2kxT3QycFo0NGRSTTAyT2tDbGlMc3hkaEhtT0xLOUVkZ0xReC05S0V1Y2dLOWNJcURhWHdsaHk3SkdQb0Jzc04xSEZpeWJFOHcwMmY3UXc?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxOaUxNOGJPQ1dpWk01NDFvVWl6ZG1VYi1BQnFIN1AtWjg1NDlfNEx4WGxjVWpTaGh4SWFPcHFLRUpTVV9LNzFqdkhpS0dfNlN2UnJkMDNKYjV1UXFWVDZjMlh6d3ZKREhxeXBKR2lnZHlFWlBnWmlXbmlOOFRmbHRQRlpxOWlUSEswemZYZ1BnRFp1TEVEeFpEU1V2a19ER1Rwb0UtN2txT2I?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOUmJYN2dpOVhseV8tb1puWHpzUlRkN3hsUUMxZ1FxbkZjcHluVER1Rjh0d2NwTXpVdFZYNGpyVzBQUWhYckRkSGtVTUFsa2ZFdlllWFZVT2tKcjFISDAyMUF1MVg1aU9zNjRqQk0yaktWNGxlUUFxdmtwVDF0eWl1TlRJS25GSmhsTVZkcTYwSldKRDhuRjM1NTBSbXJ6cnc?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQcTJKbnFNU1JTYWc0Z1BvR3BsQ3ZWcldtWkVvNTc1X1V3TGxyUVZLamFjZGVWbkNjLVRJYkl4N3g5UWlCWTNWdnQ2WHo2aGNoUEdlRldibDhmUHV0eTdDVjdJNm5XaVhsc1ZTUDNtOXVNWkJ6cUo1T01OMHhadXpRRUhNOXljRWY2MUQ2NGVNb2I3UkJKeE1DT2Rqa1FZOEk?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNbzRRUEhySHlkMHh5OUtWeXlfYjA3S1M2TkZsdF9HSU1aZkN5RzNPaktRU0VNX0swZFcwQUlwV0ZzclNMczVTN1QydEYyWjdrcllxZ0FZMzV3LVdTUElRUnVLMHZ5V0hDNE5FX2M4S1hVRVFvMHllT1I4WjdWZ3VtRkR3dXZHb05NTFZURkppUzF4SE82YXZTemRzeVdFNEVPODJGajNn?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQaXgyT20zVmlQMmt0b25MN3RKY1pkMzViOFVzTlM0ZzhVTXZua05VNDkySmxYY2VVQmxLZGhERklfMUtTQURWT1lXZ2pxckJDRzl6NjhTdmhtbWxCMW5yZXQ2TEZyYS0zV0EySl9EVVpVV2dIakdmMnByVWdCd05wakpSQnYtX25tYzJaT3AtWjlhVWRSNVpLQ1FiVUJoeW9mUVdVR2xWbUpvS1hE?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOcEF2V1R2ZEI3cWc2TUxFTFpPRnVzUkVnR3haSzhwNkxGb1VBZWVhSmxTcEpLLWhKSFZjSXJWaGloU1ZmdFNiV3JHZmVSS1l0Y2hBV3NPVGl1S19YNkpDYWxGbFotZ2F2LUcxQ1dsNlJXNkxnWWlsenRsM1U2dUtqc2RpTnBUbXpJR2ZuWC05WW1MLUF0TngtaVo4WU9PMzg4?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNY1dCNGxnUnZ1RjJDcVQ0Y25wTUdVV0JtSG5IRWtTQVlKbHo3MmdJR0ZiRGo5VGhXX2h2M29lc1NXQlQzN0ZRZGh5clhXM24yWkhJOGQwXzFiSWxnRUJoYnhkc3pxT2JFZWFySG5DR1llcGh0TFA4WTFMcUNQTXc1SmpoR19YblNKdUZXRnhTVnR3ZmtjUDJEblpJelBJVGs?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOS2JFMHhSQ3lLM0ZNN3F5X0RtVElxMGdWUUNubkRxTThEOXF2S2UtOWtnMWJxWUZJdENUcm1NeURuZUk2MXNyRHVodFRpaWJfY3lBeUFzVkMwUHhMODdkYU1Tcmxwc3dmc1VuR1dLT05Qb1FCaldhakxYLW8xa2FQUHduaGJYNkwta0JneV9Ybw?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxPVWl3LW4ydFZlY3N5LU5yam42MWo4aTN0anR2UFB1RnF1UkVjM2tmSzdMd2wzOFd0UlhQUTdNdVprMjRTTDVHTWd4cTVjdUpSMjZJWmVLUFN3WFdES1NMSXZBeVJQX1p6YllRZ0Y5a0lEM21mZ0l5Y0lrd1V3WVV1MEV6WEJZVFJ0cTd6TE55UzVaZUlwbk5DYnJsLUh6QlVuSDY4T25kaTJucDdTeWthLTZob1BadHFuRDZpNWZEM2lacFBzVkZoM1pCUmV1eTNOb0p1SkVZa0w4UFlW?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
