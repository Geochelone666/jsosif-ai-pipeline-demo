# AMZN Intelligence Report

- ticker: **AMZN**
- Report as_of: **2026-12-14**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/AMZN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMZN/key-statistics/
- AI analysis snapshot as_of: **2026-12-14**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-15T18:18:59.134964+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 18, 'rule': 5, 'ai': 8, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261214T122013Z-e17bea85/AMZN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 18 unique headlines; 14 named publishers; 1 exact duplicates; 18 HTTPS source links; largest publisher share 11.11%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 253.2800 |
| Return 1D (%) | 0.3526 |
| Return 1W (%) | -0.7757 |
| Return 1M (%) | -5.0176 |
| Return YTD (%) | 9.7305 |
| Return 1Y (%) | 11.9767 |
| Annualized volatility (%) | 34.8896 |
| Beta vs SPY | 1.2365 |
| Max drawdown (%) | -19.6419 |
| Sharpe (rf=0) | 0.5445 |
| Downside deviation (rf=0, %) | 21.5848 |
| Sortino (rf=0) | 0.8801 |
| Historical VaR 95% (1D, %) | 3.2397 |
| Historical ES 95% (1D, %) | 4.1300 |
| Correlation vs SPY | 0.5470 |
| Tracking error vs SPY (%) | 29.4351 |
| P/E (trailing) | 20.54 |
| P/B | 4.48 |
| EV/EBITDA | 15.95 |
| Revenue growth (%) | 12.10 |
| Forward P/E (estimate) | 23.24 |
| Gross margin (%) | 51.37 |
| Operating margin (%) | 13.09 |
| Return on equity (%) | 27.42 |
| Free cash flow yield (%) | -1.26 |
| MA50 | 256.5266 |
| Close vs MA50 (%) | -1.2656 |
| MA200 | 248.8468 |
| Close vs MA200 (%) | 1.7815 |
| RSI (14, Wilder) | 47.4575 |
| MACD (12,26) | -0.8598 |
| MACD signal (9) | -0.2494 |
| MACD histogram | -0.6104 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMZN': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 253.2800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.3526 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.7757 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.0176 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 9.7305 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 11.9767 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.8896 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.5848 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.8801 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2397 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1300 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5470 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.4351 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2365 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.6419 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5445 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 23.2415 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 51.3740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 13.0870 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 27.4160 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: -1.2643 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 20.5385 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.4575 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.6104 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.2656 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 1.7815 -> Slightly above the moving-average trend level.

## TAILWINDS

### Amazon stock forecast 2027: Why one Wall Street bank sees big gains as AWS AI growth accelerates
- Summary: Amazon stock forecast 2027: Why one Wall Street bank sees big gains as AWS AI growth accelerates
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi8AFBVV95cUxQSkFMRzl1QlNFeUc1RGxvZ1NlVkprc3RWYXA2THRjUmNXWXppRmpOaTJ6M1lfc3pnSGU4WjJaWlFteXlIQVBIX1ptdFlKeml6ek1lbFdPZl9McnNVZVVNTVdra1ZzRDFYeE1mYTBJcnI4STB3eENiUzR3X3ZpR2NfR3J5RFRHOWtjT2NFRWxFX2p6c3dzZE9iYXRoV1lwdldEOEhadWxMZ2FsVV9ObFYzQmtDeUdteWwzTGRMaU9YaU45SDhHM2FFOVA2d0NBaWVBU2YwYWxyZUsxa09ZS2lFZmFiempsLUExdVZET3k5bnc?oc=5>

### Amazon Stock (AMZN) Rises 1.0% as Tech Stocks Rebound (Dec 11)
- Summary: Amazon Stock (AMZN) Rises 1.0% as Tech Stocks Rebound (Dec 11)
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxNSzZWQkQ4RlZZWS1IYmlTS0Zfb3QtWDFlZHgyS3RWajBYX01IM2hmenBnOXdJdDhtZjhXZHdEZGlYMjNQNWNGYmFZVFhOZ1d3NnlBNG9Gcm50LTVLYzRORGtXSU13WXVEMWdKamtJd0VoZF90MWpfRUFOeE15N0NaaA?oc=5>

### TD Cowen Names AMZN Stock Its Top 2027 Mega-Cap Internet Pick — Here’s What The Analyst Expects
- Summary: TD Cowen designates Amazon as top 2027 mega‑cap pick, outlining expectations.
- Date: 2026-12-07 | Impact: medium | Horizon: medium | Confidence: 0.87
- Sources: <https://news.google.com/rss/articles/CBMi6gFBVV95cUxQbUt0RGUyTUhHRGFKOGpaLWRYdnRYYlI5dTdzYU51UWJOcExLeWhmWHdGcXZsOEdlTklPS0FNdlJlczFQTHFUZ1RSaHZCZFdjN1FhOWlTdGpKeXk4N0ZYZE9pRVM4VU5XRUFLWTQ5dm5mOGZ5cVRJd3pLaFJ0c2hQOGNiNlFPNXZfR2JwVG9MT2VtU1dYaTBMalpCbDZEVDg4eW9jV1dWVm1EdDZnemtvczEwUTRfMEt1RWMyelN1T1BBMC1NdVF0N214X0YzTmgxanNfbzhCV1pGOHRPeWszcHh1UlYxdWNEeHc?oc=5>

### Amazon Stock Has a Profitability Opportunity That Could Surprise Investors in 2027
- Summary: Amazon may achieve higher profitability by 2027, potentially exceeding investor expectations.
- Date: 2026-12-14 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxQUlE0SGRQdlJham1Tb29aazU4R1RzU1Z6LW0wRURrTS02VlE0V0lQWkE1c0oyT0hkRkVTQzcySzVYNVFQQmxCWl9wcDdVYjNYSVJpRzVpNk1NLUhjYTF5VHB3UXZlX0tPQkdfSDlaNGM2SGtDYU5VREVGb2pxWEJoVVpmdy1abk1seU42cWFWUjdLU0szQU0tYS1ENWcwNEZTTktHNEt2Wm9Ldm9vRE5NZk1HSFV6dndzMF9IbnNPV1QxU2VV?oc=5>

### Wells Fargo Raises Amazon Stock Price Target for 12 Months
- Summary: Wells Fargo lifts AMZN price target for the next year, signaling bullish outlook.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxPSW1PdEJaemxybnVLSFVDTk40a3ByNTlPZ3ZBWUpSejhJZmtHN3RQTVJjaFZ3bjBCcHhrUFgzQm5oTW5pb3Vqaks2SjhKaHBoWlQ1ZUtPaTNGdnNEM2VTeVFTMkkzdFJtTlpuVHVQa0psMTNzMjE5ZEx6QkZOajY0a093V1ZxbjhyVk93ank0WdIBlAFBVV95cUxNcW5uc3BoeWwwTkEzYy1xQno3SzVuSjJXcGpOU0R3bFhXakdsaUdldzBUNmdzekVtUnM1cm1vdlUwaFJFT0VhOFN0SmEydnBSdFdYODhRU3JhZU9GNV9ZSjltOVJKWE44QkRsbXVPc0lpN3RYVWZ1b2dyRjBkWG5nNHVrdWUxQll6MFBCa3k2RUZsejk1?oc=5>

### Amazon Stock Price Forecast — AMZN ($253.81) $270 Upside Target on 39% AWS Growth and $225B Anthropic Stake
- Summary: Forecast predicts AMZN price could rise to $270, driven by AWS growth and Anthropic stake.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQclNfd2wxcFJSbmUtQWVWZ2ZNdGI2NzFhY2RCVHQ3dllnZGpMdktJWDhBVkFmenZlTlhONnRraF9QbUJrNlpCeWI4NHJLSFdXOFRqSzdFSWpfdU03Z3V6Mmo5aTc1N1FFSFNKRGZ5WmFfZENfVEN2c1hTYVBHVWVfbnNVSVZKYVpjWGJzNkJFTkZHRE95ZEpralFPZnJuYnJuYjVSU1BwZE4yWlBQbFRfOQ?oc=5>

### Why Amazon Was Named Top Pick For 2027 Amid AI Debate
- Summary: Analysts rank Amazon as a top 2027 pick amid AI discussions, highlighting growth prospects and strategic positioning.
- Date: 2026-12-08 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxNVXFneVRYRnhHekFnMmJqWlhSOVAxaUFlVzBNUG55a1RUOTF1Wkl0V1hKWWlsZDZKZWw5TnUtYnE2YTdCRlo2X0s4ZjVKRlNQVmE1N3FHb3F3Qks1RFRJLXRrWVFGLURMcm4yNUFTT3FFNHY5eXJBTlZTU3VaZkVoVlFGa3k?oc=5>

## HEADWINDS

### Amazon, Google, Meta, SpaceX to accelerate capex in 2027, moderate in 2028: WF
- Summary: Amazon plans higher capex in 2027, potentially straining finances.
- Date: 2026-12-14 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxNdzFmN0lXSFM2WF8tMW9CWXJTTVd6aXItcE9zYTVCeHdCV2lTSFgyV2Q4c0g5SFFCOUN1WHhaVmNsZ0wtUDlDM1VRUktyV0MtNkZ2cTJpdVlteklqdDd4UEYzNDVvY25reWZ3VjlOUG5IU0hKX0Z2Rlk3OUx5WldLeE1mUzJLTWJhcnNld2RjYnlLYWw4SzltdXFZWDV6anBrdE9oVEYtOXYzVkNFZjVVZQ?oc=5>

## CATALYSTS

### Amazon.com, Inc. $AMZN Stock Bought by BNP Paribas
- Summary: Amazon.com, Inc. $AMZN Stock Bought by BNP Paribas
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxNMmNnX2s3aHkzOWt0S1poV3ExdG01aUFGdTVFdXNRdUV6NlJxZkl1aTA5MGo2V1BraUtySl9YZHdzOHJwUTlWSzRkNGFNbzdHbzF1MjJLYkhwbTgyaFlGNkgwaWJodzE0aFFoUHU5LTdhOUVBbUdzeXZKRzVhV0ljUzF0a2hTS21lMDdBejN3?oc=5>

### AMZN Stock Sees A Slew Of Price Hikes After ‘Clean’ Quarter – Amazon Sits 'Atop the AI Hyperscaler Pedestal', Says Analyst
- Summary: AMZN Stock Sees A Slew Of Price Hikes After ‘Clean’ Quarter – Amazon Sits 'Atop the AI Hyperscaler Pedestal', Says Analyst
- Date: 2026-12-13 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxOd1UzS01WRGZDM0otSzZPYlVOemMyZkRVY2ZGTTB3bjdTYmQwUE82TWhiSVBNZTgtaU1VT1NpbkxrYkFxOGVKWjJ3ZFg1djJQRktUZFJueklNLUpDbXVJMkVoaHR2TW92YlR4YmdOTmR2bWwzYXJBcXVEQjBqemZEV1F4bDZjU2ZMSW5yZGZjMm1SelVtU0ZqT0R4SmhrTnhWTFhuUkRGZDliT2pJU09naXdrdHJrMm5UYUFqX0JycUgzZw?oc=5>

### Amazon Paid $25.3B for 6 Deals; in AMZN Stock, $107.7B Now
- Summary: Amazon Paid $25.3B for 6 Deals; in AMZN Stock, $107.7B Now
- Date: 2026-12-13 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxPd0JNQWdRMGZJSXVhMVYybG1fcjdCM3pWRkNBb2k2enQwT2hNOVV2U2g5UXlCSUNqUWVMMHp6N3I4MWpvV3NYYUNGNjRPZmlFVno2YWkyVGM1bjlWeEZhOU15NHZuOXkwbk5JRWJ3TzV2NjktYjRlZGlRMmtmR2lDZ01hUDVPVTNRM3c?oc=5>

### Should Same Day Grocery Expansion Require Action From Amazon (AMZN) Investors?
- Summary: Amazon's same-day grocery expansion could influence investor decisions, potentially boosting demand and operational efficiency.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPMFNWd3hhS2x0SDV2RkhoVnphNEVQUEUxQU1kTVI2SmFFU3BRZ0I3azBhc0xXTVc5UHFBS2QwTHA1YThoUjhybURpaE1IcW05UmE0MWd2eFBfWjRXb1RaTEhLYnJoZURXN3VEOVE1OG1YdV9ocHJsS0NtZG5lNnJKWjhPbk5ZY2Q5LV9rYzV0bTJtcU4zaE5pNkRNX2tTZ0Vz?oc=5>

### Amazon Paid $3.5B for One Medical; in AMZN Stock, $9.22B Now
- Summary: Amazon's acquisition of One Medical for $3.5B, valuing the deal at $9.22B in AMZN shares.
- Date: 2026-12-12 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxORDQ5N0w4dW43X1RQOGZLekJIbEtaUms5SFdwVDRvWnNhVmk3MHJOaGJuWEk0MDZUUHVNb0hRdlBkWFpJeTNsTUdGTnc3MFpab3h6eW9nRTlmcVQtSGpNMHBYX2J2bzhvRVBGMUc1SlNVaU81NGphNTZIcHFBdzhDYy1VNmtUdTRpRlhVYg?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMZN** | **20.54** | **4.48** | **15.95** | **12.10** | **2,747,196,768,256.00 USD** | **11.98** |
| WMT | 45.96 | 9.55 | 22.82 | 5.20 | 957,065,854,976.00 USD | 5.94 |
| MSFT | 22.09 | 6.68 | 15.80 | 18.80 | 3,143,582,351,360.00 USD | -9.78 |
| GOOGL | 13.81 | 4.93 | 17.14 | 24.70 | 3,250,852,986,880.00 USD | -13.57 |

Peers fetched as_of: 2026-12-14; AMZN reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-14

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
- https://news.google.com/rss/articles/CBMigAFBVV95cUxNSzZWQkQ4RlZZWS1IYmlTS0Zfb3QtWDFlZHgyS3RWajBYX01IM2hmenBnOXdJdDhtZjhXZHdEZGlYMjNQNWNGYmFZVFhOZ1d3NnlBNG9Gcm50LTVLYzRORGtXSU13WXVEMWdKamtJd0VoZF90MWpfRUFOeE15N0NaaA?oc=5
- https://news.google.com/rss/articles/CBMi6gFBVV95cUxQbUt0RGUyTUhHRGFKOGpaLWRYdnRYYlI5dTdzYU51UWJOcExLeWhmWHdGcXZsOEdlTklPS0FNdlJlczFQTHFUZ1RSaHZCZFdjN1FhOWlTdGpKeXk4N0ZYZE9pRVM4VU5XRUFLWTQ5dm5mOGZ5cVRJd3pLaFJ0c2hQOGNiNlFPNXZfR2JwVG9MT2VtU1dYaTBMalpCbDZEVDg4eW9jV1dWVm1EdDZnemtvczEwUTRfMEt1RWMyelN1T1BBMC1NdVF0N214X0YzTmgxanNfbzhCV1pGOHRPeWszcHh1UlYxdWNEeHc?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxQUlE0SGRQdlJham1Tb29aazU4R1RzU1Z6LW0wRURrTS02VlE0V0lQWkE1c0oyT0hkRkVTQzcySzVYNVFQQmxCWl9wcDdVYjNYSVJpRzVpNk1NLUhjYTF5VHB3UXZlX0tPQkdfSDlaNGM2SGtDYU5VREVGb2pxWEJoVVpmdy1abk1seU42cWFWUjdLU0szQU0tYS1ENWcwNEZTTktHNEt2Wm9Ldm9vRE5NZk1HSFV6dndzMF9IbnNPV1QxU2VV?oc=5
- https://news.google.com/rss/articles/CBMi-wFBVV95cUxNN0l1dURSSHpDc0lUNkxVZlY1Z3Vha1RPRWd0SXVhLUpQMHhRTXE3V3o1bHFzS2htRS1ybXJMOHp3OGpNMUJ3MzlzVTdzMjNad2VGaEJSYnRQSFdXMnZzRFdQX0ttaW1ySzVabVo0Y2JOVzFoRnY5WmZaYjI5UlRianF5M1RzN1ZYOFRLSXMtWlRDN0xsc2FBWW5NcHU2NzcxR3dBS3NoS0E0VmtFZGRRaWN0NmstSm51YzBuZ2R4QmZHVldFT285cDF6cVp0bS1DZDlFXzNYZkZPejU3SnNWWnN6aHVZcEFmVDk3UGJRTnRXX1IzV1EzdjQxSQ?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxPSW1PdEJaemxybnVLSFVDTk40a3ByNTlPZ3ZBWUpSejhJZmtHN3RQTVJjaFZ3bjBCcHhrUFgzQm5oTW5pb3Vqaks2SjhKaHBoWlQ1ZUtPaTNGdnNEM2VTeVFTMkkzdFJtTlpuVHVQa0psMTNzMjE5ZEx6QkZOajY0a093V1ZxbjhyVk93ank0WdIBlAFBVV95cUxNcW5uc3BoeWwwTkEzYy1xQno3SzVuSjJXcGpOU0R3bFhXakdsaUdldzBUNmdzekVtUnM1cm1vdlUwaFJFT0VhOFN0SmEydnBSdFdYODhRU3JhZU9GNV9ZSjltOVJKWE44QkRsbXVPc0lpN3RYVWZ1b2dyRjBkWG5nNHVrdWUxQll6MFBCa3k2RUZsejk1?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQclNfd2wxcFJSbmUtQWVWZ2ZNdGI2NzFhY2RCVHQ3dllnZGpMdktJWDhBVkFmenZlTlhONnRraF9QbUJrNlpCeWI4NHJLSFdXOFRqSzdFSWpfdU03Z3V6Mmo5aTc1N1FFSFNKRGZ5WmFfZENfVEN2c1hTYVBHVWVfbnNVSVZKYVpjWGJzNkJFTkZHRE95ZEpralFPZnJuYnJuYjVSU1BwZE4yWlBQbFRfOQ?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxNVXFneVRYRnhHekFnMmJqWlhSOVAxaUFlVzBNUG55a1RUOTF1Wkl0V1hKWWlsZDZKZWw5TnUtYnE2YTdCRlo2X0s4ZjVKRlNQVmE1N3FHb3F3Qks1RFRJLXRrWVFGLURMcm4yNUFTT3FFNHY5eXJBTlZTU3VaZkVoVlFGa3k?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxNdzFmN0lXSFM2WF8tMW9CWXJTTVd6aXItcE9zYTVCeHdCV2lTSFgyV2Q4c0g5SFFCOUN1WHhaVmNsZ0wtUDlDM1VRUktyV0MtNkZ2cTJpdVlteklqdDd4UEYzNDVvY25reWZ3VjlOUG5IU0hKX0Z2Rlk3OUx5WldLeE1mUzJLTWJhcnNld2RjYnlLYWw4SzltdXFZWDV6anBrdE9oVEYtOXYzVkNFZjVVZQ?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNMmNnX2s3aHkzOWt0S1poV3ExdG01aUFGdTVFdXNRdUV6NlJxZkl1aTA5MGo2V1BraUtySl9YZHdzOHJwUTlWSzRkNGFNbzdHbzF1MjJLYkhwbTgyaFlGNkgwaWJodzE0aFFoUHU5LTdhOUVBbUdzeXZKRzVhV0ljUzF0a2hTS21lMDdBejN3?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxOd1UzS01WRGZDM0otSzZPYlVOemMyZkRVY2ZGTTB3bjdTYmQwUE82TWhiSVBNZTgtaU1VT1NpbkxrYkFxOGVKWjJ3ZFg1djJQRktUZFJueklNLUpDbXVJMkVoaHR2TW92YlR4YmdOTmR2bWwzYXJBcXVEQjBqemZEV1F4bDZjU2ZMSW5yZGZjMm1SelVtU0ZqT0R4SmhrTnhWTFhuUkRGZDliT2pJU09naXdrdHJrMm5UYUFqX0JycUgzZw?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxPd0JNQWdRMGZJSXVhMVYybG1fcjdCM3pWRkNBb2k2enQwT2hNOVV2U2g5UXlCSUNqUWVMMHp6N3I4MWpvV3NYYUNGNjRPZmlFVno2YWkyVGM1bjlWeEZhOU15NHZuOXkwbk5JRWJ3TzV2NjktYjRlZGlRMmtmR2lDZ01hUDVPVTNRM3c?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPMFNWd3hhS2x0SDV2RkhoVnphNEVQUEUxQU1kTVI2SmFFU3BRZ0I3azBhc0xXTVc5UHFBS2QwTHA1YThoUjhybURpaE1IcW05UmE0MWd2eFBfWjRXb1RaTEhLYnJoZURXN3VEOVE1OG1YdV9ocHJsS0NtZG5lNnJKWjhPbk5ZY2Q5LV9rYzV0bTJtcU4zaE5pNkRNX2tTZ0Vz?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxORDQ5N0w4dW43X1RQOGZLekJIbEtaUms5SFdwVDRvWnNhVmk3MHJOaGJuWEk0MDZUUHVNb0hRdlBkWFpJeTNsTUdGTnc3MFpab3h6eW9nRTlmcVQtSGpNMHBYX2J2bzhvRVBGMUc1SlNVaU81NGphNTZIcHFBdzhDYy1VNmtUdTRpRlhVYg?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
