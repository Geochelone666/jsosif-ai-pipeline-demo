# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:09:09.917135+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 0, 'ai': 15, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **0** exact headline/source/date matches; prior report **N/A** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 8 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 45.45%; oldest publication 2026-11-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 574.1200 |
| Return 1D (%) | -1.1484 |
| Return 1W (%) | 0.3075 |
| Return 1M (%) | 5.8305 |
| Return YTD (%) | 14.2186 |
| Return 1Y (%) | 11.7378 |
| Annualized volatility (%) | 15.1759 |
| Beta vs SPY | 0.0711 |
| Max drawdown (%) | -8.4849 |
| Sharpe (rf=0) | 0.8814 |
| Downside deviation (rf=0, %) | 10.2760 |
| Sortino (rf=0) | 1.3016 |
| Historical VaR 95% (1D, %) | 1.4212 |
| Historical ES 95% (1D, %) | 2.0519 |
| Correlation vs SPY | 0.0704 |
| Tracking error vs SPY (%) | 20.5906 |
| P/E (trailing) | 16.07 |
| P/B | 0.00 |
| EV/EBITDA | -2.04 |
| Revenue growth (%) | 11.20 |
| Forward P/E (estimate) | 25.16 |
| Gross margin (%) | 26.60 |
| Operating margin (%) | 26.60 |
| Return on equity (%) | 10.57 |
| Free cash flow yield (%) | 4.30 |
| MA50 | 543.1306 |
| Close vs MA50 (%) | 5.7057 |
| MA200 | 504.4554 |
| Close vs MA200 (%) | 13.8099 |
| RSI (14, Wilder) | 56.6912 |
| MACD (12,26) | 9.0688 |
| MACD signal (9) | 11.7684 |
| MACD histogram | -2.6996 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BRK-B': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 574.1200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.1484 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.3075 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 5.8305 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 14.2186 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 11.7378 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 15.1759 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 10.2760 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.3016 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.4212 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.0519 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.0704 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.5906 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.0711 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -8.4849 -> Shallow peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.8814 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.1624 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.5740 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.3021 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.0683 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 56.6912 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.6996 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 5.7057 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 13.8099 -> Clearly above the moving-average trend level.

## TAILWINDS

### Berkshire Hathaway: A Premium Built For The AI Credit Stress (NYSE:BRK.B)
- Summary: Berkshire's premium is positioned to withstand AI-related credit stress.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQSkFBb1I0azFhMWp1Y1QtSXdMVW5Ob1VFUmlrMS1kS1VuSWg0REZySHNMVE5iLXpQRlo0dDFkUWIzTHIyVVh4aWJ1cDgyRnczOEpaZVdGb052VWRIaVVaYjd5R3pYTTNzSjZUT05PU1oxV1Vrd0RvMTVMWmZSdmVicmJTdFlRMTRZZmpOMWpDNkk0MUtkU1hrRGdaMXBFNVduQ0E?oc=5>

### Berkshire Gains 15% YTD, Outperforms Industry: Time to Buy the Stock?
- Summary: Berkshire's year‑to‑date performance exceeds industry peers, suggesting a positive market perception.
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOalk1YXFCRzloSmRpTzAwYVpheVI0RTlZVV9MaTdmT2w0LW1zSmpPajJ1T0dyTUpuS3FLdlp1UlY4VjFVNFdsTjJ3SmdIU2dMeURBYk03dC1sWHFQOFpIakZwakxYSHF2TDFKLXFBYWR3eWQxRzlQQ0dDTGs0QkZlak4xN21ORjZ2WTI5UnBCYmh3a2xaTTA3QXo5NENxdXNy?oc=5>

### Warren Buffett's Successor, Greg Abel, Has 47% of Berkshire Hathaway's $346 Billion Portfolio Invested in 3 Proven Winners
- Summary: Greg Abel’s portfolio allocation focuses on three top performers, signaling confidence in these holdings.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQM3dDbG5iMlhpN1Q5U0RCTzhMdXJ6WFhYcVZ4Sk1zZS1VQ2F5N1BidWM5V1dIbm5NTTBXRjBKNlVHZklrUnprQ1dScEJkWEdGVnZrU25Pek13LWtSY2dBNkxTWGFSWlNrVHc5N1cya2RYLWxfOTFnc01wNjZBSS1vT3NNZlV6V0FVZ0FqNDFaMzVUTDR2Z29hRm9EZlp2ci03QXc?oc=5>

### Warren Buffett and Greg Abel Collect Billions From These Untouchable Berkshire Hathaway Dividend Stocks
- Summary: Buffett and Abel are harvesting substantial dividends from select Berkshire stocks.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQOHVHSFBBV1dzME9KU1o1LWFOaGtkVmhodWRXN2hrTnNNVDdXNmtxTkVfeHQ5N2dJQWJIaGlnaXhrb3llbHAwV2ppc3dJeWQyM08tMWJQVVlFdElZV3BVcDd6Zl9FdUhXUnpNUW5YWXlvM2g5MlJSS2hJZzNnWWdaaUY4M25aNC1XSkRIbjdmbEZQOFVWdFlaZUF3MzV4QQ?oc=5>

## HEADWINDS

### Berkshire Hathaway Inc. Cl B stock underperforms Monday when compared to competitors
- Summary: Berkshire's Class B shares lag behind competitors on Monday.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi8wFBVV95cUxOdkZNLXFjRndiLVliMWZrOHlNY1E2c0cwbGdwQ2poOHRzaFhMSkNsWEU3SGFFbW42SXVXc0pCRnF6ZjVNR0xEYk4xSF83TV9vT0pzTml6TGVncG9xQkNtY0k5cC1Qdlc5clpWSEt6YV9WcW1LTk9ENXQtQkdBQ29iamxhSG9VRDc1aUJ0WEhUTHREOW90cEw5NkVTXzBBTFd5dXNGa1V2eDRRMzlYdFI5clpXMjhfMktqZTR1dUJjZDdmRDBxSWhfbnBhZGU4cDdKXzZ6VWtCS1phMHZUYWI5T01vNXh1WVBONk82Y3JvUlI1Q3c?oc=5>

## CATALYSTS

### If a Bear Market Is Coming, This Is Warren Buffett's Time-Tested Strategy
- Summary: Buffett outlines a strategy for navigating a potential bear market, emphasizing risk management and value investing.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOd3hCZVVUbVBPSDk1UzRDLW9aOERyczM0bm13UUp5NGZLelNPOVpNVW0xWERKN2RlYTExU2FpMURfa2kteHRCckptbWpZWThFYkJPTU83dnpsQzhYbFB2M3FHd2M1ZHZGdmlaVGlvTmxHcy1weWJYYnVhaWdPMjJZV282ZWs1Y0Vud3NjcnpqVk9KV3J1Z0w0ZWdMUUs1SlRS?oc=5>

### Learn Why The Bull Case For Berkshire Hathaway (BRK.A) Could Change Following Operating Earnings Strength
- Summary: Analysis of potential shift in Berkshire’s bull case due to operating earnings strength.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOMzg5d1B4eS0zbXo4Y2lEdGRfUlZfV2QteEJpaUMydGhQYnFmWHpRaHVCTERybmhjLTdJb01rVkczR3JkVUdHcTFfcl8zNlBqRkVmQnNEOVREU2pfbVAwUHpGNW41dWNBRm1wTVNWQTZMUXpaTW56OUxwZXo2Q25oekFXUEVOV244RS0yd0V3bkJKOWY4bHkxYnR3?oc=5>

### Is Berkshire Hathaway (BRK.B) Reasonable After A Record Cash Pile?
- Summary: Questioning Berkshire’s valuation amid record cash holdings.
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNYlRfZmNoXzktQmp2YXlvdzN6SU9BRzB2d3pZR3ZoT2JVZ2ZpVkVaTDJuZk53UTZ2T2QzWUktVHdIMzVQUS0xbXJvQ0l5WFhJRGJjRW5lTHdOclVXXzh3VHNpcDhYVGQzMjU0U0ljb1RfclFzb0VyZzJYbGQxTXdiSnNoM0JVLWN1cVJHaUdyWXByZTg0N3BRZlpPc2hRcm5vSFE?oc=5>

### $1,000 Invested in Berkshire Hathaway Stock 10 Years Ago Is Worth About $3,650. Where Will It Be in 2036?
- Summary: Historical performance of Berkshire stock and future projection.
- Date: 2026-11-28 | Impact: low | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxNNHRjTjJZVVJSdmZZdm5oQXpuWU5XWVBvaEVBbUFidWMzU1djX0NUSnNQSFh2a2pGWTY4eG1EeGZvTlh4WEM0ZS1yaG9pRWxGMkVHNkhFWVVEd2x1aWhxWVROMEFoS3U0ZXRDaVNibldDb2ROZjFIc0NRWXFJR3RBOEljZjI5b3BsUHpGbVNaV0lFc1NieldR?oc=5>

### Berkshire Hathaway’s CEO, Greg Abel, Just Bought $9.6 Billion Worth of 1 of Buffett’s Favorite Stocks
- Summary: Greg Abel purchased $9.6B of a favored stock, increasing Berkshire’s holdings.
- Date: 2026-11-27 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxOOXY0amtEaGU0QzFZSWF4VnIyRDJZdTh4YUZOYWxNeElOeXlERTlNclNNdC1tX1NhbzhValBScTlxejZzdThUbjM1ejdIYUVfRlowUnY0MG9EVk1ZOTJ2cE5qQlpiOE5EVHpVNHBWME1yUS1CaE9DOGs2N2o2MFBjVjlReDZMSzkxeXU3WTN3NUxqMHhLTWFxaElTcFpUZGZIUVBHSHZ4VzA4V1ZuVVduMDNXV1RkNGRsYzhMa1k0U1lZUzdONzh0ZGI4Y3JjZENaWms1OXVLVV9aYWhw?oc=5>

### Berkshire Hathaway’s Greg Abel Spent $2.4 Billion Buying 4 Stocks Last Quarter. Here’s the Best of the Bunch.
- Summary: Abel’s $2.4B purchase of four stocks added to Berkshire’s portfolio.
- Date: 2026-11-29 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxOeGViV0lzY1JHTC1xdnRlZ3FOY3VEdjRKN2JXTWdLSkxBYURoUEFWNHhJbG15T3ZiMjhlRHVsWHA5M0pwMjlQTUFtUWswRFlLVGZKSDdOMVdORnpTcUw5aTdVNnBMcDh1NktEZTdjVHg1dHBJX0RpWjZoVWV2ek5zSm1Talk0Zlc1WnhjYUh6bjZhMHBkUU1FeVd2eHc3ektsMmZYSzcxckRfRVFGajQ3cERHQmV2MHlwNUprc1FTY3hCQ05Pd1psU1A0MA?oc=5>

### Berkshire Hathaway (BRK.A, BRK.B) buys $2.4 bn in 4 stocks as CEO Greg Abel shifts strategy
- Summary: Berkshire purchased $2.4 bn of shares in four companies, indicating a strategic shift under CEO Greg Abel.
- Date: 2026-11-29 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNN05wcUpUd29YVUxYc25XRFQ4WFFKSVMyNVlfMF83NlFPT3BfUUlocnhZS1AyNEM4R3dTTFc1UmZOSnJqdTZVQkRQSndiRURNN3hxeE82WWhZZ3ByQkp6azl2Zi00d081MWJ6NGZIalJRWmQ1a3FLSW55Z2V2R1VLbS1LMTM4NFFQeUJDQ1lOVTRjbDhUM21WU0RLbzB5bDA?oc=5>

### Berkshire Hathaway (BRK.A) Takes $930 Million Equity Stake In A Private Tech Company
- Summary: Berkshire Hathaway acquires a $930 million equity stake in a private tech firm, expanding its investment portfolio.
- Date: 2026-11-27 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOZUZnd19kdk5xbmZ4Wm1keWE3b2stdDBVdnRwN1QwQjZrTVNOMXE2UEQ0UVd5LTZLRDBzU1JRLWdTR3p0MmxtSGJvVC1rSGV5ZHQ2dGRPRUpOU2tZVFF1eXhBT1JFS1N6MUdqVUlhclFjcVBfUnVzNUdMR09IOEZ0dERRU21icWJBb185TmNlQlN6X0hNV2NwMlhjc1F1Zw?oc=5>

### Berkshire Hathaway’s Newest Investment Is Up Big: Here’s How Much Buffett’s Successor Made on Bending Spo
- Summary: Berkshire Hathaway's latest investment has performed strongly, generating significant returns for Buffett's successor.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihgJBVV95cUxOdC1yMFJESWE5RTUzU0xZYUtublBBdlpXdUxqLWFOQ2tXWnkwRTdKWDhSZFg4MXplaXJxRm9fajBWN3dUeWJLWkhGWkE3QVg0VGFnNUkwc1hudlFFSmxIbDhXVUJGMUF4TC1JUHF4WjVheGtucVVRVlRjaTJuT1NaOHZhY1VoZ3F4cEx1TFl5UXJ2c3pqSVI0c0hOY3hQWlZPdFZqZDE2TTJ3d0NlVGlDNGpWbVVJQjFIdEpOdHl5WEwtS0I2dXZRMGQ1QVFlVXcyaE14LWFqekN2NmUzWlNrN3BlQmVDQVA0WUdPSjY2M3FjNlNocTdGMk5lSVprZnBId3lYUWFn?oc=5>

## RISKS

### Berkshire Hathaway’s (BRK-B) Cash Pile Could Be Its Biggest Advantage in a Downturn
- Summary: Berkshire's large cash reserves may provide resilience during market downturns.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQMTJPOWZ3UnM5bHBNN3RpM2hvSE9XSTIxU2VDWVhXYlZ5alJ5aWhUZ2ttLTVfRGhWV1lyRnZrQVdJcENJVGRoVkQ5d2s0U2JXUnctVVJKYUd4Tm1yR1dyZUI1T2w2TFV6eEtmSzFwbndHNGxLVkVUR2JVLWFfV3ZzUHQ0OU5KTDhxUFd6RHA5WUttMXRmdE5UYzdB?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **16.07** | **0.00** | **-2.04** | **11.20** | **1,219,729,031,168.00 USD** | **11.74** |
| MKL | 13.91 | 1.29 | 7.99 | -11.20 | 23,897,401,344.00 USD | -6.07 |
| FFH.TO | 10.02 | 1.45 | 8.85 | 1.90 | 56,950,726,656.00 CAD | 15.01 |
| L | 15.24 | 1.22 | 8.65 | 1.90 | 22,289,264,640.00 USD | 2.41 |

Peers fetched as_of: 2026-11-30; BRK-B reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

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
- Filing date: 2026-11-09
- Revenue (latest available single quarter): 105,647,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 22,112,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1067983/000119312526452412/brka-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiogFBVV95cUxQSkFBb1I0azFhMWp1Y1QtSXdMVW5Ob1VFUmlrMS1kS1VuSWg0REZySHNMVE5iLXpQRlo0dDFkUWIzTHIyVVh4aWJ1cDgyRnczOEpaZVdGb052VWRIaVVaYjd5R3pYTTNzSjZUT05PU1oxV1Vrd0RvMTVMWmZSdmVicmJTdFlRMTRZZmpOMWpDNkk0MUtkU1hrRGdaMXBFNVduQ0E?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOalk1YXFCRzloSmRpTzAwYVpheVI0RTlZVV9MaTdmT2w0LW1zSmpPajJ1T0dyTUpuS3FLdlp1UlY4VjFVNFdsTjJ3SmdIU2dMeURBYk03dC1sWHFQOFpIakZwakxYSHF2TDFKLXFBYWR3eWQxRzlQQ0dDTGs0QkZlak4xN21ORjZ2WTI5UnBCYmh3a2xaTTA3QXo5NENxdXNy?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQM3dDbG5iMlhpN1Q5U0RCTzhMdXJ6WFhYcVZ4Sk1zZS1VQ2F5N1BidWM5V1dIbm5NTTBXRjBKNlVHZklrUnprQ1dScEJkWEdGVnZrU25Pek13LWtSY2dBNkxTWGFSWlNrVHc5N1cya2RYLWxfOTFnc01wNjZBSS1vT3NNZlV6V0FVZ0FqNDFaMzVUTDR2Z29hRm9EZlp2ci03QXc?oc=5
- https://news.google.com/rss/articles/CBMi5gFBVV95cUxOMzhDTnlmeVJhWHZzR0RIeFF5RmtrSHZEOGgzVEhQTVJhNzhyd014MjhrT1NrSWI0NkJ1UFJpX1ZWSHZGV3ZYNXJ4bzdUa1lPTkxZa2EzQ05yMS0tai1MRDhNaG5rUGotRW1KWkFmeFI1cjhYVG5wamJoX2YtTUgzcWpjRF95Q1ZpN0lIeHBQQXdkN2otUTM3NjlFUm4xeTFUenNubXZQSS1fUksxcjZXb0p6LUtqM0lmRl9hSkxhY1ZzcGMtRk95azNPNmZhd3R4aXcwajlsY2hsMjFfTXc2eTRNQXdQdw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQOHVHSFBBV1dzME9KU1o1LWFOaGtkVmhodWRXN2hrTnNNVDdXNmtxTkVfeHQ5N2dJQWJIaGlnaXhrb3llbHAwV2ppc3dJeWQyM08tMWJQVVlFdElZV3BVcDd6Zl9FdUhXUnpNUW5YWXlvM2g5MlJSS2hJZzNnWWdaaUY4M25aNC1XSkRIbjdmbEZQOFVWdFlaZUF3MzV4QQ?oc=5
- https://news.google.com/rss/articles/CBMi8wFBVV95cUxOdkZNLXFjRndiLVliMWZrOHlNY1E2c0cwbGdwQ2poOHRzaFhMSkNsWEU3SGFFbW42SXVXc0pCRnF6ZjVNR0xEYk4xSF83TV9vT0pzTml6TGVncG9xQkNtY0k5cC1Qdlc5clpWSEt6YV9WcW1LTk9ENXQtQkdBQ29iamxhSG9VRDc1aUJ0WEhUTHREOW90cEw5NkVTXzBBTFd5dXNGa1V2eDRRMzlYdFI5clpXMjhfMktqZTR1dUJjZDdmRDBxSWhfbnBhZGU4cDdKXzZ6VWtCS1phMHZUYWI5T01vNXh1WVBONk82Y3JvUlI1Q3c?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOd3hCZVVUbVBPSDk1UzRDLW9aOERyczM0bm13UUp5NGZLelNPOVpNVW0xWERKN2RlYTExU2FpMURfa2kteHRCckptbWpZWThFYkJPTU83dnpsQzhYbFB2M3FHd2M1ZHZGdmlaVGlvTmxHcy1weWJYYnVhaWdPMjJZV282ZWs1Y0Vud3NjcnpqVk9KV3J1Z0w0ZWdMUUs1SlRS?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxOSFFXZnN5ekhhd3NHT3JjVkk1aUpCMzJtQXFxTF83eFpwbkxxcko1c3pyOURsZnJ1dWZqWnY2WjdRNEZqNWN2Y3NCZWNnSVhlcnE4MF8ydUtYNDFHNmVyNVZUZFNwS3VRRHF1emlmU25tWG1NdHQ2Y2dYcFc1blRYNXdKVHNtS0NyODZjcERwMnZfZVlrR0YtN05CQzNlaGgxUkRaR09nbWNRV2N6bW5VTjNHZG4?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOMzg5d1B4eS0zbXo4Y2lEdGRfUlZfV2QteEJpaUMydGhQYnFmWHpRaHVCTERybmhjLTdJb01rVkczR3JkVUdHcTFfcl8zNlBqRkVmQnNEOVREU2pfbVAwUHpGNW41dWNBRm1wTVNWQTZMUXpaTW56OUxwZXo2Q25oekFXUEVOV244RS0yd0V3bkJKOWY4bHkxYnR3?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNYlRfZmNoXzktQmp2YXlvdzN6SU9BRzB2d3pZR3ZoT2JVZ2ZpVkVaTDJuZk53UTZ2T2QzWUktVHdIMzVQUS0xbXJvQ0l5WFhJRGJjRW5lTHdOclVXXzh3VHNpcDhYVGQzMjU0U0ljb1RfclFzb0VyZzJYbGQxTXdiSnNoM0JVLWN1cVJHaUdyWXByZTg0N3BRZlpPc2hRcm5vSFE?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxNNHRjTjJZVVJSdmZZdm5oQXpuWU5XWVBvaEVBbUFidWMzU1djX0NUSnNQSFh2a2pGWTY4eG1EeGZvTlh4WEM0ZS1yaG9pRWxGMkVHNkhFWVVEd2x1aWhxWVROMEFoS3U0ZXRDaVNibldDb2ROZjFIc0NRWXFJR3RBOEljZjI5b3BsUHpGbVNaV0lFc1NieldR?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxOOXY0amtEaGU0QzFZSWF4VnIyRDJZdTh4YUZOYWxNeElOeXlERTlNclNNdC1tX1NhbzhValBScTlxejZzdThUbjM1ejdIYUVfRlowUnY0MG9EVk1ZOTJ2cE5qQlpiOE5EVHpVNHBWME1yUS1CaE9DOGs2N2o2MFBjVjlReDZMSzkxeXU3WTN3NUxqMHhLTWFxaElTcFpUZGZIUVBHSHZ4VzA4V1ZuVVduMDNXV1RkNGRsYzhMa1k0U1lZUzdONzh0ZGI4Y3JjZENaWms1OXVLVV9aYWhw?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxOeGViV0lzY1JHTC1xdnRlZ3FOY3VEdjRKN2JXTWdLSkxBYURoUEFWNHhJbG15T3ZiMjhlRHVsWHA5M0pwMjlQTUFtUWswRFlLVGZKSDdOMVdORnpTcUw5aTdVNnBMcDh1NktEZTdjVHg1dHBJX0RpWjZoVWV2ek5zSm1Talk0Zlc1WnhjYUh6bjZhMHBkUU1FeVd2eHc3ektsMmZYSzcxckRfRVFGajQ3cERHQmV2MHlwNUprc1FTY3hCQ05Pd1psU1A0MA?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNN05wcUpUd29YVUxYc25XRFQ4WFFKSVMyNVlfMF83NlFPT3BfUUlocnhZS1AyNEM4R3dTTFc1UmZOSnJqdTZVQkRQSndiRURNN3hxeE82WWhZZ3ByQkp6azl2Zi00d081MWJ6NGZIalJRWmQ1a3FLSW55Z2V2R1VLbS1LMTM4NFFQeUJDQ1lOVTRjbDhUM21WU0RLbzB5bDA?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOZUZnd19kdk5xbmZ4Wm1keWE3b2stdDBVdnRwN1QwQjZrTVNOMXE2UEQ0UVd5LTZLRDBzU1JRLWdTR3p0MmxtSGJvVC1rSGV5ZHQ2dGRPRUpOU2tZVFF1eXhBT1JFS1N6MUdqVUlhclFjcVBfUnVzNUdMR09IOEZ0dERRU21icWJBb185TmNlQlN6X0hNV2NwMlhjc1F1Zw?oc=5
- https://news.google.com/rss/articles/CBMihgJBVV95cUxOdC1yMFJESWE5RTUzU0xZYUtublBBdlpXdUxqLWFOQ2tXWnkwRTdKWDhSZFg4MXplaXJxRm9fajBWN3dUeWJLWkhGWkE3QVg0VGFnNUkwc1hudlFFSmxIbDhXVUJGMUF4TC1JUHF4WjVheGtucVVRVlRjaTJuT1NaOHZhY1VoZ3F4cEx1TFl5UXJ2c3pqSVI0c0hOY3hQWlZPdFZqZDE2TTJ3d0NlVGlDNGpWbVVJQjFIdEpOdHl5WEwtS0I2dXZRMGQ1QVFlVXcyaE14LWFqekN2NmUzWlNrN3BlQmVDQVA0WUdPSjY2M3FjNlNocTdGMk5lSVprZnBId3lYUWFn?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQMTJPOWZ3UnM5bHBNN3RpM2hvSE9XSTIxU2VDWVhXYlZ5alJ5aWhUZ2ttLTVfRGhWV1lyRnZrQVdJcENJVGRoVkQ5d2s0U2JXUnctVVJKYUd4Tm1yR1dyZUI1T2w2TFV6eEtmSzFwbndHNGxLVkVUR2JVLWFfV3ZzUHQ0OU5KTDhxUFd6RHA5WUttMXRmdE5UYzdB?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
