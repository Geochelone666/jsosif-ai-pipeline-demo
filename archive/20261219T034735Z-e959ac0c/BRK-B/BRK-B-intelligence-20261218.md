# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-18**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-18**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-19T03:54:55.941234+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 19, 'rule': 3, 'ai': 8, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261218T035148Z-37b580cf/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 1, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 19 unique headlines; 8 named publishers; 6 exact duplicates; 19 HTTPS source links; largest publisher share 31.58%; oldest publication 2026-12-15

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
| P/E (trailing) | 16.13 |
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
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.1257 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 56.8232 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.7133 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.6249 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 13.0539 -> Clearly above the moving-average trend level.

## TAILWINDS

### Berkshire Hathaway Stock Hit Record Highs During the AI Sell-Off. Is It a Buy for 2027?
- Summary: Berkshire Hathaway Stock Hit Record Highs During the AI Sell-Off. Is It a Buy for 2027?
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQZzdZVG1PN3NSZTBIRk5jTG5jMERNbXg5YXNZbmxVLWllUEtUSnd4enV0U2RJVjg5eVktSkJKQmxkbjFHcGZQRldFN3R0Z2NSSG03UWhoSUJ1aGlTMDRtZzZxNU5jRjFHNVBQQV9LdmR2Z3V6YUNOcWlGR0h4LW9zUmRrei02UmxOb1dLUkU1WkljeWFOeG52aXhiYlNDdEpZYjJZc1pIdERrWHh6UHVrc2JpWTZUWVZCRnQ0cHozazZSbnFJYVE?oc=5>

### Berkshire Hathaway Spent $8.5 Billion on This Homebuilder Stock. Then It Doubled Down on Another.
- Summary: Berkshire Hathaway increased its stake in a homebuilder, doubling down on a second investment, signaling confidence in the sector.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxQQi1QemhWTjQxV0dlTG5VeGx3VVdmai1xV3ZoTGIxVWtrNG53Wi1uQS1pRzM1WGZERU9jWEUxM0tjRzZqNXFBYmpvT1NMeFhfLS11LTkzQ1NyT0ZBWVVOT0ZOV2pQN2sydVNaWl9taGlLUEUxSkNuTnRMUzZMa3RXNzloRHgzZDlwMzFaVWVDY0tXVUtFOXZxb2RpdUhjSF9wbk1EN2JiaWJPa2M3Q05QZ29KUF9JZ2M0LXlZRzlkOVFmUHF1Yi11RXlEMjNsU1c1SHhveEdYSQ?oc=5>

### Berkshire Hathaway Vs. The S&P 500: Five Years Later (NYSE:BRK.B)
- Summary: Comparison of Berkshire’s performance versus S&P 500 over five years, highlighting relative returns.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxPdjhXR1hEUF94TUNNX1FQZjV0bEVNMWtIMkxrNWVpZS1aMU9XM0t6bkw4LXBxZDd0ZVV0VkZ6RzFCcERFVnpBSlZMSFNxQ3VlUVVlTG1LcmoxWS1IbHVsdThFLS1RYmNqaE1fS0dJRFcyaGVMWFItb0ZkY1FlYUhZMzlVenpRZWROclN2TXo1OA?oc=5>

## HEADWINDS

### Berkshire Hathaway At $500 Would Be A Christmas Gift (Rating Downgrade) (NYSE:BRK.A)
- Summary: Berkshire Hathaway At $500 Would Be A Christmas Gift (Rating Downgrade) (NYSE:BRK.A)
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPTGZYRXdHaE9jR1ByeDQwaUlQVE1aLWc0M1hiZUxQMjl1S1h6dzhDVUxYdU5RT0JCYkt0eHdULUhCNVlkVmJfckRMbXFvM0dXQVEzN0hYV3hTWldMdU1lMlZETm9hbGhpcHpjSFdvUnBSWEFtTU9aOFc0Ym9pZ0wxRFpEZkEyZXRuanczOXlzdlFPWUtXcFNTX1lFUHlMSFBlM05lQldEOVlQV3JDOFE?oc=5>

## CATALYSTS

### Berkshire Hathaway Held These Energy and Materials Dividend Stocks. How Safe Are the Checks?
- Summary: Berkshire Hathaway Held These Energy and Materials Dividend Stocks. How Safe Are the Checks?
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxNU0dHdjIwSXluTjF3eDJZdkdBWVdMNjhBd3h1aWlicm1yblZVWnNHODN5U0NWRDZZMWtRQnJoOEdKVEt3QlJyR2xYa3loem9oT1NTdXpxMkpndzdCaUpHdHZ1b2RBQjJ2N245eWhwTUVBSElIXzhqUGVZaDBhQWhrdmpEa3dTYjAtdGp5bmlGamo0MXB2SThlOUNKNVRTd2dzNU8ycFlNeFhhTVBseHZGSEQxTW5XZmZOZGNybURMWk40VHBpNnZyVlJBRnJSaVk?oc=5>

### Berkshire Hathaway (BRKB) Stock Rose 34% in the Year After Charlie Munger Died. Can It Hold Up Without Warren Buffett?
- Summary: Stock rose 34% after Munger's death, questioning future stability.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE1pMUJWa056b1ROTkVUQjNIQVl6WExsNmdRWURCVVFQeGtyR1Vnbk9ocFlLZS01cG85ekVBVE5OODFSMmVtR3lzUEQxZlRZYUxHcHhJWjZHV3k?oc=5>

### Berkshire Hathaway Is Up 11% in a Year. Howard Marks Expects “More Mortal” Performance After Buffett. Time to Buy?
- Summary: Berkshire’s year‑to‑date gain and analyst optimism suggest potential upside.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihgJBVV95cUxNUjlUS0JUYzZ4d2dFcDkyTUFIR1dGN0hZbWVGTnM3VEdWemJMSXo1T3ZIODIwYnBRU2NBWmVMUnNOd19OejhRYV9fM1VLZFNvcWdaUUxBeVYyX0FQV29TcFYzNlNHSzUxZTlLUFVaa20yMnl0NDJsVG5LQi1IR2pNNkd5VVlpYzM1dlVrWWlFVHRodHNvLUk3Yzg4RUFqcXhBSXNRQ25meVJJOHVraTM4dTZybVN3NWxQS0NYOXhZdGNLUFB5cGJYVURoeXdzcDZjdzEyVTMzdHBoaE05UWpQRHJuUzlyeWlEWmM0OUF3QzN2OXhBZllOWHcyVmxJdDdmaWQ2V3hR?oc=5>

### Berkshire (BRK.B) Could Be 2027’s Biggest Rate Hike Winner
- Summary: Rate hikes may benefit Berkshire’s portfolio in 2027.
- Date: 2026-12-17 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOWGZvcXJUQS02dXhiWXdFOXB3UzVUVmp4Rl9sckZiaGdXZnk3ZkxOTHkxR3pKa003RlVwZFJuQU9aU0ZVcFUzTm9CWlRfRGxRVUIzRFZOZlZlTzJyM3loN0xEZEhHSEgzOTl2QUFhcnRoOGVPQ2Rfc3lSZ1ltV3I4WDhBTWQ0RXpuNm03c0VlWEd6SzY1NW9ISQ?oc=5>

### Is Berkshire Hathaway Still a Better Buy Than an S&P 500 Index Fund for 2027?
- Summary: Analyst comparison of Berkshire versus index fund for 2027.
- Date: 2026-12-16 | Impact: medium | Horizon: medium | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPLVJPOHI0UkhUMW9PaXB3aXlILU81X0U0eUFsand0d0VnWFdaSXJkVC1pVXVrR1F5U2JNbnZBcHRDLW1FVElXZk5SaGRBcHJLck5UanNMWTVXSFd4OUhtM3lMRjhoTkJxcTVwazl4NHQyWjNhOUxZb29IR0FoT3FlVVNKdktEM00weXQ1Uk53Z09yMEp0SF9keHZhZ25CbkNRVld4b0l3VWMtN3VINjdwZGdjWWlvbU5ybnY4T0tOaHg?oc=5>

### Berkshire Hathaway's Biggest Buy Last Quarter Wasn't in Its $304 Billion Portfolio
- Summary: Berkshire made a significant purchase outside its main portfolio.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOend4U0lwWUhIUUJJdmR3WnI3cWNzYS1idWp4ZHF1N2tGdHhBa2ttNWxiZ05FR1JoeWhEYnF4UUR0STJpY1NWMVFiNmh0RlVNNU13MFc5eTI5ekxSN3ZDaEJuOHZSTlV1WGVZSTBYblZheC0yNzdMSVhlbEUxOFFOcmJ5TVhUdWhSTzMzUTJuV0oxYWJ0WFFTbGhkZC1uR2hkNWdZ?oc=5>

## RISKS

### What Is a $1,000 Investment in Warren Buffett's Berkshire Hathaway Made 20 Years Ago Worth Today?
- Summary: Historical investment value, no current event.
- Date: 2026-12-15 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxONUh4bm1IREpwOVFOdnFvNkNUbHNncEJySzY0NUtTOGNpY29fWkNGbEtzSG8xVU82R01WNEI4NW9tSVpOWmsycXBGeF93ejM0YWlUdks1b05KRXRSSGFkbkNsRW9DdHdoLTZzamNudUVkRHNPVEx3eGhMektWbDVfVFlOWVFnNFBWVjRVNlROOEMwZVdaLUZXQmtUSQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **16.13** | **0.00** | **-2.04** | **11.20** | **1,224,084,291,584.00 USD** | **14.46** |
| MKL | 12.94 | 1.21 | 7.47 | -11.20 | 22,435,014,656.00 USD | -15.25 |
| FFH.TO | 10.72 | 1.53 | 9.27 | 1.90 | 60,208,943,104.00 CAD | 17.65 |
| L | 14.19 | 1.14 | 8.16 | 1.90 | 20,855,488,512.00 USD | -2.36 |

Peers fetched as_of: 2026-12-18; BRK-B reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-18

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
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxQQi1QemhWTjQxV0dlTG5VeGx3VVdmai1xV3ZoTGIxVWtrNG53Wi1uQS1pRzM1WGZERU9jWEUxM0tjRzZqNXFBYmpvT1NMeFhfLS11LTkzQ1NyT0ZBWVVOT0ZOV2pQN2sydVNaWl9taGlLUEUxSkNuTnRMUzZMa3RXNzloRHgzZDlwMzFaVWVDY0tXVUtFOXZxb2RpdUhjSF9wbk1EN2JiaWJPa2M3Q05QZ29KUF9JZ2M0LXlZRzlkOVFmUHF1Yi11RXlEMjNsU1c1SHhveEdYSQ?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxPdjhXR1hEUF94TUNNX1FQZjV0bEVNMWtIMkxrNWVpZS1aMU9XM0t6bkw4LXBxZDd0ZVV0VkZ6RzFCcERFVnpBSlZMSFNxQ3VlUVVlTG1LcmoxWS1IbHVsdThFLS1RYmNqaE1fS0dJRFcyaGVMWFItb0ZkY1FlYUhZMzlVenpRZWROclN2TXo1OA?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPTGZYRXdHaE9jR1ByeDQwaUlQVE1aLWc0M1hiZUxQMjl1S1h6dzhDVUxYdU5RT0JCYkt0eHdULUhCNVlkVmJfckRMbXFvM0dXQVEzN0hYV3hTWldMdU1lMlZETm9hbGhpcHpjSFdvUnBSWEFtTU9aOFc0Ym9pZ0wxRFpEZkEyZXRuanczOXlzdlFPWUtXcFNTX1lFUHlMSFBlM05lQldEOVlQV3JDOFE?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxNU0dHdjIwSXluTjF3eDJZdkdBWVdMNjhBd3h1aWlicm1yblZVWnNHODN5U0NWRDZZMWtRQnJoOEdKVEt3QlJyR2xYa3loem9oT1NTdXpxMkpndzdCaUpHdHZ1b2RBQjJ2N245eWhwTUVBSElIXzhqUGVZaDBhQWhrdmpEa3dTYjAtdGp5bmlGamo0MXB2SThlOUNKNVRTd2dzNU8ycFlNeFhhTVBseHZGSEQxTW5XZmZOZGNybURMWk40VHBpNnZyVlJBRnJSaVk?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE1pMUJWa056b1ROTkVUQjNIQVl6WExsNmdRWURCVVFQeGtyR1Vnbk9ocFlLZS01cG85ekVBVE5OODFSMmVtR3lzUEQxZlRZYUxHcHhJWjZHV3k?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQcnFFWXNYUmhDajVxWmo5Q3E0ZzZ5aGNkUWVBZS1uQWlSRzdEdXBXbm9MQ0NqMU1oQ2RrTUVGOUlEMDRXdUt4LXlJMVNFNTZlUmE4MkR3QUpDcHNLU01sLVdNUkJKeHVTaE51VkNlZmNzakYyWTRmOWZhWTctQXVlb1NkX2hVNWRTRmFHeWdGcmowdF9aN1A2M0xJUEFFWFhv?oc=5
- https://news.google.com/rss/articles/CBMihgJBVV95cUxNUjlUS0JUYzZ4d2dFcDkyTUFIR1dGN0hZbWVGTnM3VEdWemJMSXo1T3ZIODIwYnBRU2NBWmVMUnNOd19OejhRYV9fM1VLZFNvcWdaUUxBeVYyX0FQV29TcFYzNlNHSzUxZTlLUFVaa20yMnl0NDJsVG5LQi1IR2pNNkd5VVlpYzM1dlVrWWlFVHRodHNvLUk3Yzg4RUFqcXhBSXNRQ25meVJJOHVraTM4dTZybVN3NWxQS0NYOXhZdGNLUFB5cGJYVURoeXdzcDZjdzEyVTMzdHBoaE05UWpQRHJuUzlyeWlEWmM0OUF3QzN2OXhBZllOWHcyVmxJdDdmaWQ2V3hR?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOWGZvcXJUQS02dXhiWXdFOXB3UzVUVmp4Rl9sckZiaGdXZnk3ZkxOTHkxR3pKa003RlVwZFJuQU9aU0ZVcFUzTm9CWlRfRGxRVUIzRFZOZlZlTzJyM3loN0xEZEhHSEgzOTl2QUFhcnRoOGVPQ2Rfc3lSZ1ltV3I4WDhBTWQ0RXpuNm03c0VlWEd6SzY1NW9ISQ?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPVGZZRHZNNWFVVkg2cW9tVGxkcE5za2trZy1lY3UxRllqdm1Oc1pYZG9yLVhKN0U5b3NGME8wMkNQZmZDYkZ2bUJYNjBLM3lBbU94elkybEZaVEpfRGpYVWJSQmRUdmtZekk2YVlRNjYtZ05Wclg5NjRwNWRnejZGcEkxRFhUaUY1eHhrblNVNS1nanJlWnc?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPLVJPOHI0UkhUMW9PaXB3aXlILU81X0U0eUFsand0d0VnWFdaSXJkVC1pVXVrR1F5U2JNbnZBcHRDLW1FVElXZk5SaGRBcHJLck5UanNMWTVXSFd4OUhtM3lMRjhoTkJxcTVwazl4NHQyWjNhOUxZb29IR0FoT3FlVVNKdktEM00weXQ1Uk53Z09yMEp0SF9keHZhZ25CbkNRVld4b0l3VWMtN3VINjdwZGdjWWlvbU5ybnY4T0tOaHg?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOend4U0lwWUhIUUJJdmR3WnI3cWNzYS1idWp4ZHF1N2tGdHhBa2ttNWxiZ05FR1JoeWhEYnF4UUR0STJpY1NWMVFiNmh0RlVNNU13MFc5eTI5ekxSN3ZDaEJuOHZSTlV1WGVZSTBYblZheC0yNzdMSVhlbEUxOFFOcmJ5TVhUdWhSTzMzUTJuV0oxYWJ0WFFTbGhkZC1uR2hkNWdZ?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNa0NDSGhHM3NRVHByMmtXVng0RDN4bWdRWDN2cHU4QnlPVFp3MlhNa0ZXUDEyQVBCckVrRTNHRWQ3NURNYk9FUFBLdkJRdVNCLXdvS0xYLTBvX3RjQVJtSmt2aWlpUDR6QVNhY2ZDaFdCZUpBdXVwbDhnS3NDU1M2RnpBcWRsQmlmaXl5cEVJU2VlN0ZfX2JzT0U1UzByZ09RcUlwNmlsNkltZkhUdzlyQ1JXdFhiaE9Heks4cDV4MFRXOVY2S2c?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxONUh4bm1IREpwOVFOdnFvNkNUbHNncEJySzY0NUtTOGNpY29fWkNGbEtzSG8xVU82R01WNEI4NW9tSVpOWmsycXBGeF93ejM0YWlUdks1b05KRXRSSGFkbkNsRW9DdHdoLTZzamNudUVkRHNPVEx3eGhMektWbDVfVFlOWVFnNFBWVjRVNlROOEMwZVdaLUZXQmtUSQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNREE0N1llOHh1aU9GUkFsaEhiR0xDVG1lTTNKOEhwZzhGUldCOXhKeGJ1dFhOVUNld1NQZmlJZmdhbTF4d2x4SFdxcmM5ZV9sYXF2YmNCM0VIRWVIT0pnZ2NPeV9mRzZZX2RYZnZ0cG1BTUFDYW9HNU9YeVctOGMzRlFJRVFseWY4RTBqYktfWmdjb3dOdV9oMUgzdDh1UQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
