# T Intelligence Report

- ticker: **T**
- Report as_of: **2026-12-03**
- Market data as_of: **2026-12-03**
- Quant sources: https://finance.yahoo.com/quote/T/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/T/key-statistics/
- AI analysis snapshot as_of: **2026-12-03**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-04T13:13:41.050695+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 16, 'rule': 4, 'ai': 5, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261203T233837Z-aa635912/T** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 16 unique headlines; 10 named publishers; 0 exact duplicates; 16 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-11-28

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 22.8900 |
| Return 1D (%) | -0.6941 |
| Return 1W (%) | -0.3483 |
| Return 1M (%) | 7.0126 |
| Return YTD (%) | -3.4535 |
| Return 1Y (%) | -5.2838 |
| Annualized volatility (%) | 28.7990 |
| Beta vs SPY | -0.3225 |
| Max drawdown (%) | -28.8854 |
| Sharpe (rf=0) | -0.0439 |
| Downside deviation (rf=0, %) | 21.9639 |
| Sortino (rf=0) | -0.0575 |
| Historical VaR 95% (1D, %) | 2.8546 |
| Historical ES 95% (1D, %) | 4.6484 |
| Correlation vs SPY | -0.1681 |
| Tracking error vs SPY (%) | 34.6436 |
| P/E (trailing) | 12.31 |
| P/B | 1.45 |
| EV/EBITDA | 7.45 |
| Revenue growth (%) | 5.30 |
| Forward P/E (estimate) | 8.82 |
| Gross margin (%) | 59.74 |
| Operating margin (%) | 22.59 |
| Return on equity (%) | 11.61 |
| Free cash flow yield (%) | 7.76 |
| MA50 | 22.7024 |
| Close vs MA50 (%) | 0.8265 |
| MA200 | 24.1343 |
| Close vs MA200 (%) | -5.1558 |
| RSI (14, Wilder) | 55.2214 |
| MACD (12,26) | 0.1533 |
| MACD signal (9) | 0.0211 |
| MACD histogram | 0.1322 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'T': 295, 'SPY': 295}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 22.8900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.6941 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.3483 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 7.0126 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -3.4535 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -5.2838 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 28.7990 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.9639 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0575 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.8546 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.6484 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1681 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.6436 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.3225 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.8854 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0439 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.8190 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 59.7420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 22.5930 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.6130 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.7574 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 12.3065 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 55.2214 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.1322 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.8265 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -5.1558 -> Clearly below the moving-average trend level.

## TAILWINDS

### AT&T (NYSE:T) Stock Price Up 1.1% - Here's What Happened
- Summary: AT&T (NYSE:T) Stock Price Up 1.1% - Here's What Happened
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPSHBMOHJ2VUpPeTFfVGg1ZlR5WmIzZWdaMnRpVkF4YmxSSl9vYnRldlZUQVNqcUpQY1l4U0VDSkl1OWcya1IwLUJ0MFFRZTVNeE1XVkdQMGlvZTVSVUJ1bUVMRGptbUdhbXViUUxLVWhiZ2gzUDVheFItQzEtd0FMcWJUOXJDcGlGTURrZ25SZXl0TjNLb1ZfQk0tSmdDcmF3VmFjSk1mOEpsRkRB?oc=5>

### AT&T upgraded by Wells Fargo with a new price target
- Summary: AT&T upgraded by Wells Fargo with a new price target
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNZks1c3JuN0VERmg4LV9KTTVfeUdMSEwyVUtaQ1lrZzJSSTdHazh2VWl2d0VHVUZkQ0F5TmhQY09CQ2NZN0NCNmlRbXcwZEJlOWMzRUl6X0NDMUNZUnVRclhnNkh0MVRoTWYzcy1jblhvSDZLbVBjaFdYNGdBMEZHX0lKbXpnZGFRazlYSldNZC1kQ0dYdkEtZWtB?oc=5>

### AT&T Inc. (T) Stock: Rolls Out 12-Day Holiday Campaign With 10,000 Chances to Win
- Summary: AT&T Inc. (T) Stock: Rolls Out 12-Day Holiday Campaign With 10,000 Chances to Win
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxON2EwMW0tb0NteklFU2hJZUJqUkdkbUkzUWdKYjR1Nk0xdDVhVVplSGFWVlBXOTZNY0tVei1ub09mRFNlTWpzZ2I2ckRCSUxqZW0xc3JaaTRpVVRaMVpWMnJocmNhd0tjWXV3RkMwbTJQVVRZOHRxY1YybmNrTW5zbEVOVkFreVFraXgzcl9tSng0bGY0NkJZN2J0UWkxdUI1?oc=5>

### Should You Buy AT&T Stock For Its Cash?
- Summary: Question about buying AT&T stock for its cash dividends.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxOVnpBNG5hWTNILUh6NmJRQTFrMHpmVU5MZlBfTlBXbXl4SEMxU2ZjWkl5VTVjbnd5WEVpUGZINXRZamFpWWstNmtLT0VYTXl0YXc0endVNUszb0JLSFlzY01kMU5nSUozUnlzWkk4WnV3cElJeUItMFluVmJ3dmdhdVRtOWFPUDR6?oc=5>

### AT&T: 9.67 Times Earnings And A Debt Load The FCF Can Handle (NYSE:T)
- Summary: AT&T’s strong earnings multiple and manageable debt suggest a solid financial position, potentially boosting investor confidence.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQN0xPOXg4WTVKX2RGNnd2NTZkaWdIelNDQjgzUzdvbUQ0bk5rRWtOLVpVNk95eGNyVG1sSGU1M0ctYjc1dVg1eGVpaGNVZnhTS2R3VHFjcWlDTG12YzhUcHZwdW1sSjJLUk1zX0NyQkpwSEY0ZDBLNTEyRzc3SWpOazZqVzBNVGFoWWhSaG9BSndPU00?oc=5>

### Should You Bet on T Stock Amid Rising Earnings Estimate Revisions?
- Summary: Investors consider AT&T stock as earnings estimates rise, suggesting potential upside. Analysts note improved outlook but caution on market volatility.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOa1Jlb29jUE9zRFRNZXVsV0prTGd6UFNaTENobnMwRDJuSDZjXzBkREZ4SEN3UmNDVkZXTFpsUE5Bd2hVWUZ1TmM0VFFJSVRpczdLeVhRNDMxTzNsdzhQRkhJTU9PbWtaRGlUaDhTYldnRGoyeGlKcUdrQ2J0UHA2RFJka1pmd2F1NnlPTmkxWGdVcDhudWRhekZR?oc=5>

### This AT&T Analyst Is No Longer Bearish; Here Are Top 5 Upgrades For Thursday
- Summary: An analyst shifts from bearish to bullish on AT&T, recommending upgrades. The change reflects optimism about the company's performance and future prospects.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxQUHM0bkpfY3Q1ZE5jbFdEX3UtMU9UUXhyT2J3dnpQVEZNUF9lSzRUWFA3ZzBCMDVkOExKYVB1dVBObk5wdlJYbVVPY3h2RUY2MjAwT01NRlJJZi1LQTVaTmtwMVlaYW5kUmsyNDU0ZGh0MlNvalZtZmk2b1IxakZZZTZjX21uaU9CMjFtOHBGZ3hMSklDcGFGaGFzSWZrdVpENFphd3NmMWw3QU8xNkRKRWlIMC0xQQ?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### AT&T Is A Black Friday Bargain With A Nice Dividend Yield
- Summary: AT&T Is A Black Friday Bargain With A Nice Dividend Yield
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQSkh6WmF3elNMeThXSWR3UEVwc05Ebk5fNlYyaDRiVXF1UTdTSDNOaHZIU2Z2SGNQdGRoLUVyQkVHMzdnQzBKakZxemMwdlNyN1NBMDdicndUSTVwYVFUcXYxTXpwbW8xMjRZQUpnUlVINFMybmtMNW9Lc1M3WGV1eE1vYjU3Y2hIanhGR3h2U3ROLUlldnRiRTVaSQ?oc=5>

### Why Is AT&T Stock's Cash Yield So High?
- Summary: AT&T's high cash yield attracts investors, potentially boosting stock demand.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxPR2I0ZUpNT0gwQnBqa0xLc0VSZFNNcEFPS1pJRmxsZEVDTjdqQVQ2STdIdGxJTmxTMk9WMWZ1V1htakZHY1h0d1NMakZoM3I4N2ZLZkNvbm9nMVB6aHZSeVFkYWRCMTFVUHZjS2pYTVdEWDh4czMyc2FMcklaWXZpb2xra3JPaXI3dTFPZWstMmNiQQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **T** | **12.31** | **1.45** | **7.45** | **5.30** | **154,197,868,544.00 USD** | **-5.28** |
| VZ | 12.10 | 1.85 | 7.46 | 1.50 | 196,578,295,808.00 USD | 24.38 |
| TMUS | 16.27 | 3.18 | 8.26 | 7.40 | 178,720,473,088.00 USD | -17.20 |
| BCE | 11.36 | 1.32 | 7.32 | 2.20 | 19,601,692,672.00 USD | -4.45 |

Peers fetched as_of: 2026-12-03; T reuses existing data (market data as_of: 2026-12-03); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-03

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMirAFBVV95cUxPSHBMOHJ2VUpPeTFfVGg1ZlR5WmIzZWdaMnRpVkF4YmxSSl9vYnRldlZUQVNqcUpQY1l4U0VDSkl1OWcya1IwLUJ0MFFRZTVNeE1XVkdQMGlvZTVSVUJ1bUVMRGptbUdhbXViUUxLVWhiZ2gzUDVheFItQzEtd0FMcWJUOXJDcGlGTURrZ25SZXl0TjNLb1ZfQk0tSmdDcmF3VmFjSk1mOEpsRkRB?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNZks1c3JuN0VERmg4LV9KTTVfeUdMSEwyVUtaQ1lrZzJSSTdHazh2VWl2d0VHVUZkQ0F5TmhQY09CQ2NZN0NCNmlRbXcwZEJlOWMzRUl6X0NDMUNZUnVRclhnNkh0MVRoTWYzcy1jblhvSDZLbVBjaFdYNGdBMEZHX0lKbXpnZGFRazlYSldNZC1kQ0dYdkEtZWtB?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxON2EwMW0tb0NteklFU2hJZUJqUkdkbUkzUWdKYjR1Nk0xdDVhVVplSGFWVlBXOTZNY0tVei1ub09mRFNlTWpzZ2I2ckRCSUxqZW0xc3JaaTRpVVRaMVpWMnJocmNhd0tjWXV3RkMwbTJQVVRZOHRxY1YybmNrTW5zbEVOVkFreVFraXgzcl9tSng0bGY0NkJZN2J0UWkxdUI1?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxOVnpBNG5hWTNILUh6NmJRQTFrMHpmVU5MZlBfTlBXbXl4SEMxU2ZjWkl5VTVjbnd5WEVpUGZINXRZamFpWWstNmtLT0VYTXl0YXc0endVNUszb0JLSFlzY01kMU5nSUozUnlzWkk4WnV3cElJeUItMFluVmJ3dmdhdVRtOWFPUDR6?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQN0xPOXg4WTVKX2RGNnd2NTZkaWdIelNDQjgzUzdvbUQ0bk5rRWtOLVpVNk95eGNyVG1sSGU1M0ctYjc1dVg1eGVpaGNVZnhTS2R3VHFjcWlDTG12YzhUcHZwdW1sSjJLUk1zX0NyQkpwSEY0ZDBLNTEyRzc3SWpOazZqVzBNVGFoWWhSaG9BSndPU00?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOa1Jlb29jUE9zRFRNZXVsV0prTGd6UFNaTENobnMwRDJuSDZjXzBkREZ4SEN3UmNDVkZXTFpsUE5Bd2hVWUZ1TmM0VFFJSVRpczdLeVhRNDMxTzNsdzhQRkhJTU9PbWtaRGlUaDhTYldnRGoyeGlKcUdrQ2J0UHA2RFJka1pmd2F1NnlPTmkxWGdVcDhudWRhekZR?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxQUHM0bkpfY3Q1ZE5jbFdEX3UtMU9UUXhyT2J3dnpQVEZNUF9lSzRUWFA3ZzBCMDVkOExKYVB1dVBObk5wdlJYbVVPY3h2RUY2MjAwT01NRlJJZi1LQTVaTmtwMVlaYW5kUmsyNDU0ZGh0MlNvalZtZmk2b1IxakZZZTZjX21uaU9CMjFtOHBGZ3hMSklDcGFGaGFzSWZrdVpENFphd3NmMWw3QU8xNkRKRWlIMC0xQQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQSkh6WmF3elNMeThXSWR3UEVwc05Ebk5fNlYyaDRiVXF1UTdTSDNOaHZIU2Z2SGNQdGRoLUVyQkVHMzdnQzBKakZxemMwdlNyN1NBMDdicndUSTVwYVFUcXYxTXpwbW8xMjRZQUpnUlVINFMybmtMNW9Lc1M3WGV1eE1vYjU3Y2hIanhGR3h2U3ROLUlldnRiRTVaSQ?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxPR2I0ZUpNT0gwQnBqa0xLc0VSZFNNcEFPS1pJRmxsZEVDTjdqQVQ2STdIdGxJTmxTMk9WMWZ1V1htakZHY1h0d1NMakZoM3I4N2ZLZkNvbm9nMVB6aHZSeVFkYWRCMTFVUHZjS2pYTVdEWDh4czMyc2FMcklaWXZpb2xra3JPaXI3dTFPZWstMmNiQQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
