# JPM Intelligence Report

- ticker: **JPM**
- Report as_of: **2026-12-05**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/JPM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/JPM/key-statistics/
- AI analysis snapshot as_of: **2026-12-05**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-06T05:55:50.273526+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 20, 'rule': 1, 'ai': 16, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261205T055441Z-f4bf76bd/JPM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 20 unique headlines; 10 named publishers; 1 exact duplicates; 20 HTTPS source links; largest publisher share 30.0%; oldest publication 2026-11-28

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 317.8500 |
| Return 1D (%) | -0.9535 |
| Return 1W (%) | -1.5822 |
| Return 1M (%) | -9.7299 |
| Return YTD (%) | 0.5436 |
| Return 1Y (%) | 2.4903 |
| Annualized volatility (%) | 23.0194 |
| Beta vs SPY | 0.7576 |
| Max drawdown (%) | -15.4717 |
| Sharpe (rf=0) | 0.2222 |
| Downside deviation (rf=0, %) | 16.7655 |
| Sortino (rf=0) | 0.3052 |
| Historical VaR 95% (1D, %) | 2.4552 |
| Historical ES 95% (1D, %) | 3.3659 |
| Correlation vs SPY | 0.4967 |
| Tracking error vs SPY (%) | 20.3116 |
| P/E (trailing) | 13.33 |
| P/B | 2.40 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 10.20 |
| Forward P/E (estimate) | 12.38 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 44.79 |
| Return on equity (%) | 18.01 |
| Free cash flow yield (%) | N/A |
| MA50 | 332.4193 |
| Close vs MA50 (%) | -4.3828 |
| MA200 | 323.4892 |
| Close vs MA200 (%) | -1.7433 |
| RSI (14, Wilder) | 39.7110 |
| MACD (12,26) | -4.6507 |
| MACD signal (9) | -4.3576 |
| MACD histogram | -0.2931 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'JPM': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 317.8500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.9535 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.5822 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -9.7299 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 0.5436 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 2.4903 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 23.0194 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.7655 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3052 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.4552 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.3659 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4967 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.3116 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7576 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.4717 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2222 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 12.3835 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 44.7880 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 18.0130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 13.3326 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 39.7110 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.2931 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -4.3828 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -1.7433 -> Slightly below the moving-average trend level.

## TAILWINDS

### JPMorgan Chase & Co. (JPM) Stock Dips While Market Gains: Key Facts
- Summary: JPMorgan Chase & Co. (JPM) Stock Dips While Market Gains: Key Facts
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPWi02RV9iVUJiMEpGdWVGM3lQRVBQTHhwSmp5dDRGWWdnWEoxckU4REk5UWRCcC1xcDJ3T0Z3dzBJV3p2RHVtcWRvaTNHakp3d29lN3hETzVuVzlmY1hwN1AweE5GMnJEVWxGQVJ4ZWllaDI1Z25UVzdEeDNZU1JDYno2UjNQRGJfRjAzZ0dWbUluV2t3MkhJ?oc=5>

### JP Morgan Chase & (JPM): Fact sheet for 2-year callable notes tied to three indices
- Summary: JPM issues 2‑year callable notes linked to three indices, expanding its debt offerings.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOWWg3Ujlnbng1bE03dHVwb2RkM3UzRXhmOU1xNmFRcmVsSEM4eFZQU1RPX0s2ZUlsTWxSdzRZR0lzb3hhWjRoM3JDVjVibldHQXVsajcwQkx0Um5fSzlFLVV6RmZTbVhxRzZfeHYyak1zck9YUVZKTDhUM3lUTE1zRmF2WGlQSElKa3U4?oc=5>

### JP Morgan Chase & (JPM): Notes linked to Nasdaq-100 offer capped 2-year return with 10% buffer
- Summary: JPM offers a capped 2‑year note linked to Nasdaq‑100 with a 10% buffer, providing a defined return range.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQNWdJMUdZbDdidUc4R2M2ZkdHc0JNVUZ3NlJ6cHpLZEUyNEl5T2RfX3VvZFVKcnlWdkFBRTRNck5EUjlldGVkZTJ0b01iN1oweUpZeDAwX3ZvTDRkZWtOOExEQk9tSzBLQUo3c1FsSGRWSGo1akJycWlJM0hjblFkcFVkY0c2elQwMm5n?oc=5>

### JPMorgan Shares Trade at a Premium: Is the Valuation Justified?
- Summary: Shares trade at a premium, raising questions about valuation justification.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxPUmFybjBlWGsxOWk1a3ZNR2d6ekdLMzN4cWsxbzMzMHBRSzMwOE9nLUxJUWtpYVdCbzFtaFVZYkJ1NlRCV0VpdnVqUDA4T1dFOERuV2hIMXNfVFR5TU9IeXYzWDNhUWhrbUFPSElfSC1pT1BmanIyWWcxOTY1Y2ZqTzl3Nkxhdy1LU1dsWmx6aURXSXZ3aHRLSmZvTElpODdUUEhlcS1KYkhBVDhMVG5KQmc2MWpFajBC?oc=5>

### JP Morgan Chase & (JPM): Two-year S&P 500 capped buffered note, 22.75%-26.75% max return
- Summary: JPM offers a capped 2‑year note tied to S&P 500 with a 22.75%-26.75% maximum return.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOQWdnZmVJZjdGcnduQXo2MlRTSE5QeElFOHFjT09Hc2lXaDYzNFlIRE5IVHB3SkZWYXlZNFJvMENSdlFNSDBqVDJCRzlnQVR3RkFRanZhYlZHWVpjOGdBTmp6dzNaY2hRQnY5TTN5NVR2ZDIzYjR5a1FZdl9XeFhkUzRPMzBmVUNKUXh3?oc=5>

## HEADWINDS

### Is JP Morgan Chase & Company Stock Underperforming the S&P 500?
- Summary: Stock underperformance relative to S&P 500 raises concerns about JPM's market position.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQUEd4NXFyWVdpeG13X19hWlNzNmxjbXlwai13d0tBTmo0Y2dTUGgxcXdXTkFQeE9MQ1RpM2xWam5OMmhRZEZzdzcwT25JdHVzT0Q5N09IRlNuUXl5cXNoamhsbFRGR2ZUYWZldUlZMlM4bGxCUUJKTDNNamFraGdtM3U1X01iWWM5emo3WG1fcTc5SktsOW5EM19R?oc=5>

## CATALYSTS

### JPMorgan Chase (NYSE:JPM) Stock Dips After Bank Taps Bregje de Best as Next Finance Chief
- Summary: Stock price fell following announcement of new finance chief.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxOY21ZYTRaUDN6dG5Edm83am9uQTQxdmdMdlNGR3lsRDczX1JENl9oUlFfVG5lX1V0eWhwRFJPQlNsalVqamlGSHdVVjBwZ3VDbnJHcmZaQWdJM2Y4Wmh0UmVSem9kejlPeDZhWjBpM2xYZldCS1lqX1RnQ1V5c1o5ekJoRXd6SXVocXA5UW8wWF96bGxzM2tPQjF5QlpfS2gzYWJUUHQ4VmlReFdBSm1FMEhkZ1A1MDZvZWpwVG82dlV6UQ?oc=5>

### JP Morgan Chase & Co. (JPM) Stock Forecasts
- Summary: JPM releases a stock forecast, projecting future performance.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNWVhpUzlLSVU4MUVpRmR2TlpsR3lCVWg3ekZHMmJQek1IaERmWTcxR1FQTmlBVGlsMHQtRGVDOTk3Ni1QQjZaR2czbXdGaWJKV3pPUW9RSmJIeWhQVVN1QTBVdENVaGFrTUtyOS1VdmJjYVdtUzh0NjVuREpNVy0xX1U3aEllb0tMT0hZSzNJUl9Odw?oc=5>

### JPMorgan Chase (JPM) Issues Fresh Bonds, Is The Stock Still Undervalued?
- Summary: JPM issues fresh bonds, potentially affecting capital structure and valuation.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQMWxyb2k4QmNJakNGQ0RWVTBwb0F2azRSeS1MaHNZX2ZKV2Jzd1hfVE9GTHdoLVpBeTNPUFdHQmtnLTMtZWZELTBBUnFMTkVkU1FmZWJhUWIzel8yVTBkdDkzUHVkWExtTXczU2ZMdnV0bXVvbmJaendsNEU1OVhqU2NkeUhyVjJ2TlRoWGZBYmE3NDRESEtXaVZyRmg?oc=5>

### JPMorgan shareholders can enroll to follow board recommendations and still cast their own votes.
- Summary: Shareholders may follow board recommendations while voting independently.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxQV29KTHVJQWdmMFlGdi1hV0x3YnhidmMtRFpPQWh6UldIYmhnQ0lPYi1fXzJQRnU5NjZENlVsN056RTNmU3RYMnA1ZWpibkhnMTVjNG9ETUgzVmpwbUt0M0lKWGRRMzk4elNXdEdsU2IwODljTnhxSWNfd0VkZVZnSDk3dWg0VGlfM2NaUFl5VWhXVXJEeTBSZkJmaGxldXVZaFhPVFhPSQ?oc=5>

### JP Morgan Chase & (JPM): JPMorgan Financial sets 3-year Meta-linked contingent income notes
- Summary: JPM issues 3-year meta-linked contingent income notes, a new financial product.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOWUNmZkZYOXZUaXlfdHozaFF3ZXFFOGNxbDVWNk9hWGZqV3RZSGFqSVpCWUE5UzhVRmwxNVkzZ0toSGZ6XzdYWUE3TGx2YlZMYk4ycVNadnhDbHJObGI0YWFsZ1NJbklKekprT0hnRnNKZWFydTNpX1BzNm9hYVlsemdjOHA1bTJRYlBz?oc=5>

### JP Morgan Chase & (JPM): Callable notes tied to S&P 500, EURO STOXX 50 and Nikkei 225
- Summary: Callable notes linked to major indices may influence JPM's risk profile.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxONV9TY1hSQktIc2NQOXNCRG54QVBuYVFJc2lUOWdEYVp6Qkp1Sk4wYUtnTkk3ckVpSEI1bDRoZ1ZvNmZFYVFCMXhISEhMUzBzSXUzNnVOa2F6aFhpc3l4TlEzbEd3NmtEeWc4OHZiNHF4aHNKUzhGc1lCcVJOVHpuT2NqcDdjRFRxVFA4?oc=5>

### Redburn Initiates Coverage With a Buy Rating as JPMorgan Chase (NYSE:JPM) Ticks Up Pre-Market Today
- Summary: Analyst Redburn gives JPM a buy rating, noting a pre‑market price uptick.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxNTHo5cF85Mk9NOVZiZkNrbExBWWRadXZVZ0xuYzZuVW5BNmF2bTh6UF9UWm9OWDhBbS1zRkFFZklCQkFxZ0xMYTN5eGZVVjJvVWJmS01pc01aTXYwYmVQbktpZzNpb00wVFpIb3BoekpNdEdSREF3MEx1UHh2dG5hQ3hISVRXdlRvcnNZclNlMmd5a09mMzlST0NwQ3dOZk1lb3NZR1dXZXE1V1Y3b2tadjNyS0dUN2RoaF90QWxScHJDMVRKanVWT29DM0tXanM?oc=5>

### JPMorgan Chase (JPM) Names Bregje De Best As Next CFO
- Summary: JPM appoints Bregje De Best as its next chief financial officer.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxOSkpVZG5zNER5cUtVRE92bEtFVW1oZVVHRTZpYnM3b0xMa3RDRlZQRFV0bWptU0hUbXNYVFRmcHRKUkxwQnlORVRGYy0yS1lzN05YWnpvVkJocFZaQVVRalRBNTIwLVVobTdpSkVUTndFVWRORHZ5WDZPVXdGVHIxLTRVWGpmUEFaZk1kNWdrbWF0LWoxWDFpcTdsdnltV2c0MGZNU0NCRTVMZy10N3gzRW9BTmt6MjRyNnfSAb8BQVVfeXFMUGNyOG9hNmI3UXR4NzZ4RlBaeC15aEZVRkpQY3pyOVdUQzFnLUlTWWlqUkl5TWhIaTRUNW5kMWQ0THhjUzdLUjBQb2tybE84MW9EVTBrNFVUdC1BdWVXZzZkSjR5TnlUaWZDZE1aN29OVnBBenNWNzRxLTlEWnBVTlZwX3E0bm1KTEdoTV9OTHNkNl9STkFjdGhLMXJpb0dJTXVGQ3I2MkFQQ09IeWtGOXBFanFzbm9GSmRXRUNBZmM?oc=5>

### JPM: SEC Form FWP filed by JP Morgan Chase & Co.
- Summary: JPM filed a Form FWP with the SEC.
- Date: 2026-12-04 | Impact: low | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQTERiYmNYdHlaYVZ5M2c5bW9lU2RQd1FFSmFWM2pTVEE3dnhTbDJzSUdyZ1Vma3ZQWEVwR1Z5S3R1bDhUc1hzV1N1TmlNaDdBUFNQOHZMazB3dEF5V0E0bnhJMHFvWnJZQjk0S3ljNGNhS21zZ3JzLVRRZm5iQUU4Z1l1LVVDRVlrRDJF?oc=5>

### Key facts: JPMorgan Loans Up; Burry Shorts Stock; Vote Program
- Summary: JPM loans rise, Burry shorts the stock, and a vote program is underway.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxNaWNTYUpsWkRjd21rYmJCSG9ndzNsdk05V3RaaXY5ZnR0Uzh2WE9oYzA5c2RiQUlkOXlQMDJHdW9ncUZrSEVQeXFEa1dDNENCOVVfeXhPUkp0QzdPbzR6cmRUcDNXZEE1cHlsdjdSeHdxcE5DM3ROdGpuV2hWRFpkbVB2S0lfU0ZKSDBSSHVQZ1FCR1B3bnd4UTk3am5ZdmU2ZDB0SUF2a0xuZXlaN3BETjhJcXFicFZRMG5MbzZ3?oc=5>

## RISKS

### How JPMorgan Chase Would Fare in a Recession, Based on Its 2026 Fed Stress Test
- Summary: Analysis predicts JPM's performance under a recession scenario using 2026 Fed stress test data.
- Date: 2026-12-03 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxQQWVkRjlrN2VaWGlzRGltX3QzMHR6bE5la1FFYTZ4WXZTY0NQLUNaYkgxQTRMckQ0MkhDeFpfelFpWm1uWkhVSThuX0FuNDVpUTlabE9uMkJoQnZCQi1wbFUtbWVsYkVDa3ltNlBabmtJSDhKQUNKZ1hVY1NJYTREY0REdGJDbUltMVZHdF9mR2Q1YklZN05YTDhKS09uSGUzcWR4dDZyZDhmLTE0cWo3YTRjdmc4MkJGWlpOV0VB?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **JPM** | **13.33** | **2.40** | **N/A** | **10.20** | **844,085,526,528.00 USD** | **2.49** |
| BAC | 11.17 | 1.19 | N/A | 3.40 | 322,929,786,880.00 USD | -11.15 |
| C | 11.36 | 1.01 | N/A | 8.00 | 192,980,287,488.00 USD | 10.40 |
| WFC | 11.30 | 1.52 | N/A | 0.40 | 241,919,115,264.00 USD | -8.65 |

Peers fetched as_of: 2026-12-05; JPM reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-13
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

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
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 24,246,000,000.00 USD; period 2014-07-01/2014-09-30; fiscal year/reporting period 2014/Q3
- Net income (latest available single quarter): 15,305,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/19617/000162828026069523/jpm-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMilwFBVV95cUxPWi02RV9iVUJiMEpGdWVGM3lQRVBQTHhwSmp5dDRGWWdnWEoxckU4REk5UWRCcC1xcDJ3T0Z3dzBJV3p2RHVtcWRvaTNHakp3d29lN3hETzVuVzlmY1hwN1AweE5GMnJEVWxGQVJ4ZWllaDI1Z25UVzdEeDNZU1JDYno2UjNQRGJfRjAzZ0dWbUluV2t3MkhJ?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOWWg3Ujlnbng1bE03dHVwb2RkM3UzRXhmOU1xNmFRcmVsSEM4eFZQU1RPX0s2ZUlsTWxSdzRZR0lzb3hhWjRoM3JDVjVibldHQXVsajcwQkx0Um5fSzlFLVV6RmZTbVhxRzZfeHYyak1zck9YUVZKTDhUM3lUTE1zRmF2WGlQSElKa3U4?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQNWdJMUdZbDdidUc4R2M2ZkdHc0JNVUZ3NlJ6cHpLZEUyNEl5T2RfX3VvZFVKcnlWdkFBRTRNck5EUjlldGVkZTJ0b01iN1oweUpZeDAwX3ZvTDRkZWtOOExEQk9tSzBLQUo3c1FsSGRWSGo1akJycWlJM0hjblFkcFVkY0c2elQwMm5n?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxPUmFybjBlWGsxOWk1a3ZNR2d6ekdLMzN4cWsxbzMzMHBRSzMwOE9nLUxJUWtpYVdCbzFtaFVZYkJ1NlRCV0VpdnVqUDA4T1dFOERuV2hIMXNfVFR5TU9IeXYzWDNhUWhrbUFPSElfSC1pT1BmanIyWWcxOTY1Y2ZqTzl3Nkxhdy1LU1dsWmx6aURXSXZ3aHRLSmZvTElpODdUUEhlcS1KYkhBVDhMVG5KQmc2MWpFajBC?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOQWdnZmVJZjdGcnduQXo2MlRTSE5QeElFOHFjT09Hc2lXaDYzNFlIRE5IVHB3SkZWYXlZNFJvMENSdlFNSDBqVDJCRzlnQVR3RkFRanZhYlZHWVpjOGdBTmp6dzNaY2hRQnY5TTN5NVR2ZDIzYjR5a1FZdl9XeFhkUzRPMzBmVUNKUXh3?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQUEd4NXFyWVdpeG13X19hWlNzNmxjbXlwai13d0tBTmo0Y2dTUGgxcXdXTkFQeE9MQ1RpM2xWam5OMmhRZEZzdzcwT25JdHVzT0Q5N09IRlNuUXl5cXNoamhsbFRGR2ZUYWZldUlZMlM4bGxCUUJKTDNNamFraGdtM3U1X01iWWM5emo3WG1fcTc5SktsOW5EM19R?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxOY21ZYTRaUDN6dG5Edm83am9uQTQxdmdMdlNGR3lsRDczX1JENl9oUlFfVG5lX1V0eWhwRFJPQlNsalVqamlGSHdVVjBwZ3VDbnJHcmZaQWdJM2Y4Wmh0UmVSem9kejlPeDZhWjBpM2xYZldCS1lqX1RnQ1V5c1o5ekJoRXd6SXVocXA5UW8wWF96bGxzM2tPQjF5QlpfS2gzYWJUUHQ4VmlReFdBSm1FMEhkZ1A1MDZvZWpwVG82dlV6UQ?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNWVhpUzlLSVU4MUVpRmR2TlpsR3lCVWg3ekZHMmJQek1IaERmWTcxR1FQTmlBVGlsMHQtRGVDOTk3Ni1QQjZaR2czbXdGaWJKV3pPUW9RSmJIeWhQVVN1QTBVdENVaGFrTUtyOS1VdmJjYVdtUzh0NjVuREpNVy0xX1U3aEllb0tMT0hZSzNJUl9Odw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQMWxyb2k4QmNJakNGQ0RWVTBwb0F2azRSeS1MaHNZX2ZKV2Jzd1hfVE9GTHdoLVpBeTNPUFdHQmtnLTMtZWZELTBBUnFMTkVkU1FmZWJhUWIzel8yVTBkdDkzUHVkWExtTXczU2ZMdnV0bXVvbmJaendsNEU1OVhqU2NkeUhyVjJ2TlRoWGZBYmE3NDRESEtXaVZyRmg?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQV29KTHVJQWdmMFlGdi1hV0x3YnhidmMtRFpPQWh6UldIYmhnQ0lPYi1fXzJQRnU5NjZENlVsN056RTNmU3RYMnA1ZWpibkhnMTVjNG9ETUgzVmpwbUt0M0lKWGRRMzk4elNXdEdsU2IwODljTnhxSWNfd0VkZVZnSDk3dWg0VGlfM2NaUFl5VWhXVXJEeTBSZkJmaGxldXVZaFhPVFhPSQ?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOWUNmZkZYOXZUaXlfdHozaFF3ZXFFOGNxbDVWNk9hWGZqV3RZSGFqSVpCWUE5UzhVRmwxNVkzZ0toSGZ6XzdYWUE3TGx2YlZMYk4ycVNadnhDbHJObGI0YWFsZ1NJbklKekprT0hnRnNKZWFydTNpX1BzNm9hYVlsemdjOHA1bTJRYlBz?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxONV9TY1hSQktIc2NQOXNCRG54QVBuYVFJc2lUOWdEYVp6Qkp1Sk4wYUtnTkk3ckVpSEI1bDRoZ1ZvNmZFYVFCMXhISEhMUzBzSXUzNnVOa2F6aFhpc3l4TlEzbEd3NmtEeWc4OHZiNHF4aHNKUzhGc1lCcVJOVHpuT2NqcDdjRFRxVFA4?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxNTHo5cF85Mk9NOVZiZkNrbExBWWRadXZVZ0xuYzZuVW5BNmF2bTh6UF9UWm9OWDhBbS1zRkFFZklCQkFxZ0xMYTN5eGZVVjJvVWJmS01pc01aTXYwYmVQbktpZzNpb00wVFpIb3BoekpNdEdSREF3MEx1UHh2dG5hQ3hISVRXdlRvcnNZclNlMmd5a09mMzlST0NwQ3dOZk1lb3NZR1dXZXE1V1Y3b2tadjNyS0dUN2RoaF90QWxScHJDMVRKanVWT29DM0tXanM?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxOSkpVZG5zNER5cUtVRE92bEtFVW1oZVVHRTZpYnM3b0xMa3RDRlZQRFV0bWptU0hUbXNYVFRmcHRKUkxwQnlORVRGYy0yS1lzN05YWnpvVkJocFZaQVVRalRBNTIwLVVobTdpSkVUTndFVWRORHZ5WDZPVXdGVHIxLTRVWGpmUEFaZk1kNWdrbWF0LWoxWDFpcTdsdnltV2c0MGZNU0NCRTVMZy10N3gzRW9BTmt6MjRyNnfSAb8BQVVfeXFMUGNyOG9hNmI3UXR4NzZ4RlBaeC15aEZVRkpQY3pyOVdUQzFnLUlTWWlqUkl5TWhIaTRUNW5kMWQ0THhjUzdLUjBQb2tybE84MW9EVTBrNFVUdC1BdWVXZzZkSjR5TnlUaWZDZE1aN29OVnBBenNWNzRxLTlEWnBVTlZwX3E0bm1KTEdoTV9OTHNkNl9STkFjdGhLMXJpb0dJTXVGQ3I2MkFQQ09IeWtGOXBFanFzbm9GSmRXRUNBZmM?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQTERiYmNYdHlaYVZ5M2c5bW9lU2RQd1FFSmFWM2pTVEE3dnhTbDJzSUdyZ1Vma3ZQWEVwR1Z5S3R1bDhUc1hzV1N1TmlNaDdBUFNQOHZMazB3dEF5V0E0bnhJMHFvWnJZQjk0S3ljNGNhS21zZ3JzLVRRZm5iQUU4Z1l1LVVDRVlrRDJF?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPa2J2bFZFQnVoNFdQZWpSWjVUUXRYeEpKbWNpWVBidXlBUUh3d29aQkpqZVIzSVNiQzhWX0RoQ09zNnhaSXc2ZHVWem1ma3phRnBQbHdWbmhaSDM4TjVwaVhRaUpyNmsxd3VtM1F5Y0lJcXlycTJUUmU1TFMxTHl3T1VJWnZSZE4tRE8w?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxNaWNTYUpsWkRjd21rYmJCSG9ndzNsdk05V3RaaXY5ZnR0Uzh2WE9oYzA5c2RiQUlkOXlQMDJHdW9ncUZrSEVQeXFEa1dDNENCOVVfeXhPUkp0QzdPbzR6cmRUcDNXZEE1cHlsdjdSeHdxcE5DM3ROdGpuV2hWRFpkbVB2S0lfU0ZKSDBSSHVQZ1FCR1B3bnd4UTk3am5ZdmU2ZDB0SUF2a0xuZXlaN3BETjhJcXFicFZRMG5MbzZ3?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxQQWVkRjlrN2VaWGlzRGltX3QzMHR6bE5la1FFYTZ4WXZTY0NQLUNaYkgxQTRMckQ0MkhDeFpfelFpWm1uWkhVSThuX0FuNDVpUTlabE9uMkJoQnZCQi1wbFUtbWVsYkVDa3ltNlBabmtJSDhKQUNKZ1hVY1NJYTREY0REdGJDbUltMVZHdF9mR2Q1YklZN05YTDhKS09uSGUzcWR4dDZyZDhmLTE0cWo3YTRjdmc4MkJGWlpOV0VB?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
