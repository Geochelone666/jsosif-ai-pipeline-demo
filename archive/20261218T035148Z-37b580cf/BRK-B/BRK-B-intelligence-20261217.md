# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T03:57:11.854241+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 3, 'ai': 8, 'unknown': 0, 'irrelevant': 11})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 7 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 40.91%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 566.6200 |
| Return 1D (%) | 1.5139 |
| Return 1W (%) | 0.5448 |
| Return 1M (%) | -3.4324 |
| Return YTD (%) | 12.7265 |
| Return 1Y (%) | 12.3644 |
| Annualized volatility (%) | 15.1636 |
| Beta vs SPY | 0.1101 |
| Max drawdown (%) | -8.4021 |
| Sharpe (rf=0) | 0.8476 |
| Downside deviation (rf=0, %) | 10.2697 |
| Sortino (rf=0) | 1.2515 |
| Historical VaR 95% (1D, %) | 1.4206 |
| Historical ES 95% (1D, %) | 2.0519 |
| Correlation vs SPY | 0.1147 |
| Tracking error vs SPY (%) | 20.6045 |
| P/E (trailing) | 15.62 |
| P/B | 0.00 |
| EV/EBITDA | -2.04 |
| Revenue growth (%) | 11.20 |
| Forward P/E (estimate) | 24.83 |
| Gross margin (%) | 26.60 |
| Operating margin (%) | 26.60 |
| Return on equity (%) | 10.57 |
| Free cash flow yield (%) | 4.36 |
| MA50 | 560.1306 |
| Close vs MA50 (%) | 1.1586 |
| MA200 | 509.2631 |
| Close vs MA200 (%) | 11.2627 |
| RSI (14, Wilder) | 49.7675 |
| MACD (12,26) | -0.7186 |
| MACD signal (9) | 2.2546 |
| MACD histogram | -2.9732 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BRK-B': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 566.6200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.5139 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.5448 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.4324 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 12.7265 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 12.3644 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 15.1636 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 10.2697 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.2515 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.4206 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.0519 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1147 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.6045 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1101 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -8.4021 -> Shallow peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.8476 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 24.8337 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.5740 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.3591 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.6223 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 49.7675 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.9732 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.1586 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 11.2627 -> Clearly above the moving-average trend level.

## TAILWINDS

### Berkshire Hathaway Stock Hit Record Highs During the AI Sell-Off. Is It a Buy for 2027?
- Summary: Berkshire Hathaway Stock Hit Record Highs During the AI Sell-Off. Is It a Buy for 2027?
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQZzdZVG1PN3NSZTBIRk5jTG5jMERNbXg5YXNZbmxVLWllUEtUSnd4enV0U2RJVjg5eVktSkJKQmxkbjFHcGZQRldFN3R0Z2NSSG03UWhoSUJ1aGlTMDRtZzZxNU5jRjFHNVBQQV9LdmR2Z3V6YUNOcWlGR0h4LW9zUmRrei02UmxOb1dLUkU1WkljeWFOeG52aXhiYlNDdEpZYjJZc1pIdERrWHh6UHVrc2JpWTZUWVZCRnQ0cHozazZSbnFJYVE?oc=5>

### Warren Buffett Leaves Millions of Dollars to Berkshire Hathaway (BRK.B) Employees
- Summary: Buffett gifts millions to employees, enhancing morale and retention.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPSWRleVVRZENnVHZqWnZnRVB1V3FjdUt2aXJwNnlPRHR2MEh3VFRyWWpBclFFOTcydmNKRHNXWHdkb1c1cXFxNnNGVWRMR1RLRlpxajJnTEUxakZNaVhxZEtGbDhrMVdyellGcTR1V244bTM3ZEp4NVE5V0REaDBhWkxINDBtOGlzWWhodzh0S3NQdV9pZEtKM2dnNnFfQXZXZDBmZjdrbDdrd3dWSlE?oc=5>

### Berkshire Hathaway Spent $8.5 Billion on This Homebuilder Stock. Then It Doubled Down on Another.
- Summary: Berkshire Hathaway increased its stake in a homebuilder, doubling down on a second investment, signaling confidence in the sector.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxQQi1QemhWTjQxV0dlTG5VeGx3VVdmai1xV3ZoTGIxVWtrNG53Wi1uQS1pRzM1WGZERU9jWEUxM0tjRzZqNXFBYmpvT1NMeFhfLS11LTkzQ1NyT0ZBWVVOT0ZOV2pQN2sydVNaWl9taGlLUEUxSkNuTnRMUzZMa3RXNzloRHgzZDlwMzFaVWVDY0tXVUtFOXZxb2RpdUhjSF9wbk1EN2JiaWJPa2M3Q05QZ29KUF9JZ2M0LXlZRzlkOVFmUHF1Yi11RXlEMjNsU1c1SHhveEdYSQ?oc=5>

### Berkshire (BRK.B) Could Be 2027’s Biggest Rate Hike Winner
- Summary: Speculation that Berkshire may benefit most from future rate hikes, potentially boosting its valuation.
- Date: 2026-12-17 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOWGZvcXJUQS02dXhiWXdFOXB3UzVUVmp4Rl9sckZiaGdXZnk3ZkxOTHkxR3pKa003RlVwZFJuQU9aU0ZVcFUzTm9CWlRfRGxRVUIzRFZOZlZlTzJyM3loN0xEZEhHSEgzOTl2QUFhcnRoOGVPQ2Rfc3lSZ1ltV3I4WDhBTWQ0RXpuNm03c0VlWEd6SzY1NW9ISQ?oc=5>

## HEADWINDS

### Berkshire Hathaway At $500 Would Be A Christmas Gift (Rating Downgrade) (NYSE:BRK.A)
- Summary: Berkshire Hathaway At $500 Would Be A Christmas Gift (Rating Downgrade) (NYSE:BRK.A)
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPTGZYRXdHaE9jR1ByeDQwaUlQVE1aLWc0M1hiZUxQMjl1S1h6dzhDVUxYdU5RT0JCYkt0eHdULUhCNVlkVmJfckRMbXFvM0dXQVEzN0hYV3hTWldMdU1lMlZETm9hbGhpcHpjSFdvUnBSWEFtTU9aOFc0Ym9pZ0wxRFpEZkEyZXRuanczOXlzdlFPWUtXcFNTX1lFUHlMSFBlM05lQldEOVlQV3JDOFE?oc=5>

### Greg Abel's First Year Running Berkshire Hathaway Is Almost Over. 3 Things to Watch in 2027.
- Summary: Highlights potential leadership challenges as Greg Abel approaches his first anniversary.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxQSzJhUlR6Nl9oYnI4TUxiSTVrQ0dvaDQ2X3ZyakJMVk5MamI4bzFDdXZpQ3BoeVF3NklqVFNrSzNBZzNBQ2s4SHNtMExqbXpOejFVZ1lxRFdkUm8zdUJqQmIyNElubVp3VDBkbzVxaVB4anZQWmV0QlJuSzZ5SjZpYzJHVllFdWFGWjRyZmdRTzJRajJUMWI1bTY0UUsxeUtKSVJfSl9ZdGt6M0JfRjJmUDVHWlc2QVFESld6QmtxdWx6TTI2aEU1UUFJYUZaZw?oc=5>

## CATALYSTS

### Berkshire Hathaway Held These Energy and Materials Dividend Stocks. How Safe Are the Checks?
- Summary: Berkshire Hathaway Held These Energy and Materials Dividend Stocks. How Safe Are the Checks?
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxNU0dHdjIwSXluTjF3eDJZdkdBWVdMNjhBd3h1aWlicm1yblZVWnNHODN5U0NWRDZZMWtRQnJoOEdKVEt3QlJyR2xYa3loem9oT1NTdXpxMkpndzdCaUpHdHZ1b2RBQjJ2N245eWhwTUVBSElIXzhqUGVZaDBhQWhrdmpEa3dTYjAtdGp5bmlGamo0MXB2SThlOUNKNVRTd2dzNU8ycFlNeFhhTVBseHZGSEQxTW5XZmZOZGNybURMWk40VHBpNnZyVlJBRnJSaVk?oc=5>

### Warren Buffett's will directs millions to long-term Berkshire Hathaway employees - report (BRK.B)
- Summary: Buffett’s will allocates millions to long-term employees of Berkshire Hathaway, supporting employee retention and loyalty.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxPbFE4Uks4VWpuQnpGUzJBd1lVTllpanZ0LUxsQTFhU0tac0NUdUlBWkZLNWk0Zzk4ajJXY3NQZVBoVDNoc1h4WHJDUUZkMDBkaDkzTlh5V0o3SHl0amRuUENyU1lnR0lnWGFwVHdzaVFhYUdtenVGa191LUtEeW9kejNQaFF2NjkzM040SHhMYmpBeHBLZjdkU204RWUzMFVTcmJiYm9meG1qQzFSNjI3SURyc0NsUWV4QWJtdVMwNnNDM1M4?oc=5>

### One in every 11 Coke cans goes back to Berkshire. Today, Coke cut it a $212 million check—a week after appointing Warren Buffett’s son to its board
- Summary: Coca‑Cola paid Berkshire a $212 million check, a dividend-like cash return.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNTlNnTzhpMExQejNoOEJ1eDlvNnJVT256eDJZUUlVdzI1ZzlFNDhWeHNuSG5RZEc4NzA0dmJvUnlaV0l2OTFENi1OLUpMNnA3czVobkxuWi1hWW5TaHRfZjhQTllNVGRXeVlxMXVtem9TaEhZdEd5ZkwyNDN6WGVXeWlGbUE3LTFwTzdQa0dhMDQ?oc=5>

### How Investors Are Reacting To Berkshire Hathaway (BRK.A) Buybacks And New Deals
- Summary: Investors respond to Berkshire's recent buybacks and new deals, indicating market sentiment on these corporate actions.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxPQXhPRFFqdlJoMElKQk1JQWF0U2ZJRnowUVpkTllIczZqMEZVS1AzcXhsbnpwUkktVjMzRklTUnVGY05DTnFMUnU0WjR3TDNiaENMM1VfTWVzYXBZZVhKQ3lkRVJlb096aG8xa05rWTEtZFZRc05OdzRqMGxwOVdOekFnMUhkb3lhbkxETXRpSDZ4bFBzUkpxQ1NSWEVWU2ZNNGUzaTJYOXpzdw?oc=5>

## RISKS

### Berkshire Hathaway (BRKB) Stock Rose 34% in the Year After Charlie Munger Died. Can It Hold Up Without Warren Buffett?
- Summary: Raises concerns about future performance post-Munger and Buffett.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQcnFFWXNYUmhDajVxWmo5Q3E0ZzZ5aGNkUWVBZS1uQWlSRzdEdXBXbm9MQ0NqMU1oQ2RrTUVGOUlEMDRXdUt4LXlJMVNFNTZlUmE4MkR3QUpDcHNLU01sLVdNUkJKeHVTaE51VkNlZmNzakYyWTRmOWZhWTctQXVlb1NkX2hVNWRTRmFHeWdGcmowdF9aN1A2M0xJUEFFWFhv?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **15.62** | **0.00** | **-2.04** | **11.20** | **1,203,795,132,416.00 USD** | **12.36** |
| MKL | 12.78 | 1.20 | 7.40 | -11.20 | 22,243,381,248.00 USD | -15.45 |
| FFH.TO | 10.38 | 1.48 | 9.03 | 1.90 | 58,344,673,280.00 CAD | 14.06 |
| L | 14.14 | 1.14 | 8.12 | 1.90 | 20,734,152,704.00 USD | -3.09 |

Peers fetched as_of: 2026-12-17; BRK-B reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-17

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

- https://news.google.com/rss/articles/CBMixgFBVV95cUxQZzdZVG1PN3NSZTBIRk5jTG5jMERNbXg5YXNZbmxVLWllUEtUSnd4enV0U2RJVjg5eVktSkJKQmxkbjFHcGZQRldFN3R0Z2NSSG03UWhoSUJ1aGlTMDRtZzZxNU5jRjFHNVBQQV9LdmR2Z3V6YUNOcWlGR0h4LW9zUmRrei02UmxOb1dLUkU1WkljeWFOeG52aXhiYlNDdEpZYjJZc1pIdERrWHh6UHVrc2JpWTZUWVZCRnQ0cHozazZSbnFJYVE?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPSWRleVVRZENnVHZqWnZnRVB1V3FjdUt2aXJwNnlPRHR2MEh3VFRyWWpBclFFOTcydmNKRHNXWHdkb1c1cXFxNnNGVWRMR1RLRlpxajJnTEUxakZNaVhxZEtGbDhrMVdyellGcTR1V244bTM3ZEp4NVE5V0REaDBhWkxINDBtOGlzWWhodzh0S3NQdV9pZEtKM2dnNnFfQXZXZDBmZjdrbDdrd3dWSlE?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxQQi1QemhWTjQxV0dlTG5VeGx3VVdmai1xV3ZoTGIxVWtrNG53Wi1uQS1pRzM1WGZERU9jWEUxM0tjRzZqNXFBYmpvT1NMeFhfLS11LTkzQ1NyT0ZBWVVOT0ZOV2pQN2sydVNaWl9taGlLUEUxSkNuTnRMUzZMa3RXNzloRHgzZDlwMzFaVWVDY0tXVUtFOXZxb2RpdUhjSF9wbk1EN2JiaWJPa2M3Q05QZ29KUF9JZ2M0LXlZRzlkOVFmUHF1Yi11RXlEMjNsU1c1SHhveEdYSQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOWGZvcXJUQS02dXhiWXdFOXB3UzVUVmp4Rl9sckZiaGdXZnk3ZkxOTHkxR3pKa003RlVwZFJuQU9aU0ZVcFUzTm9CWlRfRGxRVUIzRFZOZlZlTzJyM3loN0xEZEhHSEgzOTl2QUFhcnRoOGVPQ2Rfc3lSZ1ltV3I4WDhBTWQ0RXpuNm03c0VlWEd6SzY1NW9ISQ?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPVGZZRHZNNWFVVkg2cW9tVGxkcE5za2trZy1lY3UxRllqdm1Oc1pYZG9yLVhKN0U5b3NGME8wMkNQZmZDYkZ2bUJYNjBLM3lBbU94elkybEZaVEpfRGpYVWJSQmRUdmtZekk2YVlRNjYtZ05Wclg5NjRwNWRnejZGcEkxRFhUaUY1eHhrblNVNS1nanJlWnc?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPTGZYRXdHaE9jR1ByeDQwaUlQVE1aLWc0M1hiZUxQMjl1S1h6dzhDVUxYdU5RT0JCYkt0eHdULUhCNVlkVmJfckRMbXFvM0dXQVEzN0hYV3hTWldMdU1lMlZETm9hbGhpcHpjSFdvUnBSWEFtTU9aOFc0Ym9pZ0wxRFpEZkEyZXRuanczOXlzdlFPWUtXcFNTX1lFUHlMSFBlM05lQldEOVlQV3JDOFE?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxQSzJhUlR6Nl9oYnI4TUxiSTVrQ0dvaDQ2X3ZyakJMVk5MamI4bzFDdXZpQ3BoeVF3NklqVFNrSzNBZzNBQ2s4SHNtMExqbXpOejFVZ1lxRFdkUm8zdUJqQmIyNElubVp3VDBkbzVxaVB4anZQWmV0QlJuSzZ5SjZpYzJHVllFdWFGWjRyZmdRTzJRajJUMWI1bTY0UUsxeUtKSVJfSl9ZdGt6M0JfRjJmUDVHWlc2QVFESld6QmtxdWx6TTI2aEU1UUFJYUZaZw?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxNU0dHdjIwSXluTjF3eDJZdkdBWVdMNjhBd3h1aWlicm1yblZVWnNHODN5U0NWRDZZMWtRQnJoOEdKVEt3QlJyR2xYa3loem9oT1NTdXpxMkpndzdCaUpHdHZ1b2RBQjJ2N245eWhwTUVBSElIXzhqUGVZaDBhQWhrdmpEa3dTYjAtdGp5bmlGamo0MXB2SThlOUNKNVRTd2dzNU8ycFlNeFhhTVBseHZGSEQxTW5XZmZOZGNybURMWk40VHBpNnZyVlJBRnJSaVk?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxPbFE4Uks4VWpuQnpGUzJBd1lVTllpanZ0LUxsQTFhU0tac0NUdUlBWkZLNWk0Zzk4ajJXY3NQZVBoVDNoc1h4WHJDUUZkMDBkaDkzTlh5V0o3SHl0amRuUENyU1lnR0lnWGFwVHdzaVFhYUdtenVGa191LUtEeW9kejNQaFF2NjkzM040SHhMYmpBeHBLZjdkU204RWUzMFVTcmJiYm9meG1qQzFSNjI3SURyc0NsUWV4QWJtdVMwNnNDM1M4?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNTlNnTzhpMExQejNoOEJ1eDlvNnJVT256eDJZUUlVdzI1ZzlFNDhWeHNuSG5RZEc4NzA0dmJvUnlaV0l2OTFENi1OLUpMNnA3czVobkxuWi1hWW5TaHRfZjhQTllNVGRXeVlxMXVtem9TaEhZdEd5ZkwyNDN6WGVXeWlGbUE3LTFwTzdQa0dhMDQ?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPQXhPRFFqdlJoMElKQk1JQWF0U2ZJRnowUVpkTllIczZqMEZVS1AzcXhsbnpwUkktVjMzRklTUnVGY05DTnFMUnU0WjR3TDNiaENMM1VfTWVzYXBZZVhKQ3lkRVJlb096aG8xa05rWTEtZFZRc05OdzRqMGxwOVdOekFnMUhkb3lhbkxETXRpSDZ4bFBzUkpxQ1NSWEVWU2ZNNGUzaTJYOXpzdw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQcnFFWXNYUmhDajVxWmo5Q3E0ZzZ5aGNkUWVBZS1uQWlSRzdEdXBXbm9MQ0NqMU1oQ2RrTUVGOUlEMDRXdUt4LXlJMVNFNTZlUmE4MkR3QUpDcHNLU01sLVdNUkJKeHVTaE51VkNlZmNzakYyWTRmOWZhWTctQXVlb1NkX2hVNWRTRmFHeWdGcmowdF9aN1A2M0xJUEFFWFhv?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPNld1Q1BocHdROFFIbTlZT2JOUzlESFI4ZUZSWVA2ZDhaT0JLXzBFakpGZjM4SHQzOFo3bU9ENE9aVUtqa2ZJQUtidXNHdDBWb1RYQjJqZ1JIZ1BJNk05RUptRzd6VVEwdmpYTU93dWFiQVM0REp3c1g5WURySGVNV1pIbjZTc1BObnR6Tk5KNXJLVVJUaVpSU2stMmRFaGJtNy1MSU42ajhqdkJZQWVGeFBUbTEwVHUyUGk1WHl2Q2o?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
