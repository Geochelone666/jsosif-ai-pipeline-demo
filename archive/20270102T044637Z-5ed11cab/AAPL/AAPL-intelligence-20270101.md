# AAPL Intelligence Report

- ticker: **AAPL**
- Report as_of: **2027-01-01**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/AAPL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AAPL/key-statistics/
- AI analysis snapshot as_of: **2027-01-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-02T04:49:12.511546+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 4, 'ai': 7, 'unknown': 0, 'irrelevant': 11})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20270101T051715Z-58433a06/AAPL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 13 named publishers; 1 exact duplicates; 22 HTTPS source links; largest publisher share 22.73%; oldest publication 2026-12-26

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 337.3300 |
| Return 1D (%) | -0.7795 |
| Return 1W (%) | -2.4127 |
| Return 1M (%) | -4.7090 |
| Return YTD (%) | 24.5145 |
| Return 1Y (%) | 24.5145 |
| Annualized volatility (%) | 25.4290 |
| Beta vs SPY | 0.5852 |
| Max drawdown (%) | -12.7062 |
| Sharpe (rf=0) | 0.9931 |
| Downside deviation (rf=0, %) | 17.4003 |
| Sortino (rf=0) | 1.4513 |
| Historical VaR 95% (1D, %) | 2.1065 |
| Historical ES 95% (1D, %) | 3.5516 |
| Correlation vs SPY | 0.3656 |
| Tracking error vs SPY (%) | 24.5684 |
| P/E (trailing) | 37.56 |
| P/B | 43.74 |
| EV/EBITDA | 28.81 |
| Revenue growth (%) | 11.70 |
| Forward P/E (estimate) | 31.91 |
| Gross margin (%) | 48.79 |
| Operating margin (%) | 33.01 |
| Return on equity (%) | 142.26 |
| Free cash flow yield (%) | 2.16 |
| MA50 | 345.5360 |
| Close vs MA50 (%) | -2.3749 |
| MA200 | 313.7067 |
| Close vs MA200 (%) | 7.5304 |
| RSI (14, Wilder) | 44.1047 |
| MACD (12,26) | -1.5422 |
| MACD signal (9) | -1.8316 |
| MACD histogram | 0.2894 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AAPL': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 337.3300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.7795 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.4127 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.7090 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 24.5145 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 24.5145 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.4290 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.4003 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.4513 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1065 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.5516 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3656 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.5684 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5852 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -12.7062 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9931 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 31.9050 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 48.7860 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 33.0100 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 142.2570 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.1554 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 37.5646 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 44.1047 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.2894 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.3749 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 7.5304 -> Clearly above the moving-average trend level.

## TAILWINDS

### Apple stock leads Mag 7 this year, but $345 level stands in the way (AAPL)
- Summary: Apple stock tops Mag 7 but $345 level is a hurdle.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQZEFBMU84MDlFRlFPczBwMGNHaFJIZlFYbFNQYy1LQWZkUG02RW5GUmw3Rjdyem1odXozazJBT2pGd0FSeGUyTmNVMHg1Y0kwdmFCaU85b2E4RGNUT2VqZUc1T2MyenBDT3lxXzBuUDNZQkN3R3RzTnVzNWxyaDl2cGxvVHhyUUQ1TGxoWWJBVFk0VHFXMFJrQWdFclk0QlNwRXJXYV9n?oc=5>

### Apple Stock (AAPL): A Premium Business Worth a Premium Price
- Summary: Apple’s stock is viewed as a premium business, suggesting strong investor confidence.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxOU3BVM2p2aF9oVUZLLXJXSXFzZVV1M050dUtjRVF4ekVoWjRuTFlMOGZlaHp5dkNBVzBlbHNmUC1VeWtMelNzaU9yNl8zYnJGVHMzRkZtZV9SUTNZY1RxSFE0MnZTU3VsUndOMFQ5STJVeG40NDRwb1pEajlHVldhTTFqNmdFaFBFdmJtcEsxSDR2LXFBcDVON2FsSzRWMjltTHVpekJQVmdfZ3lpYmJfZGVKX3VkZllRcUozNF85WTlOa0pSYW9MeGYtdk9VcGlRb3lPdDNVTi1tRjVa?oc=5>

### Apple (AAPL) Outshines Mag 7 Rivals in 2026 — Here’s What Wall Street Sees Next
- Summary: Wall Street expects Apple to outperform rivals in 2026, indicating future growth prospects.
- Date: 2027-01-01 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxQb1F2cEJadmVsY2ROU1c3SWF2X0p5Z3FEN29ndi12cVYtQk1YdXBmaUNheFZDejhiQkFVUWUycUxhNkFIX1Y2TGlmSWFNZ1RUUXBWRlJoc3h2V09WaDM3cDktd1lKenlDVnc2bzZCWDljSTNNa183QW5YTkFJQXJBZGJyMGlhb1lfMVlISHlLZ2d0RlN0akZ6N0dudVktSzh0TlJabVo5cw?oc=5>

## HEADWINDS

### Apple (AAPL) Stock Slips Near 50-Day Average at $340
- Summary: Apple (AAPL) Stock Slips Near 50-Day Average at $340
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxOeTZFWUhfMkVKOU9VZlJXME5za0cyS2p3djBJUnpxd1dLWUxJMkd4T3ZXb3JPbFlVYW9CeURtOF8wZ1ZrbzU5eG55TUxubzJFYzVscDBLTF8td24wWHNyVU9pZDdVeXlSN1Y2R24tYUZLbE9WdXZjLUxGWS1Gb0FCZkdqZ2p1SHc4TkhvbDdkM0k?oc=5>

### Apple Stock (AAPL) Slips amid Reports of Hackers Focusing on iOS Exploits
- Summary: Apple Stock (AAPL) Slips amid Reports of Hackers Focusing on iOS Exploits
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQajdpZE1pUXFmazRaNzhLOWlsd1BENU1NZlJuM0FMV2MydExkcFdTUlZGMnlkLWJJeTUydTBES08zUE9SYk04ay0wVExaRXhTRUtiTmFXR0Z2WUc3Yk5yb245VjNJNnJMekhSLW9tSXZwQWp4bElWcHRYNzNkLWJRXzYxSU0yMFNRaG9UTjE0TjZQOUJ2M0dOWlY4SkV4d29QQlJR?oc=5>

### Apple (AAPL) Falls 0.6%, GF Score 91/100
- Summary: Apple (AAPL) Falls 0.6%, GF Score 91/100
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMifkFVX3lxTE1QNDJJZllwSXM0UndndE5BbTJLMEJ4OGRodTlfb0lLeEVtTUt5LTNXWE5YMjZJdDVva3dta0l5RkVNNm1FZGlFQ045NkVvYnlJSUR0VnJuY09TLXE0WG1PWWV1U0VXakh1blpMaHltUzNJMzNsaHBOLThlSHEzdw?oc=5>

### Apple: Tactical Short, Long-Term Hold (NASDAQ:AAPL)
- Summary: Analyst recommends short position, long-term hold.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiggFBVV95cUxOakg1WnhsZlA2UlhDMGFiYTN4M2JwQzZ4cUZtbGxVcEV6TDJSSVdxSm5vVlp3cl9FaVhSQTBXYnNCbGNTTzh2d3VxUXRhRUdja2wzWjAyb1hiYVJZQ3ZRU1pIWENFSHlPQWlsOXJ6Nl9DZk1jemc4YzUtMTRCc3VyOVFR?oc=5>

### Apple (AAPL) Down 0.1%: GF Value $302.79 vs $343.40
- Summary: Apple shares down 0.1%, GF value $302.79 vs $343.40.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxQdEZmTTlSNkhZSWhJR0lleGR0TVNnMjBFSU1qVDZ6VF9kRmN3bThSRzN1ZE53NloxOEhuaFNNUjBvYU9tdGMzanFNWkJlcm1FaXhtTHNBa3p5YkVKYUt0c29mT0Q0LXFJSUhkdkhKeGFKWFlueFdVSEJpc25RUm10X0lrNFVpb29y?oc=5>

## CATALYSTS

### Apple (AAPL) Stock Looks Fully Valued On Cash Flow Alone
- Summary: Apple (AAPL) Stock Looks Fully Valued On Cash Flow Alone
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxNaElHZ29ZZ01uUFRvWC1Rc2hCdU1yNm1lRmdPeUc1VVk5WjBIX0VmdjA0QzI1OVp6emtOMjZsV01qcFBpc1pmU1hUb3JGMlpxYndVN21TZzF3bjgxWmtvWFNuTEZZZldabGVqQXl3czdSR0sxLW9YSUtnZksxX3dJeEhWcFpiOEw3S2xHU0p6RHEtYWJFOG0xQlpJOXQyZXducHJHTVNjcGp0Um9fLU93WUo2Z1c?oc=5>

### Apple agrees to pay Samsung 30% more for mobile memory chips: report (AAPL)
- Summary: Apple to pay Samsung 30% more for memory chips.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQci1wVldiLU1hbFpDY1VMLTFnRU9jX3VERTd5WXlBYzhpTW5OMDNFbmNtRjRNUkl5UkVPcDFTOTRnSkV1a3FFVXp5cGxXNjF1N2xsUk5CTGtWSU1maVQ4djdBNnU1c1htdVBZRk9idnByeVRUQU9ObVM0ZkhKSUNFbWttN0RISFptS2d1UUx6UTVjbDg3Y1NKSVZPUzFtY3BWRE82YkEtTjNkbnJKdmRRZmp3?oc=5>

## RISKS

### Hackers race to develop Apple iPhone exploit that could affect millions of devices: report (AAPL)
- Summary: Report indicates hackers are developing an iPhone exploit potentially impacting millions of Apple devices.
- Date: 2026-12-31 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPbXlyWjJZSnV1SGhnNmdUNV8wR0xvQUgzak5NRWd2bHFXMjllelpJbmdzY2VuMFZaZkRrbW9lb0JZZUt6Q0lza1FNa3o1X0xja254MGQ3OE5ZZHF3SGsyM29MYVZPclc0cTdnbWNwbno2eENfbktkaEZMQ3UwQVdqUElHcm9fRzA2SklUOFgtWTV1cVpOdV9UZnFwODlKOEc4NzJtR2hBdHlMUklRdnptcEU5SkNnemhMVTFCb0NR?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AAPL** | **37.56** | **43.74** | **28.81** | **11.70** | **4,902,140,510,208.00 USD** | **24.51** |
| MSFT | 23.87 | 7.22 | 16.85 | 18.80 | 3,396,072,898,560.00 USD | -4.66 |
| GOOGL | 14.69 | 5.24 | 18.12 | 24.70 | 3,457,687,486,464.00 USD | -9.90 |
| SONY | 19.62 | 2.84 | 0.30 | 10.30 | 152,964,481,024.00 USD | 2.70 |

Peers fetched as_of: 2027-01-01; AAPL reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-01-28 (yfinance; expected dates may change)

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
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 62,900,000,000.00 USD; period 2018-07-01/2018-09-29; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 29,789,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/320193/000032019326000026/aapl-20260926.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMipgFBVV95cUxQZEFBMU84MDlFRlFPczBwMGNHaFJIZlFYbFNQYy1LQWZkUG02RW5GUmw3Rjdyem1odXozazJBT2pGd0FSeGUyTmNVMHg1Y0kwdmFCaU85b2E4RGNUT2VqZUc1T2MyenBDT3lxXzBuUDNZQkN3R3RzTnVzNWxyaDl2cGxvVHhyUUQ1TGxoWWJBVFk0VHFXMFJrQWdFclk0QlNwRXJXYV9n?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxOU3BVM2p2aF9oVUZLLXJXSXFzZVV1M050dUtjRVF4ekVoWjRuTFlMOGZlaHp5dkNBVzBlbHNmUC1VeWtMelNzaU9yNl8zYnJGVHMzRkZtZV9SUTNZY1RxSFE0MnZTU3VsUndOMFQ5STJVeG40NDRwb1pEajlHVldhTTFqNmdFaFBFdmJtcEsxSDR2LXFBcDVON2FsSzRWMjltTHVpekJQVmdfZ3lpYmJfZGVKX3VkZllRcUozNF85WTlOa0pSYW9MeGYtdk9VcGlRb3lPdDNVTi1tRjVa?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNNHhpaWd2VUdRRDU5dHhSdVFiTDVlaXNVeW9XSXJvdFJpZGdfWGZBSmZIWU05dEY3dDZyZGpHZVJoeWdiWTN6d1YySHVIbHR0bjJJclVmT2FwYzZ4b2Y4WVhkNEFrTU9rN2ZZODFSNTRFRDFaUTFzU3FDdndVSXIyVmk2RTJEQ2xNWS1DWGpWRWdFRmxfZ1otRDB4M3pyMms?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQb1F2cEJadmVsY2ROU1c3SWF2X0p5Z3FEN29ndi12cVYtQk1YdXBmaUNheFZDejhiQkFVUWUycUxhNkFIX1Y2TGlmSWFNZ1RUUXBWRlJoc3h2V09WaDM3cDktd1lKenlDVnc2bzZCWDljSTNNa183QW5YTkFJQXJBZGJyMGlhb1lfMVlISHlLZ2d0RlN0akZ6N0dudVktSzh0TlJabVo5cw?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxOeTZFWUhfMkVKOU9VZlJXME5za0cyS2p3djBJUnpxd1dLWUxJMkd4T3ZXb3JPbFlVYW9CeURtOF8wZ1ZrbzU5eG55TUxubzJFYzVscDBLTF8td24wWHNyVU9pZDdVeXlSN1Y2R24tYUZLbE9WdXZjLUxGWS1Gb0FCZkdqZ2p1SHc4TkhvbDdkM0k?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQajdpZE1pUXFmazRaNzhLOWlsd1BENU1NZlJuM0FMV2MydExkcFdTUlZGMnlkLWJJeTUydTBES08zUE9SYk04ay0wVExaRXhTRUtiTmFXR0Z2WUc3Yk5yb245VjNJNnJMekhSLW9tSXZwQWp4bElWcHRYNzNkLWJRXzYxSU0yMFNRaG9UTjE0TjZQOUJ2M0dOWlY4SkV4d29QQlJR?oc=5
- https://news.google.com/rss/articles/CBMifkFVX3lxTE1QNDJJZllwSXM0UndndE5BbTJLMEJ4OGRodTlfb0lLeEVtTUt5LTNXWE5YMjZJdDVva3dta0l5RkVNNm1FZGlFQ045NkVvYnlJSUR0VnJuY09TLXE0WG1PWWV1U0VXakh1blpMaHltUzNJMzNsaHBOLThlSHEzdw?oc=5
- https://news.google.com/rss/articles/CBMiggFBVV95cUxOakg1WnhsZlA2UlhDMGFiYTN4M2JwQzZ4cUZtbGxVcEV6TDJSSVdxSm5vVlp3cl9FaVhSQTBXYnNCbGNTTzh2d3VxUXRhRUdja2wzWjAyb1hiYVJZQ3ZRU1pIWENFSHlPQWlsOXJ6Nl9DZk1jemc4YzUtMTRCc3VyOVFR?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxQdEZmTTlSNkhZSWhJR0lleGR0TVNnMjBFSU1qVDZ6VF9kRmN3bThSRzN1ZE53NloxOEhuaFNNUjBvYU9tdGMzanFNWkJlcm1FaXhtTHNBa3p5YkVKYUt0c29mT0Q0LXFJSUhkdkhKeGFKWFlueFdVSEJpc25RUm10X0lrNFVpb29y?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxNaElHZ29ZZ01uUFRvWC1Rc2hCdU1yNm1lRmdPeUc1VVk5WjBIX0VmdjA0QzI1OVp6emtOMjZsV01qcFBpc1pmU1hUb3JGMlpxYndVN21TZzF3bjgxWmtvWFNuTEZZZldabGVqQXl3czdSR0sxLW9YSUtnZksxX3dJeEhWcFpiOEw3S2xHU0p6RHEtYWJFOG0xQlpJOXQyZXducHJHTVNjcGp0Um9fLU93WUo2Z1c?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQci1wVldiLU1hbFpDY1VMLTFnRU9jX3VERTd5WXlBYzhpTW5OMDNFbmNtRjRNUkl5UkVPcDFTOTRnSkV1a3FFVXp5cGxXNjF1N2xsUk5CTGtWSU1maVQ4djdBNnU1c1htdVBZRk9idnByeVRUQU9ObVM0ZkhKSUNFbWttN0RISFptS2d1UUx6UTVjbDg3Y1NKSVZPUzFtY3BWRE82YkEtTjNkbnJKdmRRZmp3?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPbXlyWjJZSnV1SGhnNmdUNV8wR0xvQUgzak5NRWd2bHFXMjllelpJbmdzY2VuMFZaZkRrbW9lb0JZZUt6Q0lza1FNa3o1X0xja254MGQ3OE5ZZHF3SGsyM29MYVZPclc0cTdnbWNwbno2eENfbktkaEZMQ3UwQVdqUElHcm9fRzA2SklUOFgtWTV1cVpOdV9UZnFwODlKOEc4NzJtR2hBdHlMUklRdnptcEU5SkNnemhMVTFCb0NR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
