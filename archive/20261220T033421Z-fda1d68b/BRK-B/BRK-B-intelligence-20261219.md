# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-19**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-19**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-20T03:49:27.801903+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 20, 'rule': 3, 'ai': 9, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261219T034735Z-e959ac0c/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 20 unique headlines; 11 named publishers; 5 exact duplicates; 20 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-15

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 576.1700 |
| Return 1D (%) | 1.6854 |
| Return 1W (%) | 2.7554 |
| Return 1M (%) | 0.2697 |
| Return YTD (%) | 14.6265 |
| Return 1Y (%) | 14.4580 |
| Annualized volatility (%) | 15.2500 |
| Beta vs SPY | 0.1195 |
| Max drawdown (%) | -8.4021 |
| Sharpe (rf=0) | 0.9653 |
| Downside deviation (rf=0, %) | 10.2682 |
| Sortino (rf=0) | 1.4336 |
| Historical VaR 95% (1D, %) | 1.4206 |
| Historical ES 95% (1D, %) | 2.0519 |
| Correlation vs SPY | 0.1241 |
| Tracking error vs SPY (%) | 20.5835 |
| P/E (trailing) | 15.85 |
| P/B | 0.00 |
| EV/EBITDA | -2.04 |
| Revenue growth (%) | 11.20 |
| Forward P/E (estimate) | 25.25 |
| Gross margin (%) | 26.60 |
| Operating margin (%) | 26.60 |
| Return on equity (%) | 10.57 |
| Free cash flow yield (%) | 4.29 |
| MA50 | 561.4330 |
| Close vs MA50 (%) | 2.6249 |
| MA200 | 509.6419 |
| Close vs MA200 (%) | 13.0539 |
| RSI (14, Wilder) | 56.8232 |
| MACD (12,26) | 0.1129 |
| MACD signal (9) | 1.8263 |
| MACD histogram | -1.7133 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BRK-B': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 576.1700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.6854 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.7554 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.2697 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 14.6265 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 14.4580 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 15.2500 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 10.2682 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.4336 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.4206 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.0519 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1241 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.5835 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1195 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -8.4021 -> Shallow peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9653 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.2522 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.5740 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.2868 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.8550 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 56.8232 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.7133 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.6249 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 13.0539 -> Clearly above the moving-average trend level.

## TAILWINDS

### Berkshire Hathaway Vs. The S&P 500: Five Years Later (NYSE:BRK.B)
- Summary: Comparison of Berkshire’s performance versus S&P 500 over five years, highlighting relative returns.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxPdjhXR1hEUF94TUNNX1FQZjV0bEVNMWtIMkxrNWVpZS1aMU9XM0t6bkw4LXBxZDd0ZVV0VkZ6RzFCcERFVnpBSlZMSFNxQ3VlUVVlTG1LcmoxWS1IbHVsdThFLS1RYmNqaE1fS0dJRFcyaGVMWFItb0ZkY1FlYUhZMzlVenpRZWROclN2TXo1OA?oc=5>

### Berkshire Hathaway Is Up 11% in a Year. Howard Marks Expects “More Mortal” Performance After Buffett. Time to Buy?
- Summary: Berkshire’s 11% yearly gain signals strong performance, encouraging investors.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxNeU10NEJfU0FSQ3JXREdSUWNFOHZzRUdhYkxRbjBWcWd0Mmx6U3NacmxCUDI1eHB1RzdwMndNUER0a0ZsM3hnVUt5cUxULTRUV2M4TThWSVRmc0JkOE10WG1XZmc4LTNMZk9nN0lDWVctN18xMnVXbUZETGhwQWdsVml5Vi05RjVhU1EtV3NDUXZLMktzcERnWWFpZGJmY1J2MGVSZTVjZmtNbGxUYWQyd2xtbTNUeGJjTWphSFhMRGhLQWFWQ3FfMFA5UWFyYlk?oc=5>

### Berkshire (BRK.B) Could Be 2027’s Biggest Rate Hike Winner
- Summary: Potential upside from future rate hikes could boost Berkshire’s returns.
- Date: 2026-12-17 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOWGZvcXJUQS02dXhiWXdFOXB3UzVUVmp4Rl9sckZiaGdXZnk3ZkxOTHkxR3pKa003RlVwZFJuQU9aU0ZVcFUzTm9CWlRfRGxRVUIzRFZOZlZlTzJyM3loN0xEZEhHSEgzOTl2QUFhcnRoOGVPQ2Rfc3lSZ1ltV3I4WDhBTWQ0RXpuNm03c0VlWEd6SzY1NW9ISQ?oc=5>

### Warren Buffett’s Top Stock Picks Get Their Own ETF, With a Zero-Fee Offer - VistaShares Target 15 Berkshi
- Summary: New ETF offers zero-fee exposure to Buffett’s top picks, expanding investment options.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMi8AFBVV95cUxPeHNZNjBqM0ppcHJJc1NJdjlFa1oySTRGVURXWFg0RUZQVFg1WGFHSFI0VE5neFNhLXZROWNzSHBETTA4X2swbXlKYmU3VG9ZRTc5VjluYVJBdUROY0ZFZ1RzS3lDZVJRdG5pd2hUZW1BZ3lWcHFGRnNodFRyeHVrQTBoaGx3ZmUxWUU1akpCNTY0SXRzeWxFNGJySG1KTmFENUR1Rm5oRjBNU1dTbnU4WHN1THRKMGpTXzdsX3NZc1JTaU5WYjJkb0dHeFZYdHRyRWVwc2w1S0paa25CaVlsZmdrSmlxdDdZZmJ3MFoteWM?oc=5>

### Warren Buffett Compared AI to the Atom Bomb. Here's How Berkshire Hathaway's Portfolio Is Positioned.
- Summary: Buffett likens AI to the atom bomb, discussing Berkshire’s portfolio positioning relative to AI developments.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxNcUM0TnRVZlJVdjZsV1FBU1lCRlh6U293T01uXzVJbWM0VFZ3Rm1GSG43eDY2WTNzYVhRdTM2eWltY2cwUmRFNGliZE5UMVkzQ0RQVl82Uk1FYnJ1S2FYTThXLU9fdTktQWFWVFlaRE5qZTNtaTRrUkl4WFpwNDE0M0IzSVdfOUpEVjN2YmgxRHVfU1dIbDA5bWliam84MV8yNkRPQzhQTlVmWTRwX29HVDEwLVhRbklWR2plckVncWpPalNDQ3lPblZCMGhkN3FSUGFjX1VRSEstQQ?oc=5>

## HEADWINDS

### Berkshire Hathaway At $500 Would Be A Christmas Gift (Rating Downgrade) (NYSE:BRK.A)
- Summary: Berkshire Hathaway At $500 Would Be A Christmas Gift (Rating Downgrade) (NYSE:BRK.A)
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPTGZYRXdHaE9jR1ByeDQwaUlQVE1aLWc0M1hiZUxQMjl1S1h6dzhDVUxYdU5RT0JCYkt0eHdULUhCNVlkVmJfckRMbXFvM0dXQVEzN0hYV3hTWldMdU1lMlZETm9hbGhpcHpjSFdvUnBSWEFtTU9aOFc0Ym9pZ0wxRFpEZkEyZXRuanczOXlzdlFPWUtXcFNTX1lFUHlMSFBlM05lQldEOVlQV3JDOFE?oc=5>

## CATALYSTS

### Berkshire Hathaway Collects $600 Million a Year in Chevron Dividends. Retirees Can Build the Same Paycheck With $300,000
- Summary: Berkshire Hathaway Collects $600 Million a Year in Chevron Dividends. Retirees Can Build the Same Paycheck With $300,000
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi8gFBVV95cUxNblJsbVY5cTZXMWlscjRNbDlwS0hPa2kya0hVVXc0Ykd2eUlXQWZYQndNLXlHUnVFUm1JMUF4Y0Q1NmdzazJLWWI3dThDUkF2dExDaW1NSjhhSUw0b3lwbGUxNkk3UlVmYUYwb21DSy04Skp5amNleUhoVC1WTTQ3a0ExazZnOHBTU1g4Mk1sWTJuaC1GVEthdVd3empEZFJmV01OdzNxMTdSVHdIc2QxLXJzeTEwM0Z2YzJCUkZOMFF1WE14WEpETXM5X1FNUmcwbll0cFpvUEFOdE9hTlFWMUZrU0ZRZk5Fd1RZN09sTmFGUQ?oc=5>

### Berkshire Hathaway (BRK.A) Collected A $212 Million Dividend From A Core Holding
- Summary: Berkshire Hathaway (BRK.A) Collected A $212 Million Dividend From A Core Holding
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQNjhZV01tekw1cFpwQkIwTkMyVnVpTEZLQ1kxZ045YXh0R1UxUHNQM0dueHg4MTBRdURIelBESlZzMEpnUEM2T0g0Z09lZFZwTFdJQVVoVFdMZ2cyZDBXX0ZHalY3djRJbmREcGZaSFRKeTJlNmdKMzFyZnFUNExGa0liTS1XUnBuajRDaGI5MVlPZldtZUljdjdiV3FSWFlMa1pN?oc=5>

### Berkshire Hathaway's Biggest Buy Last Quarter Wasn't in Its $304 Billion Portfolio
- Summary: Berkshire made its largest purchase last quarter, outside its $304B portfolio.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOend4U0lwWUhIUUJJdmR3WnI3cWNzYS1idWp4ZHF1N2tGdHhBa2ttNWxiZ05FR1JoeWhEYnF4UUR0STJpY1NWMVFiNmh0RlVNNU13MFc5eTI5ekxSN3ZDaEJuOHZSTlV1WGVZSTBYblZheC0yNzdMSVhlbEUxOFFOcmJ5TVhUdWhSTzMzUTJuV0oxYWJ0WFFTbGhkZC1uR2hkNWdZ?oc=5>

## RISKS

### 51% of Berkshire Hathaway's $304 Billion Portfolio Is in Just 3 Stocks
- Summary: High concentration in three stocks raises diversification risk.
- Date: 2026-12-19 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxNMlhKenBkOTJZT1ZxOUQ1bWFIQTFiZktRb213NWNGbEsyOHpHZmJXRVN0Q1MyYmNZY1oyeTNfQmw1REl3SmVwQTBzbG8zWk5MNllXR1AwSXZZeGxUR0hjZlRPaFpKNjYtWVQxbFRsZE9FZWtza2VzNElTUGdVRFZkNDZvZ1c?oc=5>

### Warren Buffett's Successor, Greg Abel, Is Set to Enter 2027 With 47% of Berkshire Hathaway's $338 Billion Portfolio Invested in Just 3 Stocks
- Summary: Successor’s concentrated portfolio may increase risk exposure.
- Date: 2026-12-18 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxQVHFqd2pldTJ5RzVzbzNlU2EtemJaLWc5RGpDUkZiMGNsaXI4UU5Oc0s0Tl9vd3ZFUEJnbnBHN3JIVDN0NVZaNjE0S25tVmZWMFB1UEVObUQ4MkZpVG1kQk44YTlVQUNnaGVjUkU0Qlg2QzZuVkF1NzctOG9iZjRmcVRxYlNFOEJFdlp2MFdTTXJGNlF4OVUxX25qQkRBOUZzdE0waWxTZG9YcDJQSldPTzFvS21WRDd3R04xTm1SUE44SlozNG16LUh2SGNmc1VtRXREWno5UVJhTjBO?oc=5>

### Berkshire Hathaway (BRKB) Stock Rose 34% in the Year After Charlie Munger Died. Can It Hold Up Without Warren Buffett?
- Summary: Stock surged 34% post-Munger; concerns about future stability without Buffett.
- Date: 2026-12-16 | Impact: high | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE1pMUJWa056b1ROTkVUQjNIQVl6WExsNmdRWURCVVFQeGtyR1Vnbk9ocFlLZS01cG85ekVBVE5OODFSMmVtR3lzUEQxZlRZYUxHcHhJWjZHV3k?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **15.85** | **0.00** | **-2.04** | **11.20** | **1,224,084,291,584.00 USD** | **14.46** |
| MKL | 12.94 | 1.21 | 7.47 | -11.20 | 22,435,014,656.00 USD | -15.25 |
| FFH.TO | 11.06 | 1.53 | 9.27 | 1.90 | 60,208,943,104.00 CAD | 17.65 |
| L | 14.19 | 1.14 | 8.16 | 1.90 | 20,855,488,512.00 USD | -2.36 |

Peers fetched as_of: 2026-12-19; BRK-B reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-19

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-09
- Revenue (latest available single quarter): 105,647,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 22,112,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1067983/000119312526452412/brka-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMijwFBVV95cUxPdjhXR1hEUF94TUNNX1FQZjV0bEVNMWtIMkxrNWVpZS1aMU9XM0t6bkw4LXBxZDd0ZVV0VkZ6RzFCcERFVnpBSlZMSFNxQ3VlUVVlTG1LcmoxWS1IbHVsdThFLS1RYmNqaE1fS0dJRFcyaGVMWFItb0ZkY1FlYUhZMzlVenpRZWROclN2TXo1OA?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxNeU10NEJfU0FSQ3JXREdSUWNFOHZzRUdhYkxRbjBWcWd0Mmx6U3NacmxCUDI1eHB1RzdwMndNUER0a0ZsM3hnVUt5cUxULTRUV2M4TThWSVRmc0JkOE10WG1XZmc4LTNMZk9nN0lDWVctN18xMnVXbUZETGhwQWdsVml5Vi05RjVhU1EtV3NDUXZLMktzcERnWWFpZGJmY1J2MGVSZTVjZmtNbGxUYWQyd2xtbTNUeGJjTWphSFhMRGhLQWFWQ3FfMFA5UWFyYlk?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOWGZvcXJUQS02dXhiWXdFOXB3UzVUVmp4Rl9sckZiaGdXZnk3ZkxOTHkxR3pKa003RlVwZFJuQU9aU0ZVcFUzTm9CWlRfRGxRVUIzRFZOZlZlTzJyM3loN0xEZEhHSEgzOTl2QUFhcnRoOGVPQ2Rfc3lSZ1ltV3I4WDhBTWQ0RXpuNm03c0VlWEd6SzY1NW9ISQ?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPVGZZRHZNNWFVVkg2cW9tVGxkcE5za2trZy1lY3UxRllqdm1Oc1pYZG9yLVhKN0U5b3NGME8wMkNQZmZDYkZ2bUJYNjBLM3lBbU94elkybEZaVEpfRGpYVWJSQmRUdmtZekk2YVlRNjYtZ05Wclg5NjRwNWRnejZGcEkxRFhUaUY1eHhrblNVNS1nanJlWnc?oc=5
- https://news.google.com/rss/articles/CBMi8AFBVV95cUxPeHNZNjBqM0ppcHJJc1NJdjlFa1oySTRGVURXWFg0RUZQVFg1WGFHSFI0VE5neFNhLXZROWNzSHBETTA4X2swbXlKYmU3VG9ZRTc5VjluYVJBdUROY0ZFZ1RzS3lDZVJRdG5pd2hUZW1BZ3lWcHFGRnNodFRyeHVrQTBoaGx3ZmUxWUU1akpCNTY0SXRzeWxFNGJySG1KTmFENUR1Rm5oRjBNU1dTbnU4WHN1THRKMGpTXzdsX3NZc1JTaU5WYjJkb0dHeFZYdHRyRWVwc2w1S0paa25CaVlsZmdrSmlxdDdZZmJ3MFoteWM?oc=5
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxNcUM0TnRVZlJVdjZsV1FBU1lCRlh6U293T01uXzVJbWM0VFZ3Rm1GSG43eDY2WTNzYVhRdTM2eWltY2cwUmRFNGliZE5UMVkzQ0RQVl82Uk1FYnJ1S2FYTThXLU9fdTktQWFWVFlaRE5qZTNtaTRrUkl4WFpwNDE0M0IzSVdfOUpEVjN2YmgxRHVfU1dIbDA5bWliam84MV8yNkRPQzhQTlVmWTRwX29HVDEwLVhRbklWR2plckVncWpPalNDQ3lPblZCMGhkN3FSUGFjX1VRSEstQQ?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPTGZYRXdHaE9jR1ByeDQwaUlQVE1aLWc0M1hiZUxQMjl1S1h6dzhDVUxYdU5RT0JCYkt0eHdULUhCNVlkVmJfckRMbXFvM0dXQVEzN0hYV3hTWldMdU1lMlZETm9hbGhpcHpjSFdvUnBSWEFtTU9aOFc0Ym9pZ0wxRFpEZkEyZXRuanczOXlzdlFPWUtXcFNTX1lFUHlMSFBlM05lQldEOVlQV3JDOFE?oc=5
- https://news.google.com/rss/articles/CBMi8gFBVV95cUxNblJsbVY5cTZXMWlscjRNbDlwS0hPa2kya0hVVXc0Ykd2eUlXQWZYQndNLXlHUnVFUm1JMUF4Y0Q1NmdzazJLWWI3dThDUkF2dExDaW1NSjhhSUw0b3lwbGUxNkk3UlVmYUYwb21DSy04Skp5amNleUhoVC1WTTQ3a0ExazZnOHBTU1g4Mk1sWTJuaC1GVEthdVd3empEZFJmV01OdzNxMTdSVHdIc2QxLXJzeTEwM0Z2YzJCUkZOMFF1WE14WEpETXM5X1FNUmcwbll0cFpvUEFOdE9hTlFWMUZrU0ZRZk5Fd1RZN09sTmFGUQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQNjhZV01tekw1cFpwQkIwTkMyVnVpTEZLQ1kxZ045YXh0R1UxUHNQM0dueHg4MTBRdURIelBESlZzMEpnUEM2T0g0Z09lZFZwTFdJQVVoVFdMZ2cyZDBXX0ZHalY3djRJbmREcGZaSFRKeTJlNmdKMzFyZnFUNExGa0liTS1XUnBuajRDaGI5MVlPZldtZUljdjdiV3FSWFlMa1pN?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOend4U0lwWUhIUUJJdmR3WnI3cWNzYS1idWp4ZHF1N2tGdHhBa2ttNWxiZ05FR1JoeWhEYnF4UUR0STJpY1NWMVFiNmh0RlVNNU13MFc5eTI5ekxSN3ZDaEJuOHZSTlV1WGVZSTBYblZheC0yNzdMSVhlbEUxOFFOcmJ5TVhUdWhSTzMzUTJuV0oxYWJ0WFFTbGhkZC1uR2hkNWdZ?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxNMlhKenBkOTJZT1ZxOUQ1bWFIQTFiZktRb213NWNGbEsyOHpHZmJXRVN0Q1MyYmNZY1oyeTNfQmw1REl3SmVwQTBzbG8zWk5MNllXR1AwSXZZeGxUR0hjZlRPaFpKNjYtWVQxbFRsZE9FZWtza2VzNElTUGdVRFZkNDZvZ1c?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOakhzbE5YTTF6SGVfSFVSeFF0Y2x4TUxjRUdUOHRsTGZJbVdxQUwwczB0VloyeDNXWGlxT1A3RTR5bFN6WVotREpGOG1tNTlhRk9ocVRPYmh0bmszQXJaNTB5YnFXRVJCSHlLYllpNFA4RTFod00yN0JSRnltSDFJUHlNMzBDTmdENk5tQV9PR1M1eW5fR3dhWVFId2hJR1ZH?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxQVHFqd2pldTJ5RzVzbzNlU2EtemJaLWc5RGpDUkZiMGNsaXI4UU5Oc0s0Tl9vd3ZFUEJnbnBHN3JIVDN0NVZaNjE0S25tVmZWMFB1UEVObUQ4MkZpVG1kQk44YTlVQUNnaGVjUkU0Qlg2QzZuVkF1NzctOG9iZjRmcVRxYlNFOEJFdlp2MFdTTXJGNlF4OVUxX25qQkRBOUZzdE0waWxTZG9YcDJQSldPTzFvS21WRDd3R04xTm1SUE44SlozNG16LUh2SGNmc1VtRXREWno5UVJhTjBO?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE1pMUJWa056b1ROTkVUQjNIQVl6WExsNmdRWURCVVFQeGtyR1Vnbk9ocFlLZS01cG85ekVBVE5OODFSMmVtR3lzUEQxZlRZYUxHcHhJWjZHV3k?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQcnFFWXNYUmhDajVxWmo5Q3E0ZzZ5aGNkUWVBZS1uQWlSRzdEdXBXbm9MQ0NqMU1oQ2RrTUVGOUlEMDRXdUt4LXlJMVNFNTZlUmE4MkR3QUpDcHNLU01sLVdNUkJKeHVTaE51VkNlZmNzakYyWTRmOWZhWTctQXVlb1NkX2hVNWRTRmFHeWdGcmowdF9aN1A2M0xJUEFFWFhv?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
