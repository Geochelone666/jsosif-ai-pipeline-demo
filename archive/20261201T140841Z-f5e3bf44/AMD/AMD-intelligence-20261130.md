# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:13:01.371645+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 3, 'ai': 8, 'unknown': 0, 'irrelevant': 12})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 11 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 30.43%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 427.7800 |
| Return 1D (%) | 0.7632 |
| Return 1W (%) | -5.6631 |
| Return 1M (%) | -15.2575 |
| Return YTD (%) | 99.7478 |
| Return 1Y (%) | 96.6533 |
| Annualized volatility (%) | 75.5244 |
| Beta vs SPY | 3.2832 |
| Max drawdown (%) | -37.7290 |
| Sharpe (rf=0) | 1.2673 |
| Downside deviation (rf=0, %) | 50.2570 |
| Sortino (rf=0) | 1.9045 |
| Historical VaR 95% (1D, %) | 7.1869 |
| Historical ES 95% (1D, %) | 10.2670 |
| Correlation vs SPY | 0.6532 |
| Tracking error vs SPY (%) | 66.6875 |
| P/E (trailing) | 91.41 |
| P/B | 10.26 |
| EV/EBITDA | 62.37 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 24.25 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 1.04 |
| MA50 | 543.2988 |
| Close vs MA50 (%) | -21.2625 |
| MA200 | 435.1239 |
| Close vs MA200 (%) | -1.6878 |
| RSI (14, Wilder) | 41.3436 |
| MACD (12,26) | -30.1654 |
| MACD signal (9) | -22.5463 |
| MACD histogram | -7.6191 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMD': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 427.7800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.7632 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -5.6631 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -15.2575 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 99.7478 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 96.6533 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 75.5244 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 50.2570 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.9045 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.1869 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.2670 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6532 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 66.6875 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.2832 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.7290 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.2673 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 24.2530 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.0391 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 91.4060 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 41.3436 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -7.6191 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -21.2625 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -1.6878 -> Slightly below the moving-average trend level.

## TAILWINDS

### AMD Stock Is Positioned for a Major Rally in 2027
- Summary: AMD Stock Is Positioned for a Major Rally in 2027
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQTTBKeFQ0WWhVcGxKR3dGa3JqcTUwWVFFV295aHl3aTBxV2ZVNS1EQ2pNWjNkS3U5d2MyX3BmdVBHblR3eGVCUDBBcEl0a1VJcEtaZFpBSVZ0SU1DT3hRSEREY1hCUFBjSFRLbXlNODRmV09vX1FvdmFSMWQ5SzRvZE80M2RkVVRvUTcxeW9MUFRfdW1IZkZaUUlhNjZ1QQ?oc=5>

### AMD Stock Rises Despite Reports of Limited Gaming GPU Production
- Summary: AMD Stock Rises Despite Reports of Limited Gaming GPU Production
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOOUxnMWV6cV9kS2xlZG1FYjRpQWhfUlAxUmIwN3VubkQwVzJaSXJWdk9laEdHQ09nRnl6MUk3WVpaSTl0bzd1SUc0cVNEMHlVOThxeWlqMDZjRTlTMU1mWHdGNkp1WjJURWtVUHVXNGxNT3NkeHphREJsclFCd2hjSGlRaEZvQmcxQWtnT2pZc1pNaXNiQ05VTHNB?oc=5>

### Why Is Advanced Micro Devices (AMD) Powering A New U.S. AI Factory?
- Summary: AMD is supplying chips for a new U.S. AI factory, boosting its product portfolio and market presence.
- Date: 2026-11-28 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNSUhkZFVXNU9PWUdMTmttVFdMUGVpM1d4NjRzdVZmcDVGcDdUMXNmbEpWVDVDT1lfWU1SOHZGRzl4SEczWkNqRHFvSUtmUU8xRE1ISFBGcEwxenktSk5kREdfX3ZaNHlEWElhNGpXYXV1YWxOdkVBSHJITURSSDNhTjJpWnJ6WDNyaThVOU5HQWZMeU9IaV9sbHpR?oc=5>

### Advanced Micro Devices (AMD) After AI Data Center Wins Looks Cheap Or Already Priced In
- Summary: AI data center wins may boost AMD’s valuation, suggesting potential upside.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPdV8tZUUxREQ0MzVPWUdabFZOTzdheFJUMjhmVVd5cGk4UUVRNlRBckdHVjc5ZlJEeUFxQzMzWnRVS0E4TmxHZFQ2WGZpS3F3YWFYMmNiU21NZXVMLTdIc0RyYXBndkVKU2NlUzg2dm9tbXVNRjdNcWJwZGxzNkdVTXQ0N3hmdjZmbmt6Vjhnc21lWTZxeUlodkF3?oc=5>

### Dual AI Growth Catalysts Position Advanced Micro Devices (AMD) for Revenue Acceleration
- Summary: Two AI catalysts are expected to boost AMD’s revenue growth.
- Date: 2026-11-27 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQc1VaMHkya05hd2F1OXc4V25EeW1FZms3STJQLVlXTnIwalE2UXFRc05NckxwR1Z1cEthX2M1Y0tVRVRnWWFmUzlPcTZFdkZGY1VyWjdFS3J3UmFhdnhFZG00QjFES2lVWWFtNVVDcHpBUnZNbXhCN1d6NDFGQk00QU1OUEVtbU4zdjFRX3lEeWlKa0REa0FKclFoQXA1QQ?oc=5>

## HEADWINDS

### AMD Stock Is Down 35% Since October but Still Up 98% This Year. Buy or Wait?
- Summary: AMD Stock Is Down 35% Since October but Still Up 98% This Year. Buy or Wait?
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxPUnVJZGRTNVotSUhKcjZBVEJjbXFLeXlUSHMwMmZhZXpJS1FUUUlLaVJvMld2TGJhSFhYYzVmVHZwOEp5bHJCNzFrWW12NzFoUmNVLWEyX1dJU0pMUkJxTmhLM2F5MjFoUElaelF3NjZmS2VFa1NCYU9rY3NUM1BKZkRYeEhjbUFHMU0zNmhxZ0tEUk9KblphSXRPN0t4VTJnbGlveTdpNHNEaVZLUzdMY2drUjJRRFU?oc=5>

### AMD Shares Just Got Crushed on a Short Report. Why the Drop Is a Golden Buying Opportunity.
- Summary: Short report triggered a sharp drop, indicating negative sentiment.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxQeWFoX3BiZW91cUFEUlBMLXZVeFcxUjVMR2JWOTJveFlIcnRyNk4xUHFRUTJVWlJYajZ5QkNyOXozU2VNOTNPR3BnV3A2TzhlOEhZdldmU3Zwb0dJeDAyRDJ2c3ctM1E2MnVrclpnZmtkdkpKX3BrWUZKaThoa2lrVWdsMnNjWV8temxXeENrUFdxdU5aMURkV2d3REtzdDdDTXBYOGpfMjR2TS1YTi1NWXRscVVKUWNxOTlhS3k4ZkhybUluNUVsaVpEbFU?oc=5>

## CATALYSTS

### AMD Is Still Up 98% in a Year. Erste Group Says That’s Enough
- Summary: AMD’s year‑to‑date gain remains strong, with Erste Group deeming performance sufficient.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNek42MkRmazB3ckhpb3BEbV9HVURBaDVoWWhOakpReDN0QTgxLVpOU0ZSOHloa1BIWkNRWE95MmFoLXgta2JMTkEtTGVwS1F2SmJLYmtRakpkS3haRU5GT2JtZmw2M0dXVlgzNTFLN29aanBBMHNqRzJwdDhWR2VqNnM3bFdnMlp4b2xELUd6TFNJcE0?oc=5>

### Advanced Micro Devices (AMD) is Officially the #13 Stock Among Hedge Funds
- Summary: Hedge funds rank AMD as their 13th most held stock, indicating institutional confidence.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxQaTdXQUtDMXhUSjR5OVdZSXB4YWhjV3JGUzR0OVViNjBuekxQV3I1VWNUUGRMLUhRMTNRcndSaUdEZHFrQTJGVkhMQXVZUHZ5NTdZTFZiX2hFaW9uNnJFd3pPd2UtbDJPZWdYclkzVUg2NkRNNWNZcnVKMnhkVWdSMDNmNXctSUxzbGh2NDRNMDI0VlhJaDNlT0pTWFBndFk4ZnVUMQ?oc=5>

### AMD Stock Spikes Despite US AI Export Rules, Security Scrutiny
- Summary: AMD shares rise amid AI export rule concerns, reflecting market optimism.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQZm1qTWpXQzBhaW1JcmhPYjRxOVpNM0lFVm42TGlTSjZSLVFrTzZINHZINmU4bmpKZnVVbFVjajNTQmZuT25NM3JmTW9mVW9ucEZrcW9jUjdYTGpobzZUX2Q0ZTQtOHlOeEpvRjdUU0VObkpHMjRDQ1VhclZfdWc2Z21pcFVCaEotMTZKb2FBX2ROUmIxa3UwSUh4SmxGb3U1bHNmTHNqWHBleTJTb1AwLXhZM0Q?oc=5>

### AMD Versus NVDA Stock: AMD Is Coming For Nvidia’s AI Crown In 2027, Says Beth Kindig — Analyst Sees Two Chipmakers Heading For A Showdown
- Summary: Analyst predicts AMD will challenge Nvidia for AI dominance by 2027.
- Date: 2026-11-29 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPSGZNSU9GU1pCRTU4cDBnNDJ0M3R4V3BodlFUbnlEbUhyamlURXp3dVFrZVVWUlhDZTdsYnRHZHlsZXdKSHoxTEpIWEd2MjExVVV1WlBBaENrbkZ0TUVEMTFleEpMLVJReU9uX3YzcDdSZm1UQmxEZFhKR21OZEVlVXJTWWdfUTlCZ1A4U2hOU29BdlVt?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **91.41** | **10.26** | **62.37** | **44.70** | **708,003,954,688.00 USD** | **96.65** |
| NVDA | 16.39 | 13.79 | 14.87 | 103.20 | 3,683,624,943,616.00 USD | -13.61 |
| INTC | N/A | 2.74 | 17.11 | 20.90 | 314,648,002,560.00 USD | 45.96 |
| AVGO | 41.42 | 15.53 | 30.30 | 85.50 | 1,548,088,115,200.00 USD | -18.92 |

Peers fetched as_of: 2026-11-30; AMD reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMingFBVV95cUxQTTBKeFQ0WWhVcGxKR3dGa3JqcTUwWVFFV295aHl3aTBxV2ZVNS1EQ2pNWjNkS3U5d2MyX3BmdVBHblR3eGVCUDBBcEl0a1VJcEtaZFpBSVZ0SU1DT3hRSEREY1hCUFBjSFRLbXlNODRmV09vX1FvdmFSMWQ5SzRvZE80M2RkVVRvUTcxeW9MUFRfdW1IZkZaUUlhNjZ1QQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPc1BZRjE4V1lBODV3RnpncGRxcUJydTlMajRZcjRpVVRLbmZwRHJnV0VZZnB5clotOGZOVktVTjJRTDhLOWVJQVQzRVdXUjFJdXhlT0RzWXZqZnlicUJqdi1WWjBGYUFLQWxrWTRTcElBVG4yTi1VWmtfT0xscFdFZWM0ZDFNbHNnVGR0ZkMzNmR5Mk5vZ1BKZw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOOUxnMWV6cV9kS2xlZG1FYjRpQWhfUlAxUmIwN3VubkQwVzJaSXJWdk9laEdHQ09nRnl6MUk3WVpaSTl0bzd1SUc0cVNEMHlVOThxeWlqMDZjRTlTMU1mWHdGNkp1WjJURWtVUHVXNGxNT3NkeHphREJsclFCd2hjSGlRaEZvQmcxQWtnT2pZc1pNaXNiQ05VTHNB?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNSUhkZFVXNU9PWUdMTmttVFdMUGVpM1d4NjRzdVZmcDVGcDdUMXNmbEpWVDVDT1lfWU1SOHZGRzl4SEczWkNqRHFvSUtmUU8xRE1ISFBGcEwxenktSk5kREdfX3ZaNHlEWElhNGpXYXV1YWxOdkVBSHJITURSSDNhTjJpWnJ6WDNyaThVOU5HQWZMeU9IaV9sbHpR?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPdV8tZUUxREQ0MzVPWUdabFZOTzdheFJUMjhmVVd5cGk4UUVRNlRBckdHVjc5ZlJEeUFxQzMzWnRVS0E4TmxHZFQ2WGZpS3F3YWFYMmNiU21NZXVMLTdIc0RyYXBndkVKU2NlUzg2dm9tbXVNRjdNcWJwZGxzNkdVTXQ0N3hmdjZmbmt6Vjhnc21lWTZxeUlodkF3?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQc1VaMHkya05hd2F1OXc4V25EeW1FZms3STJQLVlXTnIwalE2UXFRc05NckxwR1Z1cEthX2M1Y0tVRVRnWWFmUzlPcTZFdkZGY1VyWjdFS3J3UmFhdnhFZG00QjFES2lVWWFtNVVDcHpBUnZNbXhCN1d6NDFGQk00QU1OUEVtbU4zdjFRX3lEeWlKa0REa0FKclFoQXA1QQ?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxPUnVJZGRTNVotSUhKcjZBVEJjbXFLeXlUSHMwMmZhZXpJS1FUUUlLaVJvMld2TGJhSFhYYzVmVHZwOEp5bHJCNzFrWW12NzFoUmNVLWEyX1dJU0pMUkJxTmhLM2F5MjFoUElaelF3NjZmS2VFa1NCYU9rY3NUM1BKZkRYeEhjbUFHMU0zNmhxZ0tEUk9KblphSXRPN0t4VTJnbGlveTdpNHNEaVZLUzdMY2drUjJRRFU?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxQeWFoX3BiZW91cUFEUlBMLXZVeFcxUjVMR2JWOTJveFlIcnRyNk4xUHFRUTJVWlJYajZ5QkNyOXozU2VNOTNPR3BnV3A2TzhlOEhZdldmU3Zwb0dJeDAyRDJ2c3ctM1E2MnVrclpnZmtkdkpKX3BrWUZKaThoa2lrVWdsMnNjWV8temxXeENrUFdxdU5aMURkV2d3REtzdDdDTXBYOGpfMjR2TS1YTi1NWXRscVVKUWNxOTlhS3k4ZkhybUluNUVsaVpEbFU?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNek42MkRmazB3ckhpb3BEbV9HVURBaDVoWWhOakpReDN0QTgxLVpOU0ZSOHloa1BIWkNRWE95MmFoLXgta2JMTkEtTGVwS1F2SmJLYmtRakpkS3haRU5GT2JtZmw2M0dXVlgzNTFLN29aanBBMHNqRzJwdDhWR2VqNnM3bFdnMlp4b2xELUd6TFNJcE0?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxQaTdXQUtDMXhUSjR5OVdZSXB4YWhjV3JGUzR0OVViNjBuekxQV3I1VWNUUGRMLUhRMTNRcndSaUdEZHFrQTJGVkhMQXVZUHZ5NTdZTFZiX2hFaW9uNnJFd3pPd2UtbDJPZWdYclkzVUg2NkRNNWNZcnVKMnhkVWdSMDNmNXctSUxzbGh2NDRNMDI0VlhJaDNlT0pTWFBndFk4ZnVUMQ?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQZm1qTWpXQzBhaW1JcmhPYjRxOVpNM0lFVm42TGlTSjZSLVFrTzZINHZINmU4bmpKZnVVbFVjajNTQmZuT25NM3JmTW9mVW9ucEZrcW9jUjdYTGpobzZUX2Q0ZTQtOHlOeEpvRjdUU0VObkpHMjRDQ1VhclZfdWc2Z21pcFVCaEotMTZKb2FBX2ROUmIxa3UwSUh4SmxGb3U1bHNmTHNqWHBleTJTb1AwLXhZM0Q?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPSGZNSU9GU1pCRTU4cDBnNDJ0M3R4V3BodlFUbnlEbUhyamlURXp3dVFrZVVWUlhDZTdsYnRHZHlsZXdKSHoxTEpIWEd2MjExVVV1WlBBaENrbkZ0TUVEMTFleEpMLVJReU9uX3YzcDdSZm1UQmxEZFhKR21OZEVlVXJTWWdfUTlCZ1A4U2hOU29BdlVt?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
