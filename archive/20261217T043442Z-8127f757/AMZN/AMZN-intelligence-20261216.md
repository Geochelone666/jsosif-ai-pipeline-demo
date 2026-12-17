# AMZN Intelligence Report

- ticker: **AMZN**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/AMZN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMZN/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:45:00.515618+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 6, 'ai': 8, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261215T181208Z-367edbe2/AMZN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 13 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 23.81%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 250.2900 |
| Return 1D (%) | -0.2312 |
| Return 1W (%) | -2.8189 |
| Return 1M (%) | -2.8943 |
| Return YTD (%) | 8.4351 |
| Return 1Y (%) | 12.4596 |
| Annualized volatility (%) | 34.8362 |
| Beta vs SPY | 1.2263 |
| Max drawdown (%) | -19.6419 |
| Sharpe (rf=0) | 0.5088 |
| Downside deviation (rf=0, %) | 21.5641 |
| Sortino (rf=0) | 0.8220 |
| Historical VaR 95% (1D, %) | 3.2284 |
| Historical ES 95% (1D, %) | 4.1300 |
| Correlation vs SPY | 0.5454 |
| Tracking error vs SPY (%) | 29.4094 |
| P/E (trailing) | 19.91 |
| P/B | 4.41 |
| EV/EBITDA | 15.77 |
| Revenue growth (%) | 12.10 |
| Forward P/E (estimate) | 22.90 |
| Gross margin (%) | 51.37 |
| Operating margin (%) | 13.09 |
| Return on equity (%) | 27.42 |
| Free cash flow yield (%) | -1.28 |
| MA50 | 256.3960 |
| Close vs MA50 (%) | -2.3815 |
| MA200 | 249.2670 |
| Close vs MA200 (%) | 0.4104 |
| RSI (14, Wilder) | 45.0531 |
| MACD (12,26) | -1.4088 |
| MACD signal (9) | -0.6252 |
| MACD histogram | -0.7836 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMZN': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 250.2900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.2312 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.8189 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.8943 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 8.4351 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 12.4596 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.8362 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.5641 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.8220 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2284 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1300 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5454 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.4094 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2263 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.6419 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5088 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.8965 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 51.3740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 13.0870 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 27.4160 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: -1.2833 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 19.9117 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 45.0531 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.7836 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.3815 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 0.4104 -> Slightly above the moving-average trend level.

## TAILWINDS

### Amazon stock forecast 2027: Why one Wall Street bank sees big gains as AWS AI growth accelerates
- Summary: Amazon stock forecast 2027: Why one Wall Street bank sees big gains as AWS AI growth accelerates
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi8AFBVV95cUxQSkFMRzl1QlNFeUc1RGxvZ1NlVkprc3RWYXA2THRjUmNXWXppRmpOaTJ6M1lfc3pnSGU4WjJaWlFteXlIQVBIX1ptdFlKeml6ek1lbFdPZl9McnNVZVVNTVdra1ZzRDFYeE1mYTBJcnI4STB3eENiUzR3X3ZpR2NfR3J5RFRHOWtjT2NFRWxFX2p6c3dzZE9iYXRoV1lwdldEOEhadWxMZ2FsVV9ObFYzQmtDeUdteWwzTGRMaU9YaU45SDhHM2FFOVA2d0NBaWVBU2YwYWxyZUsxa09ZS2lFZmFiempsLUExdVZET3k5bnc?oc=5>

### Amazon (AMZN) Stock Looks Reasonable After A 64% Three Year Gain
- Summary: Amazon (AMZN) Stock Looks Reasonable After A 64% Three Year Gain
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxObHdna1pUY0ZMbkxwczRjeHdWeWRKY2JoZ0YwbmYtWng5SGl4WWhEUUl2TjJaX0dRb2VGa2RPVUhrR0xoa1dWOS1YNFZrUW9lUDlLWmlDbE1Wdm5ucTdsMmtWY3B5MzREd3Q4Q2V4UFRVOGFuX3d3VzZUSHJtZnM2LUx1Q19wWld0aGQ4N3ZRYTVVYjllX0hSclZvRFhfQ0V1X2Mzc0xzN2Nyc01EbG8yQVJoc1dLc05RZENIR01RTmFOLURX0gHKAUFVX3lxTE9icFRkVC1rR3N4NG1HZmVQRlR3WWRVbW9GUkFqY2sxVXhvdkVZWHYyeEhfOHFHWENHUTlRVnZ1cE5lQktCY3M3UjJhbVFtd05TZGtsYW0zN3VuRk9hZzZxX0h2Z1B5S1JLeDZCYUdKMDBXLXlUNTh2VHZJdWNyNmxkZjRNb1hOVkhqTHpETnNYX0tMOXA5dVB0eWw2UDdydEFFelJPTlhnT3MwbHhDcmVLYk4zUEJ3TEY1SVR1Vnl2UHJBcUFxUjJUbUE?oc=5>

### Amazon Stock (AMZN) Rises 1.0% as Tech Stocks Rebound (Dec 11)
- Summary: Amazon Stock (AMZN) Rises 1.0% as Tech Stocks Rebound (Dec 11)
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxNSzZWQkQ4RlZZWS1IYmlTS0Zfb3QtWDFlZHgyS3RWajBYX01IM2hmenBnOXdJdDhtZjhXZHdEZGlYMjNQNWNGYmFZVFhOZ1d3NnlBNG9Gcm50LTVLYzRORGtXSU13WXVEMWdKamtJd0VoZF90MWpfRUFOeE15N0NaaA?oc=5>

### Wells Fargo Raises Amazon Stock Price Target for 12 Months
- Summary: Wells Fargo lifts AMZN price target for the next year, signaling bullish outlook.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxPSW1PdEJaemxybnVLSFVDTk40a3ByNTlPZ3ZBWUpSejhJZmtHN3RQTVJjaFZ3bjBCcHhrUFgzQm5oTW5pb3Vqaks2SjhKaHBoWlQ1ZUtPaTNGdnNEM2VTeVFTMkkzdFJtTlpuVHVQa0psMTNzMjE5ZEx6QkZOajY0a093V1ZxbjhyVk93ank0WdIBlAFBVV95cUxNcW5uc3BoeWwwTkEzYy1xQno3SzVuSjJXcGpOU0R3bFhXakdsaUdldzBUNmdzekVtUnM1cm1vdlUwaFJFT0VhOFN0SmEydnBSdFdYODhRU3JhZU9GNV9ZSjltOVJKWE44QkRsbXVPc0lpN3RYVWZ1b2dyRjBkWG5nNHVrdWUxQll6MFBCa3k2RUZsejk1?oc=5>

### Thirty-Minute Delivery Reaches 300 Cities as Retailers Head Into the Holiday Finish
- Summary: Amazon expands 30-minute delivery to 300 cities for holiday season.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxPSjB5UzFTQVk2QUtXTmZGQWM2UDg2T1A0VDJzZGU4c0hEWXl0bkZjMkFfenYycjRuS1B6bnZFMDZJWEJOUXR3cjA1bnRHemxaaG4tcFQ3cnM0NUY4dUFvSFp4VTlYV0dsS05Qenp6dFR2QW1acHdGeHROX0hON1I2d1NCWnc0bnNhbGkybkpHSDkyRVRlRnlDR2d0SjBjNk51Zkg1VXprSWFPVG9OYXg2dQ?oc=5>

## HEADWINDS

### Amazon Stock Slides: What's Going On?
- Summary: Amazon Stock Slides: What's Going On?
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNMThveTZwZ3pGWnBod01FdF9qQ0gxajBiWmc0bGRoRTlwSU9udkN3R20yTEhWem9DaDVobERPWmFVMU9wM29ZMk9waFlSUW5ndHNRd09JQmF5VUxqV2N2VDRST0dvbHBEMTd3aDZpTC1UQm90SHFvaUJzS2Q4SlhSSmd0eUczRFZsWnpucGpLY0xXZkhCVnB1TFlEWQ?oc=5>

### Amazon, Google, Meta, SpaceX to accelerate capex in 2027, moderate in 2028: WF
- Summary: Amazon plans higher capex in 2027, potentially straining finances.
- Date: 2026-12-14 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxNdzFmN0lXSFM2WF8tMW9CWXJTTVd6aXItcE9zYTVCeHdCV2lTSFgyV2Q4c0g5SFFCOUN1WHhaVmNsZ0wtUDlDM1VRUktyV0MtNkZ2cTJpdVlteklqdDd4UEYzNDVvY25reWZ3VjlOUG5IU0hKX0Z2Rlk3OUx5WldLeE1mUzJLTWJhcnNld2RjYnlLYWw4SzltdXFZWDV6anBrdE9oVEYtOXYzVkNFZjVVZQ?oc=5>

### Amazon Web Services seeing weak web metrics, Bernstein says (AMZN)
- Summary: Bernstein reports weak web metrics for AWS, indicating potential revenue pressure.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQLTU0eTlhS01Fc3BpTTJDMVcxWF9PSnlSZDNCR3FhN0locVYwSWZIQjYxNU1DWlRnY0JFMU11WFJkX2JaU3g0ZzdWak1YNk1ScWo1dE5welNNWU9hSUZrNlhpZktJcHFfa1RuMFhqMnB0d1ZickVGUUNQSHNlNUROLV9raUhnZ3NwcHJIcVJ3bzF6Nkx4TWNEbGd0VmE?oc=5>

## CATALYSTS

### Amazon.com, Inc. $AMZN Stock Bought by BNP Paribas
- Summary: Amazon.com, Inc. $AMZN Stock Bought by BNP Paribas
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxNMmNnX2s3aHkzOWt0S1poV3ExdG01aUFGdTVFdXNRdUV6NlJxZkl1aTA5MGo2V1BraUtySl9YZHdzOHJwUTlWSzRkNGFNbzdHbzF1MjJLYkhwbTgyaFlGNkgwaWJodzE0aFFoUHU5LTdhOUVBbUdzeXZKRzVhV0ljUzF0a2hTS21lMDdBejN3?oc=5>

### Amazon's 364-Day Nvidia AI Chip Deal - What's Going On?
- Summary: Amazon's 364-Day Nvidia AI Chip Deal - What's Going On?
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPck9wNUotdU1XUnJDQmdtSkkyUWFfZWRCNmdLR09vWWlIcE1OZVpNcnplLUwyRk9haGNyWU1LSHp2b2tTSzNpOTU2OUtneGJPMm5rZ2tPNHlfTjNfUHhXSF9RTlJTdUZTRTg1a1hMSk1IcG9ZSFhDdVNGbk5FaDRqLXc2ZEw0eDU2UVZVT1c2anl4LUpSb01IeWVQQnlPRDZ3WUVIZWJ3?oc=5>

### Should Same Day Grocery Expansion Require Action From Amazon (AMZN) Investors?
- Summary: Amazon's same-day grocery expansion could influence investor decisions, potentially boosting demand and operational efficiency.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPMFNWd3hhS2x0SDV2RkhoVnphNEVQUEUxQU1kTVI2SmFFU3BRZ0I3azBhc0xXTVc5UHFBS2QwTHA1YThoUjhybURpaE1IcW05UmE0MWd2eFBfWjRXb1RaTEhLYnJoZURXN3VEOVE1OG1YdV9ocHJsS0NtZG5lNnJKWjhPbk5ZY2Q5LV9rYzV0bTJtcU4zaE5pNkRNX2tTZ0Vz?oc=5>

### Amazon, Google unlikely to dump Anthropic stock despite massive lockup expiration
- Summary: Amazon and Google plan to retain Anthropic shares post lockup.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxPdGRwdE1WRmFsSUlmNFhoZTlYUzNRT1o5UTQzSm1kMkgyN1F6Q1V1aHhOZ3JYenhGYVlXa2ZocDBIRXVFSVRCQllxUGg2Qm5jTUl2b0lON0pNVnFZRTcyRTlMWGV5QkZtNkJYMnBEVHJIT1lNdUJGcVBydlhsM1dyMC13dzE0cEw4Y0huRVdVb0dkNmhTdjhpOEZraWFuaFkyNDVBdXJ1T1FMNjFUV3pGSzFCQkRWek1WR2xKUEphMTVnTjZScC1CVDBvdjRFQ1N5TmRz?oc=5>

### Amazon: AWS Surge Justifies Capex Spending (NASDAQ:AMZN)
- Summary: Amazon cites AWS growth to justify increased capital expenditures, signaling confidence in future expansion.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxNa0J2czZkaGpRSkpxZ0tLbEwwckVHVVMtV0JIZXZqYklSdE40bVFIVzNWZG5DT0xJcUs3TjVHOFZMTkNTSlhMTW03emdabC1uQzJQekw1aDR5R0doMTNPakRxSU1CZHVnVmlDUU1RWTh0eDkxYnhvZm1MYWliN1BaalE1dVNEU0hQdlE?oc=5>

## RISKS

### AMZN Stock: Amazon Gets 364 Days to Pay Nvidia for AI Chips as Investor Concerns Over Spending Grow
- Summary: Amazon faces a 364‑day payment deadline to Nvidia for AI chips, raising investor concerns about spending.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxNUjZVZ181UHpDQ05aTURkZC1KU0I1dER5dEJLSzlEWlExTktDWkl6ZTM4VFFVN2J5bkFCa09laGFSVm5QU2hjS3I4MmlzdmhBWG1KZ0R2bGNVeHZZV3J0Si1PMlZvaHRBaXZMNnZkdWQtZTVGekJIenhoTmt4WnU0QWVyVm4tcGYwVUxUQmFxSE93WGhfYUlVVjBCc2dLbzRzSUIzQTZmUVlDcGpuMkh4N25QYlNUWkE3WTYzSnd0al9LOEhnckxkeWhEYVJKN1JoTWRiZmd2Y2Y2Y3hG?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMZN** | **19.91** | **4.41** | **15.77** | **12.10** | **2,706,420,269,056.00 USD** | **12.46** |
| WMT | 43.27 | 9.66 | 22.27 | 5.20 | 945,702,895,616.00 USD | 4.34 |
| MSFT | 22.04 | 6.67 | 15.58 | 18.80 | 3,136,007,700,480.00 USD | -10.62 |
| GOOGL | 13.89 | 4.96 | 17.11 | 24.70 | 3,270,203,932,672.00 USD | -13.00 |

Peers fetched as_of: 2026-12-16; AMZN reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-04 (yfinance; expected dates may change)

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
- Filing date: 2026-10-30
- Revenue (latest available single quarter): 201,944,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 20,685,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1018724/000101872426000040/amzn-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi8AFBVV95cUxQSkFMRzl1QlNFeUc1RGxvZ1NlVkprc3RWYXA2THRjUmNXWXppRmpOaTJ6M1lfc3pnSGU4WjJaWlFteXlIQVBIX1ptdFlKeml6ek1lbFdPZl9McnNVZVVNTVdra1ZzRDFYeE1mYTBJcnI4STB3eENiUzR3X3ZpR2NfR3J5RFRHOWtjT2NFRWxFX2p6c3dzZE9iYXRoV1lwdldEOEhadWxMZ2FsVV9ObFYzQmtDeUdteWwzTGRMaU9YaU45SDhHM2FFOVA2d0NBaWVBU2YwYWxyZUsxa09ZS2lFZmFiempsLUExdVZET3k5bnc?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxObHdna1pUY0ZMbkxwczRjeHdWeWRKY2JoZ0YwbmYtWng5SGl4WWhEUUl2TjJaX0dRb2VGa2RPVUhrR0xoa1dWOS1YNFZrUW9lUDlLWmlDbE1Wdm5ucTdsMmtWY3B5MzREd3Q4Q2V4UFRVOGFuX3d3VzZUSHJtZnM2LUx1Q19wWld0aGQ4N3ZRYTVVYjllX0hSclZvRFhfQ0V1X2Mzc0xzN2Nyc01EbG8yQVJoc1dLc05RZENIR01RTmFOLURX0gHKAUFVX3lxTE9icFRkVC1rR3N4NG1HZmVQRlR3WWRVbW9GUkFqY2sxVXhvdkVZWHYyeEhfOHFHWENHUTlRVnZ1cE5lQktCY3M3UjJhbVFtd05TZGtsYW0zN3VuRk9hZzZxX0h2Z1B5S1JLeDZCYUdKMDBXLXlUNTh2VHZJdWNyNmxkZjRNb1hOVkhqTHpETnNYX0tMOXA5dVB0eWw2UDdydEFFelJPTlhnT3MwbHhDcmVLYk4zUEJ3TEY1SVR1Vnl2UHJBcUFxUjJUbUE?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxNSzZWQkQ4RlZZWS1IYmlTS0Zfb3QtWDFlZHgyS3RWajBYX01IM2hmenBnOXdJdDhtZjhXZHdEZGlYMjNQNWNGYmFZVFhOZ1d3NnlBNG9Gcm50LTVLYzRORGtXSU13WXVEMWdKamtJd0VoZF90MWpfRUFOeE15N0NaaA?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxPSW1PdEJaemxybnVLSFVDTk40a3ByNTlPZ3ZBWUpSejhJZmtHN3RQTVJjaFZ3bjBCcHhrUFgzQm5oTW5pb3Vqaks2SjhKaHBoWlQ1ZUtPaTNGdnNEM2VTeVFTMkkzdFJtTlpuVHVQa0psMTNzMjE5ZEx6QkZOajY0a093V1ZxbjhyVk93ank0WdIBlAFBVV95cUxNcW5uc3BoeWwwTkEzYy1xQno3SzVuSjJXcGpOU0R3bFhXakdsaUdldzBUNmdzekVtUnM1cm1vdlUwaFJFT0VhOFN0SmEydnBSdFdYODhRU3JhZU9GNV9ZSjltOVJKWE44QkRsbXVPc0lpN3RYVWZ1b2dyRjBkWG5nNHVrdWUxQll6MFBCa3k2RUZsejk1?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQOHB6NGRuM2JZY1ZMQXI0XzQxd3o0Q3ZzLUVUOTQ3T0VkMlVLSlVINld0RjhMdXZsYkZIb1ppWV9STURXRG1Wc3hsOWJhYUdMWDNPLVJIbV9oYXhlNXJ1dDhTLS1sSC1DMnFfM2c2RDJUc1A4RkozdXAzQnVMVmdLS242dVlCc0JGamQ3VE5zRWlGd0xXZW1MUkJsMm8?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxPSjB5UzFTQVk2QUtXTmZGQWM2UDg2T1A0VDJzZGU4c0hEWXl0bkZjMkFfenYycjRuS1B6bnZFMDZJWEJOUXR3cjA1bnRHemxaaG4tcFQ3cnM0NUY4dUFvSFp4VTlYV0dsS05Qenp6dFR2QW1acHdGeHROX0hON1I2d1NCWnc0bnNhbGkybkpHSDkyRVRlRnlDR2d0SjBjNk51Zkg1VXprSWFPVG9OYXg2dQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNMThveTZwZ3pGWnBod01FdF9qQ0gxajBiWmc0bGRoRTlwSU9udkN3R20yTEhWem9DaDVobERPWmFVMU9wM29ZMk9waFlSUW5ndHNRd09JQmF5VUxqV2N2VDRST0dvbHBEMTd3aDZpTC1UQm90SHFvaUJzS2Q4SlhSSmd0eUczRFZsWnpucGpLY0xXZkhCVnB1TFlEWQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPMG5EVEU2WHo1bmRLaG00Vi0xTmtOSFpsTEZ5NkJGNFp3bmprbG9YZ3JIaXE5RVBKV09paUJ1MktNc3FRZ1VjNFh6R3FZS3c0TWFyT0RFWHBobnExWWhLdS1nOU5UeHZtaVg4ZWVjNm9HN0E2Nm5CSUV6LXY5cUpQMGZudkRsS0JmcWZxc0VDZmRkbVJiTTBIVUlB?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxNdzFmN0lXSFM2WF8tMW9CWXJTTVd6aXItcE9zYTVCeHdCV2lTSFgyV2Q4c0g5SFFCOUN1WHhaVmNsZ0wtUDlDM1VRUktyV0MtNkZ2cTJpdVlteklqdDd4UEYzNDVvY25reWZ3VjlOUG5IU0hKX0Z2Rlk3OUx5WldLeE1mUzJLTWJhcnNld2RjYnlLYWw4SzltdXFZWDV6anBrdE9oVEYtOXYzVkNFZjVVZQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQLTU0eTlhS01Fc3BpTTJDMVcxWF9PSnlSZDNCR3FhN0locVYwSWZIQjYxNU1DWlRnY0JFMU11WFJkX2JaU3g0ZzdWak1YNk1ScWo1dE5welNNWU9hSUZrNlhpZktJcHFfa1RuMFhqMnB0d1ZickVGUUNQSHNlNUROLV9raUhnZ3NwcHJIcVJ3bzF6Nkx4TWNEbGd0VmE?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNMmNnX2s3aHkzOWt0S1poV3ExdG01aUFGdTVFdXNRdUV6NlJxZkl1aTA5MGo2V1BraUtySl9YZHdzOHJwUTlWSzRkNGFNbzdHbzF1MjJLYkhwbTgyaFlGNkgwaWJodzE0aFFoUHU5LTdhOUVBbUdzeXZKRzVhV0ljUzF0a2hTS21lMDdBejN3?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPck9wNUotdU1XUnJDQmdtSkkyUWFfZWRCNmdLR09vWWlIcE1OZVpNcnplLUwyRk9haGNyWU1LSHp2b2tTSzNpOTU2OUtneGJPMm5rZ2tPNHlfTjNfUHhXSF9RTlJTdUZTRTg1a1hMSk1IcG9ZSFhDdVNGbk5FaDRqLXc2ZEw0eDU2UVZVT1c2anl4LUpSb01IeWVQQnlPRDZ3WUVIZWJ3?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxORWlHUjNhSE5fY0JrdUE0RmJuS3I3Q2VMQ00yYUQ2ZjRCM3VlQi11eFVZVnZtR014OGVvMkctQzlKQ2dVamVrS2o0cGlndWtXdTNSdXo4RDhOeUdnNmVzcTlrb0s4X204cGxWRXYxSEJtV2xjcGZCMmVNVngxOUJEMkcyYjhoX3Z4czFWN044UVBUVGcxWWZaWUNNaDdiclNycmhkanJQeUl1bm1lWE5SNQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPMFNWd3hhS2x0SDV2RkhoVnphNEVQUEUxQU1kTVI2SmFFU3BRZ0I3azBhc0xXTVc5UHFBS2QwTHA1YThoUjhybURpaE1IcW05UmE0MWd2eFBfWjRXb1RaTEhLYnJoZURXN3VEOVE1OG1YdV9ocHJsS0NtZG5lNnJKWjhPbk5ZY2Q5LV9rYzV0bTJtcU4zaE5pNkRNX2tTZ0Vz?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxPdGRwdE1WRmFsSUlmNFhoZTlYUzNRT1o5UTQzSm1kMkgyN1F6Q1V1aHhOZ3JYenhGYVlXa2ZocDBIRXVFSVRCQllxUGg2Qm5jTUl2b0lON0pNVnFZRTcyRTlMWGV5QkZtNkJYMnBEVHJIT1lNdUJGcVBydlhsM1dyMC13dzE0cEw4Y0huRVdVb0dkNmhTdjhpOEZraWFuaFkyNDVBdXJ1T1FMNjFUV3pGSzFCQkRWek1WR2xKUEphMTVnTjZScC1CVDBvdjRFQ1N5TmRz?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxNa0J2czZkaGpRSkpxZ0tLbEwwckVHVVMtV0JIZXZqYklSdE40bVFIVzNWZG5DT0xJcUs3TjVHOFZMTkNTSlhMTW03emdabC1uQzJQekw1aDR5R0doMTNPakRxSU1CZHVnVmlDUU1RWTh0eDkxYnhvZm1MYWliN1BaalE1dVNEU0hQdlE?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxNUjZVZ181UHpDQ05aTURkZC1KU0I1dER5dEJLSzlEWlExTktDWkl6ZTM4VFFVN2J5bkFCa09laGFSVm5QU2hjS3I4MmlzdmhBWG1KZ0R2bGNVeHZZV3J0Si1PMlZvaHRBaXZMNnZkdWQtZTVGekJIenhoTmt4WnU0QWVyVm4tcGYwVUxUQmFxSE93WGhfYUlVVjBCc2dLbzRzSUIzQTZmUVlDcGpuMkh4N25QYlNUWkE3WTYzSnd0al9LOEhnckxkeWhEYVJKN1JoTWRiZmd2Y2Y2Y3hG?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
