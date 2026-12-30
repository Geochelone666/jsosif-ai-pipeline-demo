# AAPL Intelligence Report

- ticker: **AAPL**
- Report as_of: **2026-12-29**
- Market data as_of: **2026-12-29**
- Quant sources: https://finance.yahoo.com/quote/AAPL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AAPL/key-statistics/
- AI analysis snapshot as_of: **2026-12-29**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-30T04:57:50.641472+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 18, 'rule': 5, 'ai': 4, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261229T055141Z-13bf21da/AAPL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 18 unique headlines; 11 named publishers; 2 exact duplicates; 18 HTTPS source links; largest publisher share 27.78%; oldest publication 2026-12-22

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 343.4000 |
| Return 1D (%) | -0.1047 |
| Return 1W (%) | 0.5446 |
| Return 1M (%) | -4.2227 |
| Return YTD (%) | 26.7551 |
| Return 1Y (%) | 25.8753 |
| Annualized volatility (%) | 25.3981 |
| Beta vs SPY | 0.5823 |
| Max drawdown (%) | -12.7062 |
| Sharpe (rf=0) | 1.0370 |
| Downside deviation (rf=0, %) | 17.3617 |
| Sortino (rf=0) | 1.5170 |
| Historical VaR 95% (1D, %) | 2.1065 |
| Historical ES 95% (1D, %) | 3.5516 |
| Correlation vs SPY | 0.3635 |
| Tracking error vs SPY (%) | 24.5697 |
| P/E (trailing) | 38.24 |
| P/B | 44.52 |
| EV/EBITDA | 29.32 |
| Revenue growth (%) | 11.70 |
| Forward P/E (estimate) | 32.48 |
| Gross margin (%) | 48.79 |
| Operating margin (%) | 33.01 |
| Return on equity (%) | 142.26 |
| Free cash flow yield (%) | 2.12 |
| MA50 | 345.6283 |
| Close vs MA50 (%) | -0.6447 |
| MA200 | 312.8489 |
| Close vs MA200 (%) | 9.7654 |
| RSI (14, Wilder) | 50.6099 |
| MACD (12,26) | -1.2971 |
| MACD signal (9) | -2.0488 |
| MACD histogram | 0.7517 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AAPL': 312, 'SPY': 312}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 343.4000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.1047 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.5446 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.2227 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 26.7551 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 25.8753 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.3981 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.3617 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.5170 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1065 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.5516 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3635 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.5697 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5823 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -12.7062 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0370 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 32.4791 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 48.7860 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 33.0100 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 142.2570 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.1173 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 38.2405 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 50.6099 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.7517 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.6447 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 9.7654 -> Clearly above the moving-average trend level.

## TAILWINDS

### AAPL Stock Heads For 4th Year Of Gains: Yorkville Ives Calls Apple A ‘Toll Collector’ On The ‘AI Highway’, Sees 17% Upside
- Summary: AAPL Stock Heads For 4th Year Of Gains: Yorkville Ives Calls Apple A ‘Toll Collector’ On The ‘AI Highway’, Sees 17% Upside
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxQcFg2RnE4ZjE3eXBUU1B4cE9LNmw3bFJtUUVqOHk1NW1YczBFcnZfUHB4c2FYZ1ltQWktalBKSy1fLWlxMzZXNGlTcVNtQ3hVU1kzWXRrQzg4MlJGa2V6UE93Ml9GTlhKU3RXZDNXMktOdTA5LXZUTEhxMThEbWNnc3ctakgyVXdiM2xtU3kteXRIN0M1Z2c?oc=5>

### Apple(AAPL) Stock Price Today | Quotes & News
- Summary: Apple shares traded today, reflecting market sentiment and recent company developments.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi_wJBVV95cUxOUVlGN2ZEWEZnZlFuajZpZDVGVGFVWEtEUHVQRzlWdjl1Uk9mM2UtT3FNeTR6RGNSXzV4UEstZ0hlRWNnZ1NXaWRuLUpGcWNEXzZEdVpUcFREV2hkZEQxcEVNM3U5SHBRbGtObjBDS1JOOVlndjk4Uno3MkZUMFhpZ2pGdkpRdXZlNU5iVzVJMC1GWElGanZfYzdPR1UyWEFRdWh2NHZIR1VfOFM4NWFvY0x1UkNIR2tfWk52UW96WnQ5SmdaNU5ZU01tQzNHQWY3WTltUTFVQVJDZUY1bDdkSDhSWDFmWnpLRzRlRWhOMWlyQklYSzVyQktjQUhtOHQ5SW5qQjQtOFRfMVdON19QaHJ0Nm5sdjBlbGJFcEpENHNZVy13a2lmSVNoMFVoUEoyMl9PVWxLQnFiZ3VrSHRLQWtjanAzWnJVNmsxcnpiOVlNRktIS1oyT284RkZiS2NDa2tPVXhlZnlQVmdNcGt2a3l4RjlvS01yaHRpd3JBcw?oc=5>

## HEADWINDS

### Apple (AAPL) Falls 0.6%, GF Score 91/100
- Summary: Apple (AAPL) Falls 0.6%, GF Score 91/100
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMifkFVX3lxTE1QNDJJZllwSXM0UndndE5BbTJLMEJ4OGRodTlfb0lLeEVtTUt5LTNXWE5YMjZJdDVva3dta0l5RkVNNm1FZGlFQ045NkVvYnlJSUR0VnJuY09TLXE0WG1PWWV1U0VXakh1blpMaHltUzNJMzNsaHBOLThlSHEzdw?oc=5>

## CATALYSTS

### Apple (AAPL) Surged Following Record June Quarter Revenue and iPhone Growth
- Summary: Apple (AAPL) Surged Following Record June Quarter Revenue and iPhone Growth
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNRHcwaUcyQmoyd3NsVkdBempUUER1cjZ3aGVpNDVqR0lIamItMVhQbnZqWm9MTGNPWGxFVkNBU09wNGlrd01pVGV4a0xzdDBLaWNEUEVHX3ZJdGR6YUsyZDNKU2lVeUx5dm9icHlXT2c2Y2M5QTJyRDhmRkRTMFN4anlkYWhKUUNYRWtNVFlsVlVfaHJYTTZpNm1HWG5OQnhY?oc=5>

### Apple (AAPL) Stock Looks Fully Valued On Cash Flow Alone
- Summary: Apple (AAPL) Stock Looks Fully Valued On Cash Flow Alone
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxNaElHZ29ZZ01uUFRvWC1Rc2hCdU1yNm1lRmdPeUc1VVk5WjBIX0VmdjA0QzI1OVp6emtOMjZsV01qcFBpc1pmU1hUb3JGMlpxYndVN21TZzF3bjgxWmtvWFNuTEZZZldabGVqQXl3czdSR0sxLW9YSUtnZksxX3dJeEhWcFpiOEw3S2xHU0p6RHEtYWJFOG0xQlpJOXQyZXducHJHTVNjcGp0Um9fLU93WUo2Z1c?oc=5>

### AAPL Stock: Veteran Bank Sees Apple Selling 10 Million iPhone Duos
- Summary: AAPL Stock: Veteran Bank Sees Apple Selling 10 Million iPhone Duos
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNM0sySXRqMk51eXRmOTZKT2MyTzRNMWhFdElkNTZNVEI4R2JDb25udWxSVGlES2NjQkZrSjBONjktakRtTmRBNjlLemlLU01FQkM0enp1WG05ZElubENxZWF3UDNDc19vak9JSzc2cEphTkxSeklzS2VtX2VHVUUzQTBMXzkwUmhQeWlFYk9YNklHNnkzMFU0SktKcHZPQWptR3JjYmllcnlTWWN4N0RaUzJTdVdCTFZUTG1fZWoyZ1BrcTA?oc=5>

### Apple's Next Earnings Cycle Could Surprise Wall Street (AAPL)
- Summary: Apple may report earnings that exceed expectations, potentially boosting investor confidence.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOc09GVF80Rm8xamVQUlZSaXJNS3RsUW5uVHpoWmthX2xpYjNLRWZZekVOU3VDRE5VU2FHNUZoZEtOb0std3JHeVE3MnJPRjU5QTI5cmViYUc0RVZlN1pyR2ktNFNVZGtUQmpraWViRi1iQVhEeEtpSEtMcGJmdVJ1M19lc1JxRmlUUE9HVFRabmVvSC1Rd01Qa0hR?oc=5>

### Apple Stock Forecast: Top Analyst Calls AAPL the ‘Toll Collector on the AI Highway,’ Sees 17% Upside Ahead
- Summary: Analyst predicts AAPL will benefit from AI growth, projecting a 17% upside.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNVy12VWg3aXgxWEFyNExIdDZNdlZLbF9VV201eWQ0Qmw4dTNQT3hxZUNIZVhYaWlqd1NtbzNBTkJLeEpiUlBMT1Z3SlVra2RRd2RfWlZ3blpYNWRQbGZVVDI3ZkQzWU1yRV9DTGJmOG82THlLZEMyMklpZHNOLXkzc2V0cTRPT3NROWFKbU52dlZoSEJaaHloY08yNzRyZw?oc=5>

### Apple Inc. $AAPL Stock Holdings Boosted by 49 Wealth Management LLC
- Summary: 49 Wealth Management LLC increased its Apple holdings, signaling confidence in the company.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNMFNEdU9Ybl9QeWVyem1YZDNMTTFUdjN6aDNSZjUxbGx4WXU0RU9vQ2t0T1JlekhkWGd6ZmI3NTdPcTBmTmJPdTllWTV6cExYMnVUd2YyRXBVaTNfT0I3SEtKQUkyUlFWSWFBQlR0TG80MDdiM2ppQW9SNUU3VmVfeWFYd2dIZHgzVzJhY3EwdlM2QmJhMlc3bXkwTXhYU2syWFdtYjhB?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AAPL** | **38.24** | **44.52** | **29.32** | **11.70** | **4,990,351,441,920.00 USD** | **25.88** |
| MSFT | 24.10 | 7.29 | 17.01 | 18.80 | 3,429,713,575,936.00 USD | -4.40 |
| GOOGL | 14.91 | 5.32 | 18.40 | 24.70 | 3,510,551,445,504.00 USD | -8.69 |
| SONY | 19.70 | 2.85 | 0.30 | 10.30 | 153,604,489,216.00 USD | 2.44 |

Peers fetched as_of: 2026-12-29; AAPL reuses existing data (market data as_of: 2026-12-29); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-01-28 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-29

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

- https://news.google.com/rss/articles/CBMilgFBVV95cUxQcFg2RnE4ZjE3eXBUU1B4cE9LNmw3bFJtUUVqOHk1NW1YczBFcnZfUHB4c2FYZ1ltQWktalBKSy1fLWlxMzZXNGlTcVNtQ3hVU1kzWXRrQzg4MlJGa2V6UE93Ml9GTlhKU3RXZDNXMktOdTA5LXZUTEhxMThEbWNnc3ctakgyVXdiM2xtU3kteXRIN0M1Z2c?oc=5
- https://news.google.com/rss/articles/CBMihwJBVV95cUxNNzYySnNJTlNxUTM1U09EOUlxdHJrVFVYd1h5U2ZQdjgzc0pUb2pJd3hvZ1h6cy1EcFdEc0pXcXFNUFBOQlMwQXZRb0RGTHpMU0JsMEJYZlJ0N0NsdUYyZVlMVzI2UldCNFV2djNVN3pkRXJoWG1mUll5T204UGZiZUE3cWNMcWZqcU4yQUdMUTE3MExnNGdaQ3A5cFJRdU5HWXctTnViVzVvdEVIQURxM1h4WWNhSnNGUXR1VDVJMDIwcEZDLXRsZm5nNDFfSE5SamItaUZKM3hOX1R5Q0hoVHVGSjdsTm10LURKaFJTenVCdGU2TmIzdV9GNl9nbC1oRmk3RkRjcw?oc=5
- https://news.google.com/rss/articles/CBMi_wJBVV95cUxOUVlGN2ZEWEZnZlFuajZpZDVGVGFVWEtEUHVQRzlWdjl1Uk9mM2UtT3FNeTR6RGNSXzV4UEstZ0hlRWNnZ1NXaWRuLUpGcWNEXzZEdVpUcFREV2hkZEQxcEVNM3U5SHBRbGtObjBDS1JOOVlndjk4Uno3MkZUMFhpZ2pGdkpRdXZlNU5iVzVJMC1GWElGanZfYzdPR1UyWEFRdWh2NHZIR1VfOFM4NWFvY0x1UkNIR2tfWk52UW96WnQ5SmdaNU5ZU01tQzNHQWY3WTltUTFVQVJDZUY1bDdkSDhSWDFmWnpLRzRlRWhOMWlyQklYSzVyQktjQUhtOHQ5SW5qQjQtOFRfMVdON19QaHJ0Nm5sdjBlbGJFcEpENHNZVy13a2lmSVNoMFVoUEoyMl9PVWxLQnFiZ3VrSHRLQWtjanAzWnJVNmsxcnpiOVlNRktIS1oyT284RkZiS2NDa2tPVXhlZnlQVmdNcGt2a3l4RjlvS01yaHRpd3JBcw?oc=5
- https://news.google.com/rss/articles/CBMifkFVX3lxTE1QNDJJZllwSXM0UndndE5BbTJLMEJ4OGRodTlfb0lLeEVtTUt5LTNXWE5YMjZJdDVva3dta0l5RkVNNm1FZGlFQ045NkVvYnlJSUR0VnJuY09TLXE0WG1PWWV1U0VXakh1blpMaHltUzNJMzNsaHBOLThlSHEzdw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNRHcwaUcyQmoyd3NsVkdBempUUER1cjZ3aGVpNDVqR0lIamItMVhQbnZqWm9MTGNPWGxFVkNBU09wNGlrd01pVGV4a0xzdDBLaWNEUEVHX3ZJdGR6YUsyZDNKU2lVeUx5dm9icHlXT2c2Y2M5QTJyRDhmRkRTMFN4anlkYWhKUUNYRWtNVFlsVlVfaHJYTTZpNm1HWG5OQnhY?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxNaElHZ29ZZ01uUFRvWC1Rc2hCdU1yNm1lRmdPeUc1VVk5WjBIX0VmdjA0QzI1OVp6emtOMjZsV01qcFBpc1pmU1hUb3JGMlpxYndVN21TZzF3bjgxWmtvWFNuTEZZZldabGVqQXl3czdSR0sxLW9YSUtnZksxX3dJeEhWcFpiOEw3S2xHU0p6RHEtYWJFOG0xQlpJOXQyZXducHJHTVNjcGp0Um9fLU93WUo2Z1c?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNM0sySXRqMk51eXRmOTZKT2MyTzRNMWhFdElkNTZNVEI4R2JDb25udWxSVGlES2NjQkZrSjBONjktakRtTmRBNjlLemlLU01FQkM0enp1WG05ZElubENxZWF3UDNDc19vak9JSzc2cEphTkxSeklzS2VtX2VHVUUzQTBMXzkwUmhQeWlFYk9YNklHNnkzMFU0SktKcHZPQWptR3JjYmllcnlTWWN4N0RaUzJTdVdCTFZUTG1fZWoyZ1BrcTA?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxNNFlSdDhuSE1ONlRQcHRGZnMyUFI0bFJkaE84NUpkR1RwZzQ3LW5CMmRrNFpnbFkzWlhzVnNOT25QTFUzUlB5RGc5QjRTRm1Ic0JJclEyRHpYbXFIZEhuYjM1VDhfS0xLbzF4RG9fTDE2MmduNjcyblhfNDlDYjNuX21PRkdpb05rS295N0FXY2htQmpadUN1NUt0S2VOVE9OTVFkWWpZRQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOc09GVF80Rm8xamVQUlZSaXJNS3RsUW5uVHpoWmthX2xpYjNLRWZZekVOU3VDRE5VU2FHNUZoZEtOb0std3JHeVE3MnJPRjU5QTI5cmViYUc0RVZlN1pyR2ktNFNVZGtUQmpraWViRi1iQVhEeEtpSEtMcGJmdVJ1M19lc1JxRmlUUE9HVFRabmVvSC1Rd01Qa0hR?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNVy12VWg3aXgxWEFyNExIdDZNdlZLbF9VV201eWQ0Qmw4dTNQT3hxZUNIZVhYaWlqd1NtbzNBTkJLeEpiUlBMT1Z3SlVra2RRd2RfWlZ3blpYNWRQbGZVVDI3ZkQzWU1yRV9DTGJmOG82THlLZEMyMklpZHNOLXkzc2V0cTRPT3NROWFKbU52dlZoSEJaaHloY08yNzRyZw?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNMFNEdU9Ybl9QeWVyem1YZDNMTTFUdjN6aDNSZjUxbGx4WXU0RU9vQ2t0T1JlekhkWGd6ZmI3NTdPcTBmTmJPdTllWTV6cExYMnVUd2YyRXBVaTNfT0I3SEtKQUkyUlFWSWFBQlR0TG80MDdiM2ppQW9SNUU3VmVfeWFYd2dIZHgzVzJhY3EwdlM2QmJhMlc3bXkwTXhYU2syWFdtYjhB?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
