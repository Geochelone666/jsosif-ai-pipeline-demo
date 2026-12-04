# MSFT Intelligence Report

- ticker: **MSFT**
- Report as_of: **2026-12-02**
- Market data as_of: **2026-12-02**
- Quant sources: https://finance.yahoo.com/quote/MSFT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MSFT/key-statistics/
- AI analysis snapshot as_of: **2026-12-02**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-03T23:59:58.092766+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 4, 'ai': 12, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/MSFT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 17 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 12.0%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 476.5400 |
| Return 1D (%) | 0.2272 |
| Return 1W (%) | -2.7330 |
| Return 1M (%) | -5.8486 |
| Return YTD (%) | -0.6473 |
| Return 1Y (%) | -1.9409 |
| Annualized volatility (%) | 34.0868 |
| Beta vs SPY | 0.9088 |
| Max drawdown (%) | -27.9702 |
| Sharpe (rf=0) | 0.1094 |
| Downside deviation (rf=0, %) | 21.9500 |
| Sortino (rf=0) | 0.1699 |
| Historical VaR 95% (1D, %) | 2.8530 |
| Historical ES 95% (1D, %) | 4.1000 |
| Correlation vs SPY | 0.4003 |
| Tracking error vs SPY (%) | 31.2660 |
| P/E (trailing) | 24.38 |
| P/B | 7.37 |
| EV/EBITDA | 17.20 |
| Revenue growth (%) | 18.80 |
| Forward P/E (estimate) | 19.30 |
| Gross margin (%) | 67.66 |
| Operating margin (%) | 47.10 |
| Return on equity (%) | 34.22 |
| Free cash flow yield (%) | 0.09 |
| MA50 | 517.5394 |
| Close vs MA50 (%) | -7.9220 |
| MA200 | 444.9334 |
| Close vs MA200 (%) | 7.1037 |
| RSI (14, Wilder) | 35.0511 |
| MACD (12,26) | -11.3506 |
| MACD signal (9) | -7.7243 |
| MACD histogram | -3.6263 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MSFT': 294, 'SPY': 294}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 476.5400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.2272 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.7330 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.8486 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -0.6473 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -1.9409 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.0868 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.9500 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.1699 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.8530 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1000 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4003 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.2660 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.9088 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.9702 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.1094 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 19.2991 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 67.6570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 47.1040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 34.2210 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.0863 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 24.3794 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 35.0511 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -3.6263 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -7.9220 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 7.1037 -> Clearly above the moving-average trend level.

## TAILWINDS

### Microsoft Stock At Risk Of Giving Up Gains Amid Potential 'AI Winter'. Is Microsoft A Sell Now?
- Summary: Microsoft Stock At Risk Of Giving Up Gains Amid Potential 'AI Winter'. Is Microsoft A Sell Now?
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxOa0gwSU9aQnA0b3NCMy1HS1AtM3F6b0RiUWhYOENucFNWa3Z6M1FEQ05DcG9wSFhqMUtfQktTQmZjd1ZSQmV6VWQ3TnRYbVFKa0d4WmswUnFiM1Juc0pSZWd1N05jRm00S09Kc2hZTm53UWRpUC13UU8xbE1SWEhwcHpuU1M?oc=5>

### Microsoft (MSFT) Stock Price Prediction: Microsoft holds above key support as AI optimism meets softer momentum
- Summary: Microsoft remains above key support, buoyed by AI optimism despite softer momentum.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNOEhNUlhwRGE4YTBTZk9lelh6TlUyOU54b2UtYkFhYTlfUGhWakZCMEM2X2dJXy1zdHo1OVFXVjViLUJPaG1raUxrcmRtNUFDdHBtMU84QW5leEpidVc1VHc0WXhkWi00MzVRakRMazVlM01rUWQ3MkRSemZRbWtoa0lMc2k2MkgzXzZqXzJrMjEtZUhNOU9jYUpSTkc?oc=5>

## HEADWINDS

### Microsoft Stock (MSFT) Falls 1.1% to $487.20 (Nov 30)
- Summary: Microsoft Stock (MSFT) Falls 1.1% to $487.20 (Nov 30)
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigwFBVV95cUxPWjd4bU5EdHZuT3lNSEYycmFhRUF5bnU1cWgzMXkxN1RFTjlLWGw3QXFwSnBtVGtBeE0tY1lzWjFyRF9FOU51QUhuUzJLWnVWVnhJdkoyaGtReTNyRnZnRmtqZS14Rk9QYmJvbEFEU01yOGNmRnNfNFRLRkw4MDZqcVNNZw?oc=5>

### Microsoft Layoffs 2026: 60,000 Eligible, MSFT Stock
- Summary: Microsoft Layoffs 2026: 60,000 Eligible, MSFT Stock
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxPZnFudnRhUkE4TWV3OE9tQVBaeGFnT2gweF93elV5Sm45NkFlYXVLQ2NxdTJBOV9iaGR4Um80Z0tNay1jVk1iS2kxT3QycFo0NGRSTTAyT2tDbGlMc3hkaEhtT0xLOUVkZ0xReC05S0V1Y2dLOWNJcURhWHdsaHk3SkdQb0Jzc04xSEZpeWJFOHcwMmY3UXc?oc=5>

### Microsoft Nears Sale of Arkane Lyon Studio; MSFT Shares Fall 3%
- Summary: Microsoft Nears Sale of Arkane Lyon Studio; MSFT Shares Fall 3%
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQeWpVazQwQy1HeWlfenU0UlN1U25ZeXNtR3RoZU4xTW5HR2lYcm4yTFFNWFM1RmlSb3pRV0FjbzJPTHNjYzVLQ1lyVTJ4by1va1VyNHRzSFYxWXpuaW8ySkJZMThNMUhBZ0wxc3BFMmlnNHFxS1lHZ0U5NUUybnRVcHh5Z0ljUFFvZEMxblFxRzhRVlVMSl9EUllkMnk0ZlUwdEE?oc=5>

### Microsoft AWS Rivalry and EU Scrutiny Weigh as MSFT Stock Tests the Support
- Summary: EU scrutiny over Microsoft’s cloud services and competition with AWS could pressure stock performance.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxNWmNzUTJ6SXF4QzgwTllDUVFjVWI4UUYzZ3dCMi1vb2twNk5lOTVRcW11ZlU3aE1EM053ZG90dEtVaGRWRTc0YzZwbjFtYkJ5VkdZRXhINTJhMVZaMk5pSzF5NlBScHZ3R0dDay1IS05jcU1IMHhQeVltRmtsMlg0MFNxZ09TSER5QjR4dkYtVC03TGN2TXN2cC1jME45Ull3bmJSVXJUMFE3UnE3WXdzVERmV3ZFYnkwZnc?oc=5>

### Microsoft (MSFT) Tied To US Air Force Cloud One Cybersecurity Breach
- Summary: Microsoft linked to Air Force Cloud One breach, raising security concerns.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQaXpBclpEQnRaUzBJWl93bkVJZ1B4N0o4Q0xXaU9xVlNtUzZLUVJLRDFPVHRBUmtEOVhwYkZqallaTU9UZExPaUxoTG1TRGhLQVVaVzRuWVJjWDI3SjM1YnYzUWFiVGpUS1hISnhqcTBta2hIbkxDYnVuQWFDV2E2UGNDS2FDZWhyT1UzeFROdVZ2eDc2TmZMTnUtUDRxM3hWWGw5UllGZjFXT0lUX1RILThIUFNTQ29vM1Rld2YyZ3dyaHBQVHfSAcsBQVVfeXFMTlc1ZmJzZWNsYkwtNElvUllEek5EaGJNUlp4TzYtQjZkeHprM0IwM283ZFN5X0tfRmRxYVBxRG91VXJrcnBqbDVkUlhQdkdSb1dPbmROVGF4SVZOdFc1b0wxaTRwdzl0Tl95YlByZ25BS21RZDhGeFdFbUNjbzBuRGJmTVNEaWM3WkVUTDUxUHJqMGo0aUc0dm96SWY3SGtLMXpTR0NDVWI3MWx0aU1Jd2VFTHFWUnR6WmFDVlBFWDBJeVBoY3djYWR5R3M?oc=5>

### Microsoft stock trends downward amid heightened competition and external policy risks to AI and cloud business
- Summary: Stock declines due to competition and policy risks in AI and cloud.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxPeWowZGoxX1VmVzdzWlVCY1ZiY3JzcHZxOGR5TWg4OElNWXZQMzhlaWtYVzdNSmVfLWxDcTFzUFlGLVNrQ09nNFJ6LXBIREMwUGVUZERrN3NKNGpkaGtRQ2FlX2tBWWYybUVLdzg5TjdoaUtKNEgzY1RIa0ViMVM3ZkNBcnNIZUdpZ0hab3E5OFZiUQ?oc=5>

### Microsoft Drops Below $480 to Three-Month Low, Could Fall Another 20% by Year-End
- Summary: Share price falls below $480, potential 20% decline by year-end.
- Date: 2026-12-02 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxOZ3JMYjF4VTkyRTJJc1QwN3JhRUs2RGhfcThuS182a2RjcTA2NDhBYnZ5TWV1MUxpWTlDa3lwTkdyWUJZVG03cU9nMVVGNUcwMEtUemQ3dV9ZRmxaSy1Xa3Mtcml3U3lOZ1doZmViekZ1N3gtelRrTG5YYmNtVTNTc2FZNFliSkNSUFBjMGF0UEVGaGJPWnlCSDlSQmZrV3RqS3RuSWVMLWZTam93SmxWWTAzS1hGRW13a04yTHBVMEE?oc=5>

### Microsoft (MSFT) Stock Price Prediction: Outlook outage hit, but $477 keeps Microsoft above the 200-day average
- Summary: Outage hit lowers outlook, but price stays above 200-day average.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxNdFZMVEJlaGdxTWw4d3lmWXhEb2F6aXVmMk80cWJFSkQtdjMyY0dLZk9mZlF3VmVrbnlDN1dzdEZaaDNWVTNDbzJqcVlaUHljRkpPdnV5RHpkVDBReExxb2NUV1JKRXV0R2FLQW1hclB1WnNYc08wWnRhY296MVZ0VmRLWTVRMlNLZi14NGsybVMxVHlmS2dF?oc=5>

## CATALYSTS

### Microsoft weighs Arkane Lyon sale as Blade development faces delays (MSFT:NASDAQ)
- Summary: Microsoft considers selling Arkane Lyon amid Blade development delays.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxOaUxNOGJPQ1dpWk01NDFvVWl6ZG1VYi1BQnFIN1AtWjg1NDlfNEx4WGxjVWpTaGh4SWFPcHFLRUpTVV9LNzFqdkhpS0dfNlN2UnJkMDNKYjV1UXFWVDZjMlh6d3ZKREhxeXBKR2lnZHlFWlBnWmlXbmlOOFRmbHRQRlpxOWlUSEswemZYZ1BnRFp1TEVEeFpEU1V2a19ER1Rwb0UtN2txT2I?oc=5>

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

### Microsoft (MSFT) Shares Slip as November Outlook Outage Could Cost $500M
- Summary: Microsoft warns that a November outage could cost up to $500M, causing shares to slip.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQbmtIN3lfaFp0WG04TnFWSk5ZUzZvNkRJU3ItWFRmR2N5SHNsSExyMGM4NUhLcEdvQVo0OWs4VXJUSmIxOHNmVmprWEFtRzAzQ0Ixb04yX0tVY3dqQTMyYUtJVzF0NnFIcVdTSFdEZzEyZm9aanpNSk1sRU5ZRFhhcXU4eWFGTTFCLVBtN1h4UWhYODhyakNiU3hfYzQ0S1NVcTVNanQ4a3JPSTY2?oc=5>

### Microsoft Stock (MSFT) Dips on Reports That Xbox Will Shut Down Halo Studios
- Summary: Reports that Xbox will shut down Halo Studios lead to a dip in Microsoft stock.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxNS0F4Y0tiNjQ5RDhTTlRKZHdMRUJKR2xaUWplRlhlOU83cHNJYnRRdXdDb1hRZDR2SlFHc2V3aW1kTGp1endxcTlZYXU0UWNyUEZOZjJ2RDZWN056Y1diUHpWRk1GVFhNOWNTSVp0cFZ6MkQ2V1Q3eHpPSHpxRkFOZHpCcnpzOXpoT3ZJTlA0RjZsRGVDaEM5VFl6OWpzMEVYRTV1TjdSdw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MSFT** | **24.38** | **7.37** | **17.20** | **18.80** | **3,468,849,577,984.00 USD** | **-1.94** |
| ORCL | 16.88 | 5.27 | 13.40 | 29.60 | 335,745,974,272.00 USD | -45.98 |
| GOOGL | 15.13 | 5.44 | 18.80 | 24.70 | 3,586,282,487,808.00 USD | -7.42 |
| AMZN | 20.92 | 4.56 | 16.49 | 12.10 | 2,798,223,884,288.00 USD | 11.97 |

Peers fetched as_of: 2026-12-02; MSFT reuses existing data (market data as_of: 2026-12-02); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-02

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
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNOEhNUlhwRGE4YTBTZk9lelh6TlUyOU54b2UtYkFhYTlfUGhWakZCMEM2X2dJXy1zdHo1OVFXVjViLUJPaG1raUxrcmRtNUFDdHBtMU84QW5leEpidVc1VHc0WXhkWi00MzVRakRMazVlM01rUWQ3MkRSemZRbWtoa0lMc2k2MkgzXzZqXzJrMjEtZUhNOU9jYUpSTkc?oc=5
- https://news.google.com/rss/articles/CBMigwFBVV95cUxPWjd4bU5EdHZuT3lNSEYycmFhRUF5bnU1cWgzMXkxN1RFTjlLWGw3QXFwSnBtVGtBeE0tY1lzWjFyRF9FOU51QUhuUzJLWnVWVnhJdkoyaGtReTNyRnZnRmtqZS14Rk9QYmJvbEFEU01yOGNmRnNfNFRLRkw4MDZqcVNNZw?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPZnFudnRhUkE4TWV3OE9tQVBaeGFnT2gweF93elV5Sm45NkFlYXVLQ2NxdTJBOV9iaGR4Um80Z0tNay1jVk1iS2kxT3QycFo0NGRSTTAyT2tDbGlMc3hkaEhtT0xLOUVkZ0xReC05S0V1Y2dLOWNJcURhWHdsaHk3SkdQb0Jzc04xSEZpeWJFOHcwMmY3UXc?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQeWpVazQwQy1HeWlfenU0UlN1U25ZeXNtR3RoZU4xTW5HR2lYcm4yTFFNWFM1RmlSb3pRV0FjbzJPTHNjYzVLQ1lyVTJ4by1va1VyNHRzSFYxWXpuaW8ySkJZMThNMUhBZ0wxc3BFMmlnNHFxS1lHZ0U5NUUybnRVcHh5Z0ljUFFvZEMxblFxRzhRVlVMSl9EUllkMnk0ZlUwdEE?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxNWmNzUTJ6SXF4QzgwTllDUVFjVWI4UUYzZ3dCMi1vb2twNk5lOTVRcW11ZlU3aE1EM053ZG90dEtVaGRWRTc0YzZwbjFtYkJ5VkdZRXhINTJhMVZaMk5pSzF5NlBScHZ3R0dDay1IS05jcU1IMHhQeVltRmtsMlg0MFNxZ09TSER5QjR4dkYtVC03TGN2TXN2cC1jME45Ull3bmJSVXJUMFE3UnE3WXdzVERmV3ZFYnkwZnc?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQaXpBclpEQnRaUzBJWl93bkVJZ1B4N0o4Q0xXaU9xVlNtUzZLUVJLRDFPVHRBUmtEOVhwYkZqallaTU9UZExPaUxoTG1TRGhLQVVaVzRuWVJjWDI3SjM1YnYzUWFiVGpUS1hISnhqcTBta2hIbkxDYnVuQWFDV2E2UGNDS2FDZWhyT1UzeFROdVZ2eDc2TmZMTnUtUDRxM3hWWGw5UllGZjFXT0lUX1RILThIUFNTQ29vM1Rld2YyZ3dyaHBQVHfSAcsBQVVfeXFMTlc1ZmJzZWNsYkwtNElvUllEek5EaGJNUlp4TzYtQjZkeHprM0IwM283ZFN5X0tfRmRxYVBxRG91VXJrcnBqbDVkUlhQdkdSb1dPbmROVGF4SVZOdFc1b0wxaTRwdzl0Tl95YlByZ25BS21RZDhGeFdFbUNjbzBuRGJmTVNEaWM3WkVUTDUxUHJqMGo0aUc0dm96SWY3SGtLMXpTR0NDVWI3MWx0aU1Jd2VFTHFWUnR6WmFDVlBFWDBJeVBoY3djYWR5R3M?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxPeWowZGoxX1VmVzdzWlVCY1ZiY3JzcHZxOGR5TWg4OElNWXZQMzhlaWtYVzdNSmVfLWxDcTFzUFlGLVNrQ09nNFJ6LXBIREMwUGVUZERrN3NKNGpkaGtRQ2FlX2tBWWYybUVLdzg5TjdoaUtKNEgzY1RIa0ViMVM3ZkNBcnNIZUdpZ0hab3E5OFZiUQ?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxOZ3JMYjF4VTkyRTJJc1QwN3JhRUs2RGhfcThuS182a2RjcTA2NDhBYnZ5TWV1MUxpWTlDa3lwTkdyWUJZVG03cU9nMVVGNUcwMEtUemQ3dV9ZRmxaSy1Xa3Mtcml3U3lOZ1doZmViekZ1N3gtelRrTG5YYmNtVTNTc2FZNFliSkNSUFBjMGF0UEVGaGJPWnlCSDlSQmZrV3RqS3RuSWVMLWZTam93SmxWWTAzS1hGRW13a04yTHBVMEE?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxNdFZMVEJlaGdxTWw4d3lmWXhEb2F6aXVmMk80cWJFSkQtdjMyY0dLZk9mZlF3VmVrbnlDN1dzdEZaaDNWVTNDbzJqcVlaUHljRkpPdnV5RHpkVDBReExxb2NUV1JKRXV0R2FLQW1hclB1WnNYc08wWnRhY296MVZ0VmRLWTVRMlNLZi14NGsybVMxVHlmS2dF?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxOaUxNOGJPQ1dpWk01NDFvVWl6ZG1VYi1BQnFIN1AtWjg1NDlfNEx4WGxjVWpTaGh4SWFPcHFLRUpTVV9LNzFqdkhpS0dfNlN2UnJkMDNKYjV1UXFWVDZjMlh6d3ZKREhxeXBKR2lnZHlFWlBnWmlXbmlOOFRmbHRQRlpxOWlUSEswemZYZ1BnRFp1TEVEeFpEU1V2a19ER1Rwb0UtN2txT2I?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOcEF2V1R2ZEI3cWc2TUxFTFpPRnVzUkVnR3haSzhwNkxGb1VBZWVhSmxTcEpLLWhKSFZjSXJWaGloU1ZmdFNiV3JHZmVSS1l0Y2hBV3NPVGl1S19YNkpDYWxGbFotZ2F2LUcxQ1dsNlJXNkxnWWlsenRsM1U2dUtqc2RpTnBUbXpJR2ZuWC05WW1MLUF0TngtaVo4WU9PMzg4?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNY1dCNGxnUnZ1RjJDcVQ0Y25wTUdVV0JtSG5IRWtTQVlKbHo3MmdJR0ZiRGo5VGhXX2h2M29lc1NXQlQzN0ZRZGh5clhXM24yWkhJOGQwXzFiSWxnRUJoYnhkc3pxT2JFZWFySG5DR1llcGh0TFA4WTFMcUNQTXc1SmpoR19YblNKdUZXRnhTVnR3ZmtjUDJEblpJelBJVGs?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOS2JFMHhSQ3lLM0ZNN3F5X0RtVElxMGdWUUNubkRxTThEOXF2S2UtOWtnMWJxWUZJdENUcm1NeURuZUk2MXNyRHVodFRpaWJfY3lBeUFzVkMwUHhMODdkYU1Tcmxwc3dmc1VuR1dLT05Qb1FCaldhakxYLW8xa2FQUHduaGJYNkwta0JneV9Ybw?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQbmtIN3lfaFp0WG04TnFWSk5ZUzZvNkRJU3ItWFRmR2N5SHNsSExyMGM4NUhLcEdvQVo0OWs4VXJUSmIxOHNmVmprWEFtRzAzQ0Ixb04yX0tVY3dqQTMyYUtJVzF0NnFIcVdTSFdEZzEyZm9aanpNSk1sRU5ZRFhhcXU4eWFGTTFCLVBtN1h4UWhYODhyakNiU3hfYzQ0S1NVcTVNanQ4a3JPSTY2?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxNS0F4Y0tiNjQ5RDhTTlRKZHdMRUJKR2xaUWplRlhlOU83cHNJYnRRdXdDb1hRZDR2SlFHc2V3aW1kTGp1endxcTlZYXU0UWNyUEZOZjJ2RDZWN056Y1diUHpWRk1GVFhNOWNTSVp0cFZ6MkQ2V1Q3eHpPSHpxRkFOZHpCcnpzOXpoT3ZJTlA0RjZsRGVDaEM5VFl6OWpzMEVYRTV1TjdSdw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
