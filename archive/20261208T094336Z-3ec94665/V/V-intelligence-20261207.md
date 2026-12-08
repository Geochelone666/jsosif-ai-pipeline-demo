# V Intelligence Report

- ticker: **V**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/V/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/V/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T09:55:09.917401+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 16, 'rule': 1, 'ai': 12, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/V** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 16 unique headlines; 8 named publishers; 1 exact duplicates; 16 HTTPS source links; largest publisher share 43.75%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 433.5600 |
| Return 1D (%) | 0.6010 |
| Return 1W (%) | 1.1219 |
| Return 1M (%) | 2.7712 |
| Return YTD (%) | 24.5961 |
| Return 1Y (%) | 31.9197 |
| Annualized volatility (%) | 23.3096 |
| Beta vs SPY | 0.3118 |
| Max drawdown (%) | -17.1805 |
| Sharpe (rf=0) | 1.3717 |
| Downside deviation (rf=0, %) | 14.3883 |
| Sortino (rf=0) | 2.2222 |
| Historical VaR 95% (1D, %) | 1.8438 |
| Historical ES 95% (1D, %) | 2.9273 |
| Correlation vs SPY | 0.2027 |
| Tracking error vs SPY (%) | 25.0943 |
| P/E (trailing) | 35.19 |
| P/B | 22.62 |
| EV/EBITDA | 25.23 |
| Revenue growth (%) | 13.20 |
| Forward P/E (estimate) | 25.29 |
| Gross margin (%) | 97.68 |
| Operating margin (%) | 66.31 |
| Return on equity (%) | 63.51 |
| Free cash flow yield (%) | 2.59 |
| MA50 | 405.6428 |
| Close vs MA50 (%) | 6.8822 |
| MA200 | 353.1946 |
| Close vs MA200 (%) | 22.7539 |
| RSI (14, Wilder) | 62.1976 |
| MACD (12,26) | 6.5988 |
| MACD signal (9) | 6.0662 |
| MACD histogram | 0.5327 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'V': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 433.5600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.6010 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.1219 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.7712 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 24.5961 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 31.9197 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 23.3096 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.3883 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.2222 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8438 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.9273 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2027 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 25.0943 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3118 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -17.1805 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.3717 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.2946 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.6780 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.3070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 63.5070 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.5939 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 35.1916 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 62.1976 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.5327 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 6.8822 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 22.7539 -> Clearly above the moving-average trend level.

## TAILWINDS

### Visa (NYSE:V) Stock Price Up 1.9% - Still a Buy?
- Summary: Visa (NYSE:V) Stock Price Up 1.9% - Still a Buy?
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQeWlON29kZDhrWHpieFJ1dWdpaVFsUUc4dnRTTEt4eDRmMzZPYWpKY3cxMkNOdE82eDNWd3BlX0hBNmxpSHNyR2c4dHhuUDdQc2NNRDVXQ1ZKTkhzNzJzdUZSVmk2M2hJUFFvTEkxajh2cjIxTklHN1NsOTJHdEdGWDNrdDI5RVVvS3U1U3Iwcjd6OFhXV1hSMGgtSEdaZXIxY2RB?oc=5>

### Visa CFO: Trust Is “the Unlock” for Agentic Commerce. The Stock Is Already Up 23% This Year
- Summary: CFO highlights trust as key to growth, noting strong stock performance.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxOMGw5MkVONGVXczlFM0VaX2hxdHpqNzh3MzFXMk9na1h5OTNtSXV6dkVObWZ2Q0tFMkJwdl8wVWJJQV9hb1JqVzl3YWplN3MwbTZRd0ZyQzRFVmE5VkoyeXctcC1ZcHA3SUNPUWs5d01TNkw2V1BGYjdidHBoS25Dbm1mOTZuQU1OOVF4NXBxWmJIdFlOVlhXSkdEZHlDZ2dIeUhwSHV3OFhwLWtSLVJWVDRB?oc=5>

### Visa cardholders from abroad can send one bag from Seoul to Busan free through Feb. 28, 2027
- Summary: Visa offers free one‑bag shipping for cardholders traveling between Seoul and Busan until Feb. 28, 2027.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxNcU9BYUZINXB1LTlyekRzeXVWWDNtM3ZCWjYzSXBXSUR1SUMxb1ZyV25WXzhmcHlRenpEbDlPUGlseDNidUFVenlGazhOUHlpMm5famtwYUpaUkZOTlhSMm4wZ1NhN21WS2g2M3lqdGRoOE5VcFR1YXNwMkFEVjlvZnA4UkF6dld4bnNXUUhIUkRrZm4tdWFDVzZUdUJqLXhPM0stSkU0eG91a0ViR3JqZEFhMkljTlVY?oc=5>

### Everli, Visa partner for shoppers' cards (V:NYSE)
- Summary: Visa partners with Everli to offer shoppers' cards, expanding its payment services ecosystem.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiggFBVV95cUxPNU1iN2pLZzA5aWxrSElOZUpNLW5aemtYcWo0RGxEejhWQXJwSk1SMDZFcElrX0RWSFc5YnZFaGdGQjZ0T0NtOXhFbVFocTU4VnFVNWFRTml4UVlkcG0ycHJmNWplamtFcUFzelFsbERoVzZNMlBmN0JFZUYwNXh1UktR?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Visa (V): A Payments Compounder Adapting to Stablecoins
- Summary: Visa is expanding its payment services to include stablecoin integration, enhancing transaction speed and reducing volatility for merchants and consumers.
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxPdWltYkxXbmZZcEpZTWxIUElmRHNrYTZjT092UHBxSmF1N3Fkd2lXUGduQWxqTDVSbmwtS3Jkd2lVUV9Yc1J2Q0JxYldfa2VkUmo0Rk5Eb1ZQRF90UENkWW9MLTJsdE1JR1RSSFBqTThORzdreWdlOENkYzVvLUV1YVZFMWJGc09nNUpEaDRfNlZ4bmxaQllKUWZlWFl6RWdfeHc?oc=5>

### Visa finds cross-border flows grew, while partner diversity slipped in 23 economies
- Summary: Visa reports increased cross-border flows and partner diversity decline.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxOR1NvZC1nOWRremZ4aTJOcVg2enZxQkRHT3poS05GSF9VekFUZ3FEWGptajduYmRjY2ctZHM2WjFoeG9KeURGLWlWeEJQVHhnYlBGblFpdzd1TWFhdUU2S1VJMk9kOWRoT3JtSnU3Qkx2WWRCd1l6cWs0cjhNMUN3MVRobXlaNnJOX0xEVndyT3FIdmwwYW9JSU41SnYwOUkwUW51Yl9RLU1DVVN2bnRXQS13?oc=5>

### Visa (V) risk chief Fabara sells 6,902 Class A shares at $423.99 each.
- Summary: Insider sale of 6,902 shares by Visa risk chief.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQam1tcXFDVDlSNXdJTUxudng0WFA4cGh6Zko5bWJyaHVrc0Z4ZWRoZTJzcE9fbjNqRlZ5WE1vbVZkMmtPdHdNRy0zMkR2dTRzYjMtaG5sWWpQODVHV3BhcHlHZTc3SzV4aTRqSEhwazR0WWV0YjE4cjFRbHFyMWNDcW13dWdNMjRNTUI2LWprMkRncjFSYnpyZ2ZRVmEtXzVt?oc=5>

### What Could Visa Stock Be Worth Three Years From Now?
- Summary: Speculative analysis projecting Visa's future stock value over a three-year horizon.
- Date: 2026-12-07 | Impact: low | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxORHV0NTEya2Z0OVR1TkpFMXhjcW9XVGxtMDZvaGNOZDI0cHEtMlRvalVVQUJWaldaRlAyZk5qXzMzTUszUUZSZ3RUN1U1cTdPUms2Uk42SmlPcE1XaXU5d0VmYjF3bWx5M3pubW13OUt1YXN1aTZ4V3JhdEFHOGNCcEROeUlSNTQyQjd4eVgzZTRDVjlmMGlBXy1DY0VxX0Y4TnJGRVRuWjAxZjBuOXc?oc=5>

### 1 Reason to Buy Visa Stock as Holiday Shopping Hits a Record
- Summary: Highlights a single factor encouraging investment in Visa amid record holiday sales.
- Date: 2026-12-06 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxPaTNGTmFqbW0yVG9JSEtFeXRua010Mmw2aHE0NTBSbERIY1MzakI3dm1DRUZ2dDR0Y2ZTSG5lb2RGZDVaN0trb3VwTGRJSUdRYnJCMlRSdzNEQndUTVlTdnotaDBvYU1BdEhsMzlSRXlMUjhUMVRXNG1sSUhoeTVIRS01UDlJMHl2cXZPOFNRVE9mdw?oc=5>

### Visa Inc. (V) Stock Forecasts
- Summary: Provides projected performance metrics for Visa's stock.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxPQUtLU05ubVZ0TDBFTXRxeVhaR2RqM2xFTGV3X0dHY0pOYVpXODJtWGtMc1Y3Rnd6bUttQ2lqR28wWTRGbnVrSXlHSDdwS2ExOVBkM2JJNXlkNkR3YkF5VGhOeFdISlZHam1tV2w3c2NlNG1fV0p1YXd1S0JucHl5ZlFXNk1LczN5ZkNDeHY0RTA?oc=5>

### Invest Diva Stock Deep Dive: Visa Inc. - TalkMarkets
- Summary: In-depth analysis of Visa's financials and market position.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiO0FVX3lxTE9aQ2dneWRrNGlKQm9FU3RyOWZZNnBrNmpQRW95T2xPUnoxcXpCNTNBMjRMbnJqWm0zNU1J?oc=5>

### After gifting 343 shares, Visa (V) general counsel Julie B. Rottenberg held 25,659 shares directly.
- Summary: Shares ownership details of Visa's general counsel post-gift.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxObThVMzV5SFRYVTBLWXJvT2RNLXVsYUdEWXNQWFJRdUxqaVFOWmZ1bEJnYXhWNFJzLXBXOHRXb0laeGFhb1gybVBRLWRsWkxZRDdtbHJDNHBtN3BqdWgwM2p4czVETUlTX1RBbkw2ZG1XS1ZRYi1XS1ctUzZ5Ti15S2xjVElqejFYTE1fR0hkdFd6M0JWWGE3azBvRUU0ZWFy?oc=5>

## RISKS

### Is Visa Stock Increasing Your Market Risk?
- Summary: Analysis suggests Visa’s stock may add volatility to a portfolio.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNb2RoR25icm1sZHA2RzhoMWVGRkJYUHY5bE9GSG5sRS1YajBrNmdJUHN1czNVa0E3LWxzbVRRb1VGZUU5Y2Z3V3pxd2VkeGVRYXBZOVQ2LWtDQUh3Tzd6M3VQSUZOTnRvWm9hNE5fQVVJU2VfbGM1cWhDR1dIdnRnYW5veGJyWjdycmRVN1dlcUpSOE16MjYwZkozcUNrVU9pWXFV?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **V** | **35.19** | **22.62** | **25.23** | **13.20** | **808,936,275,968.00 USD** | **31.92** |
| MA | 35.30 | 87.12 | 26.10 | 14.00 | 587,651,874,816.00 USD | 24.45 |
| PYPL | 11.04 | 2.48 | 7.98 | 2.00 | 48,045,277,184.00 USD | -6.08 |
| AXP | 17.38 | 5.78 | N/A | 11.30 | 206,818,344,960.00 USD | -15.78 |

Peers fetched as_of: 2026-12-07; V reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-01-26 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-07

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMiowFBVV95cUxQeWlON29kZDhrWHpieFJ1dWdpaVFsUUc4dnRTTEt4eDRmMzZPYWpKY3cxMkNOdE82eDNWd3BlX0hBNmxpSHNyR2c4dHhuUDdQc2NNRDVXQ1ZKTkhzNzJzdUZSVmk2M2hJUFFvTEkxajh2cjIxTklHN1NsOTJHdEdGWDNrdDI5RVVvS3U1U3Iwcjd6OFhXV1hSMGgtSEdaZXIxY2RB?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxOMGw5MkVONGVXczlFM0VaX2hxdHpqNzh3MzFXMk9na1h5OTNtSXV6dkVObWZ2Q0tFMkJwdl8wVWJJQV9hb1JqVzl3YWplN3MwbTZRd0ZyQzRFVmE5VkoyeXctcC1ZcHA3SUNPUWs5d01TNkw2V1BGYjdidHBoS25Dbm1mOTZuQU1OOVF4NXBxWmJIdFlOVlhXSkdEZHlDZ2dIeUhwSHV3OFhwLWtSLVJWVDRB?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNcU9BYUZINXB1LTlyekRzeXVWWDNtM3ZCWjYzSXBXSUR1SUMxb1ZyV25WXzhmcHlRenpEbDlPUGlseDNidUFVenlGazhOUHlpMm5famtwYUpaUkZOTlhSMm4wZ1NhN21WS2g2M3lqdGRoOE5VcFR1YXNwMkFEVjlvZnA4UkF6dld4bnNXUUhIUkRrZm4tdWFDVzZUdUJqLXhPM0stSkU0eG91a0ViR3JqZEFhMkljTlVY?oc=5
- https://news.google.com/rss/articles/CBMiggFBVV95cUxPNU1iN2pLZzA5aWxrSElOZUpNLW5aemtYcWo0RGxEejhWQXJwSk1SMDZFcElrX0RWSFc5YnZFaGdGQjZ0T0NtOXhFbVFocTU4VnFVNWFRTml4UVlkcG0ycHJmNWplamtFcUFzelFsbERoVzZNMlBmN0JFZUYwNXh1UktR?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxPdWltYkxXbmZZcEpZTWxIUElmRHNrYTZjT092UHBxSmF1N3Fkd2lXUGduQWxqTDVSbmwtS3Jkd2lVUV9Yc1J2Q0JxYldfa2VkUmo0Rk5Eb1ZQRF90UENkWW9MLTJsdE1JR1RSSFBqTThORzdreWdlOENkYzVvLUV1YVZFMWJGc09nNUpEaDRfNlZ4bmxaQllKUWZlWFl6RWdfeHc?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxOR1NvZC1nOWRremZ4aTJOcVg2enZxQkRHT3poS05GSF9VekFUZ3FEWGptajduYmRjY2ctZHM2WjFoeG9KeURGLWlWeEJQVHhnYlBGblFpdzd1TWFhdUU2S1VJMk9kOWRoT3JtSnU3Qkx2WWRCd1l6cWs0cjhNMUN3MVRobXlaNnJOX0xEVndyT3FIdmwwYW9JSU41SnYwOUkwUW51Yl9RLU1DVVN2bnRXQS13?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQam1tcXFDVDlSNXdJTUxudng0WFA4cGh6Zko5bWJyaHVrc0Z4ZWRoZTJzcE9fbjNqRlZ5WE1vbVZkMmtPdHdNRy0zMkR2dTRzYjMtaG5sWWpQODVHV3BhcHlHZTc3SzV4aTRqSEhwazR0WWV0YjE4cjFRbHFyMWNDcW13dWdNMjRNTUI2LWprMkRncjFSYnpyZ2ZRVmEtXzVt?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxORHV0NTEya2Z0OVR1TkpFMXhjcW9XVGxtMDZvaGNOZDI0cHEtMlRvalVVQUJWaldaRlAyZk5qXzMzTUszUUZSZ3RUN1U1cTdPUms2Uk42SmlPcE1XaXU5d0VmYjF3bWx5M3pubW13OUt1YXN1aTZ4V3JhdEFHOGNCcEROeUlSNTQyQjd4eVgzZTRDVjlmMGlBXy1DY0VxX0Y4TnJGRVRuWjAxZjBuOXc?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxPaTNGTmFqbW0yVG9JSEtFeXRua010Mmw2aHE0NTBSbERIY1MzakI3dm1DRUZ2dDR0Y2ZTSG5lb2RGZDVaN0trb3VwTGRJSUdRYnJCMlRSdzNEQndUTVlTdnotaDBvYU1BdEhsMzlSRXlMUjhUMVRXNG1sSUhoeTVIRS01UDlJMHl2cXZPOFNRVE9mdw?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNb0hqcjRMdGlWaXNwMFV0aDNIWC1waHlwVmFORGJrN2ZiYV91c2U3YVAweVNxeGhxVjdPajBaMUVIbzVOZEQ5aVpUVTZ3NTRYUnRHRE5JVndDRXd3WEZsY3cwdFRyaTlIaFpOTHhCZ01QMDBmYmFXdmxaQkdXQkhDSDJKWlZJRkRiOTBoSg?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPQUtLU05ubVZ0TDBFTXRxeVhaR2RqM2xFTGV3X0dHY0pOYVpXODJtWGtMc1Y3Rnd6bUttQ2lqR28wWTRGbnVrSXlHSDdwS2ExOVBkM2JJNXlkNkR3YkF5VGhOeFdISlZHam1tV2w3c2NlNG1fV0p1YXd1S0JucHl5ZlFXNk1LczN5ZkNDeHY0RTA?oc=5
- https://news.google.com/rss/articles/CBMiO0FVX3lxTE9aQ2dneWRrNGlKQm9FU3RyOWZZNnBrNmpQRW95T2xPUnoxcXpCNTNBMjRMbnJqWm0zNU1J?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxObThVMzV5SFRYVTBLWXJvT2RNLXVsYUdEWXNQWFJRdUxqaVFOWmZ1bEJnYXhWNFJzLXBXOHRXb0laeGFhb1gybVBRLWRsWkxZRDdtbHJDNHBtN3BqdWgwM2p4czVETUlTX1RBbkw2ZG1XS1ZRYi1XS1ctUzZ5Ti15S2xjVElqejFYTE1fR0hkdFd6M0JWWGE3azBvRUU0ZWFy?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNb2RoR25icm1sZHA2RzhoMWVGRkJYUHY5bE9GSG5sRS1YajBrNmdJUHN1czNVa0E3LWxzbVRRb1VGZUU5Y2Z3V3pxd2VkeGVRYXBZOVQ2LWtDQUh3Tzd6M3VQSUZOTnRvWm9hNE5fQVVJU2VfbGM1cWhDR1dIdnRnYW5veGJyWjdycmRVN1dlcUpSOE16MjYwZkozcUNrVU9pWXFV?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
