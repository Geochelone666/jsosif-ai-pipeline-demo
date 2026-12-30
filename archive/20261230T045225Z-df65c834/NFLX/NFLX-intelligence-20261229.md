# NFLX Intelligence Report

- ticker: **NFLX**
- Report as_of: **2026-12-29**
- Market data as_of: **2026-12-29**
- Quant sources: https://finance.yahoo.com/quote/NFLX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NFLX/key-statistics/
- AI analysis snapshot as_of: **2026-12-29**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-30T05:14:54.329580+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 2, 'ai': 12, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261229T055141Z-13bf21da/NFLX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'positive_sentiment_in_headwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 11 named publishers; 0 exact duplicates; 21 HTTPS source links; largest publisher share 23.81%; oldest publication 2026-12-22

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 63.0300 |
| Return 1D (%) | -2.4303 |
| Return 1W (%) | -0.2690 |
| Return 1M (%) | 3.4466 |
| Return YTD (%) | -32.7752 |
| Return 1Y (%) | -33.0536 |
| Annualized volatility (%) | 35.9762 |
| Beta vs SPY | 0.4290 |
| Max drawdown (%) | -47.3699 |
| Sharpe (rf=0) | -0.9407 |
| Downside deviation (rf=0, %) | 25.7345 |
| Sortino (rf=0) | -1.3150 |
| Historical VaR 95% (1D, %) | 3.2526 |
| Historical ES 95% (1D, %) | 4.9209 |
| Correlation vs SPY | 0.1891 |
| Tracking error vs SPY (%) | 36.4690 |
| P/E (trailing) | 18.22 |
| P/B | 8.84 |
| EV/EBITDA | 16.80 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 16.77 |
| Gross margin (%) | 50.69 |
| Operating margin (%) | 31.30 |
| Return on equity (%) | 53.46 |
| Free cash flow yield (%) | 9.84 |
| MA50 | 62.0826 |
| Close vs MA50 (%) | 1.5260 |
| MA200 | 76.6593 |
| Close vs MA200 (%) | -17.7791 |
| RSI (14, Wilder) | 53.6167 |
| MACD (12,26) | 0.6323 |
| MACD signal (9) | -0.0002 |
| MACD histogram | 0.6325 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NFLX': 312, 'SPY': 312}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 63.0300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.4303 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.2690 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 3.4466 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -32.7752 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -33.0536 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.9762 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 25.7345 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.3150 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2526 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.9209 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1891 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.4690 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4290 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -47.3699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.9407 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.7704 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 50.6850 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.2960 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 53.4630 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 9.8430 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 18.2168 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 53.6167 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.6325 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.5260 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -17.7791 -> Clearly below the moving-average trend level.

## TAILWINDS

### Netflix Stock Rides A 7-Day Winning Streak To A 12% Gain
- Summary: Netflix Stock Rides A 7-Day Winning Streak To A 12% Gain
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxNMTBhcjdiYm9nOU9lYlByZ0xlajIzTjR3VUhoMlNSR0NOdGI2MFJDZEFnUV9oVVo1SkpkU2FfcjNKckdYQlN0NThjUVJPTlNaOHpXRHpuSlJ0ODJDWlZPVTNaU1prTnNCOTlwQlZkWEV3bWY2N1VSazFfbElpUDlsa2c0ZmcwcTlISktFR3kyVUNJUmNocnVIZjFmZ1NqN1VzNko2eWhFdTg1ZmxJemJnZ0RGUk8yZFU?oc=5>

### 6 Green Days In A Row: Netflix Stock Is Up 11%
- Summary: Netflix shares rose 11% over six consecutive days, indicating strong short‑term momentum.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxPYmNYcUlWaHExNnhmWjRVY0xFZG82TnNneC0zbkJpQWpGemFLaG9ZTHlZSVAzQ2FfNWY1cl9KRU1QSGNZYU1mM0Y5bFcwbG03cTV1SkhOVE5zZ2FxaWp1UjZxVkM1VGsxNHZmblgzR3pjRlZGUGJfWjk2UElNaUlwMmltbHBRS1FOcERaaWF5YUY1dGFJN1JCSEFGeDJnWWJZb2tmRzVWRUo?oc=5>

### Netflix (NFLX) Stock Could Trade Below Fair Value As 32% Gain Holds
- Summary: Despite a 32% gain, some analysts believe Netflix may still be undervalued, hinting at potential upside.
- Date: 2026-12-24 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPbWhTbnBGUXBSU0NXeXlaYmhCUE96VkU4XzF6TjAzVl80UXhKUDllOXBxbGtSWmttRnZTSWdVZ1ItQkxITVRMYTVoWFJNTWRhdzN5b2JSbDJlM0M5MTZPZzZCMTVwTXpBZ2JRcWwwa1IzVW5MRFZfdGxzd3liMmVxRHFhZ20yanV6ZV93dkJFaVd1LTByVXg3ZjlVWGVqMjlpcGNSZ0dJTGVYTEtWTjRGcDlEb3BuSlZuOFVIUTdVRzc?oc=5>

### Netflix: The Streaming Race Is Entering Its Appointment TV Era
- Summary: Industry shift toward appointment TV could boost Netflix’s content strategy.
- Date: 2026-12-29 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNb1ZuUm9kc1hyYlo3LTRJTEpPTmlkREhCcEhuQ1BIeW91TU5mcVlDMUZtbEoxYXFTaHRsS0dXVkJwSFduZnJSWjlua3VMeHRVbzI5ZEhCSUFPamRlNGJUMFk4NHdCajNtN25uUl90Y0RmS2o3Ym1oR0ZkWFRGMjJnSFhSNUphVTg5cEQ5XzBWeTY3QVdNTjJBaWszMVFWNzlTelR5MQ?oc=5>

### Prediction: Netflix Could Be the Next Big Stock Market Winner in 2027
- Summary: Positive outlook predicting Netflix as a future market leader.
- Date: 2026-12-23 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQcmNFblhHdWVELXppWkZiZXhENlNkMjM5eW0yOXYyWVpjMThFcjVxSEZwREVLbzduYjZTSlhseDJnbVZmX1ZOeVd5MGFScC0zVXZHRVduWlBxaEF4czI2ZWxqdjhoQmY2UUpKcDRRdXFMM0pnYmYwSDc3YjkzUHhPMWljMGNOZjktUFdZenEwSlZNUkRvWTN1TUhYWGN6anA4cEg3NFpnMU1Ca1VEbmJiaUtn?oc=5>

## HEADWINDS

### Netflix Stock Fell 33% in 2026. Is It Finally a Buy?
- Summary: Netflix Stock Fell 33% in 2026. Is It Finally a Buy?
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxQaDU5NE0xMHFnTVdOVGdfdWYzekcwYnlLMlVoRGFZYW9BSUtpUWpScjFaWnkzMGRnZTBkTl9IUmdlVENqdmdxQkhvNkFZRVViRFNlc1dqSEJGWC0yRHo3RzZKd2t1MFp5Vk5SMXZfaWdMTUJXRk9uVTdzejI4OUdRV01zZFVFRWhtVk9PNFJBLUNvLWZMMXc?oc=5>

### Michael Burry flags Netflix growth concerns; favors Broadcom amid Nvidia woes (NFLX)
- Summary: Analyst warns of Netflix growth concerns.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQaFEwMW9HdWs0RGFxY1JUVE5jVjROMjFDaXFMVmpQbWJZRlpRNzA5ZUFzWW55M0FtSGZnRDFJYzVJQkh2NmFKblVLLWhkYk85MklXLWtxRmk0d2toTVBxLWY2ZzJJMGo3b0FnYzBpc001LTFDOEt3dDVRY0RoRDFGQlI1YnJXaVZyNl8zWFhWSWg4c0VRbS1rQndYMWFDVU9Bd3hzdHFtbXAwcGstT25feFJETl8?oc=5>

### Everything that's gone wrong for Netflix this year
- Summary: Multiple operational and financial setbacks have impacted Netflix’s performance this year.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxPLV9CRHJaR1pBVHV1YUExc011MC1vbWxZNE5aRV9tVUZuUkI5ZXV5YVRPODNtcEk2MU4yQXdmd1ZKOGEtM09GSHRfdmcyUEIxdVE4TDZjQjMtSlZ4azBWTTZmU29tR0xqQXpEWTJLdHpxT2tjazNZaXVOdkktV0NxOTFjVkxiVUplbmZpTEVJdnVyY21yMVhkd3o4b3RaWEF0OHhobWdsdWVtUjlkUWFPMUhrMA?oc=5>

### Can NFLX's Global Growth Strategy Sustain Double-Digit Revenue Gains?
- Summary: Uncertainty about sustaining revenue growth may hinder expansion.
- Date: 2026-12-29 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxNXzRxbTBvTzYwbHp4eW9UMXJiTE05elpzY0M2cG56RUJpQzJMaFlDaThQR0dmR1E3Sm5yLWVUNFBwYmZReWdfSGEzQXB4RGNPTWJhQW0xUDRIa3ZlNWNhN203TGxnN0lPemRYTHFkU2FOU3JkRzNxQWdFS19pRTVvb2xTTDVTbnZidU43Z3ZPY3FWdnluWlladDBVaVZTSHk5dm5UdGJpRkhRRGJKeXFSRW80akY5YmVTWnV1T01KOGdkdw?oc=5>

### Netflix (NFLX) Recently Broke Out Above the 50-Day Moving Average
- Summary: Technical breakout suggests short‑term bullish momentum.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNWm9xb1hGSlV3Q096MHpOeUdLaHc4REpXY3VoZ09DaVdtTF91SGp5UUdySWZ6aVl5ZndhUGxwdHRCWG8zelZ3Mmtadi0zQlhGR0VRaDNCdVN2VVEwMzRGa3FjUS1URzZjRC12OWtLUENDUU9jcW50Y0hsWENIa21fMmhBSng3MFd4SC0wOE5jUll4a1JFbHc?oc=5>

### Netflix (NFLX) Down 1.5%: GF Value $107.16 vs $64.60
- Summary: Recent share decline indicates short‑term weakness.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxPdVBxSDhTWkNHXzVVcm9LY0pnV0RHRlA2QUFXMWJEVFVPNk5pMnFvQXE1a1dySTFHbkY0dWRaa3JXUklkNURTMVRWaUE2c3NZZzBBNnhtMTd6QWZtbnZ2N05WNmxVaDBfQm5uSW1mZTBYU1JJeFNHZnBlZ3g3UDh6RWxxZkhLZmVsRmc?oc=5>

### Netflix Fell 31% Because They “Just Don’t Have the Shows,” per Josh Brown. Time to Buy?
- Summary: Sharp drop attributed to content concerns signals significant downside.
- Date: 2026-12-29 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxNdTl3dlZHNl90QzJYUWxCUDdoYjhFY3pWeDJCQ0NFMmZhdnJvdWlWcVdlOWxtVzJDSWhabWN2dG5nX0otUDJoYTZBdVpRNU1ZQTNvYlpwdzhKU1hUNTNGQkZCVHhibWhNZUdKbTRsQkpCN2pNQkFleUtwM2J6VXhnR1ZLZXRWc2dXNVo5cFhPTTVCUFNwaGhtWkNENWRROUk4LW4tTDRPN3MyUQ?oc=5>

## CATALYSTS

### From Soldier Field to Brazil: Netflix's big sports push (NFLX)
- Summary: Netflix is expanding into sports content, targeting new audiences in Brazil and beyond.
- Date: 2026-12-25 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNZzc3U1hqT085Sl9NTUFlTV85bnNyZUNjWjI5dXFFQmpJeURfZjFQd0dhSVk4dF9oeF9MaE10LXdtV1BJZHN3ZmpJQlh6QmgxRGFVa3cyTncwcWZhSXFQUkhPMDVTQVM4T3lpdWU5YXh0RzZuMGE2LUFobDZ2Z1VKTWZqbjVJcFAzY24wZzFMZS0ycTNQMUE?oc=5>

## RISKS

### Michael Burry Warns Netflix Could Make A 'Big Dumb Deal' After Warner Bros Discovery Setback — Turns Bullish On Broadcom
- Summary: Potential risky acquisition could strain finances.
- Date: 2026-12-26 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQXzdCUkF3dVBkakVNYlRIWTBrM3hZV3BCVFVzM25zckc0bi1BcFRiMmxjRTBFc3RIZE83ejRlSkJRSW1fcWktU0luNFlVakdZLW9EcGRRY0RiM1FRQzZwRkktMmRRUXlpRy1ZS3VZS01lbDZHX3pxQXJRd1VnQS1YcVJMb0hpaUFIWEV2TFV5aWIxTlhPOUhjYmRPWjhoMDQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NFLX** | **18.22** | **8.84** | **16.80** | **11.80** | **258,821,718,016.00 USD** | **-33.05** |
| DIS | 24.07 | 2.11 | 12.40 | 15.50 | 231,438,024,704.00 USD | 20.50 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| CMCSA | 8.71 | 1.06 | 5.29 | -6.10 | 97,688,182,784.00 USD | 3.53 |

Peers fetched as_of: 2026-12-29; NFLX reuses existing data (market data as_of: 2026-12-29); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-29

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 12,874,176,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,663,927,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1065280/000106528026000291/nflx-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMitwFBVV95cUxNMTBhcjdiYm9nOU9lYlByZ0xlajIzTjR3VUhoMlNSR0NOdGI2MFJDZEFnUV9oVVo1SkpkU2FfcjNKckdYQlN0NThjUVJPTlNaOHpXRHpuSlJ0ODJDWlZPVTNaU1prTnNCOTlwQlZkWEV3bWY2N1VSazFfbElpUDlsa2c0ZmcwcTlISktFR3kyVUNJUmNocnVIZjFmZ1NqN1VzNko2eWhFdTg1ZmxJemJnZ0RGUk8yZFU?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPYmNYcUlWaHExNnhmWjRVY0xFZG82TnNneC0zbkJpQWpGemFLaG9ZTHlZSVAzQ2FfNWY1cl9KRU1QSGNZYU1mM0Y5bFcwbG03cTV1SkhOVE5zZ2FxaWp1UjZxVkM1VGsxNHZmblgzR3pjRlZGUGJfWjk2UElNaUlwMmltbHBRS1FOcERaaWF5YUY1dGFJN1JCSEFGeDJnWWJZb2tmRzVWRUo?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPbWhTbnBGUXBSU0NXeXlaYmhCUE96VkU4XzF6TjAzVl80UXhKUDllOXBxbGtSWmttRnZTSWdVZ1ItQkxITVRMYTVoWFJNTWRhdzN5b2JSbDJlM0M5MTZPZzZCMTVwTXpBZ2JRcWwwa1IzVW5MRFZfdGxzd3liMmVxRHFhZ20yanV6ZV93dkJFaVd1LTByVXg3ZjlVWGVqMjlpcGNSZ0dJTGVYTEtWTjRGcDlEb3BuSlZuOFVIUTdVRzc?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNb1ZuUm9kc1hyYlo3LTRJTEpPTmlkREhCcEhuQ1BIeW91TU5mcVlDMUZtbEoxYXFTaHRsS0dXVkJwSFduZnJSWjlua3VMeHRVbzI5ZEhCSUFPamRlNGJUMFk4NHdCajNtN25uUl90Y0RmS2o3Ym1oR0ZkWFRGMjJnSFhSNUphVTg5cEQ5XzBWeTY3QVdNTjJBaWszMVFWNzlTelR5MQ?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQcmNFblhHdWVELXppWkZiZXhENlNkMjM5eW0yOXYyWVpjMThFcjVxSEZwREVLbzduYjZTSlhseDJnbVZmX1ZOeVd5MGFScC0zVXZHRVduWlBxaEF4czI2ZWxqdjhoQmY2UUpKcDRRdXFMM0pnYmYwSDc3YjkzUHhPMWljMGNOZjktUFdZenEwSlZNUkRvWTN1TUhYWGN6anA4cEg3NFpnMU1Ca1VEbmJiaUtn?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxQaDU5NE0xMHFnTVdOVGdfdWYzekcwYnlLMlVoRGFZYW9BSUtpUWpScjFaWnkzMGRnZTBkTl9IUmdlVENqdmdxQkhvNkFZRVViRFNlc1dqSEJGWC0yRHo3RzZKd2t1MFp5Vk5SMXZfaWdMTUJXRk9uVTdzejI4OUdRV01zZFVFRWhtVk9PNFJBLUNvLWZMMXc?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQaFEwMW9HdWs0RGFxY1JUVE5jVjROMjFDaXFMVmpQbWJZRlpRNzA5ZUFzWW55M0FtSGZnRDFJYzVJQkh2NmFKblVLLWhkYk85MklXLWtxRmk0d2toTVBxLWY2ZzJJMGo3b0FnYzBpc001LTFDOEt3dDVRY0RoRDFGQlI1YnJXaVZyNl8zWFhWSWg4c0VRbS1rQndYMWFDVU9Bd3hzdHFtbXAwcGstT25feFJETl8?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxPLV9CRHJaR1pBVHV1YUExc011MC1vbWxZNE5aRV9tVUZuUkI5ZXV5YVRPODNtcEk2MU4yQXdmd1ZKOGEtM09GSHRfdmcyUEIxdVE4TDZjQjMtSlZ4azBWTTZmU29tR0xqQXpEWTJLdHpxT2tjazNZaXVOdkktV0NxOTFjVkxiVUplbmZpTEVJdnVyY21yMVhkd3o4b3RaWEF0OHhobWdsdWVtUjlkUWFPMUhrMA?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxNXzRxbTBvTzYwbHp4eW9UMXJiTE05elpzY0M2cG56RUJpQzJMaFlDaThQR0dmR1E3Sm5yLWVUNFBwYmZReWdfSGEzQXB4RGNPTWJhQW0xUDRIa3ZlNWNhN203TGxnN0lPemRYTHFkU2FOU3JkRzNxQWdFS19pRTVvb2xTTDVTbnZidU43Z3ZPY3FWdnluWlladDBVaVZTSHk5dm5UdGJpRkhRRGJKeXFSRW80akY5YmVTWnV1T01KOGdkdw?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNWm9xb1hGSlV3Q096MHpOeUdLaHc4REpXY3VoZ09DaVdtTF91SGp5UUdySWZ6aVl5ZndhUGxwdHRCWG8zelZ3Mmtadi0zQlhGR0VRaDNCdVN2VVEwMzRGa3FjUS1URzZjRC12OWtLUENDUU9jcW50Y0hsWENIa21fMmhBSng3MFd4SC0wOE5jUll4a1JFbHc?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxPdVBxSDhTWkNHXzVVcm9LY0pnV0RHRlA2QUFXMWJEVFVPNk5pMnFvQXE1a1dySTFHbkY0dWRaa3JXUklkNURTMVRWaUE2c3NZZzBBNnhtMTd6QWZtbnZ2N05WNmxVaDBfQm5uSW1mZTBYU1JJeFNHZnBlZ3g3UDh6RWxxZkhLZmVsRmc?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxNdTl3dlZHNl90QzJYUWxCUDdoYjhFY3pWeDJCQ0NFMmZhdnJvdWlWcVdlOWxtVzJDSWhabWN2dG5nX0otUDJoYTZBdVpRNU1ZQTNvYlpwdzhKU1hUNTNGQkZCVHhibWhNZUdKbTRsQkpCN2pNQkFleUtwM2J6VXhnR1ZLZXRWc2dXNVo5cFhPTTVCUFNwaGhtWkNENWRROUk4LW4tTDRPN3MyUQ?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNZzc3U1hqT085Sl9NTUFlTV85bnNyZUNjWjI5dXFFQmpJeURfZjFQd0dhSVk4dF9oeF9MaE10LXdtV1BJZHN3ZmpJQlh6QmgxRGFVa3cyTncwcWZhSXFQUkhPMDVTQVM4T3lpdWU5YXh0RzZuMGE2LUFobDZ2Z1VKTWZqbjVJcFAzY24wZzFMZS0ycTNQMUE?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQXzdCUkF3dVBkakVNYlRIWTBrM3hZV3BCVFVzM25zckc0bi1BcFRiMmxjRTBFc3RIZE83ejRlSkJRSW1fcWktU0luNFlVakdZLW9EcGRRY0RiM1FRQzZwRkktMmRRUXlpRy1ZS3VZS01lbDZHX3pxQXJRd1VnQS1YcVJMb0hpaUFIWEV2TFV5aWIxTlhPOUhjYmRPWjhoMDQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
