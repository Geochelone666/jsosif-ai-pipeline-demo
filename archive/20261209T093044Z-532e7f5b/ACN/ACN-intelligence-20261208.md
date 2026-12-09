# ACN Intelligence Report

- ticker: **ACN**
- Report as_of: **2026-12-08**
- Market data as_of: **2026-12-08**
- Quant sources: https://finance.yahoo.com/quote/ACN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ACN/key-statistics/
- AI analysis snapshot as_of: **2026-12-08**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-09T09:37:12.791841+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 4, 'ai': 14, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **14** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/ACN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 9 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-01

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 251.9500 |
| Return 1D (%) | 1.6132 |
| Return 1W (%) | 10.6694 |
| Return 1M (%) | -3.2822 |
| Return YTD (%) | -3.3900 |
| Return 1Y (%) | -2.7375 |
| Annualized volatility (%) | 51.0598 |
| Beta vs SPY | -0.0306 |
| Max drawdown (%) | -56.5068 |
| Sharpe (rf=0) | 0.2016 |
| Downside deviation (rf=0, %) | 35.7187 |
| Sortino (rf=0) | 0.2882 |
| Historical VaR 95% (1D, %) | 4.7185 |
| Historical ES 95% (1D, %) | 6.8166 |
| Correlation vs SPY | -0.0091 |
| Tracking error vs SPY (%) | 53.3846 |
| P/E (trailing) | 18.28 |
| P/B | 4.75 |
| EV/EBITDA | 11.26 |
| Revenue growth (%) | 6.20 |
| Forward P/E (estimate) | 15.88 |
| Gross margin (%) | 32.05 |
| Operating margin (%) | 16.42 |
| Return on equity (%) | 26.02 |
| Free cash flow yield (%) | 7.18 |
| MA50 | 233.6654 |
| Close vs MA50 (%) | 7.8251 |
| MA200 | 188.3741 |
| Close vs MA200 (%) | 33.7498 |
| RSI (14, Wilder) | 56.9938 |
| MACD (12,26) | 3.1520 |
| MACD signal (9) | 1.9841 |
| MACD histogram | 1.1679 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ACN': 298, 'SPY': 298}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 251.9500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.6132 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 10.6694 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.2822 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -3.3900 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -2.7375 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 51.0598 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 35.7187 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.2882 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.7185 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.8166 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0091 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 53.3846 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.0306 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -56.5068 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2016 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.8785 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 32.0500 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.4190 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 26.0250 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.1787 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 18.2837 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 56.9938 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.1679 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 7.8251 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 33.7498 -> Clearly above the moving-average trend level.

## TAILWINDS

### Accenture (ACN) Shares Surge Nearly 50% in Q3 as Growing AI Services Counter “AI Victim” Narrative
- Summary: Accenture (ACN) Shares Surge Nearly 50% in Q3 as Growing AI Services Counter “AI Victim” Narrative
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNc3ZqcGtpNVZKMjVqTDdSaVhZbk9tVDQ1RkxYdEk0Vi1QMnRIVUhBTGpaOVV2TlhndDVyQ2EtTlBzMzlhSHF3MzNkUzFrM2lJdmYtbkNxRVd5Umk0RnVjQ19uT0t2LXVrTGllblNOb1dxa0FRMGdzVFMxcFNlTVJDNlBMS1E0dnFxZ2hXdG9mdFducE01blo4X1BkNFAxNzA?oc=5>

### ACN Stock Rises 25.6% in Three Months: Here's What You Should Know
- Summary: ACN Stock Rises 25.6% in Three Months: Here's What You Should Know
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxOb0V3S2ZGRnlfR1I5X2M4M3JHdzczVnZ3MFZ5eHdOXzVoOTFnbDFSMEEwbHVPUG1lVjFpbTRRdWdIM0RQcFF5Rm1uUzZmUmZSU1E2OUdnX0trWWZ1aS1QTlI5c3htNW10QWdqU1A1ekU5a09VV09LWWk2YmlIdWxDMFgtNzdHZ1I5RGlRQmFn?oc=5>

### Accenture Stock (ACN) Rises After Americas CEO John Walsh Is Terminated
- Summary: Accenture Stock (ACN) Rises After Americas CEO John Walsh Is Terminated
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOcm9NRGJsd2hfMzkyVVc3M3RRNC1mTm1QX3RDbkFNTktQaWlSN19zQllHSDQzLVJ1cml5REdVWHVtNjBaWHMzVENZdDdGQzBVSTN1VU1oSDRHendlMHlXTzBYa1pMcFE4M3gyQ0Fyd1hFVEVDN1J2b0U3NGFSVVl0dTNoN0FfRW1ic1JjQVktTThJWVJPWEZma3RDU3RNVzJX?oc=5>

### How Much Upside Is Left In Accenture Stock?
- Summary: Analysts discuss potential upside for Accenture shares.
- Date: 2026-12-07 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNdUZ6SzIwd05uMXZLXzVqelJTVDlYWXdFOG5IeGVIN0RRN0FhZXVPVGFiUkJ5QVpTdHhhaVRRNmVrNG94bHlYT2hwOVJEQklxajJ1S3hUSHpybTN1WmJJQU9oOHlXd1hEYkVHSmxMSUpSakVZdndHQnc1dEpkY2QtMUFmRUJnZGI0bkpWU0p0UXhURHl2MXBmTGxWSmRLQUhSbDJLSg?oc=5>

### Accenture (ACN) Americas CEO Walsh buys 3,368 shares at $257.53 each through the company’s equity program.
- Summary: CEO buys shares, indicating management confidence.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxOSFFCb19QSF9GOUxDNHFKS3JGanB1ODdEd1ZFZHJZLVVHeVctUEUwUXZscmdPTHVkLU9PRG5xOHZGSElkbkVSZkZvdTN3aU93Y0w2T0hmTFl1QTB4WV80YjFFQkhpTFBvdDJNby1STEpDcWVwU09FLWFiTGtOdkdVVGtub1hfbEpOcF9EazB1elZTRHZkMVh3MDdXdGxhRjUwdnFWYXNPbkVzQQ?oc=5>

### Accenture (ACN) CFO Park buys 3,369 shares at $257.53 each through its voluntary equity program.
- Summary: CFO purchases shares, signaling confidence in company value.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxPc0FDRGxFMmtzUFZJazVIQ1gwVkNXc2tMT2FuYmFIbjVLN2V3bENLZHZldEIxSmZPSjdETTR0TEV1VTlOVi14WFdfMnN6T2txaFFBUVRudmszTEZuTVhKYTdkamRpeV9xWlVxYVB0RU5PdzJHOC1mWVlmeDlEN2ZPaGQ4WUgtazJtdkQyZlhkMFEtQmpEZ2xfWXZzOFlJNndHcUl1Ykk3VE1Hdw?oc=5>

### Through a voluntary equity program, Accenture (ACN) general counsel Unruch acquired 3,369 shares.
- Summary: General counsel acquires shares, reflecting internal confidence.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxOazhaejRaek1Jb2VhS1IyQ3B4TEJ0SjdEUlU5VHJKWHI4X0JZWHhHQ1ZiMjNyNG9nZC1fYlJ1bTlMRU1ZZmdmSEZmbXEtakN0bklKOFJFZWtXQ1VMV2F1aFdkV1F1Vlg2ZndkQ2dJM2ZpZENjX0I1SVZBX0lYbjczVFBOTmd4TWFpRlVEU180eVI2NV9yMXdlNWRxd1FMWmdZdDJVNVVFMTRRdw?oc=5>

### Accenture (ACN) HR chief Clifford buys 1,518 shares through its Voluntary Equity Investment Program.
- Summary: HR chief purchases shares, showing confidence in company prospects.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxQTEl0TWtLemZ6aWNnenoxbHhUSXFHTDFXYVVwaDBrUUhMOTl2UHRDandHRTVfTjJzSnI1SlNVSjlHeDU5T05JWVVDVmhveWkwWkJLaGxpX3JvTXg0REtTVDhFYzBKSFBvek4yVU9LRDhqUHpULVNmejhDbTdTc0Q5dVdRWGN5SzluLWNaQkJxVDdzcnNEa2lybW1rLVNzQ2RSQmlfU0hpbFVhdw?oc=5>

## HEADWINDS

### What's Going On With Accenture Stock Monday? (UPDATED)
- Summary: Uncertainty surrounding Accenture stock on Monday.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNY0xIdE9MejI4U2tpWjdDN2FxcTJ1SzFaMkhRcDU1cE5iSnBWbFhNLUFFWlJneGdmcnU3bEw1Tm1sMllrSnJ6ME03QnpMNzRKU1hwN1pfRXh5NlYwVlBfeTVjcGtLdDE1dVFZOFhUZEJIMUlzbmo3QUpWSnFwU1M2SWhheGNpeXR0SWJUVlEtZ3FRMmdfQzhUWDVsazZQZw?oc=5>

### Here's Why Accenture (ACN) Fell More Than Broader Market
- Summary: Accenture shares dropped more than the broader market.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQcXhDQTE2R3FtTm9HbUVGa3ZUd3kwN0s4YlQ2VTgtbWFGYkVQT3gzc0N2QTNmZ1ZoT3VILUJPbXctNkM2UU5mcjViZjRaOHZYTFJwN3p6eEZJTUxfcWVHc1ZmRUJ4RjdaVnlWa3Bia2tDQ2Ywd25XV0p2QVdwNlhrWEVBWGpOQmp0NWdPM1dnZmxJNGI3UjZDWg?oc=5>

## CATALYSTS

### Accenture (ACN) officer Manish Sharma acquired 2,246 shares at $257.53 each through its voluntary equity program.
- Summary: Accenture (ACN) officer Manish Sharma acquired 2,246 shares at $257.53 each through its voluntary equity program.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxNbG9ndU0zSFl3d0p2WnhESDhlWG5sTTBWQlpRYTZMSGQ0S01XT2pKS1RVbDN3V2w5VzlmZk0tcEdxa0YxcG16RF9Ld3NKQ0U4QllLMV9Ob05xYXJIQUNuOWUzZFYwd1dlZkpfbDhYSDFWXzB1RmYzMmx6UXYzbWpBSXlJVEplQTNKOWM2WHh3ZHc2Z2tDNjlSWjhueFRZLTBEaXVIdEtvTXF4dw?oc=5>

### Through a voluntary equity program, Accenture (ACN) officer Burgum buys 602 shares at $257.525 each.
- Summary: Officer purchases shares via voluntary equity program.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxNcDFBVDRaY2pKUXJOckJrWDBGN2xKQUY1a1ZQMllpajd6eW1YNkEzeTR4OUVCY3dFazFONHpWYTZVNEx1bnBaMUwwQ1dVdHFCWHlidUFBcTJqYXFNZk1QNWtSTTNBbVNMX1lja0lTUW9TY05RenhCU1FzX2xsb0RQa3B4VXBDN3IwMGtPN2lTTWVkdzlwTnR3QlF1VW9RdDhZU0xHMExGUnJGdw?oc=5>

### Dear Accenture Stock Fans, Mark Your Calendars for December 17
- Summary: Upcoming event on December 17, likely earnings release.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQaU0zY1dNRzlBMXpsQUpIUldib2Q5ZlpPcW5GRy1PaWNaSTd2TlBDdmxBSFZ6MWdGYWxsRzlVdWlYQ3hLbTdscWxMc2otWU9jMy01VEJ6d0RjNDBTTEQ3SHl0VW00Y0t6SG0xb3ZIQk5jN00ySzFkUDQ3dDhBazV6ckNEd0xIMTdoclNzVFNmZFNPWWNLTEY3OEZJRQ?oc=5>

## RISKS

### Accenture Terminates Americas CEO John Walsh Following Policy Violation and Appoints Manish Sharma as Successor
- Summary: CEO termination due to policy violation, leadership change may disrupt operations.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQOTk3NnVlcVdTLUJRbHdwNHRpaTA1b3k2LTYxeGYyb0hqc29lZE9zNjhmOWRxS19jOHhtdnNHbXRYUk54Rndxa0IyNkQ0ZjQyVlVicFYyNVEtYzVENUF3RVJNZkxwNy1BS3UwZ1ZqN2cwU3RyVjU3MFBqTkRFd1dqeFNFUVRSOGNSSFpOaTBCX0RSaVdBaXBuQ1ZzelgzU2ZxVDNfYTdB?oc=5>

### How Far Could Accenture Stock Fall If Its Prices Keep Slipping?
- Summary: Speculation on potential further decline in Accenture stock price.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxPT00wU0w4QzlGM05ocDlpaVM3SkVUbXlKUE5lckNOTXplZVJxb21TTnRURnJYVkEwcTZrcVVxM1p4ZEIteXM4elJoYmFwYk93aGQxdm0xOG1ZRGphR1JfUkVua3Zlc2VKVV8tc2lxVHFUQjdKMVZBZEUxVVJNTHZ2d2p1OXd2UFhsclBWMlJDeUU0cE1zeGRrZjRoMDZmd0wwQU4tZFR3VVBxc0ZFeTdGMTg4MS1sMWlVcUl6aHdDVQ?oc=5>

### Accenture's new Americas chief keeps his strategy role
- Summary: Leadership shift in Americas may affect strategic execution.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQcnFWemxJV2xRbnNNZkI5TW1PNC1PMW5GRlRXLWNTNzRXNVVlWmJ1YWlNUlR6cHpRTzNHTmVpY3RHb1RPaXQzeVdlVFBqMWhqallrdDB1Ui04ckstTV81bXdvU19USWdGQkFnOENKc3pRdUQ2cEpkSWFJRjBTeTk0RUdsVmVlei1ybURzT2ZmNkNwMkFq?oc=5>

### Accenture in focus as Wedbush weighs in on upcoming Q1 results (ACN:NYSE)
- Summary: Analyst review of upcoming Q1 results.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxPNUJUTFRnT3k1Vi1ieUgtcWNHSXQtUktYSjRJenY1bzFSNklYWDNKTnAwTFc4c1FPWF8tUFFZVUkwVktuTXVYYWxiR3lBWHoxblJPVnVpN1hpQkFMNUtHV0FHQmRrQTBEYjc1anJxUU9JRE9iZzNQZENLS0hnbWNZbWZabWQ3VU52WEpVeXNIMkVTYllwWUdCWmhnbEtIVEhvaVE?oc=5>

### Can Accenture (ACN) Justify Its Price With Future Cash Flow?
- Summary: Valuation question about future cash flow justification.
- Date: 2026-12-02 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPNXZWcFktbFBXUXdqQ1UzYVExSHpHWUNGOUlZODc1SE4yRjZJZjBSSUlBTHQ1ZjVXMFFRdl94eERfcjZXTDhMVEJpYjR1dUF2eXBLanpFb2xpU194Zmd4ZV9mRUswWTR2cWJrbThSRlJfcld4TkZIOEVhaURDb0NveFIxVnBjNjdicTlMTnFDQ2thX1BtVnowZk5nUlVyR3RN?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ACN** | **18.28** | **4.75** | **11.26** | **6.20** | **148,836,302,848.00 USD** | **-2.74** |
| IBM | 22.88 | 7.61 | 19.67 | 4.70 | 270,484,127,744.00 USD | -4.90 |
| CTSH | 11.73 | 1.96 | 7.14 | 4.60 | 28,744,058,880.00 USD | -18.47 |
| INFY | 16.72 | 10.62 | 21.77 | 1.40 | 54,845,935,616.00 USD | -21.94 |

Peers fetched as_of: 2026-12-08; ACN reuses existing data (market data as_of: 2026-12-08); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-01
- Next expected earnings: 2026-12-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-08

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-10-16
- Revenue (latest available single quarter): 18,679,110,000.00 USD; period 2026-06-01/2026-08-31; fiscal year/reporting period 2026/FY
- Net income (latest available single quarter): 1,991,267,000.00 USD; period 2026-06-01/2026-08-31; fiscal year/reporting period 2026/FY
- SEC link: https://www.sec.gov/Archives/edgar/data/1467373/000146737326000049/acn-20260831.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMinwFBVV95cUxNc3ZqcGtpNVZKMjVqTDdSaVhZbk9tVDQ1RkxYdEk0Vi1QMnRIVUhBTGpaOVV2TlhndDVyQ2EtTlBzMzlhSHF3MzNkUzFrM2lJdmYtbkNxRVd5Umk0RnVjQ19uT0t2LXVrTGllblNOb1dxa0FRMGdzVFMxcFNlTVJDNlBMS1E0dnFxZ2hXdG9mdFducE01blo4X1BkNFAxNzA?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxOb0V3S2ZGRnlfR1I5X2M4M3JHdzczVnZ3MFZ5eHdOXzVoOTFnbDFSMEEwbHVPUG1lVjFpbTRRdWdIM0RQcFF5Rm1uUzZmUmZSU1E2OUdnX0trWWZ1aS1QTlI5c3htNW10QWdqU1A1ekU5a09VV09LWWk2YmlIdWxDMFgtNzdHZ1I5RGlRQmFn?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxQcXF6SG9sTklYdEgweF9PWHNhSnNlSWNNMC1ITERIWF9rU2xDVHRRNVo4elJ1dUtkdHI0RGZuTGZSb05Lc2dyU21WNGxlT0tScE8yNnl2TWtDckFsMW9NVVJVQXlFdzhtUXA3Q1N2MjlkdFgzQ0EydkQzd3dIdWUzdS1KTTZ1UmtJbHlGMVVaVG43WE5yeGNBcXBpdGxfX1dBUkNwS19Ea2E2VFdYQXNDUjRJdHFEdktwWmJR?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOcm9NRGJsd2hfMzkyVVc3M3RRNC1mTm1QX3RDbkFNTktQaWlSN19zQllHSDQzLVJ1cml5REdVWHVtNjBaWHMzVENZdDdGQzBVSTN1VU1oSDRHendlMHlXTzBYa1pMcFE4M3gyQ0Fyd1hFVEVDN1J2b0U3NGFSVVl0dTNoN0FfRW1ic1JjQVktTThJWVJPWEZma3RDU3RNVzJX?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNdUZ6SzIwd05uMXZLXzVqelJTVDlYWXdFOG5IeGVIN0RRN0FhZXVPVGFiUkJ5QVpTdHhhaVRRNmVrNG94bHlYT2hwOVJEQklxajJ1S3hUSHpybTN1WmJJQU9oOHlXd1hEYkVHSmxMSUpSakVZdndHQnc1dEpkY2QtMUFmRUJnZGI0bkpWU0p0UXhURHl2MXBmTGxWSmRLQUhSbDJLSg?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxOSFFCb19QSF9GOUxDNHFKS3JGanB1ODdEd1ZFZHJZLVVHeVctUEUwUXZscmdPTHVkLU9PRG5xOHZGSElkbkVSZkZvdTN3aU93Y0w2T0hmTFl1QTB4WV80YjFFQkhpTFBvdDJNby1STEpDcWVwU09FLWFiTGtOdkdVVGtub1hfbEpOcF9EazB1elZTRHZkMVh3MDdXdGxhRjUwdnFWYXNPbkVzQQ?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPc0FDRGxFMmtzUFZJazVIQ1gwVkNXc2tMT2FuYmFIbjVLN2V3bENLZHZldEIxSmZPSjdETTR0TEV1VTlOVi14WFdfMnN6T2txaFFBUVRudmszTEZuTVhKYTdkamRpeV9xWlVxYVB0RU5PdzJHOC1mWVlmeDlEN2ZPaGQ4WUgtazJtdkQyZlhkMFEtQmpEZ2xfWXZzOFlJNndHcUl1Ykk3VE1Hdw?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxOazhaejRaek1Jb2VhS1IyQ3B4TEJ0SjdEUlU5VHJKWHI4X0JZWHhHQ1ZiMjNyNG9nZC1fYlJ1bTlMRU1ZZmdmSEZmbXEtakN0bklKOFJFZWtXQ1VMV2F1aFdkV1F1Vlg2ZndkQ2dJM2ZpZENjX0I1SVZBX0lYbjczVFBOTmd4TWFpRlVEU180eVI2NV9yMXdlNWRxd1FMWmdZdDJVNVVFMTRRdw?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQTEl0TWtLemZ6aWNnenoxbHhUSXFHTDFXYVVwaDBrUUhMOTl2UHRDandHRTVfTjJzSnI1SlNVSjlHeDU5T05JWVVDVmhveWkwWkJLaGxpX3JvTXg0REtTVDhFYzBKSFBvek4yVU9LRDhqUHpULVNmejhDbTdTc0Q5dVdRWGN5SzluLWNaQkJxVDdzcnNEa2lybW1rLVNzQ2RSQmlfU0hpbFVhdw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNY0xIdE9MejI4U2tpWjdDN2FxcTJ1SzFaMkhRcDU1cE5iSnBWbFhNLUFFWlJneGdmcnU3bEw1Tm1sMllrSnJ6ME03QnpMNzRKU1hwN1pfRXh5NlYwVlBfeTVjcGtLdDE1dVFZOFhUZEJIMUlzbmo3QUpWSnFwU1M2SWhheGNpeXR0SWJUVlEtZ3FRMmdfQzhUWDVsazZQZw?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQcXhDQTE2R3FtTm9HbUVGa3ZUd3kwN0s4YlQ2VTgtbWFGYkVQT3gzc0N2QTNmZ1ZoT3VILUJPbXctNkM2UU5mcjViZjRaOHZYTFJwN3p6eEZJTUxfcWVHc1ZmRUJ4RjdaVnlWa3Bia2tDQ2Ywd25XV0p2QVdwNlhrWEVBWGpOQmp0NWdPM1dnZmxJNGI3UjZDWg?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxNbG9ndU0zSFl3d0p2WnhESDhlWG5sTTBWQlpRYTZMSGQ0S01XT2pKS1RVbDN3V2w5VzlmZk0tcEdxa0YxcG16RF9Ld3NKQ0U4QllLMV9Ob05xYXJIQUNuOWUzZFYwd1dlZkpfbDhYSDFWXzB1RmYzMmx6UXYzbWpBSXlJVEplQTNKOWM2WHh3ZHc2Z2tDNjlSWjhueFRZLTBEaXVIdEtvTXF4dw?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxNcDFBVDRaY2pKUXJOckJrWDBGN2xKQUY1a1ZQMllpajd6eW1YNkEzeTR4OUVCY3dFazFONHpWYTZVNEx1bnBaMUwwQ1dVdHFCWHlidUFBcTJqYXFNZk1QNWtSTTNBbVNMX1lja0lTUW9TY05RenhCU1FzX2xsb0RQa3B4VXBDN3IwMGtPN2lTTWVkdzlwTnR3QlF1VW9RdDhZU0xHMExGUnJGdw?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQaU0zY1dNRzlBMXpsQUpIUldib2Q5ZlpPcW5GRy1PaWNaSTd2TlBDdmxBSFZ6MWdGYWxsRzlVdWlYQ3hLbTdscWxMc2otWU9jMy01VEJ6d0RjNDBTTEQ3SHl0VW00Y0t6SG0xb3ZIQk5jN00ySzFkUDQ3dDhBazV6ckNEd0xIMTdoclNzVFNmZFNPWWNLTEY3OEZJRQ?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQOTk3NnVlcVdTLUJRbHdwNHRpaTA1b3k2LTYxeGYyb0hqc29lZE9zNjhmOWRxS19jOHhtdnNHbXRYUk54Rndxa0IyNkQ0ZjQyVlVicFYyNVEtYzVENUF3RVJNZkxwNy1BS3UwZ1ZqN2cwU3RyVjU3MFBqTkRFd1dqeFNFUVRSOGNSSFpOaTBCX0RSaVdBaXBuQ1ZzelgzU2ZxVDNfYTdB?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPT00wU0w4QzlGM05ocDlpaVM3SkVUbXlKUE5lckNOTXplZVJxb21TTnRURnJYVkEwcTZrcVVxM1p4ZEIteXM4elJoYmFwYk93aGQxdm0xOG1ZRGphR1JfUkVua3Zlc2VKVV8tc2lxVHFUQjdKMVZBZEUxVVJNTHZ2d2p1OXd2UFhsclBWMlJDeUU0cE1zeGRrZjRoMDZmd0wwQU4tZFR3VVBxc0ZFeTdGMTg4MS1sMWlVcUl6aHdDVQ?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxQcnFWemxJV2xRbnNNZkI5TW1PNC1PMW5GRlRXLWNTNzRXNVVlWmJ1YWlNUlR6cHpRTzNHTmVpY3RHb1RPaXQzeVdlVFBqMWhqallrdDB1Ui04ckstTV81bXdvU19USWdGQkFnOENKc3pRdUQ2cEpkSWFJRjBTeTk0RUdsVmVlei1ybURzT2ZmNkNwMkFq?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxPNUJUTFRnT3k1Vi1ieUgtcWNHSXQtUktYSjRJenY1bzFSNklYWDNKTnAwTFc4c1FPWF8tUFFZVUkwVktuTXVYYWxiR3lBWHoxblJPVnVpN1hpQkFMNUtHV0FHQmRrQTBEYjc1anJxUU9JRE9iZzNQZENLS0hnbWNZbWZabWQ3VU52WEpVeXNIMkVTYllwWUdCWmhnbEtIVEhvaVE?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPNXZWcFktbFBXUXdqQ1UzYVExSHpHWUNGOUlZODc1SE4yRjZJZjBSSUlBTHQ1ZjVXMFFRdl94eERfcjZXTDhMVEJpYjR1dUF2eXBLanpFb2xpU194Zmd4ZV9mRUswWTR2cWJrbThSRlJfcld4TkZIOEVhaURDb0NveFIxVnBjNjdicTlMTnFDQ2thX1BtVnowZk5nUlVyR3RN?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
