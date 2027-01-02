# V Intelligence Report

- ticker: **V**
- Report as_of: **2027-01-01**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/V/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/V/key-statistics/
- AI analysis snapshot as_of: **2027-01-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-02T04:48:14.632185+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 18, 'rule': 1, 'ai': 10, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20270101T051715Z-58433a06/V** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 18 unique headlines; 12 named publishers; 2 exact duplicates; 18 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 434.2400 |
| Return 1D (%) | -2.0018 |
| Return 1W (%) | -2.9436 |
| Return 1M (%) | 1.2805 |
| Return YTD (%) | 24.7915 |
| Return 1Y (%) | 24.7915 |
| Annualized volatility (%) | 22.9642 |
| Beta vs SPY | 0.3481 |
| Max drawdown (%) | -17.1805 |
| Sharpe (rf=0) | 1.0825 |
| Downside deviation (rf=0, %) | 14.8868 |
| Sortino (rf=0) | 1.6698 |
| Historical VaR 95% (1D, %) | 2.0481 |
| Historical ES 95% (1D, %) | 3.0086 |
| Correlation vs SPY | 0.2408 |
| Tracking error vs SPY (%) | 24.5768 |
| P/E (trailing) | 34.88 |
| P/B | 22.66 |
| EV/EBITDA | 25.27 |
| Revenue growth (%) | 13.20 |
| Forward P/E (estimate) | 25.32 |
| Gross margin (%) | 97.68 |
| Operating margin (%) | 66.31 |
| Return on equity (%) | 63.51 |
| Free cash flow yield (%) | 2.59 |
| MA50 | 424.0721 |
| Close vs MA50 (%) | 2.3977 |
| MA200 | 363.6005 |
| Close vs MA200 (%) | 19.4278 |
| RSI (14, Wilder) | 52.6056 |
| MACD (12,26) | 5.8309 |
| MACD signal (9) | 5.5700 |
| MACD histogram | 0.2609 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'V': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 434.2400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.0018 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.9436 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.2805 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 24.7915 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 24.7915 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.9642 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.8868 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.6698 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0481 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.0086 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2408 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.5768 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3481 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -17.1805 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0825 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.3192 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.6780 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.3070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 63.5070 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.5920 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 34.8787 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.6056 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.2609 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.3977 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 19.4278 -> Clearly above the moving-average trend level.

## TAILWINDS

### Broker Darlings of the Dow: Visa Ranks As a Top 15 Analyst Pick
- Summary: Visa highlighted as a top analyst pick among Dow companies.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxPS2VuMWdPbzduY2dmZFRBUjJ1dXVqSFJoelltVDNVckljRmNmNmdnYS1hVVhWZV9keGlkRjZYY2oyUVhwMEJEQnZrSjh3OFZvdmJGeXhXS2FMUEZBbFVHS0ZNbEpDWWpoQXBXRDB3ZG9JbzFzTmZKSkN4SGRIWk9rWHNSUkIyVE1LQmc?oc=5>

### Visa: Holiday Cheer With A Side Of Sticker Shock (NYSE:V)
- Summary: Holiday spending boosts Visa, though sticker shock may temper growth.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQdzZyTlRfR3J0ZG11cDBHUVZBUGgyVW5samJPWFVaTnY0cVQ3U1QtTWVVS2lqLWE0ZjZ0RURMSzlSdzVCYVdlRXFPeFhlS0dPTEkxNlNnczJhak1NSlJXLTUtVFhJNk1FM20zem8zVzF5QVYzU3VTbDNueHdFVHFTYjdYT2RzNG1WQ1dzLWFKNkVRQQ?oc=5>

### V Stock Gains Overnight — Visa Gets China’s Nod To Prepare For Domestic Payments Market Entry
- Summary: Visa receives approval to enter China’s domestic payments market, boosting growth prospects.
- Date: 2026-12-31 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi6wFBVV95cUxNSVlnemxRTXc5RnRCRU53OUNUYkdXeTJZX0RBM3hraWNLN0M0S2dBMUU2RGk5UkR2bXhockYxeVd1WUlSbG9YNUt4TDZhS1Z2ZWRpTFVFVmJ1bmdPbUQzVmdJVExvUHB2NW5VRWZpdlpkTGFOcUhWQ21oSElNOS0wbW1HR2dxU1lPb0tka1hQTk1KUTljcDBWSUotMG9US0ZzT18zaFdLcFlzMUhVbmpTQWZPeXB1bVJZWXNhVnVpd2JxclFvdnV4T3QzQ0I1aFVkTmtLY2RTbkIzZHZMVzFQM1lha0dQajE2YTdN?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Visa (V) Renews PriceSmart Deal But Is The Stock Already Fully Valued
- Summary: Visa (V) Renews PriceSmart Deal But Is The Stock Already Fully Valued
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxQZ1h2Yy1FeVVGS2ZVc2NlOFdLUkMxVVNZQ2JkOG8tbEh6ME02VXAtdFNyVEJqTFB6enpMTVBZbXo1TmZxYzRjRjNRMWpfR0hxeU82b1JnRkh0UW5WUE5HbHZ6OWYzN0xyU05Id2ZBb2lGdnNXSnRpMzd4dkV5VE5kMkdQRkxrUXRva1p1eXJ5ZTZQUTN5TndCUjNRN1Bna1h2QTBVaUtSQU9Ob0tFQ0NweVhrcWk5cFRGX2MydTh5cE1nX2JLSE5JX0hTSEPSAdIBQVVfeXFMTXYxYkcwVng5bnc0MHhndTRrVHFmbTVIWU51SkRQVS1Henl1VmhHTXA3MXNPWWRZd3F3NTZzeXJXaDloQVlwVjFPZm1hZ0NYd3BxS0g3TmhPTzd4a1FKampLN3pvR0ZnVmw3UHUyVlVoQVYxQVQ2dWlwZC1pY1JKYXBYalU4eHcwbEVHQ3lkQXFLWjJfSGs4VVJ6N3BQakdadjlyRFg3QTdBOVlVUEFnZHlxLWFGTmNrM3UwUUdIX0p3OFlHUGkyWk9yZkhKZ3A4dVZ3?oc=5>

### Visa and Mastercard Stocks Just Hit Records in a Quarter When the S&P 500 Is Down
- Summary: Visa and Mastercard reached record highs during a quarter despite a falling S&P 500, indicating strong performance.
- Date: 2026-12-25 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxPUWQxR0Zuc0ZlYXVhSURMRlNieGhVTWRFNVQyOVMyanM1Z1RzY25halhZdmFHLWRtTW5icjgxZGxkRElEYWNITV9MaHZyYWtzdF9uenlVb0JDUHE1ZGtoa1Q2RS10SHR5UTRZb1Y5RWNJLXR2MmUwT1prZzdxUlM2eGoyNXJaTnQxNy0xSkxGTGtkbXFURzlVY1NaelhsR0xEdTVLZkdUcTl6Mk5pWTRrY3ROYlZmZDJqTGh3MDlkaFVwUQ?oc=5>

### Visa (V) Stock Could Be 8% Below Fair Value As Data Centre And BioCatch Deal Land
- Summary: Data center and BioCatch partnership may boost value, but current price is below fair value.
- Date: 2026-12-25 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxQVjlNa01HbERmOUttOWRXQzUwWUVORkVrTEZ3S2l6dEpPQWRuUDAyWURRTXoydUw1Qkw3b2M1QnpnLW4tUTB0dWlRRmQwX2hvLWhtQy1UbUVRVG4tLXRmY0lRNmUzVnI5SlU5bk1USEs1eE1zZENxNjN0R3VPSWZfZTgzd1VXeUMzMm10OVYtQmpqMVJrMC1TZTlheXZ1X210a2hmb1RBa0pGazVmUjhYNGJtczJyQmpSV1VMWWNVekpsNEx2Vkt6M1YzONIB0AFBVV95cUxNUmw3aUhza3dVeUQ2RkFOZ2NFa2k2dnVaak9NYWg0T0I0eUJHUVUweHFwZnhKZDhmSXBtMk1renVwYUZEQS11eGpGTXdYZ0k5cVl4SXp1TTk3azJuOHA2dFI5ZV91dE5mNXpWbDNpUVQzQVhlS1dsd0pqcGZRaGJTeXotQkpJWk02NzNacXVITy13NW9KMUZmcks2RUNFSkZYcGRtMWVyMlF4TW1BTzBhU0VUOUlUN0FBSzBiLUZjcFhpcmZnMzg2TnUyVDQ4QnUz?oc=5>

### Is Visa Stock a Buy, Sell, or Hold Within 1% of Its 52-Week High?
- Summary: Analyst review of Visa’s stock position relative to its 52‑week high.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQS3ozSW5sc3JrUnNsazM2TXN6c0RJdjJpajFGUjNodWt2TUcwUWN6bGhVQVY4U3VOSWdCT2c3d2dWZjVmd1k5eW1fV1JXeURCQTFjQy1pSGhvOG9KRWhSalVwbEJtem96YWhLUWQ0clhucUYyLWZUcHVkSzkyMVk2U3pCSUh5N3ctMWVZNXl3?oc=5>

### Visa Inc. (V) Stock Forecasts
- Summary: Analyst forecasts for Visa’s future stock performance.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQSkxQTGUtV0RYVjJPTHVJRVJmMFBvcGItaDdmYm02TUxyUDlCQ1NnWHdXOTBCNGNfOHZHY2QtUjA2U1NmMGwwWW0zaGtNZC1tME40TjU2cDZVMVloY25wWUx3ZTJ4M3dpdTNLbnpwTHJxZEZXOXEtaDl3YW1OMWZMUURKMF9zOHptWHVqMU1EcVdkZmc?oc=5>

### Visa Stock Forecast: Can V Clear $448.98 in a Heavy Renewal Year?
- Summary: Analysis of Visa’s ability to hit $448.98 amid renewal pressures.
- Date: 2027-01-01 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipAJBVV95cUxPTEhkZmVGd0VDSGo4RHY1VlRhcWFVWFFTaFhPSElCVDJMeWJXQ1JCd2UwQ3JNM2VIRWxMaXpPejFGeFh6TW5GVmRrTmlEbkQ0SGhrb0d0QXc2bHExUUg2dlVka1U5Tno1UVJ5ODVwcWlmNEtEaG5EcEFJRFhSZER6cXh4N3paV2szcHY4LU5MN3NJZnJ3UjJJNHNOdEJidGlwalR5YjZXZlN2NzJibV82WmlIVXYwb3pvekRVU0VOU1pGMlgyaFBVLXctVlpVa25EcDl3cUJRaWtrMDZjUU00Y1BwZXNCSHBtWTlIaE1Tb19sVGdMOWM0bk5ZSXROTFNTcHlPdUJpbnpGWVUyQXRGRkhsWmI2NWV5RDZPSjdMSzRTV0N6?oc=5>

## RISKS

### Visa: The Upside Is Already Priced In (Rating Downgrade) (V)
- Summary: Visa receives a rating downgrade, signaling potential downside risk for investors.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNLVJkdEc4QjNyaDA0Vndqcjg2blRMZnlmSlduRkZjNFBSU09iRktZczZWZTRBUDhhSFB2THk2eFUyQzlXcjgwMVdiQVgtbTVSeUhjYVNWbnNkcUI1ZjZkVm80ZFNOdXE2UmxURmpGaThjeGF4UGgwdVlhNHh0ZHR1cmJmUUJxQ29KUURyU0tpbmM?oc=5>

### Why Is Visa (V) Paying Into A $167.5 Million ATM Fee Settlement?
- Summary: Visa faces a $167.5M settlement over ATM fee disputes, potentially affecting earnings and regulatory scrutiny.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxOdkQ2amJkbW9wc2hhU2ZkeXNpZXgzSkxuQ1pQemo2MF9XdzBUT0t3cEI5RjRDVE1UZnVOOE01MXVtdEdGNTBDSTQ1Wnd4NWNTRHFfV0dnbm5QOUFrU3h6M3VHUzV2UVJCUGRhN0NDOHhSdnRtczZCYVJ0VXJoS0V3MTd2ZU56dURxVDBuSEY2QlFhdTZ6elJRZG1fdmRsZXFmd0YtRlljX2Zia3FDbWxwNEMzdml1dWNOMzh2cmo4bUdrTnpfc3pqVkRiTdIB0AFBVV95cUxNVjJxN3RwM1lYMWFtdU9KcjdwR3RpaU13RmJGSTA0TVB0cDBqTDNaNk8tZVdweXpMYnpMcE1jV0kybERQc2ktanlFMnFtTTlVZTFhNWw1VXdBTTBRSnZHWjNzWnBEVHl5YjJKMUtpVWx6RElhMEs1WFh5OEt0SjZTc1QtbEdycVd5RFhfTGQ1NUVrT2sxbFRiYURlY1lZeXdtaGlPbHpCMlc5bjI4ZzRVTndnNll2RTFENzNjMDhQdzluU296eW5SV0hfclFueXBX?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **V** | **34.88** | **22.66** | **25.27** | **13.20** | **809,553,231,872.00 USD** | **24.79** |
| MA | 34.73 | 85.70 | 25.69 | 14.00 | 578,112,454,656.00 USD | 16.99 |
| PYPL | 10.40 | 2.34 | 7.55 | 2.00 | 45,254,262,784.00 USD | -5.63 |
| AXP | 16.83 | 5.60 | N/A | 11.30 | 200,354,234,368.00 USD | -18.33 |

Peers fetched as_of: 2027-01-01; V reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-01-26 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2027-01-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-05
- Revenue (latest available single quarter): 5,840,000,000.00 USD; period 2019-04-01/2019-06-30; fiscal year/reporting period 2019/Q3
- Net income (latest available single quarter): 5,628,000,000.00 USD; period 2026-04-01/2026-06-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1403161/000140316126000134/v-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiigFBVV95cUxPS2VuMWdPbzduY2dmZFRBUjJ1dXVqSFJoelltVDNVckljRmNmNmdnYS1hVVhWZV9keGlkRjZYY2oyUVhwMEJEQnZrSjh3OFZvdmJGeXhXS2FMUEZBbFVHS0ZNbEpDWWpoQXBXRDB3ZG9JbzFzTmZKSkN4SGRIWk9rWHNSUkIyVE1LQmc?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQdzZyTlRfR3J0ZG11cDBHUVZBUGgyVW5samJPWFVaTnY0cVQ3U1QtTWVVS2lqLWE0ZjZ0RURMSzlSdzVCYVdlRXFPeFhlS0dPTEkxNlNnczJhak1NSlJXLTUtVFhJNk1FM20zem8zVzF5QVYzU3VTbDNueHdFVHFTYjdYT2RzNG1WQ1dzLWFKNkVRQQ?oc=5
- https://news.google.com/rss/articles/CBMi6wFBVV95cUxNSVlnemxRTXc5RnRCRU53OUNUYkdXeTJZX0RBM3hraWNLN0M0S2dBMUU2RGk5UkR2bXhockYxeVd1WUlSbG9YNUt4TDZhS1Z2ZWRpTFVFVmJ1bmdPbUQzVmdJVExvUHB2NW5VRWZpdlpkTGFOcUhWQ21oSElNOS0wbW1HR2dxU1lPb0tka1hQTk1KUTljcDBWSUotMG9US0ZzT18zaFdLcFlzMUhVbmpTQWZPeXB1bVJZWXNhVnVpd2JxclFvdnV4T3QzQ0I1aFVkTmtLY2RTbkIzZHZMVzFQM1lha0dQajE2YTdN?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxQZ1h2Yy1FeVVGS2ZVc2NlOFdLUkMxVVNZQ2JkOG8tbEh6ME02VXAtdFNyVEJqTFB6enpMTVBZbXo1TmZxYzRjRjNRMWpfR0hxeU82b1JnRkh0UW5WUE5HbHZ6OWYzN0xyU05Id2ZBb2lGdnNXSnRpMzd4dkV5VE5kMkdQRkxrUXRva1p1eXJ5ZTZQUTN5TndCUjNRN1Bna1h2QTBVaUtSQU9Ob0tFQ0NweVhrcWk5cFRGX2MydTh5cE1nX2JLSE5JX0hTSEPSAdIBQVVfeXFMTXYxYkcwVng5bnc0MHhndTRrVHFmbTVIWU51SkRQVS1Henl1VmhHTXA3MXNPWWRZd3F3NTZzeXJXaDloQVlwVjFPZm1hZ0NYd3BxS0g3TmhPTzd4a1FKampLN3pvR0ZnVmw3UHUyVlVoQVYxQVQ2dWlwZC1pY1JKYXBYalU4eHcwbEVHQ3lkQXFLWjJfSGs4VVJ6N3BQakdadjlyRFg3QTdBOVlVUEFnZHlxLWFGTmNrM3UwUUdIX0p3OFlHUGkyWk9yZkhKZ3A4dVZ3?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxPUWQxR0Zuc0ZlYXVhSURMRlNieGhVTWRFNVQyOVMyanM1Z1RzY25halhZdmFHLWRtTW5icjgxZGxkRElEYWNITV9MaHZyYWtzdF9uenlVb0JDUHE1ZGtoa1Q2RS10SHR5UTRZb1Y5RWNJLXR2MmUwT1prZzdxUlM2eGoyNXJaTnQxNy0xSkxGTGtkbXFURzlVY1NaelhsR0xEdTVLZkdUcTl6Mk5pWTRrY3ROYlZmZDJqTGh3MDlkaFVwUQ?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxQVjlNa01HbERmOUttOWRXQzUwWUVORkVrTEZ3S2l6dEpPQWRuUDAyWURRTXoydUw1Qkw3b2M1QnpnLW4tUTB0dWlRRmQwX2hvLWhtQy1UbUVRVG4tLXRmY0lRNmUzVnI5SlU5bk1USEs1eE1zZENxNjN0R3VPSWZfZTgzd1VXeUMzMm10OVYtQmpqMVJrMC1TZTlheXZ1X210a2hmb1RBa0pGazVmUjhYNGJtczJyQmpSV1VMWWNVekpsNEx2Vkt6M1YzONIB0AFBVV95cUxNUmw3aUhza3dVeUQ2RkFOZ2NFa2k2dnVaak9NYWg0T0I0eUJHUVUweHFwZnhKZDhmSXBtMk1renVwYUZEQS11eGpGTXdYZ0k5cVl4SXp1TTk3azJuOHA2dFI5ZV91dE5mNXpWbDNpUVQzQVhlS1dsd0pqcGZRaGJTeXotQkpJWk02NzNacXVITy13NW9KMUZmcks2RUNFSkZYcGRtMWVyMlF4TW1BTzBhU0VUOUlUN0FBSzBiLUZjcFhpcmZnMzg2TnUyVDQ4QnUz?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxQS3ozSW5sc3JrUnNsazM2TXN6c0RJdjJpajFGUjNodWt2TUcwUWN6bGhVQVY4U3VOSWdCT2c3d2dWZjVmd1k5eW1fV1JXeURCQTFjQy1pSGhvOG9KRWhSalVwbEJtem96YWhLUWQ0clhucUYyLWZUcHVkSzkyMVk2U3pCSUh5N3ctMWVZNXl3?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxOSWNfWEFvWXFuSHc2LW8tVkg1MXpicTdZLVNDQkktNGVQUjhTVk8xYXFOSGxDWEhFMUlXWm11bWJvbTRSLWNqVWs1TWtEblhudW5oa1gtOGNObFhsQlphUHduelVIUV92c1FaU0NvaERGZU14UzR2TEZJaDlrdGFxX2hkY2NlTjNfalhIbWE1Z1ZsY3p2SW1RVWJ3czVfZ2lxWV9yN1pOMklCX2xXMjM1R2ZUcFlRX1owLVMzSnhKWXJ0WmNXVXZwNWZCZThKLURldUJhX0tmdGtHQkdPN0E?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQSkxQTGUtV0RYVjJPTHVJRVJmMFBvcGItaDdmYm02TUxyUDlCQ1NnWHdXOTBCNGNfOHZHY2QtUjA2U1NmMGwwWW0zaGtNZC1tME40TjU2cDZVMVloY25wWUx3ZTJ4M3dpdTNLbnpwTHJxZEZXOXEtaDl3YW1OMWZMUURKMF9zOHptWHVqMU1EcVdkZmc?oc=5
- https://news.google.com/rss/articles/CBMipAJBVV95cUxPTEhkZmVGd0VDSGo4RHY1VlRhcWFVWFFTaFhPSElCVDJMeWJXQ1JCd2UwQ3JNM2VIRWxMaXpPejFGeFh6TW5GVmRrTmlEbkQ0SGhrb0d0QXc2bHExUUg2dlVka1U5Tno1UVJ5ODVwcWlmNEtEaG5EcEFJRFhSZER6cXh4N3paV2szcHY4LU5MN3NJZnJ3UjJJNHNOdEJidGlwalR5YjZXZlN2NzJibV82WmlIVXYwb3pvekRVU0VOU1pGMlgyaFBVLXctVlpVa25EcDl3cUJRaWtrMDZjUU00Y1BwZXNCSHBtWTlIaE1Tb19sVGdMOWM0bk5ZSXROTFNTcHlPdUJpbnpGWVUyQXRGRkhsWmI2NWV5RDZPSjdMSzRTV0N6?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNLVJkdEc4QjNyaDA0Vndqcjg2blRMZnlmSlduRkZjNFBSU09iRktZczZWZTRBUDhhSFB2THk2eFUyQzlXcjgwMVdiQVgtbTVSeUhjYVNWbnNkcUI1ZjZkVm80ZFNOdXE2UmxURmpGaThjeGF4UGgwdVlhNHh0ZHR1cmJmUUJxQ29KUURyU0tpbmM?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxOdkQ2amJkbW9wc2hhU2ZkeXNpZXgzSkxuQ1pQemo2MF9XdzBUT0t3cEI5RjRDVE1UZnVOOE01MXVtdEdGNTBDSTQ1Wnd4NWNTRHFfV0dnbm5QOUFrU3h6M3VHUzV2UVJCUGRhN0NDOHhSdnRtczZCYVJ0VXJoS0V3MTd2ZU56dURxVDBuSEY2QlFhdTZ6elJRZG1fdmRsZXFmd0YtRlljX2Zia3FDbWxwNEMzdml1dWNOMzh2cmo4bUdrTnpfc3pqVkRiTdIB0AFBVV95cUxNVjJxN3RwM1lYMWFtdU9KcjdwR3RpaU13RmJGSTA0TVB0cDBqTDNaNk8tZVdweXpMYnpMcE1jV0kybERQc2ktanlFMnFtTTlVZTFhNWw1VXdBTTBRSnZHWjNzWnBEVHl5YjJKMUtpVWx6RElhMEs1WFh5OEt0SjZTc1QtbEdycVd5RFhfTGQ1NUVrT2sxbFRiYURlY1lZeXdtaGlPbHpCMlc5bjI4ZzRVTndnNll2RTFENzNjMDhQdzluU296eW5SV0hfclFueXBX?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
