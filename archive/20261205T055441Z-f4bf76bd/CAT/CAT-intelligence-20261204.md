# CAT Intelligence Report

- ticker: **CAT**
- Report as_of: **2026-12-04**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/CAT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CAT/key-statistics/
- AI analysis snapshot as_of: **2026-12-04**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-05T06:13:23.870553+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 17, 'rule': 0, 'ai': 11, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261204T125203Z-1528874f/CAT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **5**; {'directional_claim_without_event_type': 5}
- RSS source audit (metadata only, not article fact-checking): 17 unique headlines; 10 named publishers; 2 exact duplicates; 17 HTTPS source links; largest publisher share 23.53%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 586.4400 |
| Return 1D (%) | -1.6222 |
| Return 1W (%) | 4.3971 |
| Return 1M (%) | -0.8219 |
| Return YTD (%) | 3.2393 |
| Return 1Y (%) | -1.2890 |
| Annualized volatility (%) | 42.9125 |
| Beta vs SPY | 1.8101 |
| Max drawdown (%) | -51.8628 |
| Sharpe (rf=0) | 0.1836 |
| Downside deviation (rf=0, %) | 30.3000 |
| Sortino (rf=0) | 0.2600 |
| Historical VaR 95% (1D, %) | 4.5111 |
| Historical ES 95% (1D, %) | 5.8851 |
| Correlation vs SPY | 0.6366 |
| Tracking error vs SPY (%) | 35.2795 |
| P/E (trailing) | 23.02 |
| P/B | 12.49 |
| EV/EBITDA | 18.08 |
| Revenue growth (%) | 17.30 |
| Forward P/E (estimate) | 18.23 |
| Gross margin (%) | 29.54 |
| Operating margin (%) | 18.76 |
| Return on equity (%) | 56.14 |
| Free cash flow yield (%) | 1.48 |
| MA50 | 671.9240 |
| Close vs MA50 (%) | -12.7223 |
| MA200 | 792.9561 |
| Close vs MA200 (%) | -26.0438 |
| RSI (14, Wilder) | 46.2200 |
| MACD (12,26) | -22.4441 |
| MACD signal (9) | -34.0886 |
| MACD histogram | 11.6445 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CAT': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 586.4400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.6222 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.3971 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.8219 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 3.2393 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -1.2890 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 42.9125 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 30.3000 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.2600 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.5111 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8851 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6366 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 35.2795 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.8101 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -51.8628 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.1836 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.2348 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 29.5420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 18.7610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 56.1350 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.4806 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.0157 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.2200 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 11.6445 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -12.7223 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -26.0438 -> Clearly below the moving-average trend level.

## TAILWINDS

### Caterpillar (CAT) Stock May Be 38% Undervalued As Safety Tech Rolls Out
- Summary: Investors see potential upside as safety technology adoption may boost future earnings.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxOa2hUMHR6MnhZQlBsREtCc0tQQklwM1BZdk9wa1ZyT3ctYVpxdW40TEFRM2t6bDQtQkt4VENtNzZKUFRqaGtrclRHRVh4MGVETlRNeFZQZWI5c3BzQmcxU0Rocnlta1RJVXRQRzRrVnNFZXpKaUlUZ1ZKb2dhaDFENEhOVTM2M3NJUEZBYnpZZ0x4Y1RHRHJFOXIwcmZZa2plczFjZ2V4ZWh4WXVyV25ITVRBY1dfamJyV0NTMkszN1BfZUMxdWpxcmVKMWo?oc=5>

### Caterpillar Turned $1,000 Into $7,725 in 10 Years. Now It’s Cashing In on the AI Boom
- Summary: Historical growth highlighted; current focus on AI could drive further gains.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPYmJwSGEydktpMFN0dkowSEttNGJpRGI1clh5dnlZYWhUeW5qNlV4YzhkakU0WS1rcmNfczM2c0VEV2NEZElTZzNmaGFlamZPWW1kc0tKTUNTc0tzc0NwVlhoZVlTaEl2ZjdidXJwRGhxYUJ1T1FnMENRVFBnaTM2Mm83NFBqaU1SQXZsc2F6NFoyd0ZLWVNEWlF4dnQ1UW1PVGlrY3M5TmloM0NHTC1lN01KeklZS1VJanhPRkp0ZW8?oc=5>

### Caterpillar Inc. (CAT) stock price, news, quote and history
- Summary: Provides current price and historical data, indicating market interest.
- Date: 2026-12-04 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiYEFVX3lxTE9pbk0ydkk1TVF6M3ZSM1dmeGd5bkk2bVNtVXE4aURtTVUtcFBaTHF6NFgxaUJyRkhPYzJqZ1lscWVtNEUwSlk0NWNvUXA1WGR5amtyekNrcGUyTXVILU1hNw?oc=5>

### Here is What to Know Beyond Why Caterpillar Inc. (CAT) is a Trending Stock
- Summary: Explains factors behind recent popularity and potential upside.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOeS00RmNKblhnRnlfSFdvYTc4bXZsa24zbWJ0Q3dtUEYySnprRGRwdkF6RHFGLXJNM1U5djFZYWJlbXVnNFBuNEpvQkJjUWRUdDFmUTREZ0xOYkc0a1hJb05HWWxfYzh0YWJyUXhoVE9zWXljTXY3SmVTY081OTRYVTRoRGtWWHVLenR3TDRULWZqel91YjVmUVFObWc?oc=5>

### Caterpillar, Inc. (CAT) Stock Forecasts
- Summary: Offers analyst projections, suggesting possible future performance.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxQcXlXZ0VqdHRzalNUc1hiZ2xZU0lKZnJUeG93cS00NVFkVEdlTUZtYU4xVE81UWV5ekJhaXVNYU9XYWFsMnB1WWpZRWRRckFyWjFTQ1NsWG80anRqbkFvQ0JQNHg1UkJaQ0FYX2pxSFAwVjJ1QWd2REpuLXlSbVF3S3RYUnNSUHBRd1Iza2FEdW0?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Caterpillar (NYSE:CAT) Stock Extends Rebound Pre-Market Today as Data Center Power Demand Lifts Sentiment and the Backlog Hits a Record $78 Billion
- Summary: Backlog hits record $78B, boosting sentiment and pre-market rebound.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAJBVV95cUxQdU5MLUVtdjRlMDd2T3plbU5pU2dlblZjUS13VndMOVQyM0h6dWJvMXhqM1NRLXhnc1Rtdm1BTzdtZFRGRlZ2bUlnajdTNmNsMlBLci1Bc2lmbXdrU2ZKY2lRN1dNckg4ZHZtZllaRklUSmpHbGM1NjlsM2E1M19qWnZxVk1hNGRsY3YzTF9sZWJOQ0NvUGJPS2pUNzI2ci1ET3FjUzRERjVqd3lLaWtfWjRYYnU5X3lHaGJBMzhORFFVNTlzZVhwNFlka2hOeVFOSUs5emtsd0RueVFGZ0FoUjBiLXRQVFp6ZWNIaUZIaFNOVmVIUjVNeUc3cXMtdHJSTEFhN2x5YWN1MmJY?oc=5>

### Does Record Order Backlog Change The Bull Case For Caterpillar Stock (CAT)?
- Summary: Record backlog may alter bullish outlook.
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxOTFcwWWJ4aGRUNUQ5THJqM3lEeXZkY2NIVGV6UkNSU2RmcHRRUHg0UFRhVTdRR21HSmJwSVNnQXBaSWZlVWprWWRRYzQ2Y3lrY2dKM2tZRE1ack4yd25RRDVKaUxxa0phS0xHQVZ3WmxIVENSWUVBS3BfTWNjaXNTbjViOE9zM05MbUU1blk4MExER0NEVVRjMUs0VVI3SndmWEJ0X1VWMjhUMHdVSGR3alJkVUtCTjMyM0pYTjBNdzR4N25DOHJDaWRLaHPSAdIBQVVfeXFMTzhwUkhHOTNIQ3otaFE4YUhuVVh6N1NHeEN6VE9FV2VjRC1SNlFERHp2c2dZNGhsbTRmakROSWFzU1JObDM3a21LcG9BdUttWl8zcmVKaXNkOF9rS0h3OFktZmF1aDBwRURpbEh3VC1pS3BUWWxSZ3dIMTBnUUlYSFdRNVdZcmcyaWpzNDk1VU1yYTZjSFVrYkVfY19xNl9Vb3RjUmRVM0FCLXByTzFpMk13ejVuYWx5NmF4VGF4eHVIdHgwWmNZZWFWRktXd3JRZURR?oc=5>

### All 29 new phantom stock units for Caterpillar (CAT) CEO Creed will pay out in cash when he leaves.
- Summary: CEO Creed’s phantom stock units to be paid in cash upon departure.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQTlc2ODJvcE9uNVk2S0RETW45TEMwUmZuVDRZZVhlbF9UVWZZVDZBN1h3RlFzTzVYYnc4ZnhVWGpydkd2dmZ4VTg4R2FkNkJfa2cwazZEZFhzbWtMNm9nTTN2ZkJmZEZCNmRBMTAyVG9aQjZiajMtTXgzc2MxZ3ppcWZUaUktRFBCRTdHUkVhMGJOXzJrR3BpZ20wRlJndkVHS3VVSEpLNzdGWVdH?oc=5>

### Caterpillar (CAT) Stock Could Be 44% Below Fair Value Following AI Sell Off
- Summary: Analysts suggest CAT stock may be undervalued by 44% after AI sell‑off, indicating potential upside.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxOUkFMWmxianAwbDZhXzBCV2R0UjJiclZTeU1Odm5xUnhSRUF4NWtIMU5MYmtMVDdqNTRyZTlCMTEtQmw1bUZldm9fcEpVRW54TmhNektzS3l3TVAtOUl3RnFoUWEwNlFNcWxTWDZRUm5tZWdvYzhDYzlRTHdsMDY3Zk8zUF95NUpaNG90U1Z6LXNFUm5EYU5YQ0dkR25lMzUwRVBsR2RVcHhtQ0dKWlJpY2pYUkhmcWN1d2xmcUR0cTRPRjVDNzRCRHRKcHI?oc=5>

### The 16 phantom stock units Caterpillar (CAT) group president Jason Kaiser acquired settle in cash.
- Summary: Caterpillar exec Jason Kaiser acquired 16 phantom stock units, settled in cash.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPR3c0Mm13NGV3UkR6ZWdyaDhLeVdScFhfek1XVS13RG9JNEtrbDZnUHhCNXVBZmVObmJ1ZTUwUmtRS05HNzM0M1plNkxFUkZPTUZfeEtXekRfekl0X2pqTVJPMWY0YktkY1psc3ZfWThlSm5KZUp5TlNzR1FmeDBDZUE3QUozY2NLY0tiM0h6THBKTkpQZXhERFpuaEtYczVKZWJYZUNnRlREN3Rn?oc=5>

### Cash is the only payout for the 16 and 10 share-linked units Caterpillar (CAT) CFO Epley acquired.
- Summary: Caterpillar CFO Epley acquired 16 phantom and 10 share-linked units, paid in cash.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPZ2Y3VXpKTXFPQldqSVJUODg0WXJWNmFOM3Jtc2xkYUtFbk1kRDFXZVpmUl9iYnNOZGJFYVlmV0pRNWN2QWlFN0tsQWdXMldUcWN4N0I2S01JYVVMeFVlRHhpbGtkUC0wNnhEMjNITTVWcWozczRhX3FQczlxM0pmTUxXb19Sc3d4VlA2cm1vSW1KQkpoY1BNRXF4UGxpUFJZUkRoUzBub3BmTVQ1?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CAT** | **23.02** | **12.49** | **18.08** | **17.30** | **268,351,537,152.00 USD** | **-1.29** |
| DE | 36.58 | 6.40 | 26.41 | -1.80 | 180,692,156,416.00 USD | 40.32 |
| CNH | 59.14 | 1.97 | 36.57 | -1.00 | 19,944,613,888.00 USD | 32.42 |
| CMI | 19.04 | 4.57 | 12.28 | 13.50 | 60,834,848,768.00 USD | -11.70 |

Peers fetched as_of: 2026-12-04; CAT reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-04

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 20,682,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 1,141,000,000.00 USD; period 2011-07-01/2011-09-30; fiscal year/reporting period 2011/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/18230/000001823026000057/cat-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMizAFBVV95cUxOa2hUMHR6MnhZQlBsREtCc0tQQklwM1BZdk9wa1ZyT3ctYVpxdW40TEFRM2t6bDQtQkt4VENtNzZKUFRqaGtrclRHRVh4MGVETlRNeFZQZWI5c3BzQmcxU0Rocnlta1RJVXRQRzRrVnNFZXpKaUlUZ1ZKb2dhaDFENEhOVTM2M3NJUEZBYnpZZ0x4Y1RHRHJFOXIwcmZZa2plczFjZ2V4ZWh4WXVyV25ITVRBY1dfamJyV0NTMkszN1BfZUMxdWpxcmVKMWo?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPYmJwSGEydktpMFN0dkowSEttNGJpRGI1clh5dnlZYWhUeW5qNlV4YzhkakU0WS1rcmNfczM2c0VEV2NEZElTZzNmaGFlamZPWW1kc0tKTUNTc0tzc0NwVlhoZVlTaEl2ZjdidXJwRGhxYUJ1T1FnMENRVFBnaTM2Mm83NFBqaU1SQXZsc2F6NFoyd0ZLWVNEWlF4dnQ1UW1PVGlrY3M5TmloM0NHTC1lN01KeklZS1VJanhPRkp0ZW8?oc=5
- https://news.google.com/rss/articles/CBMiYEFVX3lxTE9pbk0ydkk1TVF6M3ZSM1dmeGd5bkk2bVNtVXE4aURtTVUtcFBaTHF6NFgxaUJyRkhPYzJqZ1lscWVtNEUwSlk0NWNvUXA1WGR5amtyekNrcGUyTXVILU1hNw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOeS00RmNKblhnRnlfSFdvYTc4bXZsa24zbWJ0Q3dtUEYySnprRGRwdkF6RHFGLXJNM1U5djFZYWJlbXVnNFBuNEpvQkJjUWRUdDFmUTREZ0xOYkc0a1hJb05HWWxfYzh0YWJyUXhoVE9zWXljTXY3SmVTY081OTRYVTRoRGtWWHVLenR3TDRULWZqel91YjVmUVFObWc?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxQcXlXZ0VqdHRzalNUc1hiZ2xZU0lKZnJUeG93cS00NVFkVEdlTUZtYU4xVE81UWV5ekJhaXVNYU9XYWFsMnB1WWpZRWRRckFyWjFTQ1NsWG80anRqbkFvQ0JQNHg1UkJaQ0FYX2pxSFAwVjJ1QWd2REpuLXlSbVF3S3RYUnNSUHBRd1Iza2FEdW0?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxOM1drVUtJY0t1WWtzcDRsQVlzVVlJUktnd2I1eVEwaUo2SjhweDRJQ09GTXZWalhFZDEzcUhTMERZZmFWcnl2MHJIa3E5STVMNmROdTlBRi1NYWFVUDIyRnlZeG8yR3R4ZW40WDZZQUkzZTRTams4eDN1cEp3ek1DMmlOM21WR1FhdUlDYUVYTWw1QQ?oc=5
- https://news.google.com/rss/articles/CBMijAJBVV95cUxQdU5MLUVtdjRlMDd2T3plbU5pU2dlblZjUS13VndMOVQyM0h6dWJvMXhqM1NRLXhnc1Rtdm1BTzdtZFRGRlZ2bUlnajdTNmNsMlBLci1Bc2lmbXdrU2ZKY2lRN1dNckg4ZHZtZllaRklUSmpHbGM1NjlsM2E1M19qWnZxVk1hNGRsY3YzTF9sZWJOQ0NvUGJPS2pUNzI2ci1ET3FjUzRERjVqd3lLaWtfWjRYYnU5X3lHaGJBMzhORFFVNTlzZVhwNFlka2hOeVFOSUs5emtsd0RueVFGZ0FoUjBiLXRQVFp6ZWNIaUZIaFNOVmVIUjVNeUc3cXMtdHJSTEFhN2x5YWN1MmJY?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxOTFcwWWJ4aGRUNUQ5THJqM3lEeXZkY2NIVGV6UkNSU2RmcHRRUHg0UFRhVTdRR21HSmJwSVNnQXBaSWZlVWprWWRRYzQ2Y3lrY2dKM2tZRE1ack4yd25RRDVKaUxxa0phS0xHQVZ3WmxIVENSWUVBS3BfTWNjaXNTbjViOE9zM05MbUU1blk4MExER0NEVVRjMUs0VVI3SndmWEJ0X1VWMjhUMHdVSGR3alJkVUtCTjMyM0pYTjBNdzR4N25DOHJDaWRLaHPSAdIBQVVfeXFMTzhwUkhHOTNIQ3otaFE4YUhuVVh6N1NHeEN6VE9FV2VjRC1SNlFERHp2c2dZNGhsbTRmakROSWFzU1JObDM3a21LcG9BdUttWl8zcmVKaXNkOF9rS0h3OFktZmF1aDBwRURpbEh3VC1pS3BUWWxSZ3dIMTBnUUlYSFdRNVdZcmcyaWpzNDk1VU1yYTZjSFVrYkVfY19xNl9Vb3RjUmRVM0FCLXByTzFpMk13ejVuYWx5NmF4VGF4eHVIdHgwWmNZZWFWRktXd3JRZURR?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQTlc2ODJvcE9uNVk2S0RETW45TEMwUmZuVDRZZVhlbF9UVWZZVDZBN1h3RlFzTzVYYnc4ZnhVWGpydkd2dmZ4VTg4R2FkNkJfa2cwazZEZFhzbWtMNm9nTTN2ZkJmZEZCNmRBMTAyVG9aQjZiajMtTXgzc2MxZ3ppcWZUaUktRFBCRTdHUkVhMGJOXzJrR3BpZ20wRlJndkVHS3VVSEpLNzdGWVdH?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxOUkFMWmxianAwbDZhXzBCV2R0UjJiclZTeU1Odm5xUnhSRUF4NWtIMU5MYmtMVDdqNTRyZTlCMTEtQmw1bUZldm9fcEpVRW54TmhNektzS3l3TVAtOUl3RnFoUWEwNlFNcWxTWDZRUm5tZWdvYzhDYzlRTHdsMDY3Zk8zUF95NUpaNG90U1Z6LXNFUm5EYU5YQ0dkR25lMzUwRVBsR2RVcHhtQ0dKWlJpY2pYUkhmcWN1d2xmcUR0cTRPRjVDNzRCRHRKcHI?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPR3c0Mm13NGV3UkR6ZWdyaDhLeVdScFhfek1XVS13RG9JNEtrbDZnUHhCNXVBZmVObmJ1ZTUwUmtRS05HNzM0M1plNkxFUkZPTUZfeEtXekRfekl0X2pqTVJPMWY0YktkY1psc3ZfWThlSm5KZUp5TlNzR1FmeDBDZUE3QUozY2NLY0tiM0h6THBKTkpQZXhERFpuaEtYczVKZWJYZUNnRlREN3Rn?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPZ2Y3VXpKTXFPQldqSVJUODg0WXJWNmFOM3Jtc2xkYUtFbk1kRDFXZVpmUl9iYnNOZGJFYVlmV0pRNWN2QWlFN0tsQWdXMldUcWN4N0I2S01JYVVMeFVlRHhpbGtkUC0wNnhEMjNITTVWcWozczRhX3FQczlxM0pmTUxXb19Sc3d4VlA2cm1vSW1KQkpoY1BNRXF4UGxpUFJZUkRoUzBub3BmTVQ1?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
