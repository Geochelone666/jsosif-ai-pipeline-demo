# GOOGL Intelligence Report

- ticker: **GOOGL**
- Report as_of: **2026-12-24**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/GOOGL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/GOOGL/key-statistics/
- AI analysis snapshot as_of: **2026-12-24**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-25T04:41:01.555703+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 3, 'ai': 10, 'unknown': 0, 'irrelevant': 12})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261224T044910Z-2ea5d964/GOOGL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 11 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 28.0%; oldest publication 2026-12-17

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 292.9100 |
| Return 1D (%) | 1.2059 |
| Return 1W (%) | 4.6406 |
| Return 1M (%) | 5.0478 |
| Return YTD (%) | -6.1641 |
| Return 1Y (%) | -6.4898 |
| Annualized volatility (%) | 34.9267 |
| Beta vs SPY | 1.2546 |
| Max drawdown (%) | -34.6534 |
| Sharpe (rf=0) | -0.0182 |
| Downside deviation (rf=0, %) | 24.4581 |
| Sortino (rf=0) | -0.0260 |
| Historical VaR 95% (1D, %) | 3.2946 |
| Historical ES 95% (1D, %) | 4.8678 |
| Correlation vs SPY | 0.5695 |
| Tracking error vs SPY (%) | 28.9924 |
| P/E (trailing) | 15.15 |
| P/B | 5.46 |
| EV/EBITDA | 18.89 |
| Revenue growth (%) | 24.70 |
| Forward P/E (estimate) | 19.02 |
| Gross margin (%) | 60.86 |
| Operating margin (%) | 33.32 |
| Return on equity (%) | 44.29 |
| Free cash flow yield (%) | -0.03 |
| MA50 | 292.4584 |
| Close vs MA50 (%) | 0.1544 |
| MA200 | 333.4577 |
| Close vs MA200 (%) | -12.1598 |
| RSI (14, Wilder) | 56.0188 |
| MACD (12,26) | -1.2483 |
| MACD signal (9) | -4.2673 |
| MACD histogram | 3.0190 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'GOOGL': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 292.9100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.2059 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.6406 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 5.0478 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -6.1641 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -6.4898 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.9267 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 24.4581 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0260 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2946 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.8678 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5695 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 28.9924 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2546 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.6534 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0182 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 19.0221 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 60.8570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 33.3210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 44.2860 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: -0.0323 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.1531 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 56.0188 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 3.0190 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.1544 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -12.1598 -> Clearly below the moving-average trend level.

## TAILWINDS

### Alphabet (GOOGL) Outpaces Stock Market Gains: What You Should Know
- Summary: Alphabet (GOOGL) Outpaces Stock Market Gains: What You Should Know
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOd2VWYUpnSUpUYWt2MjhBeGQwZkNrT1JEcktUYnpYdnJTbGtlRk5Rdy12bWZRekZlWnNfQmVnbGc3V1NTaDR3dHI1VUdDYkJ4RElxbDc2OHNzQklBdkxQMVBuUVB5ZGx6cHRLakZuWThxV0hGWmZtV2pveGtwcWNUMWxuTHN3WXVXbTc2QTg5MzB5U0Nna05aNlItUVphTTNpV1RB?oc=5>

### Alphabet Stock Is Back Near GF Value After a 10.5% Four-Day Rally
- Summary: Alphabet Stock Is Back Near GF Value After a 10.5% Four-Day Rally
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQeGZTdXU2UWFlQkFKalN3ckp2X3pndkRUUWJTS3k4WXFadmlXTnFTZGc2QkFNeWZ2WEtZYjJGUHFYdVdabC1pZEVodzhva0RKRTFkT05Va1AzWlExeDFLdUpFc0Y5YXI0NXhSVFBnVFVMYnBCZF81QjNjQjg1M0NRbWJwemlMY2V3azdpcndLNlhuVkVIU1NZ?oc=5>

### Stock Market Today, Dec. 21: Google Parent Alphabet Rises on Praise for Gemini Helium AI Model
- Summary: Alphabet's stock gains as market praises its Gemini Helium AI model.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi5wFBVV95cUxPTjJBYlUyV3JQZjBXS1A5WVNpRzkwd1NkVVBYRS1KSGJjaTF0cU5DbFFGaWVIVW1CNWpOVHhseXNfTDFkaEF0WFBLYU5fVF9OZTJJakV6a3RzVWtwYWlXSzN5UElCajR2YXh4cmlKSnV4Y2t1M1hSRXQ3WFVQbzNNSllsV3V1UU1TZkFXSmRCRUlaRFRtNmlUbldXWEtUbk8yQkNvdWlmYklZMkZQTThCN2c2X0YtUFpvcEVDaHh4N01rSm1Wd2RRUEJJUTAwVlRFb2pQaHpCRkpUb3I3SVUxYTZVRWM5b28?oc=5>

### Alphabet (GOOGL) Stock Could Be Undervalued After $1 Billion FTC Settlement
- Summary: Potential undervaluation after FTC settlement may boost investor confidence.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNT0t2ZjYxUkJQZ2lSYWJNTjltTWo1LUZSSENnU25BU0xHUzdPUy0xZDdVeFFZcm9kcVpmVjBBZVFJSndfTVhrLXZNQ2xUZnFKdHdpeXRudHpvb2M0UVFnaTJyNVJfbmc2d2V3YTB1MXd4cDdCenFtT25DX3FRWXFPdThpVkFfbU9PZW53Wl95aVlYdkY2ZzhUaUU3Mm9sRnRvd0FnV2FB?oc=5>

## HEADWINDS

### Google Stock Suffers Worst Crash in 22 Years. What Happened?
- Summary: Google Stock Suffers Worst Crash in 22 Years. What Happened?
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTFBIdFFVS21ocVJ4OE8yV25ZdThWM18xdmNUS0U3MTZVMFVsMzNWOG52N25oRHlxenpLMFVON19ZdS1NRVZYY3I4S21zSS1VbWZOam9LM1A0RjVFN3NMcXFoeHJsVW5xY0p1RzJINkN3NTBmWmIzb1J2NGNR?oc=5>

### Alphabet Just Lost Another AI Safety Engineer. What That Really Means for GOOGL Stock.
- Summary: Loss of an AI safety engineer may hinder Alphabet’s AI development.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxQUUYtekViRWExX2ZIUkdJTHNqU3pfODRuNGctYVBxUk9RSDZlZDg2MVg3Y2Uxc19YUnVNdHEwX0J3VDFZUHRVaDhNWnhNeGpJMWNmR3lhS0Zpd1JLVm5MZVo0d2F5Yk11VWtVNGtKS25RVWJmVUk1c3V6Q1VnTDg3bmszMG1DQi1uMjk0SFMyT0t3Z3liTXRFVXlsaXE0THlfOGhFTGd1bGUzZjdSa2dWVVd6QWtpZjQ3eDdtTWRtQ0JNak5EbzlJ?oc=5>

## CATALYSTS

### Is Alphabet Stock a Buy After Google's Gemini Tied Claude Opus on an AI Test at About a Third of the Cost?
- Summary: Gemini’s AI test success suggests strong product performance.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxNZE1xLThVNWlLdHF2Sk04OTNRYWdQbHRJaXYxU1RNMjFrM0dQY1I5OFllOTgxSHNxVGNKSjYxMzVkeHlnRHR5MF9LOTF1YWF4YnRZTUI2WWhLaE1IQ2N1Ukhid0lwRk56cTRacHFNVGlRc29TVktVTmNMTDlTcW9IV0hxNXVycGlLTk9wc1BOSDJyaEFuWGFEN2UxN1NReTR2MDc3RzR2ZEh4SVFPMTdzTEg0bw?oc=5>

### Alphabet: With Stock Down And Fair Value Up, I'm Back On Board With This Strategy (Rating Upgrade)
- Summary: Analyst upgrades rating, citing undervaluation and strategy confidence, potentially boosting investor sentiment.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPX0Q2X1JNc0JXZGtSV0xiRXV5Und6VG54UmFYMGJlNHN1U2FQNWhLNTczVV9fSUhWMU1JMmdxenhwQUNPTVRTX3EzWmU2YTY0YVZSdTlvNVNlQVRoVTNXdnRkS3Y1R2Q1SjZVRlIzTTFHZUVoVFpaTXRMWmF5NVZETFBGNkJmVzR5Vndlc3F1VkZKTVhsTnc3dzFjaTRnN0NiVkJwR1pqOVlCWC1STjJPRWt6cDduY0s4VXU1VC1qSEY?oc=5>

### Wall Street Is Piling Into Alphabet Stock: Up 10.5% in 4 Days on Gemini Helium
- Summary: Alphabet shares surged 10.5% over four days, driven by investor enthusiasm on Gemini Helium platform.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxPeFN0eEJCbld2UjU3bE5RRHdmRTBRQ2lOVEdqSm1fWFNpaWxVVU5oZnNhb0N4N01IQmRVcUowcTlrYmNFTm9zZENrbl8wUm1MUDkybGJVWld6a0FpM0p2dnpKQWRWQVRWYmlfanlldG1jMExUdTBfejJKNk1BUGJvTWhmaW1CaDc3S0luVjhaQS0xd2NZSmxkakljRG51RldEb0ZNRlJhN0dybk52cWJ0a2pQOXBJVGVnZDFzMA?oc=5>

### Alphabet Just Changed AI Forever (NASDAQ:GOOG)
- Summary: New AI breakthrough positions Alphabet ahead of competitors.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMifkFVX3lxTFBNVTloaUVFMFBlQWh2UWc1TWhnNm4wTFIwQUdvMFJ3S1FySTVUSUt1ZWx0LWRhcHgzWkJWMUZYQU54WEV0MGN6SXljLS1IaDd0a0pyNXN4aDZySG54Wjd1QXk2VHJHMlhNeURYcWZuSE5BU2p3VmFyQXNEbFBYZw?oc=5>

### Alphabet: Buy The Pullback Despite The $1 Trillion Elephant (Rating Upgrade)
- Summary: Analyst upgrades Alphabet, recommending buy amid market pullback, citing strong fundamentals and growth prospects.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNYThuVGs4VUxPV1l5RmFodHlJT1cwQlkwRTlibmJGZnp2NTYzX09keEJOenRmM2tIZDU5U242SDVvU2lRZG9LdjQzMi14U0dLYTlVQjItdDBLN21WampFN2dFdGtvb3dxTzZjQnpqbnRQNjBIQWRBcklPSm84eHdtZDVYcERKdmJlaTJiOHJHTEdhaXpiMXJNem1tVnJfbmM?oc=5>

### Dan Ives Sees 38% Upside for Alphabet Stock on AI Chip Growth
- Summary: Dan Ives projects significant upside for Alphabet, driven by AI chip expansion and related revenue growth.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxPU1ZuWnZPcy1QczhKSEJ0RVZMbTBfTG1ZSHU3SGFCZ2NFTTl1WVdtRFJ0OFNuYnB3aHJJT3NlQzlveEdFQWxKXzFtME1PZmlhcnJ3TmJQd3VmMlNUM09WMkdDWFVPbWdOaTNFZ2xHalpYWmdMRXZ2bHFydW54MGJYcDZJeVFJMXVpbHJJZjlyZXc?oc=5>

### Dan Ives' Bold Google Stock Forecast Hinges on Two Bets
- Summary: Ives' forecast relies on two key bets: AI chip growth and broader AI adoption, underpinning bullish outlook.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPV29FSW1EeU84amZjejd5QjRvZjY5bVU5TVVvbmwyMHp1M2c1QUp2aWk5NWhLdXRSUlpFMVNHOHpsd2M3OFZRZUt5VVFENnZsNjhIcTRobUhWTUJNQUpBdUlBOTI5dl93cEhUeC1IaGoxUHdneTNBRzhmLWxBUGtYY1haNXRYLU51cWNEVVNoM2RYWTNG?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **GOOGL** | **15.15** | **5.46** | **18.89** | **24.70** | **3,601,035,427,840.00 USD** | **-6.49** |
| META | 25.14 | 6.91 | 16.49 | 26.10 | 1,883,668,611,072.00 USD | 10.76 |
| MSFT | 24.35 | 7.37 | 17.18 | 18.80 | 3,465,285,206,016.00 USD | -3.59 |
| AMZN | 22.20 | 4.83 | 17.18 | 12.10 | 2,965,070,413,824.00 USD | 18.00 |

Peers fetched as_of: 2026-12-24; GOOGL reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-24

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-29
- Revenue (latest available single quarter): 127,577,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 26,468,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1652044/000165204426000084/goog-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiowFBVV95cUxOd2VWYUpnSUpUYWt2MjhBeGQwZkNrT1JEcktUYnpYdnJTbGtlRk5Rdy12bWZRekZlWnNfQmVnbGc3V1NTaDR3dHI1VUdDYkJ4RElxbDc2OHNzQklBdkxQMVBuUVB5ZGx6cHRLakZuWThxV0hGWmZtV2pveGtwcWNUMWxuTHN3WXVXbTc2QTg5MzB5U0Nna05aNlItUVphTTNpV1RB?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQeGZTdXU2UWFlQkFKalN3ckp2X3pndkRUUWJTS3k4WXFadmlXTnFTZGc2QkFNeWZ2WEtZYjJGUHFYdVdabC1pZEVodzhva0RKRTFkT05Va1AzWlExeDFLdUpFc0Y5YXI0NXhSVFBnVFVMYnBCZF81QjNjQjg1M0NRbWJwemlMY2V3azdpcndLNlhuVkVIU1NZ?oc=5
- https://news.google.com/rss/articles/CBMi5wFBVV95cUxPTjJBYlUyV3JQZjBXS1A5WVNpRzkwd1NkVVBYRS1KSGJjaTF0cU5DbFFGaWVIVW1CNWpOVHhseXNfTDFkaEF0WFBLYU5fVF9OZTJJakV6a3RzVWtwYWlXSzN5UElCajR2YXh4cmlKSnV4Y2t1M1hSRXQ3WFVQbzNNSllsV3V1UU1TZkFXSmRCRUlaRFRtNmlUbldXWEtUbk8yQkNvdWlmYklZMkZQTThCN2c2X0YtUFpvcEVDaHh4N01rSm1Wd2RRUEJJUTAwVlRFb2pQaHpCRkpUb3I3SVUxYTZVRWM5b28?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNT0t2ZjYxUkJQZ2lSYWJNTjltTWo1LUZSSENnU25BU0xHUzdPUy0xZDdVeFFZcm9kcVpmVjBBZVFJSndfTVhrLXZNQ2xUZnFKdHdpeXRudHpvb2M0UVFnaTJyNVJfbmc2d2V3YTB1MXd4cDdCenFtT25DX3FRWXFPdThpVkFfbU9PZW53Wl95aVlYdkY2ZzhUaUU3Mm9sRnRvd0FnV2FB?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTFBIdFFVS21ocVJ4OE8yV25ZdThWM18xdmNUS0U3MTZVMFVsMzNWOG52N25oRHlxenpLMFVON19ZdS1NRVZYY3I4S21zSS1VbWZOam9LM1A0RjVFN3NMcXFoeHJsVW5xY0p1RzJINkN3NTBmWmIzb1J2NGNR?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxQUUYtekViRWExX2ZIUkdJTHNqU3pfODRuNGctYVBxUk9RSDZlZDg2MVg3Y2Uxc19YUnVNdHEwX0J3VDFZUHRVaDhNWnhNeGpJMWNmR3lhS0Zpd1JLVm5MZVo0d2F5Yk11VWtVNGtKS25RVWJmVUk1c3V6Q1VnTDg3bmszMG1DQi1uMjk0SFMyT0t3Z3liTXRFVXlsaXE0THlfOGhFTGd1bGUzZjdSa2dWVVd6QWtpZjQ3eDdtTWRtQ0JNak5EbzlJ?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxNZE1xLThVNWlLdHF2Sk04OTNRYWdQbHRJaXYxU1RNMjFrM0dQY1I5OFllOTgxSHNxVGNKSjYxMzVkeHlnRHR5MF9LOTF1YWF4YnRZTUI2WWhLaE1IQ2N1Ukhid0lwRk56cTRacHFNVGlRc29TVktVTmNMTDlTcW9IV0hxNXVycGlLTk9wc1BOSDJyaEFuWGFEN2UxN1NReTR2MDc3RzR2ZEh4SVFPMTdzTEg0bw?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPX0Q2X1JNc0JXZGtSV0xiRXV5Und6VG54UmFYMGJlNHN1U2FQNWhLNTczVV9fSUhWMU1JMmdxenhwQUNPTVRTX3EzWmU2YTY0YVZSdTlvNVNlQVRoVTNXdnRkS3Y1R2Q1SjZVRlIzTTFHZUVoVFpaTXRMWmF5NVZETFBGNkJmVzR5Vndlc3F1VkZKTVhsTnc3dzFjaTRnN0NiVkJwR1pqOVlCWC1STjJPRWt6cDduY0s4VXU1VC1qSEY?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxPeFN0eEJCbld2UjU3bE5RRHdmRTBRQ2lOVEdqSm1fWFNpaWxVVU5oZnNhb0N4N01IQmRVcUowcTlrYmNFTm9zZENrbl8wUm1MUDkybGJVWld6a0FpM0p2dnpKQWRWQVRWYmlfanlldG1jMExUdTBfejJKNk1BUGJvTWhmaW1CaDc3S0luVjhaQS0xd2NZSmxkakljRG51RldEb0ZNRlJhN0dybk52cWJ0a2pQOXBJVGVnZDFzMA?oc=5
- https://news.google.com/rss/articles/CBMifkFVX3lxTFBNVTloaUVFMFBlQWh2UWc1TWhnNm4wTFIwQUdvMFJ3S1FySTVUSUt1ZWx0LWRhcHgzWkJWMUZYQU54WEV0MGN6SXljLS1IaDd0a0pyNXN4aDZySG54Wjd1QXk2VHJHMlhNeURYcWZuSE5BU2p3VmFyQXNEbFBYZw?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNYThuVGs4VUxPV1l5RmFodHlJT1cwQlkwRTlibmJGZnp2NTYzX09keEJOenRmM2tIZDU5U242SDVvU2lRZG9LdjQzMi14U0dLYTlVQjItdDBLN21WampFN2dFdGtvb3dxTzZjQnpqbnRQNjBIQWRBcklPSm84eHdtZDVYcERKdmJlaTJiOHJHTEdhaXpiMXJNem1tVnJfbmM?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPU1ZuWnZPcy1QczhKSEJ0RVZMbTBfTG1ZSHU3SGFCZ2NFTTl1WVdtRFJ0OFNuYnB3aHJJT3NlQzlveEdFQWxKXzFtME1PZmlhcnJ3TmJQd3VmMlNUM09WMkdDWFVPbWdOaTNFZ2xHalpYWmdMRXZ2bHFydW54MGJYcDZJeVFJMXVpbHJJZjlyZXc?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPV29FSW1EeU84amZjejd5QjRvZjY5bVU5TVVvbmwyMHp1M2c1QUp2aWk5NWhLdXRSUlpFMVNHOHpsd2M3OFZRZUt5VVFENnZsNjhIcTRobUhWTUJNQUpBdUlBOTI5dl93cEhUeC1IaGoxUHdneTNBRzhmLWxBUGtYY1haNXRYLU51cWNEVVNoM2RYWTNG?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
