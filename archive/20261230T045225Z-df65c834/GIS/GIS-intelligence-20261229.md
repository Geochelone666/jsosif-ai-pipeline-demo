# GIS Intelligence Report

- ticker: **GIS**
- Report as_of: **2026-12-29**
- Market data as_of: **2026-12-29**
- Quant sources: https://finance.yahoo.com/quote/GIS/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/GIS/key-statistics/
- AI analysis snapshot as_of: **2026-12-29**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-30T05:06:01.246119+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 15, 'rule': 3, 'ai': 9, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261229T055141Z-13bf21da/GIS** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 1, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 15 unique headlines; 6 named publishers; 0 exact duplicates; 15 HTTPS source links; largest publisher share 26.67%; oldest publication 2026-12-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 30.9800 |
| Return 1D (%) | -1.2117 |
| Return 1W (%) | 2.1768 |
| Return 1M (%) | -13.5844 |
| Return YTD (%) | -28.7798 |
| Return 1Y (%) | -29.4173 |
| Annualized volatility (%) | 31.7126 |
| Beta vs SPY | -0.3437 |
| Max drawdown (%) | -35.6242 |
| Sharpe (rf=0) | -0.9449 |
| Downside deviation (rf=0, %) | 22.4091 |
| Sortino (rf=0) | -1.3373 |
| Historical VaR 95% (1D, %) | 3.0349 |
| Historical ES 95% (1D, %) | 3.9673 |
| Correlation vs SPY | -0.1718 |
| Tracking error vs SPY (%) | 37.8128 |
| P/E (trailing) | N/A |
| P/B | 1.96 |
| EV/EBITDA | 9.14 |
| Revenue growth (%) | -4.10 |
| Forward P/E (estimate) | 10.19 |
| Gross margin (%) | 32.82 |
| Operating margin (%) | 14.50 |
| Return on equity (%) | -5.20 |
| Free cash flow yield (%) | 4.88 |
| MA50 | 33.3718 |
| Close vs MA50 (%) | -7.1671 |
| MA200 | 34.3759 |
| Close vs MA200 (%) | -9.8787 |
| RSI (14, Wilder) | 41.4411 |
| MACD (12,26) | -0.8837 |
| MACD signal (9) | -0.9278 |
| MACD histogram | 0.0441 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'GIS': 312, 'SPY': 312}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 30.9800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.2117 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.1768 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -13.5844 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -28.7798 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -29.4173 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.7126 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.4091 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.3373 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.0349 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9673 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1718 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 37.8128 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.3437 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -35.6242 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.9449 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 10.1857 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 32.8240 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 14.5030 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: -5.2010 -> Adjusted price fell over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.8750 -> No interpretation rule is available for this metric.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 41.4411 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0441 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -7.1671 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -9.8787 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### General Mills (GIS) Stock Sees Fair Value Cut As Analysts Weigh Costs And Volume Pressure
- Summary: General Mills (GIS) Stock Sees Fair Value Cut As Analysts Weigh Costs And Volume Pressure
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQbUw0cWNtWVh1YkdZQ0M2bF9rTW9IcFN0cW03Y2FWZVQxUHRXMGpqMkNBNVdnNzlZd3YxdEU4VDBRalNWSENwSGRZNVYzLURpcnpKUDdyWVV0eEVzMXhzVkVmY1dreXdGbkJCaklmYXpGbVFhR2c0OGF4QWthOGRkOTdhMzhJckF4c3E5RUdTYzMyRTZJNWpHcg?oc=5>

### General Mills (GIS) Appoints Dana McNabb As CEO As Dividend Questions Grow
- Summary: General Mills (GIS) Appoints Dana McNabb As CEO As Dividend Questions Grow
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQZlZVdHdNYm1FbEhPRkdyOXJMQ3pPQWExRGoxT3B0TFM2MXpXY2cxNVhqelJtbHZxRU9HaV9hOHZaZGd1ckpYbUMxaXJXRUFHWDZPTmJYZ1QtdkJZaU1WaXJiLUsxUTBEdkdJYTlMX294QzFvdHFQX2E0V2VFZVBIb3pzMl9ZRFhKMnJCVWx0MGEwaTMwbVpqWlJ6M1k?oc=5>

### General Mills Gets a New CEO Jan. 1. Conagra’s New CEO Halved the Dividend in 6 Weeks
- Summary: General Mills Gets a New CEO Jan. 1. Conagra’s New CEO Halved the Dividend in 6 Weeks
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxPcmRpZEVFNDFNWVN5enZ1cUp5RzFtLTFEZ01PTk5XZ3lrQ3BlckRHaW9EUUJaa2llSHY4S25iaGNiV1NPSFlUd3kxaDJ3X29TUFdDRlVSTl9KWlcyb1prM2VnWlNFVHR3dUF0Z2tpNEY4RkYyNERENVBTYlhzeEgwbTBfUG5QbDBUdkV4LVVnNktKdENiNHc?oc=5>

### General Mills (GIS) Stock May Be Reasonable After CMO Appointment
- Summary: CMO appointment may stabilize stock, indicating management confidence.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOS1RTSW1DTXh3Q0NORmZINnQ5cmlSZTI5R0hqa2g0cFEtMmg5dnlnZWtRWEQ0VHI0NGRkalVfR2tGckUyVTNndG9CSF9FcWx6QmJWR2o4N2lyaXlxUUJtZFVJeExRR0VVX3ktVzNDdVkyYUl4QTdtVkp6YzZIeWhPWkg2M1U1ODlFUFNNMHZUa2dwclg5MmlZ?oc=5>

### How Big Could General Mills Stock’s Next Fall Be?
- Summary: Speculation on potential decline of GIS stock, analyzing factors that could drive a future drop.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQSVY1cElpVm9OMVgwa3lLazFOZHpSdzlCd2QzS2pJVE1URW5mN2RSQTlFLUxpZDk2ZDVCMU9NdjVEazBQeDMtTk5WbWk4VFFTVl9lZUNMS3FvMUdMVGRxME9KcW5lYVQ0RHJpM2w3TXowdG9pT2VWR3pVZWp0alVkWlhaN01mN0ItMlQwaGxPcjBKOU1XQUNBQ3hxMWJhMFFPdmUwX2VobWdKbExj?oc=5>

### How Dividend Coverage Concerns At General Mills (GIS) Have Changed Its Investment Story
- Summary: General Mills faces dividend coverage worries, potentially affecting investor perception and future dividend sustainability.
- Date: 2026-12-26 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxPTzlwYkQzd01DOUo1N0VramFGcV85Q05KbzByYWd0X0Ntd2pTNloySUVRM0t4cC1nLXl1Y0hhUFFrblliLXFYY3JfbExKNkdnVzdyN0l1UDI2em5IR2NaR3h3cGlPZ19JcFN1UGlCdXA4QXpGUXlBN3NhTU1RQzVQQmtUNEVCVDg0U0pMZXJGdGl1cGJTemZtaEV1WXpjMnVfVmZlVnUycHl3T1NMMlY2cnJQbjFXekVVRXN3bXdZRkdaenlCT1BOX181Z2I5cG9pNUx4MWRMdEZ3d9IB3wFBVV95cUxPY18xNHVfdHp1UldzUk5zWHp6SFFMSzJCVFBVM0x3MFNVRjFyc1IzeEI3bWY1Yk9vM3Bac0RGQUU2T21Dc3JhY04xNm5KVjEzLXlwYndOVEltTkp6dktaQzBlQ2hqdGNDeXF0Z2l2aDZRbExfV3NXcl9FUjQ5Nkw1dGoxcWNUenhiUFdJWmVWQ3p4VUU4dFFaSUtHdEhhT2FLa0g2THd3eEF0cWRTd2tDR0dWWmg1aW9HRklKWFl2RTliWFN6dkpfZ0hVSEtuX2JLSjB1TkdRcGFwazF4dFdV?oc=5>

### Better Dividend Stock: Procter & Gamble vs. General Mills
- Summary: Comparison of dividend yields and stability between P&G and General Mills, highlighting P&G as a more attractive dividend stock.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxQZjZ1QmdKYTFlOVEzbENwOFdkR2t0WjJ4S1NXSjhoTXIyWnJhM3NiX3dMTWxHeUZHcjQ2c1FVUFNucUowclJVWVZCU2MtMXFucVZkcHVYbGIzT1RxLTlFMVZTSlAxYUtFY0wtNHNmTG52bVo4S055QlY1RURXUmNhak1Zd3JTZw?oc=5>

### Hormel and General Mills Serve Up Hefty Dividends at Bargain-Bin Prices
- Summary: General Mills announces a substantial dividend payout, signaling strong cash flow and shareholder return strategy.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNZlUyZVVBeFRieHBpZGFqVTNTRzh0WEZqeW1ZTFVyNFAwbGNtX3phbVFrZ1BDbmlzLVlUQ0x2azBxTGJqYnZkRGxrR0dfUllaRnptN2FSWm4tVUNrNl9lUjJUdEhsQXdZekJBdld6UW9ZRXFaSjgxOVpaZko1bDZ2N1VaU2xwcFdZN3BJQlVlZV9fMG9YUVB3cWJmNDJUZw?oc=5>

### Stamos Capital Partners, L.P.'s General Mills Inc(GIS) Holding History
- Summary: Details of Stamos Capital Partners' stake in General Mills, reflecting ownership structure and institutional investment.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxQM2VIX3g1bkVNbXUxckdOWGxHNHZUQlY4eFZsZjJPNDdEQUZVaUl0cXIwY1NiWE8xdWpzR2lNampDN1ZrVENoYlNPa2UtemluX2ZmUVJrSzhPUEc1SG1GM0JZcU1FNTYzUHBFY3lkY2xzbk9UaTk4WXpQUWREUWtTaWhYZ3E5Y2c?oc=5>

### General Mills (GIS) Names Dana McNabb As CEO Effective January 1
- Summary: General Mills appoints Dana McNabb as new CEO, marking a leadership transition for the company.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxQLXNyX1hGQ1MzdU5VdDdKR3hPRGY1WG9vUW40aGQtZE9QVTJKT3AyRTR2T3RPbE4yaTRoSVU5cnlYaDNXb19FaFFUdDJ0TUFLdXltM3BfdEYzVk9aeUtncHlkS2JZOGJrY0N5ZEIzN0toME5BbHpDM0VBT3lONFVya053bVdvZGd3X0dKeV9DcU1LaGRVUGt4NFlpVDZIaEZ2Um5hN192a01fa0FnRFJJRnRlTks4R3lFa01fZTNGYno5UVVJakxJY2gtV2tlc1VHejhzV3ZMWjQ5UdIB3wFBVV95cUxPbmhXQ3RpQlFfM1ZsZkctcEF3YkRsNHV0OThNSk1xclBZY0JIejBLa2FJLWpLZlFwSXJzSEdKa2Y1OTJIcmVoazlwa2dXRDZVN1JtLVVWNlNrbzRseC1MZHFJYmhSc2ZpWGNTRnJXdDYybTJ2WTczMGdjX2ZOcktvTFc3UU9OQ1hPc21ybHhiNmVpUV9WS1dyN1FqQkk0SnVaSDFxUDM2Tl9NLWVXR1ZzNF9DcExJNFNpQzdfMGx0a0o5N2xiVEd3QnBDYnRUQUIyRkZWMXNPYU1VTUwwYVVv?oc=5>

## RISKS

### General Mills Has Fallen 35% in a Year. What Will It Take to Get GIS Stock Back to $47?
- Summary: Examines causes of GIS's 35% decline and what is needed to recover to $47.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxQOVRlaTE2WDIxcUV3UnIwdUlPQUZZMDBtU3g0Z2I5aVdOeXl0Zkx5R1dEQXNBQ2JwUThvMTJvOUJ3eXRkZlVLa09qZGdlcE9aOXZWNERDMWpWNnJqRnJvOWRDdnZqdHdILThXQmd6ZDRYY21Wc3MtRUFGTk5SNmstTHdjb1VaSGIxdTJ3UGdJZmhUdHM1S0ZpcGpMRXhpSV9GSl9GMEVxSERuaEp6TUE?oc=5>

### Is General Mills Stock Still Worth Owning After Earnings?
- Summary: Post-earnings uncertainty could affect GIS stock valuation, raising concerns about future performance.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxOb0RWbFh2aUstQzFvNkJmc2R1UDlDNDRZY2dFQkhkQjFZMmwzVnRRTmRmcW5fTjRLY2JtWk5uMl9nN1dKQVBpaXJXYUNZRldZa2JGUTdrczh5dERMX2dxTTJ6VGJ4M1NEOHR5VTlKXzAwemV1U3Y3ZWI3dFBFNEc5T1doRlFsVXJ2bHh1Y0k3YVFTOFRyX0t2S25ObjhaNEZ4VEQzTUtzRTFMTjFaTFlsNmtCdHdObmc?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **GIS** | **N/A** | **1.96** | **9.14** | **-4.10** | **16,570,895,360.00 USD** | **-29.42** |
| KHC | N/A | 0.81 | 8.40 | -2.00 | 29,169,545,216.00 USD | 8.57 |
| CPB | 22.06 | 1.64 | 9.17 | -1.30 | 6,332,218,880.00 USD | -19.95 |
| SJM | 59.21 | 2.36 | 9.57 | -2.00 | 13,932,553,216.00 USD | 36.43 |

Peers fetched as_of: 2026-12-29; GIS reuses existing data (market data as_of: 2026-12-29); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-17
- Next expected earnings: 2027-03-24 (yfinance; expected dates may change)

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
- Filing date: 2026-12-17
- Revenue (latest available single quarter): 4,659,900,000.00 USD; period 2026-08-31/2026-11-29; fiscal year/reporting period 2027/Q2
- Net income (latest available single quarter): 843,600,000.00 USD; period 2026-08-31/2026-11-29; fiscal year/reporting period 2027/Q2
- SEC link: https://www.sec.gov/Archives/edgar/data/40704/000162828026080045/gis-20261129.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimAFBVV95cUxQbUw0cWNtWVh1YkdZQ0M2bF9rTW9IcFN0cW03Y2FWZVQxUHRXMGpqMkNBNVdnNzlZd3YxdEU4VDBRalNWSENwSGRZNVYzLURpcnpKUDdyWVV0eEVzMXhzVkVmY1dreXdGbkJCaklmYXpGbVFhR2c0OGF4QWthOGRkOTdhMzhJckF4c3E5RUdTYzMyRTZJNWpHcg?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQZlZVdHdNYm1FbEhPRkdyOXJMQ3pPQWExRGoxT3B0TFM2MXpXY2cxNVhqelJtbHZxRU9HaV9hOHZaZGd1ckpYbUMxaXJXRUFHWDZPTmJYZ1QtdkJZaU1WaXJiLUsxUTBEdkdJYTlMX294QzFvdHFQX2E0V2VFZVBIb3pzMl9ZRFhKMnJCVWx0MGEwaTMwbVpqWlJ6M1k?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPcmRpZEVFNDFNWVN5enZ1cUp5RzFtLTFEZ01PTk5XZ3lrQ3BlckRHaW9EUUJaa2llSHY4S25iaGNiV1NPSFlUd3kxaDJ3X29TUFdDRlVSTl9KWlcyb1prM2VnWlNFVHR3dUF0Z2tpNEY4RkYyNERENVBTYlhzeEgwbTBfUG5QbDBUdkV4LVVnNktKdENiNHc?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxOS1RTSW1DTXh3Q0NORmZINnQ5cmlSZTI5R0hqa2g0cFEtMmg5dnlnZWtRWEQ0VHI0NGRkalVfR2tGckUyVTNndG9CSF9FcWx6QmJWR2o4N2lyaXlxUUJtZFVJeExRR0VVX3ktVzNDdVkyYUl4QTdtVkp6YzZIeWhPWkg2M1U1ODlFUFNNMHZUa2dwclg5MmlZ?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQSVY1cElpVm9OMVgwa3lLazFOZHpSdzlCd2QzS2pJVE1URW5mN2RSQTlFLUxpZDk2ZDVCMU9NdjVEazBQeDMtTk5WbWk4VFFTVl9lZUNMS3FvMUdMVGRxME9KcW5lYVQ0RHJpM2w3TXowdG9pT2VWR3pVZWp0alVkWlhaN01mN0ItMlQwaGxPcjBKOU1XQUNBQ3hxMWJhMFFPdmUwX2VobWdKbExj?oc=5
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxPTzlwYkQzd01DOUo1N0VramFGcV85Q05KbzByYWd0X0Ntd2pTNloySUVRM0t4cC1nLXl1Y0hhUFFrblliLXFYY3JfbExKNkdnVzdyN0l1UDI2em5IR2NaR3h3cGlPZ19JcFN1UGlCdXA4QXpGUXlBN3NhTU1RQzVQQmtUNEVCVDg0U0pMZXJGdGl1cGJTemZtaEV1WXpjMnVfVmZlVnUycHl3T1NMMlY2cnJQbjFXekVVRXN3bXdZRkdaenlCT1BOX181Z2I5cG9pNUx4MWRMdEZ3d9IB3wFBVV95cUxPY18xNHVfdHp1UldzUk5zWHp6SFFMSzJCVFBVM0x3MFNVRjFyc1IzeEI3bWY1Yk9vM3Bac0RGQUU2T21Dc3JhY04xNm5KVjEzLXlwYndOVEltTkp6dktaQzBlQ2hqdGNDeXF0Z2l2aDZRbExfV3NXcl9FUjQ5Nkw1dGoxcWNUenhiUFdJWmVWQ3p4VUU4dFFaSUtHdEhhT2FLa0g2THd3eEF0cWRTd2tDR0dWWmg1aW9HRklKWFl2RTliWFN6dkpfZ0hVSEtuX2JLSjB1TkdRcGFwazF4dFdV?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxQZjZ1QmdKYTFlOVEzbENwOFdkR2t0WjJ4S1NXSjhoTXIyWnJhM3NiX3dMTWxHeUZHcjQ2c1FVUFNucUowclJVWVZCU2MtMXFucVZkcHVYbGIzT1RxLTlFMVZTSlAxYUtFY0wtNHNmTG52bVo4S055QlY1RURXUmNhak1Zd3JTZw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNZlUyZVVBeFRieHBpZGFqVTNTRzh0WEZqeW1ZTFVyNFAwbGNtX3phbVFrZ1BDbmlzLVlUQ0x2azBxTGJqYnZkRGxrR0dfUllaRnptN2FSWm4tVUNrNl9lUjJUdEhsQXdZekJBdld6UW9ZRXFaSjgxOVpaZko1bDZ2N1VaU2xwcFdZN3BJQlVlZV9fMG9YUVB3cWJmNDJUZw?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxQM2VIX3g1bkVNbXUxckdOWGxHNHZUQlY4eFZsZjJPNDdEQUZVaUl0cXIwY1NiWE8xdWpzR2lNampDN1ZrVENoYlNPa2UtemluX2ZmUVJrSzhPUEc1SG1GM0JZcU1FNTYzUHBFY3lkY2xzbk9UaTk4WXpQUWREUWtTaWhYZ3E5Y2c?oc=5
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxQLXNyX1hGQ1MzdU5VdDdKR3hPRGY1WG9vUW40aGQtZE9QVTJKT3AyRTR2T3RPbE4yaTRoSVU5cnlYaDNXb19FaFFUdDJ0TUFLdXltM3BfdEYzVk9aeUtncHlkS2JZOGJrY0N5ZEIzN0toME5BbHpDM0VBT3lONFVya053bVdvZGd3X0dKeV9DcU1LaGRVUGt4NFlpVDZIaEZ2Um5hN192a01fa0FnRFJJRnRlTks4R3lFa01fZTNGYno5UVVJakxJY2gtV2tlc1VHejhzV3ZMWjQ5UdIB3wFBVV95cUxPbmhXQ3RpQlFfM1ZsZkctcEF3YkRsNHV0OThNSk1xclBZY0JIejBLa2FJLWpLZlFwSXJzSEdKa2Y1OTJIcmVoazlwa2dXRDZVN1JtLVVWNlNrbzRseC1MZHFJYmhSc2ZpWGNTRnJXdDYybTJ2WTczMGdjX2ZOcktvTFc3UU9OQ1hPc21ybHhiNmVpUV9WS1dyN1FqQkk0SnVaSDFxUDM2Tl9NLWVXR1ZzNF9DcExJNFNpQzdfMGx0a0o5N2xiVEd3QnBDYnRUQUIyRkZWMXNPYU1VTUwwYVVv?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxQOVRlaTE2WDIxcUV3UnIwdUlPQUZZMDBtU3g0Z2I5aVdOeXl0Zkx5R1dEQXNBQ2JwUThvMTJvOUJ3eXRkZlVLa09qZGdlcE9aOXZWNERDMWpWNnJqRnJvOWRDdnZqdHdILThXQmd6ZDRYY21Wc3MtRUFGTk5SNmstTHdjb1VaSGIxdTJ3UGdJZmhUdHM1S0ZpcGpMRXhpSV9GSl9GMEVxSERuaEp6TUE?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxOb0RWbFh2aUstQzFvNkJmc2R1UDlDNDRZY2dFQkhkQjFZMmwzVnRRTmRmcW5fTjRLY2JtWk5uMl9nN1dKQVBpaXJXYUNZRldZa2JGUTdrczh5dERMX2dxTTJ6VGJ4M1NEOHR5VTlKXzAwemV1U3Y3ZWI3dFBFNEc5T1doRlFsVXJ2bHh1Y0k3YVFTOFRyX0t2S25ObjhaNEZ4VEQzTUtzRTFMTjFaTFlsNmtCdHdObmc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
