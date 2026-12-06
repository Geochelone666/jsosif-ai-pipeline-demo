# T Intelligence Report

- ticker: **T**
- Report as_of: **2026-12-05**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/T/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/T/key-statistics/
- AI analysis snapshot as_of: **2026-12-05**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-06T05:46:31.871135+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 7, 'ai': 9, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261205T055441Z-f4bf76bd/T** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 13 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-11-28

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 22.9000 |
| Return 1D (%) | 0.0437 |
| Return 1W (%) | -1.3356 |
| Return 1M (%) | 4.9015 |
| Return YTD (%) | -3.4113 |
| Return 1Y (%) | -5.5036 |
| Annualized volatility (%) | 28.7976 |
| Beta vs SPY | -0.3196 |
| Max drawdown (%) | -28.8854 |
| Sharpe (rf=0) | -0.0520 |
| Downside deviation (rf=0, %) | 21.9639 |
| Sortino (rf=0) | -0.0682 |
| Historical VaR 95% (1D, %) | 2.8546 |
| Historical ES 95% (1D, %) | 4.6484 |
| Correlation vs SPY | -0.1675 |
| Tracking error vs SPY (%) | 34.6793 |
| P/E (trailing) | 12.25 |
| P/B | 1.45 |
| EV/EBITDA | 7.45 |
| Revenue growth (%) | 5.30 |
| Forward P/E (estimate) | 8.81 |
| Gross margin (%) | 59.74 |
| Operating margin (%) | 22.59 |
| Return on equity (%) | 11.61 |
| Free cash flow yield (%) | 7.75 |
| MA50 | 22.6571 |
| Close vs MA50 (%) | 1.0723 |
| MA200 | 24.1142 |
| Close vs MA200 (%) | -5.0352 |
| RSI (14, Wilder) | 55.3578 |
| MACD (12,26) | 0.1581 |
| MACD signal (9) | 0.0485 |
| MACD histogram | 0.1096 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'T': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 22.9000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.0437 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.3356 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 4.9015 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -3.4113 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -5.5036 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 28.7976 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.9639 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0682 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.8546 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.6484 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1675 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.6793 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.3196 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.8854 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0520 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.8147 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 59.7420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 22.5930 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.6130 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.7540 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 12.2460 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 55.3578 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.1096 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.0723 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -5.0352 -> Clearly below the moving-average trend level.

## TAILWINDS

### AT&T upgraded by Wells Fargo with a new price target
- Summary: AT&T upgraded by Wells Fargo with a new price target
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNZks1c3JuN0VERmg4LV9KTTVfeUdMSEwyVUtaQ1lrZzJSSTdHazh2VWl2d0VHVUZkQ0F5TmhQY09CQ2NZN0NCNmlRbXcwZEJlOWMzRUl6X0NDMUNZUnVRclhnNkh0MVRoTWYzcy1jblhvSDZLbVBjaFdYNGdBMEZHX0lKbXpnZGFRazlYSldNZC1kQ0dYdkEtZWtB?oc=5>

### AT&T (NYSE:T) Stock Price Up 1.1% - Here's What Happened
- Summary: AT&T (NYSE:T) Stock Price Up 1.1% - Here's What Happened
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPSHBMOHJ2VUpPeTFfVGg1ZlR5WmIzZWdaMnRpVkF4YmxSSl9vYnRldlZUQVNqcUpQY1l4U0VDSkl1OWcya1IwLUJ0MFFRZTVNeE1XVkdQMGlvZTVSVUJ1bUVMRGptbUdhbXViUUxLVWhiZ2gzUDVheFItQzEtd0FMcWJUOXJDcGlGTURrZ25SZXl0TjNLb1ZfQk0tSmdDcmF3VmFjSk1mOEpsRkRB?oc=5>

### This AT&T Analyst Is No Longer Bearish; Here Are Top 5 Upgrades For Thursday
- Summary: An analyst shifts from bearish to bullish on AT&T, recommending upgrades. The change reflects optimism about the company's performance and future prospects.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxQUHM0bkpfY3Q1ZE5jbFdEX3UtMU9UUXhyT2J3dnpQVEZNUF9lSzRUWFA3ZzBCMDVkOExKYVB1dVBObk5wdlJYbVVPY3h2RUY2MjAwT01NRlJJZi1LQTVaTmtwMVlaYW5kUmsyNDU0ZGh0MlNvalZtZmk2b1IxakZZZTZjX21uaU9CMjFtOHBGZ3hMSklDcGFGaGFzSWZrdVpENFphd3NmMWw3QU8xNkRKRWlIMC0xQQ?oc=5>

### AT&T Celebrates its Customers With 12 Days of Surprises and Up to 10,000 Chances to Win
- Summary: AT&T launches a customer celebration campaign with prizes and surprises.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNYTljUEtvdThHRnJkakFieEgwbEo1akRKa3RtVnlwNnk0UGs3NGdhUjdCVjNNX1dudDRhQXFDU1FjVXFORDFYZmtKQW55cE1HcjVraTlqR3VaVTViV1M0dm1wcFo5aWdTMElxNVRLQ2JQTzczSXpxelJTb1RRb1ZUVjlZZ1hhel82dU03NDRwYnFxRzRCUVR5SHVMMlk1aHUyQlpv?oc=5>

## HEADWINDS

### AT&T (NYSE:T) Stock Falls 1.5% Following Analyst Downgrade
- Summary: AT&T (NYSE:T) Stock Falls 1.5% Following Analyst Downgrade
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxPalkyM3BJNzB0Qy1ZXzR3U0xLd2l3YUlqUHh3aTFPVFp1SjdKblNJcEhSeXFxbS1CR1RKeDhqdlVJZVJRLXRZeE5QMEdpbzBxTkVJZjItelR4Qmh2cFNuUVFxcjd5Q04ydEtyUVl5S1VYSmdZdnB5UkZIYWdTYURtY29SUUphNEJqdUd0ZU1uVXFQV1BaZ0pNdDBjdEhWUUF2bGRhM0VobFJtX0JkdWFoc2RGdw?oc=5>

## CATALYSTS

### AT&T (T) granted Sanders 23,876 stock units. She acquired 227 deferred units via payroll and a company match.
- Summary: AT&T (T) granted Sanders 23,876 stock units. She acquired 227 deferred units via payroll and a company match.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPWEJnLUpPdEpTNHdHNVRLbXhqMGNfemZER21oUnlTX0loalluZUVJOWdJeFpVR1FpbkJxeHlBMmFNQlgweTlYZHlsZHNCblZfM1g4eUJOaF9ZUXlHU1BZelZOQWhBSGF3Q2Vrd24tal90bGYtUW1YQW00ODM1eDVqWFlDTWhsbS02dTJEMUFCWGFYamZuRlBQTXlvcUMzWjVI?oc=5>

### AT&T (T) CFO Desroches acquired 1,939.032 deferred stock units via payroll deductions and a partial company match.
- Summary: AT&T (T) CFO Desroches acquired 1,939.032 deferred stock units via payroll deductions and a partial company match.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQb2N4ZXBEV0VVT1hPTVlCckZHSFJzWmVxcndOaGE5dmFUVnU3Q2hHZXVhMkdzRXNJU2p4NmdkQmlaeU5UWXl4U2QwT1VwOFJGNmpTYW1yRjNvYTFQUUVSTGhxOFpJVlVIREI3LW1xaENkRkk5U2hEaklDaUNDZnNQZ3ZXQkc5ZDlTY2FsNjNOX0lfRTRqTGVqSTByd0hjVGFm?oc=5>

### AT&T Is A Black Friday Bargain With A Nice Dividend Yield
- Summary: AT&T Is A Black Friday Bargain With A Nice Dividend Yield
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQSkh6WmF3elNMeThXSWR3UEVwc05Ebk5fNlYyaDRiVXF1UTdTSDNOaHZIU2Z2SGNQdGRoLUVyQkVHMzdnQzBKakZxemMwdlNyN1NBMDdicndUSTVwYVFUcXYxTXpwbW8xMjRZQUpnUlVINFMybmtMNW9Lc1M3WGV1eE1vYjU3Y2hIanhGR3h2U3ROLUlldnRiRTVaSQ?oc=5>

### AT&T or BP: The One Dividend Stock I’d Hold for the Next 10 Years
- Summary: AT&T or BP: The One Dividend Stock I’d Hold for the Next 10 Years
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNdDlDakUxQTMxeTNueG5OcEIwcFpBZGFXYlZoNnF6dmZVMm1DM184a2xGdkFiRXZpRF9wQkZPZnV5QWRTRzZOelZNS1hHNWI1a0QzSkNTRUlqRVQtaXBLbHU2Sl9IeXJxaHMzbXIxYTJwVlB3eVFUcW5RZjd2SUFSZGpGWURWVkw2Z3VId1hsM1ZrZw?oc=5>

### Why Is AT&T Stock's Cash Yield So High?
- Summary: AT&T's high cash yield attracts investors, potentially boosting stock demand.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxPR2I0ZUpNT0gwQnBqa0xLc0VSZFNNcEFPS1pJRmxsZEVDTjdqQVQ2STdIdGxJTmxTMk9WMWZ1V1htakZHY1h0d1NMakZoM3I4N2ZLZkNvbm9nMVB6aHZSeVFkYWRCMTFVUHZjS2pYTVdEWDh4czMyc2FMcklaWXZpb2xra3JPaXI3dTFPZWstMmNiQQ?oc=5>

### With a partial company match, AT&T (T) officer Lori Lee acquired 389.612 stock units via payroll.
- Summary: Officer Lori Lee acquired stock units through payroll.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNUWhXeHJ0eUpiZmJXOUlVZ3lmNjNQYWRPeW5ORUdLNU5TSFFGMXVFTzR4Z3dFN2Z4aTA4SUJtZXJQOVdHbUpEbEdBZGxzZWQwWm4wNExlaTRpM1ktZWdXUi14WkNjY0VLMVppaG1ka1BoSHVpZ2V5QVlYRkVlQmNvT1pjNDFIeUwtSEJud09mQXR6bUc1UTVOU0xfSUlWM2Nw?oc=5>

### The 540 stock units AT&T (T) director Luczo acquired pay out in cash after he leaves the board.
- Summary: Director Luczo received cash payout for stock units after board departure.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOMTh6VldXRkh3bFZaMk94Y3FNaXg2V0VMa1ZVSjh5bWVUTlJ6SWxPNWtUZ1Jqei1VTEpNNVVVRldUdHRZb2JVYmdvTEZWMkVPX3NOaWdvN0wzVm1iR09WN3YzRTdzRWpydTZ3TVB0eTh4eUM2UGt5UGhtQW45U2Q3a0dpbDdlWjNSSVhYUkFpUk9rV05pVDVGczN4TjlyY3pE?oc=5>

### AT&T (NYSE:T) Stock Rating Cut to "Sell" at Arete Research
- Summary: Arete Research downgraded AT&T to Sell.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxNV05MVERhUFpoLU43bmpoanFUTFVlZ2hJVS1LT25pZUNFOGR0bDZsbVN2WU5rVERFNFdlOU5XU012NC0zWTJkUWwtVFN3anVkdkxINlRwaFhRb1JIV09zV3R4RDYwN1FrdHlQbXd5YTFpR2dsU3ljSkdmOWx3elhTcklIXzJaYTlXOTVZQUtDWjg2dDRqV04xenQ3d3BqaEFXS2pwUm9uX1JQbFNvTGZxVlFRM1RBdw?oc=5>

### Free Cash Flow Outlook Could Be A Game Changer For AT&T Stock (T)
- Summary: AT&T’s free cash flow outlook may significantly influence its stock.
- Date: 2026-12-05 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPcGMzczhVN09GSk9qTWFrRlBmMzhUWHBOS1ZSN1JCS0l2a0xyZDVSMjh5dEFLQWEwdUtwVjdkUExVb0NROEdmR1hIRmhIMUJUSXVXQlN6YllKdVp6Qm9Venp5SnJpcFlzMDRULTA2ZmVsVklpR2hUbDVFOUVrVDNMWmZOaU9sUXdQUmhXcWdiVk1PUEk2OTdUWA?oc=5>

### Should You Bet on T Stock Amid Rising Earnings Estimate Revisions?
- Summary: Rising earnings estimate revisions could affect AT&T’s stock outlook.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxNNlQ5TzE3d0k5VlgybzdfUjRfSG84bXN2d0VQelJTUjdDRmlTZkpjRzVYd0JLeXRLM3JVaFRfZnlsYmhmVlI1a1h0SlhvM1h2LVFNdm5RQ2dUNi11MUtBSEdOZWxVaTdlUS13VENrdVc0Ui1TVFFreFU0TjlzWUZZUjRUV181TUZiZ09lRk1UWUhKZ3I2LVppQjAzaUt0X1VGdjlPR2pzOFJXUE9qZ094azR1M3FyRGN2Qzh4Qw?oc=5>

### AT&T Inc. (T) Stock Forecasts
- Summary: AT&T releases stock forecasts for investors.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNRENud0lScUg5Vzk4aEJkRmFPYm9vc3RVTTVyWldFSVRwQ21DUWlpdk5VMGRROVNCV09NM2JHN0E4a1luLW9yMEJiWkhpLVdoOTB4V1liWUYzc0wwQlZGUlI1VGNid3gwem1JTkZiVzJqM0J3dkoyYXRERXBvU0NYYVZwUVg2Z1EtQnRGUTVrZlg?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **T** | **12.25** | **1.45** | **7.45** | **5.30** | **154,265,239,552.00 USD** | **-5.50** |
| VZ | 12.36 | 1.89 | 7.54 | 1.50 | 200,805,793,792.00 USD | 25.24 |
| TMUS | 16.22 | 3.17 | 8.24 | 7.40 | 178,137,874,432.00 USD | -17.27 |
| BCE | 11.55 | 1.34 | 7.35 | 2.20 | 19,928,078,336.00 USD | -3.03 |

Peers fetched as_of: 2026-12-05; T reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-05

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 32,322,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 891,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/732717/000073271726000372/t-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimgFBVV95cUxNZks1c3JuN0VERmg4LV9KTTVfeUdMSEwyVUtaQ1lrZzJSSTdHazh2VWl2d0VHVUZkQ0F5TmhQY09CQ2NZN0NCNmlRbXcwZEJlOWMzRUl6X0NDMUNZUnVRclhnNkh0MVRoTWYzcy1jblhvSDZLbVBjaFdYNGdBMEZHX0lKbXpnZGFRazlYSldNZC1kQ0dYdkEtZWtB?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPSHBMOHJ2VUpPeTFfVGg1ZlR5WmIzZWdaMnRpVkF4YmxSSl9vYnRldlZUQVNqcUpQY1l4U0VDSkl1OWcya1IwLUJ0MFFRZTVNeE1XVkdQMGlvZTVSVUJ1bUVMRGptbUdhbXViUUxLVWhiZ2gzUDVheFItQzEtd0FMcWJUOXJDcGlGTURrZ25SZXl0TjNLb1ZfQk0tSmdDcmF3VmFjSk1mOEpsRkRB?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxQUHM0bkpfY3Q1ZE5jbFdEX3UtMU9UUXhyT2J3dnpQVEZNUF9lSzRUWFA3ZzBCMDVkOExKYVB1dVBObk5wdlJYbVVPY3h2RUY2MjAwT01NRlJJZi1LQTVaTmtwMVlaYW5kUmsyNDU0ZGh0MlNvalZtZmk2b1IxakZZZTZjX21uaU9CMjFtOHBGZ3hMSklDcGFGaGFzSWZrdVpENFphd3NmMWw3QU8xNkRKRWlIMC0xQQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNYTljUEtvdThHRnJkakFieEgwbEo1akRKa3RtVnlwNnk0UGs3NGdhUjdCVjNNX1dudDRhQXFDU1FjVXFORDFYZmtKQW55cE1HcjVraTlqR3VaVTViV1M0dm1wcFo5aWdTMElxNVRLQ2JQTzczSXpxelJTb1RRb1ZUVjlZZ1hhel82dU03NDRwYnFxRzRCUVR5SHVMMlk1aHUyQlpv?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxPalkyM3BJNzB0Qy1ZXzR3U0xLd2l3YUlqUHh3aTFPVFp1SjdKblNJcEhSeXFxbS1CR1RKeDhqdlVJZVJRLXRZeE5QMEdpbzBxTkVJZjItelR4Qmh2cFNuUVFxcjd5Q04ydEtyUVl5S1VYSmdZdnB5UkZIYWdTYURtY29SUUphNEJqdUd0ZU1uVXFQV1BaZ0pNdDBjdEhWUUF2bGRhM0VobFJtX0JkdWFoc2RGdw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPWEJnLUpPdEpTNHdHNVRLbXhqMGNfemZER21oUnlTX0loalluZUVJOWdJeFpVR1FpbkJxeHlBMmFNQlgweTlYZHlsZHNCblZfM1g4eUJOaF9ZUXlHU1BZelZOQWhBSGF3Q2Vrd24tal90bGYtUW1YQW00ODM1eDVqWFlDTWhsbS02dTJEMUFCWGFYamZuRlBQTXlvcUMzWjVI?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQb2N4ZXBEV0VVT1hPTVlCckZHSFJzWmVxcndOaGE5dmFUVnU3Q2hHZXVhMkdzRXNJU2p4NmdkQmlaeU5UWXl4U2QwT1VwOFJGNmpTYW1yRjNvYTFQUUVSTGhxOFpJVlVIREI3LW1xaENkRkk5U2hEaklDaUNDZnNQZ3ZXQkc5ZDlTY2FsNjNOX0lfRTRqTGVqSTByd0hjVGFm?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQSkh6WmF3elNMeThXSWR3UEVwc05Ebk5fNlYyaDRiVXF1UTdTSDNOaHZIU2Z2SGNQdGRoLUVyQkVHMzdnQzBKakZxemMwdlNyN1NBMDdicndUSTVwYVFUcXYxTXpwbW8xMjRZQUpnUlVINFMybmtMNW9Lc1M3WGV1eE1vYjU3Y2hIanhGR3h2U3ROLUlldnRiRTVaSQ?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNdDlDakUxQTMxeTNueG5OcEIwcFpBZGFXYlZoNnF6dmZVMm1DM184a2xGdkFiRXZpRF9wQkZPZnV5QWRTRzZOelZNS1hHNWI1a0QzSkNTRUlqRVQtaXBLbHU2Sl9IeXJxaHMzbXIxYTJwVlB3eVFUcW5RZjd2SUFSZGpGWURWVkw2Z3VId1hsM1ZrZw?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxPR2I0ZUpNT0gwQnBqa0xLc0VSZFNNcEFPS1pJRmxsZEVDTjdqQVQ2STdIdGxJTmxTMk9WMWZ1V1htakZHY1h0d1NMakZoM3I4N2ZLZkNvbm9nMVB6aHZSeVFkYWRCMTFVUHZjS2pYTVdEWDh4czMyc2FMcklaWXZpb2xra3JPaXI3dTFPZWstMmNiQQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNUWhXeHJ0eUpiZmJXOUlVZ3lmNjNQYWRPeW5ORUdLNU5TSFFGMXVFTzR4Z3dFN2Z4aTA4SUJtZXJQOVdHbUpEbEdBZGxzZWQwWm4wNExlaTRpM1ktZWdXUi14WkNjY0VLMVppaG1ka1BoSHVpZ2V5QVlYRkVlQmNvT1pjNDFIeUwtSEJud09mQXR6bUc1UTVOU0xfSUlWM2Nw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOMTh6VldXRkh3bFZaMk94Y3FNaXg2V0VMa1ZVSjh5bWVUTlJ6SWxPNWtUZ1Jqei1VTEpNNVVVRldUdHRZb2JVYmdvTEZWMkVPX3NOaWdvN0wzVm1iR09WN3YzRTdzRWpydTZ3TVB0eTh4eUM2UGt5UGhtQW45U2Q3a0dpbDdlWjNSSVhYUkFpUk9rV05pVDVGczN4TjlyY3pE?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxNV05MVERhUFpoLU43bmpoanFUTFVlZ2hJVS1LT25pZUNFOGR0bDZsbVN2WU5rVERFNFdlOU5XU012NC0zWTJkUWwtVFN3anVkdkxINlRwaFhRb1JIV09zV3R4RDYwN1FrdHlQbXd5YTFpR2dsU3ljSkdmOWx3elhTcklIXzJaYTlXOTVZQUtDWjg2dDRqV04xenQ3d3BqaEFXS2pwUm9uX1JQbFNvTGZxVlFRM1RBdw?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPcGMzczhVN09GSk9qTWFrRlBmMzhUWHBOS1ZSN1JCS0l2a0xyZDVSMjh5dEFLQWEwdUtwVjdkUExVb0NROEdmR1hIRmhIMUJUSXVXQlN6YllKdVp6Qm9Venp5SnJpcFlzMDRULTA2ZmVsVklpR2hUbDVFOUVrVDNMWmZOaU9sUXdQUmhXcWdiVk1PUEk2OTdUWA?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxNNlQ5TzE3d0k5VlgybzdfUjRfSG84bXN2d0VQelJTUjdDRmlTZkpjRzVYd0JLeXRLM3JVaFRfZnlsYmhmVlI1a1h0SlhvM1h2LVFNdm5RQ2dUNi11MUtBSEdOZWxVaTdlUS13VENrdVc0Ui1TVFFreFU0TjlzWUZZUjRUV181TUZiZ09lRk1UWUhKZ3I2LVppQjAzaUt0X1VGdjlPR2pzOFJXUE9qZ094azR1M3FyRGN2Qzh4Qw?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNY3JQSmEteHV5MGVXRmYzQ3lHOThQNnNJb0lxcVNXcnhCd0ZqX2s0RDFUNEFXeDMyV2JlbHhxeUQxWFJkY3pIX2xrTVpfblp3TGVreWd2YjU4X0VvUU9WaG1BNzVkcEhKNTJPQjM0NmMtM09FQ1Y5NXQ2cWRlazRLMWxkaC03VThtZWI4M1ZZSXRhdw?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNRENud0lScUg5Vzk4aEJkRmFPYm9vc3RVTTVyWldFSVRwQ21DUWlpdk5VMGRROVNCV09NM2JHN0E4a1luLW9yMEJiWkhpLVdoOTB4V1liWUYzc0wwQlZGUlI1VGNid3gwem1JTkZiVzJqM0J3dkoyYXRERXBvU0NYYVZwUVg2Z1EtQnRGUTVrZlg?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
