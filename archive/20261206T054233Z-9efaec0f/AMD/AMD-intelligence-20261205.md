# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-12-05**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-12-05**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-06T05:48:45.695951+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 20, 'rule': 3, 'ai': 8, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261205T055441Z-f4bf76bd/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 20 unique headlines; 10 named publishers; 5 exact duplicates; 20 HTTPS source links; largest publisher share 45.0%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 451.1400 |
| Return 1D (%) | -8.0113 |
| Return 1W (%) | 6.2656 |
| Return 1M (%) | -7.7008 |
| Return YTD (%) | 110.6556 |
| Return 1Y (%) | 108.8805 |
| Annualized volatility (%) | 76.5358 |
| Beta vs SPY | 3.3283 |
| Max drawdown (%) | -37.7290 |
| Sharpe (rf=0) | 1.3498 |
| Downside deviation (rf=0, %) | 50.7641 |
| Sortino (rf=0) | 2.0351 |
| Historical VaR 95% (1D, %) | 7.3972 |
| Historical ES 95% (1D, %) | 10.3214 |
| Correlation vs SPY | 0.6563 |
| Tracking error vs SPY (%) | 67.5964 |
| P/E (trailing) | 96.40 |
| P/B | 10.82 |
| EV/EBITDA | 65.81 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 25.58 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 0.99 |
| MA50 | 530.8960 |
| Close vs MA50 (%) | -15.0229 |
| MA200 | 440.3695 |
| Close vs MA200 (%) | 2.4458 |
| RSI (14, Wilder) | 45.5656 |
| MACD (12,26) | -20.3716 |
| MACD signal (9) | -22.7261 |
| MACD histogram | 2.3545 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMD': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 451.1400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -8.0113 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 6.2656 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -7.7008 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 110.6556 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 108.8805 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 76.5358 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 50.7641 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.0351 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.3972 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.3214 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6563 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 67.5964 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.3283 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.7290 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.3498 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.5774 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9853 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 96.3974 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 45.5656 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.3545 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -15.0229 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 2.4458 -> Slightly above the moving-average trend level.

## TAILWINDS

### AMD (AMD) Stock Could Trade Below Fair Value As Its 292% Run Continues
- Summary: Suggests AMD stock may be undervalued despite strong recent gains.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxOU1ZYVWNhR1VrUGJpNFpMSVJaWkFaR0RfTkctRHR3TnczclVnNXE2UzRpb01ZZ2JSQUFOUXFCUmMtSk4wdnhranV2d0VldFFJU08wU0J3R1BMaS1mN2dkS1N2TEl4S012UlFOUnJzWFBOYXp1WGNHc1oyR1VrUGVuRndQYzUxX3YtSTBmNTlIS1UxVDJL?oc=5>

### Advanced Micro Devices (AMD) is Officially the #13 Stock Among Hedge Funds
- Summary: Hedge funds rank AMD 13th, indicating institutional interest.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxQaTdXQUtDMXhUSjR5OVdZSXB4YWhjV3JGUzR0OVViNjBuekxQV3I1VWNUUGRMLUhRMTNRcndSaUdEZHFrQTJGVkhMQXVZUHZ5NTdZTFZiX2hFaW9uNnJFd3pPd2UtbDJPZWdYclkzVUg2NkRNNWNZcnVKMnhkVWdSMDNmNXctSUxzbGh2NDRNMDI0VlhJaDNlT0pTWFBndFk4ZnVUMQ?oc=5>

## HEADWINDS

### Advanced Micro Devices (NASDAQ:AMD) Stock Rating Lowered by Wall Street Zen
- Summary: Advanced Micro Devices (NASDAQ:AMD) Stock Rating Lowered by Wall Street Zen
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxOMmZycFhGa2xZTlJ3UXZwdGJfbjVfa1M1WGlLZEpSbFRuaVhKNUdnN2JMYUp2SHFYelI0VnJtbm5qcFBpWmRUNHY4Y0dLV2FMMHFjd3FWZl9PMkhpaUtWbVQ3UzR0RjU4ZjFvblVFUWU4QngtLVp0T2RuZGxHZlhWQ3o3OGxIbHRsMjFremxzakFRY3Y4XzB0a3R3bEZxN1JmMUdKazN5ZVFBVnVmV3FNZmUtdG9hQlRDLVVWOGkwUU54Ny1Mc0NuQXFpN0RFN1Zp?oc=5>

### AMD Stock Drops 9% as OpenAI Revenue Falls 20% Short of Internal Target
- Summary: AMD Stock Drops 9% as OpenAI Revenue Falls 20% Short of Internal Target
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxObGtvcEFpQW5FMFhoMUpKajRDR1lwZ3lOOGQ4NFhXRkNFWU5TQjJ5NGxaenFqT2VYM1pBVWl4YVdiUmZOcHpWeHpoMzRmUVI3Q1FQMUFqVXpvMXM0MWVfX1ptRWh1RG9zTzFkSEdMc0lLYXJYOWV1N1RYZjN4LVVxYzY2VnNIMndmb3AwTENQeThSVURudlp2VU5BUQ?oc=5>

### Advanced Micro (AMD) Down 6.4% Since Last Earnings Report: Can It Rebound?
- Summary: AMD shares fell 6.4% post-earnings, raising rebound concerns.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE1kN2gzb3BTS0tnNDV1ZXIwYUdnYUtZaVJjVVhwMFJvQlZpWFkwRlRrM1ZGOWhWQjM2cTZrOHNHUEdqcUo0QS10MkYyYUZsVGFJeHVqYm1Zc2VVc0lhRVRndzhJV3h1MDEyeVpLMDIyNWtyWmFjTGdIdlNCNEk2c0k?oc=5>

### NVDA, CRWV, ORCL, AMD, AVGO Stocks Plunge After Report Says OpenAI Trails Internal Sales Target
- Summary: Stocks fell after a report indicating OpenAI missed internal sales targets, negatively impacting AMD and peers.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxOcGlfbWZXZ0NXVUtrU1lxVzdMTUl4RzFvZWNiWkpyUWloOEhqTmhXb2xndTlCZTNENGp2cWE0OUhpN1JBQjN0Yl9wQWNzakx1ckFyaW5KWHctd19ZQmM4MmZTbGFYUi1EMXBNM3FBZ2tZVVYtRGtXMVVvNU5JR3JTcUIwM3M5dk1mamVRVWpvQ3RqTnl0VTJ3SGlrVk5tNDdFT2gzZGhoUk5fUUNIRG5rYjRGemEzVGFRcEdHdFZNUUxxLUE0bUJycWtPekQ5TkY4dERrdU5Mb3c1SkdnLW82czBjVzRpbEFwMXl5Mw?oc=5>

### Advanced Micro Devices (AMD) Grapples With AI Demand Questions After A Major Customer Misses By 20%
- Summary: Major customer miss raises AI demand concerns for AMD.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNUUctR1N2dVk0QVNSWE02dE1OQzFMSWFDNVItVVg0Vm1paUFxSjBPLVJyeVZjakJSVlI1Vzh3VmFzZFBfZ3owZVJJVi1oeHhxQ29vNFMwTFA5MHFiVVY0bTM4TFB3ZUw3cVpqMy13VHJkaE1ydTZjZlJzWGhGLUU5Q1VwNTIzMWIxYUEzMA?oc=5>

### AMD Stock Is Down Around 30% From Its All-Time High. Is It Time to Buy This Beaten-Down AI Giant?
- Summary: Stock decline prompts buying question, indicating potential downside risk.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxNR2hBbFZCT2JQWjBPYXVuTDhNb0F1RFhubjBsekpIREluVWZLcXp2SE4xS01Uekl3Z0JnRW9oVFJhR1RoNFJQVHhoLWpyNFA0Q1NseUJUNURBRWlsT2xzWFJZdlB1RHk2bTRiSC0ydXB4bnAzd2Y3Mm1MTzM4X28zb0pmUllSanh0VDdlMHY5eGVabUxjZFhkdlNja05RekUwSlBHTE1oaG01SXh1UVpWZ2pFVlJkamdGekFwamcxTlBnc241OUNMNExMZXdMdXJJX3cw?oc=5>

### Advanced Micro Devices (AMD) Stock Looks Significantly Overvalued: A Full Valuation Analysis
- Summary: Valuation analysis flags AMD as overvalued, suggesting price correction risk.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxOWTB2MG03M005XzM3dmZGdWhFZDc5WXlNUjNtUFBKaGozZGZaVW54Um9tZEFWeTdWcS1fRjRPY3hTUUdOTEZQYm9kUmpCUlEzeWExRGVzRDh5bzQ2ZDJvMTBxME5Bbm1HTy1IYW9HTG1VTEY0eXlyUkRzMDlXcEJheUFsUnJCaGtBLXZ4cEQ1YUNzUTNGcHZnYlNwcjZFRnRKSmhNZTlwZjdpNFhDNEZrUlJtamEybmtDRnA5NncwYnBwT1FUaVZF?oc=5>

## CATALYSTS

### Advanced Micro Devices Sees Over 80% Revenue Growth in 2027 as AI Demand Outstrips Supply
- Summary: Advanced Micro Devices Sees Over 80% Revenue Growth in 2027 as AI Demand Outstrips Supply
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOX2JTSklVVHRiTk51MXI0M21vakpXNnROc29RcGpULWE0bFFvM3BQWURuanNCVGRtU1Y5VW1neVNOdTR5cE5XTk5URHBFSkNNak91QjBTTmNTUjdfWVBGeGxvWWdJMUhXVU1IcTR5UFR1UnMxdFZXVXp6eXJ1Vnd3ZG9vT3Bma21RaERZVktPVm9XZUk3WGt0YkM4cE8?oc=5>

### Why Advanced Micro Devices (AMD) Stock Is Up Today
- Summary: AMD shares rise today, reflecting positive market sentiment and potential investor confidence.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNU3BIMVNMRHpBdXVvcUFwRnM2bjVZZGd4Wk5vbW5pX2w0R2hXMTM4RTdybFppb09CSnB5YWVfZmUxUzZEZlVpNFY5QXhCaGxZa3htbEFuUGRaVFk1Um5UZGxYc0hxRnVwSlR2N3g1ZzQ1LUEyc05PcVdrcmZIMl9iZzdFYlZkSE5FZm1ISU04c0Q?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **96.40** | **10.82** | **65.81** | **44.70** | **746,666,328,064.00 USD** | **108.88** |
| NVDA | 14.91 | 12.55 | 13.51 | 103.20 | 3,351,845,011,456.00 USD | -24.01 |
| INTC | N/A | 2.70 | 16.92 | 20.90 | 310,980,640,768.00 USD | 44.47 |
| AVGO | 38.45 | 15.19 | 29.65 | 85.50 | 1,514,099,965,952.00 USD | -16.14 |

Peers fetched as_of: 2026-12-05; AMD reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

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
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 1,584,000,000.00 USD; period 2017-07-02/2017-09-30; fiscal year/reporting period 2018/Q3
- Net income (latest available single quarter): 2,428,000,000.00 USD; period 2026-06-28/2026-09-26; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/2488/000000248826000191/amd-20260926.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMilAFBVV95cUxOU1ZYVWNhR1VrUGJpNFpMSVJaWkFaR0RfTkctRHR3TnczclVnNXE2UzRpb01ZZ2JSQUFOUXFCUmMtSk4wdnhranV2d0VldFFJU08wU0J3R1BMaS1mN2dkS1N2TEl4S012UlFOUnJzWFBOYXp1WGNHc1oyR1VrUGVuRndQYzUxX3YtSTBmNTlIS1UxVDJL?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxQaTdXQUtDMXhUSjR5OVdZSXB4YWhjV3JGUzR0OVViNjBuekxQV3I1VWNUUGRMLUhRMTNRcndSaUdEZHFrQTJGVkhMQXVZUHZ5NTdZTFZiX2hFaW9uNnJFd3pPd2UtbDJPZWdYclkzVUg2NkRNNWNZcnVKMnhkVWdSMDNmNXctSUxzbGh2NDRNMDI0VlhJaDNlT0pTWFBndFk4ZnVUMQ?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxOMmZycFhGa2xZTlJ3UXZwdGJfbjVfa1M1WGlLZEpSbFRuaVhKNUdnN2JMYUp2SHFYelI0VnJtbm5qcFBpWmRUNHY4Y0dLV2FMMHFjd3FWZl9PMkhpaUtWbVQ3UzR0RjU4ZjFvblVFUWU4QngtLVp0T2RuZGxHZlhWQ3o3OGxIbHRsMjFremxzakFRY3Y4XzB0a3R3bEZxN1JmMUdKazN5ZVFBVnVmV3FNZmUtdG9hQlRDLVVWOGkwUU54Ny1Mc0NuQXFpN0RFN1Zp?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxObGtvcEFpQW5FMFhoMUpKajRDR1lwZ3lOOGQ4NFhXRkNFWU5TQjJ5NGxaenFqT2VYM1pBVWl4YVdiUmZOcHpWeHpoMzRmUVI3Q1FQMUFqVXpvMXM0MWVfX1ptRWh1RG9zTzFkSEdMc0lLYXJYOWV1N1RYZjN4LVVxYzY2VnNIMndmb3AwTENQeThSVURudlp2VU5BUQ?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE1kN2gzb3BTS0tnNDV1ZXIwYUdnYUtZaVJjVVhwMFJvQlZpWFkwRlRrM1ZGOWhWQjM2cTZrOHNHUEdqcUo0QS10MkYyYUZsVGFJeHVqYm1Zc2VVc0lhRVRndzhJV3h1MDEyeVpLMDIyNWtyWmFjTGdIdlNCNEk2c0k?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxOcGlfbWZXZ0NXVUtrU1lxVzdMTUl4RzFvZWNiWkpyUWloOEhqTmhXb2xndTlCZTNENGp2cWE0OUhpN1JBQjN0Yl9wQWNzakx1ckFyaW5KWHctd19ZQmM4MmZTbGFYUi1EMXBNM3FBZ2tZVVYtRGtXMVVvNU5JR3JTcUIwM3M5dk1mamVRVWpvQ3RqTnl0VTJ3SGlrVk5tNDdFT2gzZGhoUk5fUUNIRG5rYjRGemEzVGFRcEdHdFZNUUxxLUE0bUJycWtPekQ5TkY4dERrdU5Mb3c1SkdnLW82czBjVzRpbEFwMXl5Mw?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNUUctR1N2dVk0QVNSWE02dE1OQzFMSWFDNVItVVg0Vm1paUFxSjBPLVJyeVZjakJSVlI1Vzh3VmFzZFBfZ3owZVJJVi1oeHhxQ29vNFMwTFA5MHFiVVY0bTM4TFB3ZUw3cVpqMy13VHJkaE1ydTZjZlJzWGhGLUU5Q1VwNTIzMWIxYUEzMA?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxNR2hBbFZCT2JQWjBPYXVuTDhNb0F1RFhubjBsekpIREluVWZLcXp2SE4xS01Uekl3Z0JnRW9oVFJhR1RoNFJQVHhoLWpyNFA0Q1NseUJUNURBRWlsT2xzWFJZdlB1RHk2bTRiSC0ydXB4bnAzd2Y3Mm1MTzM4X28zb0pmUllSanh0VDdlMHY5eGVabUxjZFhkdlNja05RekUwSlBHTE1oaG01SXh1UVpWZ2pFVlJkamdGekFwamcxTlBnc241OUNMNExMZXdMdXJJX3cw?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxOWTB2MG03M005XzM3dmZGdWhFZDc5WXlNUjNtUFBKaGozZGZaVW54Um9tZEFWeTdWcS1fRjRPY3hTUUdOTEZQYm9kUmpCUlEzeWExRGVzRDh5bzQ2ZDJvMTBxME5Bbm1HTy1IYW9HTG1VTEY0eXlyUkRzMDlXcEJheUFsUnJCaGtBLXZ4cEQ1YUNzUTNGcHZnYlNwcjZFRnRKSmhNZTlwZjdpNFhDNEZrUlJtamEybmtDRnA5NncwYnBwT1FUaVZF?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOX2JTSklVVHRiTk51MXI0M21vakpXNnROc29RcGpULWE0bFFvM3BQWURuanNCVGRtU1Y5VW1neVNOdTR5cE5XTk5URHBFSkNNak91QjBTTmNTUjdfWVBGeGxvWWdJMUhXVU1IcTR5UFR1UnMxdFZXVXp6eXJ1Vnd3ZG9vT3Bma21RaERZVktPVm9XZUk3WGt0YkM4cE8?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNU3BIMVNMRHpBdXVvcUFwRnM2bjVZZGd4Wk5vbW5pX2w0R2hXMTM4RTdybFppb09CSnB5YWVfZmUxUzZEZlVpNFY5QXhCaGxZa3htbEFuUGRaVFk1Um5UZGxYc0hxRnVwSlR2N3g1ZzQ1LUEyc05PcVdrcmZIMl9iZzdFYlZkSE5FZm1ISU04c0Q?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
