# JPM Intelligence Report

- ticker: **JPM**
- Report as_of: **2026-12-31**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/JPM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/JPM/key-statistics/
- AI analysis snapshot as_of: **2026-12-31**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-01T05:41:43.834627+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 17, 'rule': 0, 'ai': 14, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261231T045607Z-fd6afa06/JPM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 17 unique headlines; 4 named publishers; 8 exact duplicates; 17 HTTPS source links; largest publisher share 70.59%; oldest publication 2026-12-28

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 305.2900 |
| Return 1D (%) | -0.9506 |
| Return 1W (%) | -1.9936 |
| Return 1M (%) | -5.2806 |
| Return YTD (%) | -3.4294 |
| Return 1Y (%) | -3.4294 |
| Annualized volatility (%) | 22.7198 |
| Beta vs SPY | 0.7757 |
| Max drawdown (%) | -20.0781 |
| Sharpe (rf=0) | -0.0408 |
| Downside deviation (rf=0, %) | 16.6742 |
| Sortino (rf=0) | -0.0556 |
| Historical VaR 95% (1D, %) | 2.5031 |
| Historical ES 95% (1D, %) | 3.2748 |
| Correlation vs SPY | 0.5424 |
| Tracking error vs SPY (%) | 19.4175 |
| P/E (trailing) | 12.81 |
| P/B | 2.31 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 10.20 |
| Forward P/E (estimate) | 11.92 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 44.79 |
| Return on equity (%) | 18.01 |
| Free cash flow yield (%) | N/A |
| MA50 | 322.3128 |
| Close vs MA50 (%) | -5.2815 |
| MA200 | 324.8502 |
| Close vs MA200 (%) | -6.0213 |
| RSI (14, Wilder) | 41.9119 |
| MACD (12,26) | -3.7423 |
| MACD signal (9) | -5.3117 |
| MACD histogram | 1.5694 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'JPM': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 305.2900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.9506 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.9936 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.2806 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -3.4294 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -3.4294 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.7198 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.6742 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0556 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5031 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.2748 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5424 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 19.4175 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7757 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -20.0781 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0408 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.9247 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 44.7880 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 18.0130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 12.8058 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 41.9119 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.5694 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -5.2815 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -6.0213 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### JPMorgan Chase (JPM) Draws Focus As Sanders Revives 10% Card Rate Cap
- Summary: Policy revives 10% card rate cap, affecting JPM.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE5IY19tbDVsOThkWENHdXU2bUgyT05Td1o0MzFFM0IyWWxERnpFSUlZWVBmMzM2N09yalgxYzduSnc2RGp0Y2NJTEVKcEw0RmItZThsRlRoNzk?oc=5>

### JP Morgan Chase & (JPM): JPMorgan prices notes tied to a volatility-targeted S&P 500 index
- Summary: JPMorgan issues volatility‑targeted S&P 500 notes.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxPVjliUm0za2F2MnBXWU9aRThvM2Y1RGd5ejl6Q0RfZmtZZWFhTWc2WXVWblF5ZHF2aWFNZVMxMzNUSUNVSEttNVVPOHFoSEJkQmpJQXl2MlVxYngtUEhuS1Z6VmVGYXBEaUlCMnVpbUtBSEZTVXNOTDlaRF8xc2UweHpURUZ3a0NtVXZHZU1R?oc=5>

### JP Morgan Chase & (JPM): Auto-callable notes tied to lowest of S&P 500, Nasdaq-100, AMZN
- Summary: JPMorgan offers auto‑callable notes linked to major indices.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOZU5UYUdNYk5QMklQVmlocTRlVGFnNUtfbUhrMjB2MjJtOEVQMnRhSTNGY25iOGpnc3pjbVJ5ZnFPRHhDRG92Z2FvTW1FZzZtTXM3TGlrLTdRbE1TUU1jYW1RUDdYbUtMa20xa2g1cFpEY2ZSUVk4SVNhSHo5MWpwUlBseWQwZ3V3MHNj?oc=5>

### Is JPMorgan Chase (JPM) a Bargain After 0.0% Drop?
- Summary: Analysts question JPM's valuation after a flat stock move, weighing potential upside for investors.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxPakkyb3dreGVJSW5STFJhbE0wUUgyMFZBRDZsemVGeFMtZEl1ekNPbTduWGdYZXRIMHpFQmVJbXRwa0lxUVB4UlR4cWJueW90ZF9qUFJPYjUwZHJlZG41eG9rOXVlZElQenpTY0RTZzFqMThZYnM2YUJZZWNGbzRQc2pSZ3huY3M0Yk1mVQ?oc=5>

### JPM: SEC Form 424B3 filed by JP Morgan Chase & Co.
- Summary: JPM filed a 424B3 registration statement for a new securities offering.
- Date: 2026-12-31 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxNUTJDM2JVTmNNRUR4T25MMUhuZlI1Ri1HdTZKYktGRU8xNGoxb3k0blJlSXdSVmE3eDhHX3RKb004S3JJbjVsdzY0UWs3c0FqdEladHp3QjFCX2l0c1UwX1JvUXplV2ZSZVdacmVPYlhQV0pCRktjd2lTdnVibGFuWU41S2U5VU5HenZvOWxB?oc=5>

### Dear JPMorgan Stock Fans, Mark Your Calendars for January 14
- Summary: JPM announces a scheduled event on January 14.
- Date: 2026-12-31 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNTVhZUFZOS1BUdWlfU1FHWUQ4MUZQS3QwTl84eG5OMHppWDl5TC1CNFF3ZDI2NUxfWWM0SHEzNE9PRmoyTzNFdWFRZVBHTm1pbDhvMmc4T1dZQVM3bzJqX3FCRnN5aVAxSnZUMEtucWFxVmkxZGFzcGJVTEhjT0dITDYwaEJnVzZzQ2ZuWE45cklmX0pwR2owT2VR?oc=5>

### JPM: SEC Form FWP filed by JP Morgan Chase & Co.
- Summary: JPM filed a FWP registration statement for a new securities offering.
- Date: 2026-12-31 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxONnp1YVBHUmhjMmlscmpiR283RjNSWmk5cW84MjNpVnF5dHF0Y2dycjF4b3poM01aVVVVQVcwVWxJaVh6ODBnYXVGd0dzX1FJb1NFNGF3d1JTeU5Yam1uV21RTFVka19jQW1wOXItcWxpaTFjQjFUOEJ2cTl4Tm1QUnFCeEhBbnpqcG1J?oc=5>

### JP Morgan Chase & (JPM): JPMorgan notes tied to three indices, 5-year term, principal protected
- Summary: JPMorgan offers 5‑year principal‑protected notes linked to three indices.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQMHNEQUZQYUsydjljZGJkc0xuVW1mYVZLVjFEODAzdHNVal85Y0RmOW1lODQycEstYzNnc2lSend1cFNJbjkyS1RhTmRIYzRYSFNqT3Z1TWQxd3JvM0lZbEp3VGYwT2xiWmYtVXFjSGtwaU9pS0ZnZW5HVzNUUlhkdVlqSFFJSEt2Z2pR?oc=5>

### JP Morgan Chase & (JPM): Structured notes tied to J.P. Morgan Multi-Asset Index due 2034
- Summary: JPMorgan issues structured notes linked to its Multi‑Asset Index, maturing 2034.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQWlZiT0YycWRfUG9HTy1JNEJXaHpSMTJ3VVliX0JjUmM1bGJMWU9WWGxuUE1RcW9EcE8wN09KWmNqYkpZQlF1TlpXR1IwVE8zNUg2NGx0ajY2TjdyZlpHeDZKRFAtZWhac3BZaHpYR3RQNnUwU2otbkctMTlwcUpFcWhORDVFbnp4a1Uxd0ln?oc=5>

### JP Morgan Chase & (JPM): Structured note tied to S&P 500 with 75% barrier, due 2032
- Summary: JPM issues a structured note linked to the S&P 500 with a 75% barrier, maturing in 2032.
- Date: 2026-12-31 | Impact: low | Horizon: long | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOUWpmUzBsVlJ3VlY4Z2gyRno3QVptRVA5eGlJQmNDQW1lZWN2QXBSTWJoLXpuU2M2OHpJaEE0Mkp5bmNXdVNKZzdGa0QzTmY1ZWdyN2F2X003SHpETFN2SDQxS1E3alk4WndkbmhTbEVoWGxZWmpUN0psMXJqdVZ0TUgxNGNFMWhQMW5Z?oc=5>

### JP Morgan Chase & (JPM): Tesla-linked note pays 2.9625% quarterly if stock holds above 50%
- Summary: JPM offers a Tesla‑linked note paying 2.9625% quarterly if Tesla stock stays above 50%.
- Date: 2026-12-31 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQcUpZMzhubDRDYzNMZk8xcVpSengtVG1jZzFodlRFcDdDbldRYkhFd2lZV0xZSVBYVGRHejcxZFpOdTZYQ0dTemJrZmlDS2M1SXFfeFR1ZXZVRGRLcVpESkpscEdWZkxmbUVsbThwTmdGX3BkNWQ5LWpXcUQzbld2ak91SnkxVzBheGt3?oc=5>

### JP Morgan Chase & (JPM): JPMorgan notes tied to Nasdaq-100 Tech and Russell 2000, maturing 2030
- Summary: JPM issues notes linked to Nasdaq‑100 Tech and Russell 2000, due in 2030.
- Date: 2026-12-31 | Impact: low | Horizon: long | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPREFLdXBlOHB5Y21vZ3RieGVqbXhFV3h2M09GNjZEcHRnTFRJcnFLbExWWmxQRnpPZHZONXp3dWNmOVFNTmQ3dW1RUThhdHJhREcwRTAzVXg5NjJQbFpMZjFmeURrU2o5VUUzVzVmVDVKUHhMVlc1dWx4OXA1eW52WnpDTlpDY0ZzNFN3?oc=5>

### JP Morgan Chase & (JPM): JPMorgan notes tied to S&P 500 and Russell 2000, 5-year term
- Summary: JPM offers 5‑year notes tied to the S&P 500 and Russell 2000.
- Date: 2026-12-31 | Impact: low | Horizon: medium | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxNSXFWNzRuX3FwbGxUTXFnRzR1Z280Z1BkU1M1QmlUT1pzUnNxczhpamxjLWJfd1JmZE9LSkZETG1OVzRlR1MzbTZLR3Q3czU4d0dmOGJGVVVNYVRVZGVzNG1yck1xUkIzVXU4LUlxbkhKZW1LZTR6dnZJaEk1SXlRc1R3OFY2V2VmMHBZ?oc=5>

### JP Morgan Chase & (JPM): Six-year S&P 500 futures-linked note with 40% buffer
- Summary: JPM issues a six‑year S&P 500 futures‑linked note with a 40% buffer.
- Date: 2026-12-28 | Impact: low | Horizon: medium | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxNZHRPV0szWFUtaER6Z1VBUTlSNWJsR1dndHB1VkY4bGdySktjSkFwX0d0eVNQN28tMlJVSmt3VkdiRGktV0kwUTZBTkhLcHlHY1M2MTZFWjgyU19WbldKc3ZiTnJBc0d6ZzVMbjhyZXliTDVwZWg4UEphNmtWWW40WXlhQ3JDQnRiVWxR?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **JPM** | **12.81** | **2.31** | **N/A** | **10.20** | **810,731,044,864.00 USD** | **-3.43** |
| BAC | 11.10 | 1.18 | N/A | 3.40 | 320,790,724,608.00 USD | -13.53 |
| C | 10.69 | 0.95 | N/A | 8.00 | 181,575,925,760.00 USD | -4.05 |
| WFC | 10.95 | 1.48 | N/A | 0.40 | 234,324,426,752.00 USD | -14.36 |

Peers fetched as_of: 2026-12-31; JPM reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-13
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-31

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 24,246,000,000.00 USD; period 2014-07-01/2014-09-30; fiscal year/reporting period 2014/Q3
- Net income (latest available single quarter): 15,305,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/19617/000162828026069523/jpm-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiWEFVX3lxTE5IY19tbDVsOThkWENHdXU2bUgyT05Td1o0MzFFM0IyWWxERnpFSUlZWVBmMzM2N09yalgxYzduSnc2RGp0Y2NJTEVKcEw0RmItZThsRlRoNzk?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPVjliUm0za2F2MnBXWU9aRThvM2Y1RGd5ejl6Q0RfZmtZZWFhTWc2WXVWblF5ZHF2aWFNZVMxMzNUSUNVSEttNVVPOHFoSEJkQmpJQXl2MlVxYngtUEhuS1Z6VmVGYXBEaUlCMnVpbUtBSEZTVXNOTDlaRF8xc2UweHpURUZ3a0NtVXZHZU1R?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOZU5UYUdNYk5QMklQVmlocTRlVGFnNUtfbUhrMjB2MjJtOEVQMnRhSTNGY25iOGpnc3pjbVJ5ZnFPRHhDRG92Z2FvTW1FZzZtTXM3TGlrLTdRbE1TUU1jYW1RUDdYbUtMa20xa2g1cFpEY2ZSUVk4SVNhSHo5MWpwUlBseWQwZ3V3MHNj?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxPakkyb3dreGVJSW5STFJhbE0wUUgyMFZBRDZsemVGeFMtZEl1ekNPbTduWGdYZXRIMHpFQmVJbXRwa0lxUVB4UlR4cWJueW90ZF9qUFJPYjUwZHJlZG41eG9rOXVlZElQenpTY0RTZzFqMThZYnM2YUJZZWNGbzRQc2pSZ3huY3M0Yk1mVQ?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNUTJDM2JVTmNNRUR4T25MMUhuZlI1Ri1HdTZKYktGRU8xNGoxb3k0blJlSXdSVmE3eDhHX3RKb004S3JJbjVsdzY0UWs3c0FqdEladHp3QjFCX2l0c1UwX1JvUXplV2ZSZVdacmVPYlhQV0pCRktjd2lTdnVibGFuWU41S2U5VU5HenZvOWxB?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNWFpWYTRtcGtXeGFlNXZQdUNjU0pZTGw3TFJNRUwwQ2g0OEFDY0xtVzRQVjR3RzBVc0ZTOUtKa1RGYk43WjJWYTJ0V2FYRmNkTDg0NEI1azJyY3ZSV3JUYnFaNnVWYkZEWHhBVnpWMG82aU1rNUJxYUo1UVFNRXFnT25SWS1CMWMwd2FZNEF3?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNTVhZUFZOS1BUdWlfU1FHWUQ4MUZQS3QwTl84eG5OMHppWDl5TC1CNFF3ZDI2NUxfWWM0SHEzNE9PRmoyTzNFdWFRZVBHTm1pbDhvMmc4T1dZQVM3bzJqX3FCRnN5aVAxSnZUMEtucWFxVmkxZGFzcGJVTEhjT0dITDYwaEJnVzZzQ2ZuWE45cklmX0pwR2owT2VR?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxONnp1YVBHUmhjMmlscmpiR283RjNSWmk5cW84MjNpVnF5dHF0Y2dycjF4b3poM01aVVVVQVcwVWxJaVh6ODBnYXVGd0dzX1FJb1NFNGF3d1JTeU5Yam1uV21RTFVka19jQW1wOXItcWxpaTFjQjFUOEJ2cTl4Tm1QUnFCeEhBbnpqcG1J?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOVi02dzFOLVRZTzV6dXZOc295WjYteUI3Qkw5MTV5VGtRMlJqMlF2ZURBUVQwb0x1YmxmSWJzbHU4RXV1R0toYUg1UVEzVkIzSm1OeDBSaGZxTGp4cnBNcUhISjExYmJTV3NjQkpEX0FvSE51S0dqMmtoN3ltcU9XeWJfVjZVTDJveUpB?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQMHNEQUZQYUsydjljZGJkc0xuVW1mYVZLVjFEODAzdHNVal85Y0RmOW1lODQycEstYzNnc2lSend1cFNJbjkyS1RhTmRIYzRYSFNqT3Z1TWQxd3JvM0lZbEp3VGYwT2xiWmYtVXFjSGtwaU9pS0ZnZW5HVzNUUlhkdVlqSFFJSEt2Z2pR?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxQWlZiT0YycWRfUG9HTy1JNEJXaHpSMTJ3VVliX0JjUmM1bGJMWU9WWGxuUE1RcW9EcE8wN09KWmNqYkpZQlF1TlpXR1IwVE8zNUg2NGx0ajY2TjdyZlpHeDZKRFAtZWhac3BZaHpYR3RQNnUwU2otbkctMTlwcUpFcWhORDVFbnp4a1Uxd0ln?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOUWpmUzBsVlJ3VlY4Z2gyRno3QVptRVA5eGlJQmNDQW1lZWN2QXBSTWJoLXpuU2M2OHpJaEE0Mkp5bmNXdVNKZzdGa0QzTmY1ZWdyN2F2X003SHpETFN2SDQxS1E3alk4WndkbmhTbEVoWGxZWmpUN0psMXJqdVZ0TUgxNGNFMWhQMW5Z?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQcUpZMzhubDRDYzNMZk8xcVpSengtVG1jZzFodlRFcDdDbldRYkhFd2lZV0xZSVBYVGRHejcxZFpOdTZYQ0dTemJrZmlDS2M1SXFfeFR1ZXZVRGRLcVpESkpscEdWZkxmbUVsbThwTmdGX3BkNWQ5LWpXcUQzbld2ak91SnkxVzBheGt3?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPREFLdXBlOHB5Y21vZ3RieGVqbXhFV3h2M09GNjZEcHRnTFRJcnFLbExWWmxQRnpPZHZONXp3dWNmOVFNTmQ3dW1RUThhdHJhREcwRTAzVXg5NjJQbFpMZjFmeURrU2o5VUUzVzVmVDVKUHhMVlc1dWx4OXA1eW52WnpDTlpDY0ZzNFN3?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxNSXFWNzRuX3FwbGxUTXFnRzR1Z280Z1BkU1M1QmlUT1pzUnNxczhpamxjLWJfd1JmZE9LSkZETG1OVzRlR1MzbTZLR3Q3czU4d0dmOGJGVVVNYVRVZGVzNG1yck1xUkIzVXU4LUlxbkhKZW1LZTR6dnZJaEk1SXlRc1R3OFY2V2VmMHBZ?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxNZHRPV0szWFUtaER6Z1VBUTlSNWJsR1dndHB1VkY4bGdySktjSkFwX0d0eVNQN28tMlJVSmt3VkdiRGktV0kwUTZBTkhLcHlHY1M2MTZFWjgyU19WbldKc3ZiTnJBc0d6ZzVMbjhyZXliTDVwZWg4UEphNmtWWW40WXlhQ3JDQnRiVWxR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
