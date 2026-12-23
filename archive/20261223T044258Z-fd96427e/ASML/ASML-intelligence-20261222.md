# ASML Intelligence Report

- ticker: **ASML**
- Report as_of: **2026-12-22**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/ASML/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ASML/key-statistics/
- AI analysis snapshot as_of: **2026-12-22**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-23T04:56:59.945236+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 2, 'ai': 14, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/ASML** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 15 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 20.83%; oldest publication 2026-12-15

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1408.5601 |
| Return 1D (%) | -1.8035 |
| Return 1W (%) | 10.7733 |
| Return 1M (%) | 11.2413 |
| Return YTD (%) | 32.4654 |
| Return 1Y (%) | 34.2014 |
| Annualized volatility (%) | 50.7234 |
| Beta vs SPY | 2.1323 |
| Max drawdown (%) | -37.1547 |
| Sharpe (rf=0) | 0.8352 |
| Downside deviation (rf=0, %) | 33.9303 |
| Sortino (rf=0) | 1.2486 |
| Historical VaR 95% (1D, %) | 4.7720 |
| Historical ES 95% (1D, %) | 6.5918 |
| Correlation vs SPY | 0.6664 |
| Tracking error vs SPY (%) | 41.8628 |
| P/E (trailing) | 33.32 |
| P/B | 1159.18 |
| EV/EBITDA | 1775.03 |
| Revenue growth (%) | 55.20 |
| Forward P/E (estimate) | 21.09 |
| Gross margin (%) | 54.34 |
| Operating margin (%) | 38.55 |
| Return on equity (%) | 65.64 |
| Free cash flow yield (%) | N/A |
| MA50 | 1459.3500 |
| Close vs MA50 (%) | -3.4803 |
| MA200 | 1588.5295 |
| Close vs MA200 (%) | -11.3293 |
| RSI (14, Wilder) | 53.0866 |
| MACD (12,26) | -21.7467 |
| MACD signal (9) | -44.8064 |
| MACD histogram | 23.0598 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ASML': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1408.5601 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.8035 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 10.7733 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 11.2413 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 32.4654 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 34.2014 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 50.7234 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.9303 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.2486 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.7720 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.5918 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6664 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 41.8628 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.1323 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.1547 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.8352 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 21.0890 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 38.5520 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 65.6360 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 33.3169 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 53.0866 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 23.0598 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -3.4803 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -11.3293 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### ASML Stock Falls 2.7% as House Weighs Curbs on Its China DUV Sales
- Summary: ASML Stock Falls 2.7% as House Weighs Curbs on Its China DUV Sales
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxOTjYyRkFfOVhhUURIVFJwazNWSHUwbmxJd2ttTTdiTVRaYTdWeFNvSWVGb05zZ3h3UllYRlNnT2dPbXpDRVZoTXBjVnVoYUF3RjdNRmZtV0VzeGVRNElMUFBjNXVObkRrcDJQWF9JeUpIWGxhVExoVktIR3oyZnRXWGJqOFhINGd5X01NcXhNUU1BWUhnbTA4LWszZnF4czlJWHpDVXJsWFJsQU56WENnczMyWklRQWJ4eG5wS3FwdE1rQkk?oc=5>

### ASML (NasdaqGS:ASML) Stock Could Be 27% Overvalued After China Sales Curbs
- Summary: Valuation concerns due to China sales restrictions.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOYzZsOTBIbFpKT2ctMHkyaUhuQWJ4VVFjOUhUWjBjc0Rha2hEcEFnVW0talVQMWlsTVM3TnoxR3ZuX3NtazlSdXlaQ3VJUy1PQW8tck9LOXBTTFZ6NXhWVkdvZmwtYVB2ZG1PT1Vnb3lxem9YdlNyZ1pPYThMZHR6aktXRjA2SmRwZ2NGNm9Zc3BRcllxWFU2Z25Paw?oc=5>

### Why ASML Holding Stock Slumped Today
- Summary: ASML shares fell sharply today, driven by market concerns over earnings outlook and supply chain delays.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxPdHRkQXRMTk53UHM0QmZSMzZ0bzBhaE5TejBLWF9yUWFtSzRUTkdpemZuRFg2cHFhaGh0UDhWRHdDLThoUFp6ZnB6czZvUGhwS1ROUVlVUHZieG1YVlJUUlV6TEtSZnVNQ0dOWUNscnFfYzlvOGZUbnVDVjZNRGZBcGtjSHZaQQ?oc=5>

### Why Is ASML Stock Falling Tuesday? - ASML Holding (NASDAQ:ASML)
- Summary: ASML shares decline due to market volatility and investor concerns about earnings outlook.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxNSk9Gd1BjZjZxRnFvVWlhQjRWay1JdFpvakVXUkQ0djJ5dXZnNzNYelcwUVpXZGNOdmNJWWtZVWwyeEh4Y2pYdFlOcHowWGpOWDJpQVhBMmpuQVZFQzJULTNmREF2a1RmX3lid3pzbkI0R0JZV204cHRtd19QOWtSM3AtTkRlTm9XWVk5OG1mSk9VWHNwak9jX2N1anpQSlhuNWpMZmJSdU91eWZPWUNvcXFtS3VOTG1rQjB1UEpYUzNhNkliaml4eXZvTUNEcUJTQlA0cA?oc=5>

### Why is ASML stock sliding today?
- Summary: ASML shares drop amid broader tech selloff and uncertainty over future demand.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPODM5X2JpLUlwWTd0Q01IczBfYUhHTjUtWDFKb3FNUGliZ1ltcHVKWGZ3Z3J0WjR3SDQ0Mlg4MVFPek45NWpMWTFONVRkdjN6ZWc1YUh3ekRSbXNLY2gtMkJiM3ZyNUZXUjdiTlNjZlB3VlpJVk0tWncxeTJpbE4xQVdXMDdhTW9wdHNhbG5WelJmU0ZYVlI0MQ?oc=5>

## CATALYSTS

### ASML reports transactions and completion of its current share buyback program
- Summary: ASML reports transactions and completion of its current share buyback program
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxNNHFXTWVxQTNFQUVqSFhBMGhURDhPNVNtZzgwdmRZODA4UTZfa25qUXQ2NUNPWjZ5WF9SQ2VLWUlYY05nRWRnR1E4bVlFT1A1ZFpuNFBPNl9uSm9Fdk5YNHRBRzY2YkxXcEw5REFWWFEwVTUyRGZiakh2ZDFNRDhIZlg3d3pRQ0hLLU1TQ3BhMVBIOVhkNjItNEhKeVdsdExZcEJoZnNWeXR4alJod1E?oc=5>

### What Could Metrology Growth Mean For ASML Holding (ENXTAM:ASML)?
- Summary: Explores potential growth from metrology advancements for ASML.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOOE1JVktuQ1RRUkNXWTJsMy1lZTRrZmxkRXAyY29sRWYzczV4SnZ1S0lsZTZZNFk5VGVqempnQzFwQ1FZT1dtWVVlS3JxbEF0djZRSmNuaHRtUFdOVllQQ2lhM2V5cU5LN09KWnBSNVRDUGFLclh5Q3VLd2lLUXoxLUFfU0pqa1QtVEpwZ0NoMDJDcnI2d09mdA?oc=5>

### Von der Leyen Pushes Back as Match Act Sends ASML Stock Down 4.5%
- Summary: EU regulation delays push ASML shares down 4.5%, reflecting regulatory risk.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxQMV9uaWNaMUpYODFpUjdRMXBBS05XNklrd0xpbzRuUWJJaEYzUnFLRkMyV2xQN29oMkQ5UWM0aTNuLTVWYWpMUUk5MGRwZ3BTbFl6M1N3a3VRZ3RCTFBtU2J3b2ZNTjh2VlhaYjBiSHQxNXE1cExRWDY1aDdIYjFTMy1mc2pfV3NONzBNd21Vb2I4cWFOQ241OTJuOHUzZEU3T0NnVA?oc=5>

## RISKS

### Nvidia and ASML Stock Fall After Congress Passes the Match Act. Why Beijing May Hold Its Fire.
- Summary: Congress passed the Match Act, causing ASML shares to drop due to potential export restrictions.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxQbUMyQXQ3SEVEVl9RWXFJQ2lHWWtySkNjS0x6eDJLUTU0M1VRTHVPTFFwbTFabVZVcmFrRTRZZnZsMDJnX01keTZRbUV6MC1TQ05GTVhzdWEwNzFVY0l0THNPQjl2LVhZUi0tVkhacHpoeFRYd3FRdlQ1eU1xamtmOS11bnVQSGRNMzFMaXpBeVBuaW5iMi1Wa1hyYUFPeDBPZktLNA?oc=5>

### Congress Just Put $4.8 Billion of ASML's Annual Revenue at Risk. The Long-Term Damage Could Be Even Worse.
- Summary: New U.S. export curbs threaten $4.8B of ASML revenue, risking long-term losses.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi3wFBVV95cUxOeVhpd3dDYXVwOTg3VUlWZWdYZXVXdzNiaWZ2Mmt2bVJYVmhqYlduN2txTDJBeGp4LUdLOGJDWEdkQ0I1SEV1S3BuUnc3T3JYNE5IdUF0YzVPU2RJMHdQSGJ1WXRGbWxGdG15RkYxMW9ZNGxPNmZERmdmVEkzemlndW56TDZkV283bVhFVmthamxObTlNVnd3cDFWN2tuV25wTzhfczlLbk5mbVJkYVd4MmpUejIwUzY5Q2t3cERaZFlQZC1pdzlHbFVRazIwYmFNbzVFeGVSVlZnUFlOTlQ4?oc=5>

### ASML Says MATCH Act Could Disrupt Chip Supply Chains As Shares Fall After House Vote
- Summary: ASML warns the Match Act may disrupt supply chains, leading to share decline.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxQTmR5MmhiVGpTYkpjRVhmMXN5RjBvWVVHYV80engtdmNYLU02d3Y0UmFZMFcyWFQyVmJOXy1SVHQ4YTFmb2FDbnJmeXZ6WHkxUEt4SW9KX2s0WEkwc3VUaDlpa2JkQWNKUGNZeWJ4a3BVY3ZHSlQtbXFKVGxnc1pwSmx3VVA0NnpUQVJSdlAyLXFXR1M4ZmxVQm1hTC13MkhIWGlLUGVTVVBmeGZ5bXhJT1FoV0dTRDZzZEJ5Qnd3dm85azJSSHZ0ZzZlWW92YVdlN3RycWxJb0REdmdRNWc?oc=5>

### ASML warns new U.S. export curbs could deepen chip shortages
- Summary: ASML cautions that U.S. export curbs could worsen chip shortages.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOVUhjZEJyTXJoaGJvSkdZQ0swN2tncDZ0OG5QSWRKbThsdllPRktDYVY5b05uT2N4ckRUVDIwQnN2QUVCWEtFdklGYmJPc1lzUWhtSDdWWG5rUXRtU25DbWxLZWdoTGJDaTRzZ0pTZ1ZfSjVmWDlFOE9iMk96UTlQNEFSNlQ4SnZsc0N4c1R6WjFlbDF6elNqT3pqSk8?oc=5>

### Why ASML Holding Stock Popped Today
- Summary: ASML stock surged due to positive market sentiment and strong earnings outlook.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxOR2ltNFF1Y3NVZHgtZUtJLUZwak5RSk8tNVQwTy11SlpuenZxdW9LZ2pNY0tXLU5XLUJtNjhpV3Aybk92ZUhoXzhOUDhES2lUd21ucTlGZUx3Y0RKMFE2UWRFNzRpcnVsOTR5cVFSSjZ0RzZIUmwtZzU0M25XcGRPZUpVUU4?oc=5>

### ASML (NASDAQ:ASML) Stock Falls as Chipmaking Giant Warns US Export Curbs Could Worsen Global Chip Shortages
- Summary: US export curbs may worsen global chip shortages, posing risk to ASML.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxQWGlPSEpMVHROMUdndTJNZUJVSEpELUU4SDZzbHF3eVVoS0NoeTF2M21WcmdYUy1MV3kwdWtTVWhJSmFkZ0JHN1FCbTU2a3h3RV9pM3lLR2pGVHpMYWlEV2cwdlgySjBWVDl1LWo2V0ZJRW13Y2FrMl9xNmNvYndzYg?oc=5>

### ASML Says U.S. Chip Bill Could Disrupt China Servicing as Stock Falls 5%
- Summary: US chip bill could disrupt China servicing, increasing risk for ASML.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxNNW53SzRJdVo1azV5RE9NX0ZILUNWZ1RXTVZSVjFLaFVxNFZEOHYyaVRuemJlTXJad09zdFpZQ0lSVzZvN1kwY3dKaHFhQnA3QnM3NnJ5R0pVQlpYOHBzTzRvSjEzVUg3M2wxa3drR0ZOUktpQk5WV0pyNWxMX19HM0k1TGtiYThhdXFOczJIZms0bkpaOGZMMEJwNmFFT054ZnJCWU82ZXBFQm91?oc=5>

### NVIDIA, AMD and ASML shares fall after Congress passes chip export bill
- Summary: Congressional chip export bill causes share decline, indicating risk for ASML.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxPTjgzVUtpX00wZHJTTXNfYWdjNkRGSW9iSjIxWE81Q1VtcHRjd3RqTm9VbFpIeUNMeGdjYk1hSUF4al9GQmFkMlBPb2ZZYlJ4NWNjNC1tQWpKci1NNkdCLXA4RF9UcUtRbmpOVklkSi1uRmJYM0UwQ05UYlRBblE0cVJhaGJLWmc?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ASML** | **33.32** | **1,159.18** | **1,775.03** | **55.20** | **520,313,929,728.00 USD** | **34.20** |
| AMAT | 25.18 | 9.08 | 19.64 | 53.10 | 236,094,980,096.00 USD | 24.55 |
| LRCX | 26.84 | 16.17 | 21.87 | 54.40 | 224,950,697,984.00 USD | 11.45 |
| KLAC | 34.34 | 27.65 | 27.60 | 28.90 | 180,323,483,648.00 USD | 18.66 |

Peers fetched as_of: 2026-12-22; ASML reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-14
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-22

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: N/A
- Filing date: N/A
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: N/A

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiwwFBVV95cUxOTjYyRkFfOVhhUURIVFJwazNWSHUwbmxJd2ttTTdiTVRaYTdWeFNvSWVGb05zZ3h3UllYRlNnT2dPbXpDRVZoTXBjVnVoYUF3RjdNRmZtV0VzeGVRNElMUFBjNXVObkRrcDJQWF9JeUpIWGxhVExoVktIR3oyZnRXWGJqOFhINGd5X01NcXhNUU1BWUhnbTA4LWszZnF4czlJWHpDVXJsWFJsQU56WENnczMyWklRQWJ4eG5wS3FwdE1rQkk?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOYzZsOTBIbFpKT2ctMHkyaUhuQWJ4VVFjOUhUWjBjc0Rha2hEcEFnVW0talVQMWlsTVM3TnoxR3ZuX3NtazlSdXlaQ3VJUy1PQW8tck9LOXBTTFZ6NXhWVkdvZmwtYVB2ZG1PT1Vnb3lxem9YdlNyZ1pPYThMZHR6aktXRjA2SmRwZ2NGNm9Zc3BRcllxWFU2Z25Paw?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPdHRkQXRMTk53UHM0QmZSMzZ0bzBhaE5TejBLWF9yUWFtSzRUTkdpemZuRFg2cHFhaGh0UDhWRHdDLThoUFp6ZnB6czZvUGhwS1ROUVlVUHZieG1YVlJUUlV6TEtSZnVNQ0dOWUNscnFfYzlvOGZUbnVDVjZNRGZBcGtjSHZaQQ?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxQQU0zWW5JajdWa2NlUUNFdlFPYldQSlFHREF4WlVRbXhIX3VhWEdiT25rMFVYTUZkSUhzN0J1ZXVRU1pHNkR2NmEzWEFhMTVZRjZvdjU4bTRpdlNmdTIzTF9qWGozMTB2WUpkV3lJcFVyaThZYWVjc3NnZURtc3E2ZlJoZlNqRVVCZ0NEWU1JemNhU3YzR29YTmFybU5tdF9JVE9HYTNwUlB4QlczRUhGVmt3RS1lZw?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxNSk9Gd1BjZjZxRnFvVWlhQjRWay1JdFpvakVXUkQ0djJ5dXZnNzNYelcwUVpXZGNOdmNJWWtZVWwyeEh4Y2pYdFlOcHowWGpOWDJpQVhBMmpuQVZFQzJULTNmREF2a1RmX3lid3pzbkI0R0JZV204cHRtd19QOWtSM3AtTkRlTm9XWVk5OG1mSk9VWHNwak9jX2N1anpQSlhuNWpMZmJSdU91eWZPWUNvcXFtS3VOTG1rQjB1UEpYUzNhNkliaml4eXZvTUNEcUJTQlA0cA?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPODM5X2JpLUlwWTd0Q01IczBfYUhHTjUtWDFKb3FNUGliZ1ltcHVKWGZ3Z3J0WjR3SDQ0Mlg4MVFPek45NWpMWTFONVRkdjN6ZWc1YUh3ekRSbXNLY2gtMkJiM3ZyNUZXUjdiTlNjZlB3VlpJVk0tWncxeTJpbE4xQVdXMDdhTW9wdHNhbG5WelJmU0ZYVlI0MQ?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxNNHFXTWVxQTNFQUVqSFhBMGhURDhPNVNtZzgwdmRZODA4UTZfa25qUXQ2NUNPWjZ5WF9SQ2VLWUlYY05nRWRnR1E4bVlFT1A1ZFpuNFBPNl9uSm9Fdk5YNHRBRzY2YkxXcEw5REFWWFEwVTUyRGZiakh2ZDFNRDhIZlg3d3pRQ0hLLU1TQ3BhMVBIOVhkNjItNEhKeVdsdExZcEJoZnNWeXR4alJod1E?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOOE1JVktuQ1RRUkNXWTJsMy1lZTRrZmxkRXAyY29sRWYzczV4SnZ1S0lsZTZZNFk5VGVqempnQzFwQ1FZT1dtWVVlS3JxbEF0djZRSmNuaHRtUFdOVllQQ2lhM2V5cU5LN09KWnBSNVRDUGFLclh5Q3VLd2lLUXoxLUFfU0pqa1QtVEpwZ0NoMDJDcnI2d09mdA?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxQMV9uaWNaMUpYODFpUjdRMXBBS05XNklrd0xpbzRuUWJJaEYzUnFLRkMyV2xQN29oMkQ5UWM0aTNuLTVWYWpMUUk5MGRwZ3BTbFl6M1N3a3VRZ3RCTFBtU2J3b2ZNTjh2VlhaYjBiSHQxNXE1cExRWDY1aDdIYjFTMy1mc2pfV3NONzBNd21Vb2I4cWFOQ241OTJuOHUzZEU3T0NnVA?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxQbUMyQXQ3SEVEVl9RWXFJQ2lHWWtySkNjS0x6eDJLUTU0M1VRTHVPTFFwbTFabVZVcmFrRTRZZnZsMDJnX01keTZRbUV6MC1TQ05GTVhzdWEwNzFVY0l0THNPQjl2LVhZUi0tVkhacHpoeFRYd3FRdlQ1eU1xamtmOS11bnVQSGRNMzFMaXpBeVBuaW5iMi1Wa1hyYUFPeDBPZktLNA?oc=5
- https://news.google.com/rss/articles/CBMi3wFBVV95cUxOeVhpd3dDYXVwOTg3VUlWZWdYZXVXdzNiaWZ2Mmt2bVJYVmhqYlduN2txTDJBeGp4LUdLOGJDWEdkQ0I1SEV1S3BuUnc3T3JYNE5IdUF0YzVPU2RJMHdQSGJ1WXRGbWxGdG15RkYxMW9ZNGxPNmZERmdmVEkzemlndW56TDZkV283bVhFVmthamxObTlNVnd3cDFWN2tuV25wTzhfczlLbk5mbVJkYVd4MmpUejIwUzY5Q2t3cERaZFlQZC1pdzlHbFVRazIwYmFNbzVFeGVSVlZnUFlOTlQ4?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxQTmR5MmhiVGpTYkpjRVhmMXN5RjBvWVVHYV80engtdmNYLU02d3Y0UmFZMFcyWFQyVmJOXy1SVHQ4YTFmb2FDbnJmeXZ6WHkxUEt4SW9KX2s0WEkwc3VUaDlpa2JkQWNKUGNZeWJ4a3BVY3ZHSlQtbXFKVGxnc1pwSmx3VVA0NnpUQVJSdlAyLXFXR1M4ZmxVQm1hTC13MkhIWGlLUGVTVVBmeGZ5bXhJT1FoV0dTRDZzZEJ5Qnd3dm85azJSSHZ0ZzZlWW92YVdlN3RycWxJb0REdmdRNWc?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOVUhjZEJyTXJoaGJvSkdZQ0swN2tncDZ0OG5QSWRKbThsdllPRktDYVY5b05uT2N4ckRUVDIwQnN2QUVCWEtFdklGYmJPc1lzUWhtSDdWWG5rUXRtU25DbWxLZWdoTGJDaTRzZ0pTZ1ZfSjVmWDlFOE9iMk96UTlQNEFSNlQ4SnZsc0N4c1R6WjFlbDF6elNqT3pqSk8?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxOR2ltNFF1Y3NVZHgtZUtJLUZwak5RSk8tNVQwTy11SlpuenZxdW9LZ2pNY0tXLU5XLUJtNjhpV3Aybk92ZUhoXzhOUDhES2lUd21ucTlGZUx3Y0RKMFE2UWRFNzRpcnVsOTR5cVFSSjZ0RzZIUmwtZzU0M25XcGRPZUpVUU4?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxQWGlPSEpMVHROMUdndTJNZUJVSEpELUU4SDZzbHF3eVVoS0NoeTF2M21WcmdYUy1MV3kwdWtTVWhJSmFkZ0JHN1FCbTU2a3h3RV9pM3lLR2pGVHpMYWlEV2cwdlgySjBWVDl1LWo2V0ZJRW13Y2FrMl9xNmNvYndzYg?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxNNW53SzRJdVo1azV5RE9NX0ZILUNWZ1RXTVZSVjFLaFVxNFZEOHYyaVRuemJlTXJad09zdFpZQ0lSVzZvN1kwY3dKaHFhQnA3QnM3NnJ5R0pVQlpYOHBzTzRvSjEzVUg3M2wxa3drR0ZOUktpQk5WV0pyNWxMX19HM0k1TGtiYThhdXFOczJIZms0bkpaOGZMMEJwNmFFT054ZnJCWU82ZXBFQm91?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxPTjgzVUtpX00wZHJTTXNfYWdjNkRGSW9iSjIxWE81Q1VtcHRjd3RqTm9VbFpIeUNMeGdjYk1hSUF4al9GQmFkMlBPb2ZZYlJ4NWNjNC1tQWpKci1NNkdCLXA4RF9UcUtRbmpOVklkSi1uRmJYM0UwQ05UYlRBblE0cVJhaGJLWmc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
