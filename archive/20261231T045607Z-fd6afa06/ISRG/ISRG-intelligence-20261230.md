# ISRG Intelligence Report

- ticker: **ISRG**
- Report as_of: **2026-12-30**
- Market data as_of: **2026-12-30**
- Quant sources: https://finance.yahoo.com/quote/ISRG/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ISRG/key-statistics/
- AI analysis snapshot as_of: **2026-12-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-31T05:05:26.131496+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 8, 'rule': 0, 'ai': 4, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261230T045225Z-df65c834/ISRG** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 2}
- RSS source audit (metadata only, not article fact-checking): 8 unique headlines; 6 named publishers; 0 exact duplicates; 8 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 429.7600 |
| Return 1D (%) | -0.6312 |
| Return 1W (%) | -1.4312 |
| Return 1M (%) | 0.2169 |
| Return YTD (%) | -24.1189 |
| Return 1Y (%) | -24.9498 |
| Annualized volatility (%) | 36.4968 |
| Beta vs SPY | 0.8497 |
| Max drawdown (%) | -43.9960 |
| Sharpe (rf=0) | -0.6052 |
| Downside deviation (rf=0, %) | 27.0937 |
| Sortino (rf=0) | -0.8153 |
| Historical VaR 95% (1D, %) | 3.3733 |
| Historical ES 95% (1D, %) | 5.1883 |
| Correlation vs SPY | 0.3697 |
| Tracking error vs SPY (%) | 33.9946 |
| P/E (trailing) | 51.97 |
| P/B | 9.32 |
| EV/EBITDA | 32.45 |
| Revenue growth (%) | 21.70 |
| Forward P/E (estimate) | 34.45 |
| Gross margin (%) | 66.64 |
| Operating margin (%) | 31.70 |
| Return on equity (%) | 17.93 |
| Free cash flow yield (%) | 2.31 |
| MA50 | 431.0878 |
| Close vs MA50 (%) | -0.3080 |
| MA200 | 418.3028 |
| Close vs MA200 (%) | 2.7390 |
| RSI (14, Wilder) | 53.3389 |
| MACD (12,26) | 2.3421 |
| MACD signal (9) | -0.4728 |
| MACD histogram | 2.8149 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ISRG': 313, 'SPY': 313}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 429.7600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.6312 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.4312 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.2169 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -24.1189 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -24.9498 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 36.4968 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 27.0937 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.8153 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.3733 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.1883 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3697 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 33.9946 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.8497 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -43.9960 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.6052 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 34.4468 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 66.6420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.7020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 17.9320 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.3056 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 51.9661 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 53.3389 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.8149 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.3080 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 2.7390 -> Slightly above the moving-average trend level.

## TAILWINDS

### Intuitive Surgical (ISRG), Why Is It Drawing Fresh Attention Now?
- Summary: Intuitive Surgical gains renewed investor interest, prompting analysis of its growth prospects and market position.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxPOTVIQ0Zhb21PdG0xbFhLQ194RlpFZENDUzFCajFkX1E3Q2JoLV9iWUFQdGlWNUlKWWpvTmFLNlFGdWNvbm95RmE4SW1RNUc4LXh0ekRpUzJNY3ljRHFkazRzUDR3RGdxNUNjc2F4YUV4SFltZkVMSWU4cHhDLUgzdEQwSzkzUHg5cHEyZFV3ZTFTb1N2YnYybk8tVk5iSjNnSWc?oc=5>

## HEADWINDS

### ISRG Faces ASC Competition: Can Its Ecosystem Protect Market Leadership?
- Summary: Intuitive Surgical faces competition from ambulatory surgery centers, potentially threatening its market dominance.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPU28tb2hzaVVHR3lrUzAxNHY0WDk0bFIwYkdHNEkxSnBrUlZEeFQzRlR1OTZFLS1wRXVVT3pWNmZ6LWtjWUp1UjdjXzZTci15RDgwbUx2V1A3eGl1MG1TWWtkQzNzUWlvME51X3ZZTC1VOWc5UmNOVDI3eXNrbkF4ZFFCYU9GV0IzaGk2N2JyVmVxTVYweExnSXNHa2RFWVU3ZjBudw?oc=5>

### Intuitive Surgical (ISRG) Is Facing Rising ASC Robotics Competition
- Summary: Rising competition from ASC robotics could erode Intuitive Surgical's market share.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxOMm1jM1hqOTZCeGNYdm5WeVdDaktoVzRLU2Jtbm9fc2FnTVNVSXhxMVI3MDZidEtIRDVNZ3NBUGZvaUd2bmNIaHlDSnlTVllaNFo5Ulo1YzdjX3JMbnNEVDBfN045cjFmdG5zNzUtZ2U0aUVFT2lHNkFJQmZwZDZXR2FRYTNXZDNWZzZvaGczOGpRTTBXVnFTeVhpdE45OWJyU1p4UnJ0TmNsZVlybXdnUy1mQ3JjSldSeEZVWDJiUFZlUy03aHQwMnNhTE56T2t6Q3BmbGZB0gHbAUFVX3lxTE1yTDFPNFVhQjBIZUVocm1RYjdrc0NtZmMtQm02ME1LdjVPS3VReHN0U3FfWUtnYWQxTkpYVXU3UE85ZjQ3T29FUXpQRENCWFFnS0p0ajRvMnRla0lzWjh2TUpTckU5RXRpc05rSjZyNkVjMm01cVVnamJ5dDQ4cXZ3QTVyaGNJYzVDZUIwT3VZZ092dG1vbU9VTDh0NGV6aHVxVXU5bnF1bDRDcmJOUEV3dnRXQ016REg2Z2JDMVVpNElGUDAzQUZzVXZYemY5LTNkR0d4VlBsMEpGNA?oc=5>

## CATALYSTS

No items in this run

## RISKS

### How Investors May Respond To Intuitive Surgical (ISRG) Growth Outlook And Litigation Risk
- Summary: Investors may react negatively to growth outlook amid litigation risk for Intuitive Surgical.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTFAybTJmZFkyTHhhMmZhMVR5aDRLWnNQWEt2a0NBRVVuYlBKMFRmQ0RkVXVSTFR6RkdTRzh4SEl2NnNTRU1Ma2pPQmpnb1FwblI4dHlWSm1yRXM?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ISRG** | **51.97** | **9.32** | **32.45** | **21.70** | **148,973,600,768.00 USD** | **-24.95** |
| MDT | 18.02 | 2.41 | 13.03 | 4.50 | 114,042,503,168.00 USD | -0.56 |
| SYK | 31.96 | 4.75 | 16.44 | 7.60 | 111,321,669,632.00 USD | -16.51 |
| BSX | 19.13 | 2.56 | 13.88 | 1.40 | 65,704,628,224.00 USD | -52.79 |

Peers fetched as_of: 2026-12-30; ISRG reuses existing data (market data as_of: 2026-12-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 3,048,700,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 522,800,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1035267/000103526726000071/isrg-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiogFBVV95cUxPOTVIQ0Zhb21PdG0xbFhLQ194RlpFZENDUzFCajFkX1E3Q2JoLV9iWUFQdGlWNUlKWWpvTmFLNlFGdWNvbm95RmE4SW1RNUc4LXh0ekRpUzJNY3ljRHFkazRzUDR3RGdxNUNjc2F4YUV4SFltZkVMSWU4cHhDLUgzdEQwSzkzUHg5cHEyZFV3ZTFTb1N2YnYybk8tVk5iSjNnSWc?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPU28tb2hzaVVHR3lrUzAxNHY0WDk0bFIwYkdHNEkxSnBrUlZEeFQzRlR1OTZFLS1wRXVVT3pWNmZ6LWtjWUp1UjdjXzZTci15RDgwbUx2V1A3eGl1MG1TWWtkQzNzUWlvME51X3ZZTC1VOWc5UmNOVDI3eXNrbkF4ZFFCYU9GV0IzaGk2N2JyVmVxTVYweExnSXNHa2RFWVU3ZjBudw?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxOMm1jM1hqOTZCeGNYdm5WeVdDaktoVzRLU2Jtbm9fc2FnTVNVSXhxMVI3MDZidEtIRDVNZ3NBUGZvaUd2bmNIaHlDSnlTVllaNFo5Ulo1YzdjX3JMbnNEVDBfN045cjFmdG5zNzUtZ2U0aUVFT2lHNkFJQmZwZDZXR2FRYTNXZDNWZzZvaGczOGpRTTBXVnFTeVhpdE45OWJyU1p4UnJ0TmNsZVlybXdnUy1mQ3JjSldSeEZVWDJiUFZlUy03aHQwMnNhTE56T2t6Q3BmbGZB0gHbAUFVX3lxTE1yTDFPNFVhQjBIZUVocm1RYjdrc0NtZmMtQm02ME1LdjVPS3VReHN0U3FfWUtnYWQxTkpYVXU3UE85ZjQ3T29FUXpQRENCWFFnS0p0ajRvMnRla0lzWjh2TUpTckU5RXRpc05rSjZyNkVjMm01cVVnamJ5dDQ4cXZ3QTVyaGNJYzVDZUIwT3VZZ092dG1vbU9VTDh0NGV6aHVxVXU5bnF1bDRDcmJOUEV3dnRXQ016REg2Z2JDMVVpNElGUDAzQUZzVXZYemY5LTNkR0d4VlBsMEpGNA?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTFAybTJmZFkyTHhhMmZhMVR5aDRLWnNQWEt2a0NBRVVuYlBKMFRmQ0RkVXVSTFR6RkdTRzh4SEl2NnNTRU1Ma2pPQmpnb1FwblI4dHlWSm1yRXM?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
