# NFLX Intelligence Report

- ticker: **NFLX**
- Report as_of: **2026-12-25**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/NFLX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NFLX/key-statistics/
- AI analysis snapshot as_of: **2026-12-25**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-26T04:35:08.866604+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 5, 'ai': 12, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261225T043327Z-982a3ef2/NFLX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 15 named publishers; 2 exact duplicates; 21 HTTPS source links; largest publisher share 19.05%; oldest publication 2026-12-18

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 65.5900 |
| Return 1D (%) | 1.2973 |
| Return 1W (%) | 8.4491 |
| Return 1M (%) | 11.4150 |
| Return YTD (%) | -30.0448 |
| Return 1Y (%) | -29.9552 |
| Annualized volatility (%) | 35.8898 |
| Beta vs SPY | 0.4245 |
| Max drawdown (%) | -47.3699 |
| Sharpe (rf=0) | -0.8174 |
| Downside deviation (rf=0, %) | 25.5766 |
| Sortino (rf=0) | -1.1470 |
| Historical VaR 95% (1D, %) | 3.2526 |
| Historical ES 95% (1D, %) | 4.9209 |
| Correlation vs SPY | 0.1875 |
| Tracking error vs SPY (%) | 36.4146 |
| P/E (trailing) | 18.96 |
| P/B | 9.20 |
| EV/EBITDA | 17.46 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 17.45 |
| Gross margin (%) | 50.69 |
| Operating margin (%) | 31.30 |
| Return on equity (%) | 53.46 |
| Free cash flow yield (%) | 9.46 |
| MA50 | 62.3928 |
| Close vs MA50 (%) | 5.1243 |
| MA200 | 76.9692 |
| Close vs MA200 (%) | -14.7842 |
| RSI (14, Wilder) | 64.2079 |
| MACD (12,26) | 0.4862 |
| MACD signal (9) | -0.3585 |
| MACD histogram | 0.8447 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NFLX': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 65.5900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.2973 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 8.4491 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 11.4150 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -30.0448 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -29.9552 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.8898 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 25.5766 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.1470 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2526 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.9209 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1875 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.4146 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4245 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -47.3699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.8174 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 17.4516 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 50.6850 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.2960 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 53.4630 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 9.4588 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 18.9566 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 64.2079 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.8447 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 5.1243 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -14.7842 -> Clearly below the moving-average trend level.

## TAILWINDS

### Netflix Stock Rides A 7-Day Winning Streak To A 12% Gain
- Summary: Netflix Stock Rides A 7-Day Winning Streak To A 12% Gain
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxNMTBhcjdiYm9nOU9lYlByZ0xlajIzTjR3VUhoMlNSR0NOdGI2MFJDZEFnUV9oVVo1SkpkU2FfcjNKckdYQlN0NThjUVJPTlNaOHpXRHpuSlJ0ODJDWlZPVTNaU1prTnNCOTlwQlZkWEV3bWY2N1VSazFfbElpUDlsa2c0ZmcwcTlISktFR3kyVUNJUmNocnVIZjFmZ1NqN1VzNko2eWhFdTg1ZmxJemJnZ0RGUk8yZFU?oc=5>

### Netflix Shares Edge Higher as Barron’s Highlights Valuation and Evercore Assesses FIFA World Cup Rights Agreement
- Summary: Netflix Shares Edge Higher as Barron’s Highlights Valuation and Evercore Assesses FIFA World Cup Rights Agreement
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQc005NHczZDVwYV9qbmdQQ3Z1aExmQ0ZkSU5NNlg0cHdHRWxvR3pReElUM1ZOaC1CLXV4YkRlZy01ZUtfTUVrN2pTNnpZMjc1dGJPTnJmaUt3alRJLVJidl9MS3dRZ09kRFlRQk1ac3d5RUlzdVM4TDNTR3ROUlpaci1ucHBWR3NXUXg1LThzUUVNR2x6SUdHZnFhUU1VbThkaGxj?oc=5>

### Netflix stock rises after Barron’s highlights buying opportunity
- Summary: Netflix stock rises after Barron’s highlights buying opportunity
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxPYkpoREV1MGVHelBIMFlVRjI5Q29KWVRZRDRmazNqcTF2UEhrQ3pPM3RxMGs1Wkgyc0lSR0ZXc2otWVExdXdxZngtUm52blV5am54T3F2Umc2MFRTR1NUbDh2XzNJUzJVQkMyU0EtUzNqZ1VvcW5YOGotMFVsTUJ6SENzTlVuYmJoZ0twVHV4SFFmZm1aMVhUWEsyYk5hek9lRk5tYXQ3b1I2Zkc2ZnB6aGRETG5DV1BKMThZVTQyOFVESUU?oc=5>

### Netflix (NFLX) Stock Could Trade Below Fair Value As 32% Gain Holds
- Summary: Despite a 32% gain, some analysts believe Netflix may still be undervalued, hinting at potential upside.
- Date: 2026-12-24 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPbWhTbnBGUXBSU0NXeXlaYmhCUE96VkU4XzF6TjAzVl80UXhKUDllOXBxbGtSWmttRnZTSWdVZ1ItQkxITVRMYTVoWFJNTWRhdzN5b2JSbDJlM0M5MTZPZzZCMTVwTXpBZ2JRcWwwa1IzVW5MRFZfdGxzd3liMmVxRHFhZ20yanV6ZV93dkJFaVd1LTByVXg3ZjlVWGVqMjlpcGNSZ0dJTGVYTEtWTjRGcDlEb3BuSlZuOFVIUTdVRzc?oc=5>

### 6 Green Days In A Row: Netflix Stock Is Up 11%
- Summary: Netflix shares rose 11% over six consecutive days, indicating strong short‑term momentum.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxPYmNYcUlWaHExNnhmWjRVY0xFZG82TnNneC0zbkJpQWpGemFLaG9ZTHlZSVAzQ2FfNWY1cl9KRU1QSGNZYU1mM0Y5bFcwbG03cTV1SkhOVE5zZ2FxaWp1UjZxVkM1VGsxNHZmblgzR3pjRlZGUGJfWjk2UElNaUlwMmltbHBRS1FOcERaaWF5YUY1dGFJN1JCSEFGeDJnWWJZb2tmRzVWRUo?oc=5>

### Netflix (NFLX) Recently Broke Out Above the 50-Day Moving Average
- Summary: Short‑term technical breakout suggests bullish momentum.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQX2J4MmU4U1gwODFSaGZMRkpaa0ZibVhQS1FtQ3NSQU41NE1BdDZNdFVLNGNibHpqbm9MUW4yZHByVzJKOVZPdUI3anFlVHdCMjdlWS1PQmtfRDd3ZU5lSDUyOTl1YTFiOW43OVBCeXJETUZUdFZUaWEtcnlLQy1OX21IU25sZDVzV09pYy12RGo4TEVTd0xyRzFoc2h1YWc?oc=5>

### Netflix (NFLX) Up 1.3% and Still Undervalued
- Summary: Netflix shares increased 1.3%, yet remain undervalued according to market analysts.
- Date: 2026-12-24 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxNNFBBZDExRGRpYmNDbk04Z2dCSHRnaFZCZVlKS2FjNW8xY2ROaGVUNzBydm1OdHR4SmN0cVZ4aFdUR19XcDBNSFpLUzJocDZhMFFwOTB5dXN1aDgtdFlwYU5ETVhwaUpCNzh2OVhUejBOcmZtem1ZdmNwTDQxczJnZlgwM0VjUQ?oc=5>

## HEADWINDS

### Netflix Stock Fell 33% in 2026. Is It Finally a Buy?
- Summary: Netflix Stock Fell 33% in 2026. Is It Finally a Buy?
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxQaDU5NE0xMHFnTVdOVGdfdWYzekcwYnlLMlVoRGFZYW9BSUtpUWpScjFaWnkzMGRnZTBkTl9IUmdlVENqdmdxQkhvNkFZRVViRFNlc1dqSEJGWC0yRHo3RzZKd2t1MFp5Vk5SMXZfaWdMTUJXRk9uVTdzejI4OUdRV01zZFVFRWhtVk9PNFJBLUNvLWZMMXc?oc=5>

### Lawmakers take aim at Netflix's FIFA World Cup deal (NFLX)
- Summary: Regulatory scrutiny could limit revenue from FIFA deal.
- Date: 2026-12-22 | Impact: high | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxPREFtWE0wcEhxZjhZSmxGaG1lekpWbEJwWXlEVUxJQTVKLTNQdlA4OTBVOTM4NEVXYi1jcUxmVDV3aXNOTDhqQnJhWEZ2X0g5dUdCeWVNTm43R0R1UlRBRDVFV1lUV1VaY2NXbmR2Y3hKVGUtd0JmYVRwZmNlLWZ4Z3FRSUpOcWtZLVJMVXZrZm85QQ?oc=5>

### Netflix Stock Has Fallen 45% and Trades Cheap, But Here’s Why Caution Is Warranted
- Summary: Netflix shares dropped 45%, raising concerns about valuation and future growth.
- Date: 2026-12-20 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTFBTcjJkRHpDMUJlWG9US3l4ZHZMQVJVVXdQWTFDbUNrb0RRNXFwVl90Q0x2Wm5WTGR6cFRTQmp5bFAzODRsdWowc0licWFnZF8wSF9lM1RaYW4?oc=5>

### Everything that's gone wrong for Netflix this year
- Summary: Multiple operational and financial setbacks have impacted Netflix’s performance this year.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxPLV9CRHJaR1pBVHV1YUExc011MC1vbWxZNE5aRV9tVUZuUkI5ZXV5YVRPODNtcEk2MU4yQXdmd1ZKOGEtM09GSHRfdmcyUEIxdVE4TDZjQjMtSlZ4azBWTTZmU29tR0xqQXpEWTJLdHpxT2tjazNZaXVOdkktV0NxOTFjVkxiVUplbmZpTEVJdnVyY21yMVhkd3o4b3RaWEF0OHhobWdsdWVtUjlkUWFPMUhrMA?oc=5>

## CATALYSTS

### Netflix stock nears a death cross as analysts slash price targets for 2027
- Summary: Netflix stock nears a death cross as analysts slash price targets for 2027
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxNVEQtTU85WUNVazFQaGtwMlBXdl9ZdklLZzZkVFJIR1Etakx0RDJPRWgzVXIyQ1ROLXRYZExHUFdoWE0zSWlpZjdWcDltMGJaY0FTMXdOM2hNTzg5M1NQbThTZnhoSWEwWE5CQU5TVW04ejgxektDUTJ5eFprQVNxbVpBMThDbzlLYnMtZGhkWnZMV1FoZXdGai1DSFU4bGhjNkk3ZHpMTk9DUnBLSEhwRG5pRDJvMU4xNVVpMUZYOHZ0ajZJVGVYZlVNZw?oc=5>

### Valuation, Not Earnings, Will Decide Where Netflix (NASDAQ: NFLX) Stock Lands By End Of 2027
- Summary: Analysts suggest future valuation, not earnings, will drive Netflix stock performance by 2027.
- Date: 2026-12-24 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxPdmpjX0hfb2pwTFIyLWRFa09DSHVNeEI1WTlMZmdmOUlDRV9aVmhoMFV1bFB6ZnJLYmo1QlBwRGMtNmlmeERUb3IycTJDRHpfNk1GOUF1dGVZTlZpcTBaeFlacHlnY2dhVDFHcHZmM2JMb3R3cTIxbmtEcXhVRWxleUJUTTkwNVhMNjdYV2EycVZkSE9SOWExOFNHX0UyTS1pY2lqZGJXWnJSM1dBTjJId0xmTUFlM0Z1NkZEa2pZWnZhR1c5Sjh6MXA0TzdYc1A2d2c?oc=5>

### From Soldier Field to Brazil: Netflix's big sports push (NFLX)
- Summary: Netflix is expanding into sports content, targeting new audiences in Brazil and beyond.
- Date: 2026-12-25 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNZzc3U1hqT085Sl9NTUFlTV85bnNyZUNjWjI5dXFFQmpJeURfZjFQd0dhSVk4dF9oeF9MaE10LXdtV1BJZHN3ZmpJQlh6QmgxRGFVa3cyTncwcWZhSXFQUkhPMDVTQVM4T3lpdWU5YXh0RzZuMGE2LUFobDZ2Z1VKTWZqbjVJcFAzY24wZzFMZS0ycTNQMUE?oc=5>

### Netflix, Inc. (NFLX) Stock Forecasts
- Summary: NFLX releases new stock forecasts, indicating potential upside for investors.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxPOG1XVEs4XzhPb2RramR5VjdDTzNtbmhPdkhFT3k5SFVPODg4UExZYTAwaVRKRTNJZDhMTG94OWlOQ3hWUUpGLTVqeWJwV1liV0dtSXhla0tLNnBaXzJYa3F2b0JtRU5LMHFFdVRmRVpYeEJOMHBPbU9WRVduMjZVV3h5cy1ZamZ2N2c?oc=5>

### Netflix, Inc. (NFLX) Stock forecasts
- Summary: NFLX issues updated stock forecasts, suggesting possible growth opportunities.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxObTZoQnUzdVdlaG5ZOTJrRWZGZXlzbkk2ZGdRV1Z2SHlwRzh6SUdnUjZUWndVMVBoQlVfWjFjdnNJQU1jM2VKaXBHVGllOE1TbEF1cTE5Mmpvdi1fbUI5V2gzTWRoc2RWOGd1NjlOOThfWVRlSklPTmNHdk13Wk5TOUxVTC1oWDBuTnc?oc=5>

### Netflix Reportedly Paid $75 Million a Game for NFL Christmas
- Summary: NFLX acquires NFL Christmas game rights for $75M, expanding its sports content library.
- Date: 2026-12-25 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxNM2dWRlFtWXM2clB0VGVVZWw1WDJfMWJMc3YxYktwWkFoQTdrT3ZVTzRSbFRlQmhjamNtUXNrTkgwaFF1ay0wcWwwSkNkTENTM3AxM0J5YnY3UFM1Wlg4MjQwc2tvRko2Wl9iVFRFREViMTBxeW5kMXgyNTBZbWJvZWRpUzI2LTlX?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NFLX** | **18.96** | **9.20** | **17.46** | **11.80** | **269,333,905,408.00 USD** | **-29.96** |
| DIS | 24.20 | 2.12 | 12.46 | 15.50 | 232,753,217,536.00 USD | 20.88 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| CMCSA | 8.66 | 1.05 | 5.28 | -6.10 | 97,155,530,752.00 USD | 3.28 |

Peers fetched as_of: 2026-12-25; NFLX reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-25

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 12,874,176,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,663,927,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1065280/000106528026000291/nflx-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMitwFBVV95cUxNMTBhcjdiYm9nOU9lYlByZ0xlajIzTjR3VUhoMlNSR0NOdGI2MFJDZEFnUV9oVVo1SkpkU2FfcjNKckdYQlN0NThjUVJPTlNaOHpXRHpuSlJ0ODJDWlZPVTNaU1prTnNCOTlwQlZkWEV3bWY2N1VSazFfbElpUDlsa2c0ZmcwcTlISktFR3kyVUNJUmNocnVIZjFmZ1NqN1VzNko2eWhFdTg1ZmxJemJnZ0RGUk8yZFU?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQc005NHczZDVwYV9qbmdQQ3Z1aExmQ0ZkSU5NNlg0cHdHRWxvR3pReElUM1ZOaC1CLXV4YkRlZy01ZUtfTUVrN2pTNnpZMjc1dGJPTnJmaUt3alRJLVJidl9MS3dRZ09kRFlRQk1ac3d5RUlzdVM4TDNTR3ROUlpaci1ucHBWR3NXUXg1LThzUUVNR2x6SUdHZnFhUU1VbThkaGxj?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxPYkpoREV1MGVHelBIMFlVRjI5Q29KWVRZRDRmazNqcTF2UEhrQ3pPM3RxMGs1Wkgyc0lSR0ZXc2otWVExdXdxZngtUm52blV5am54T3F2Umc2MFRTR1NUbDh2XzNJUzJVQkMyU0EtUzNqZ1VvcW5YOGotMFVsTUJ6SENzTlVuYmJoZ0twVHV4SFFmZm1aMVhUWEsyYk5hek9lRk5tYXQ3b1I2Zkc2ZnB6aGRETG5DV1BKMThZVTQyOFVESUU?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPbWhTbnBGUXBSU0NXeXlaYmhCUE96VkU4XzF6TjAzVl80UXhKUDllOXBxbGtSWmttRnZTSWdVZ1ItQkxITVRMYTVoWFJNTWRhdzN5b2JSbDJlM0M5MTZPZzZCMTVwTXpBZ2JRcWwwa1IzVW5MRFZfdGxzd3liMmVxRHFhZ20yanV6ZV93dkJFaVd1LTByVXg3ZjlVWGVqMjlpcGNSZ0dJTGVYTEtWTjRGcDlEb3BuSlZuOFVIUTdVRzc?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPYmNYcUlWaHExNnhmWjRVY0xFZG82TnNneC0zbkJpQWpGemFLaG9ZTHlZSVAzQ2FfNWY1cl9KRU1QSGNZYU1mM0Y5bFcwbG03cTV1SkhOVE5zZ2FxaWp1UjZxVkM1VGsxNHZmblgzR3pjRlZGUGJfWjk2UElNaUlwMmltbHBRS1FOcERaaWF5YUY1dGFJN1JCSEFGeDJnWWJZb2tmRzVWRUo?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQX2J4MmU4U1gwODFSaGZMRkpaa0ZibVhQS1FtQ3NSQU41NE1BdDZNdFVLNGNibHpqbm9MUW4yZHByVzJKOVZPdUI3anFlVHdCMjdlWS1PQmtfRDd3ZU5lSDUyOTl1YTFiOW43OVBCeXJETUZUdFZUaWEtcnlLQy1OX21IU25sZDVzV09pYy12RGo4TEVTd0xyRzFoc2h1YWc?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxNNFBBZDExRGRpYmNDbk04Z2dCSHRnaFZCZVlKS2FjNW8xY2ROaGVUNzBydm1OdHR4SmN0cVZ4aFdUR19XcDBNSFpLUzJocDZhMFFwOTB5dXN1aDgtdFlwYU5ETVhwaUpCNzh2OVhUejBOcmZtem1ZdmNwTDQxczJnZlgwM0VjUQ?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxQaDU5NE0xMHFnTVdOVGdfdWYzekcwYnlLMlVoRGFZYW9BSUtpUWpScjFaWnkzMGRnZTBkTl9IUmdlVENqdmdxQkhvNkFZRVViRFNlc1dqSEJGWC0yRHo3RzZKd2t1MFp5Vk5SMXZfaWdMTUJXRk9uVTdzejI4OUdRV01zZFVFRWhtVk9PNFJBLUNvLWZMMXc?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxPREFtWE0wcEhxZjhZSmxGaG1lekpWbEJwWXlEVUxJQTVKLTNQdlA4OTBVOTM4NEVXYi1jcUxmVDV3aXNOTDhqQnJhWEZ2X0g5dUdCeWVNTm43R0R1UlRBRDVFV1lUV1VaY2NXbmR2Y3hKVGUtd0JmYVRwZmNlLWZ4Z3FRSUpOcWtZLVJMVXZrZm85QQ?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTFBTcjJkRHpDMUJlWG9US3l4ZHZMQVJVVXdQWTFDbUNrb0RRNXFwVl90Q0x2Wm5WTGR6cFRTQmp5bFAzODRsdWowc0licWFnZF8wSF9lM1RaYW4?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxOLVkzZERidUtSX284TjdrX0ZxcDRDRWpJRWM5MFRmeWNvOC1oenVWMExKNDg2TXFNQWhZT2NCcUhsV2JTQVFiM21kNUVTM1JNc0cwamhQcWI2UU14bmdwY0ZIQ1l6Y3A1bXhoazR4UFQtVGlSVl9rYm5qTDQ4d3czcWZ6em1EdjRwWEN3VXN0dmJya1lXenRSbDRlWDhpRlo0cEphY0dSbHl3dzk5bXlkR0g5NFp1Z3l2bm5VYlVfUEE?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxPLV9CRHJaR1pBVHV1YUExc011MC1vbWxZNE5aRV9tVUZuUkI5ZXV5YVRPODNtcEk2MU4yQXdmd1ZKOGEtM09GSHRfdmcyUEIxdVE4TDZjQjMtSlZ4azBWTTZmU29tR0xqQXpEWTJLdHpxT2tjazNZaXVOdkktV0NxOTFjVkxiVUplbmZpTEVJdnVyY21yMVhkd3o4b3RaWEF0OHhobWdsdWVtUjlkUWFPMUhrMA?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxNVEQtTU85WUNVazFQaGtwMlBXdl9ZdklLZzZkVFJIR1Etakx0RDJPRWgzVXIyQ1ROLXRYZExHUFdoWE0zSWlpZjdWcDltMGJaY0FTMXdOM2hNTzg5M1NQbThTZnhoSWEwWE5CQU5TVW04ejgxektDUTJ5eFprQVNxbVpBMThDbzlLYnMtZGhkWnZMV1FoZXdGai1DSFU4bGhjNkk3ZHpMTk9DUnBLSEhwRG5pRDJvMU4xNVVpMUZYOHZ0ajZJVGVYZlVNZw?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxPdmpjX0hfb2pwTFIyLWRFa09DSHVNeEI1WTlMZmdmOUlDRV9aVmhoMFV1bFB6ZnJLYmo1QlBwRGMtNmlmeERUb3IycTJDRHpfNk1GOUF1dGVZTlZpcTBaeFlacHlnY2dhVDFHcHZmM2JMb3R3cTIxbmtEcXhVRWxleUJUTTkwNVhMNjdYV2EycVZkSE9SOWExOFNHX0UyTS1pY2lqZGJXWnJSM1dBTjJId0xmTUFlM0Z1NkZEa2pZWnZhR1c5Sjh6MXA0TzdYc1A2d2c?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNZzc3U1hqT085Sl9NTUFlTV85bnNyZUNjWjI5dXFFQmpJeURfZjFQd0dhSVk4dF9oeF9MaE10LXdtV1BJZHN3ZmpJQlh6QmgxRGFVa3cyTncwcWZhSXFQUkhPMDVTQVM4T3lpdWU5YXh0RzZuMGE2LUFobDZ2Z1VKTWZqbjVJcFAzY24wZzFMZS0ycTNQMUE?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxPOG1XVEs4XzhPb2RramR5VjdDTzNtbmhPdkhFT3k5SFVPODg4UExZYTAwaVRKRTNJZDhMTG94OWlOQ3hWUUpGLTVqeWJwV1liV0dtSXhla0tLNnBaXzJYa3F2b0JtRU5LMHFFdVRmRVpYeEJOMHBPbU9WRVduMjZVV3h5cy1ZamZ2N2c?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxObTZoQnUzdVdlaG5ZOTJrRWZGZXlzbkk2ZGdRV1Z2SHlwRzh6SUdnUjZUWndVMVBoQlVfWjFjdnNJQU1jM2VKaXBHVGllOE1TbEF1cTE5Mmpvdi1fbUI5V2gzTWRoc2RWOGd1NjlOOThfWVRlSklPTmNHdk13Wk5TOUxVTC1oWDBuTnc?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxNM2dWRlFtWXM2clB0VGVVZWw1WDJfMWJMc3YxYktwWkFoQTdrT3ZVTzRSbFRlQmhjamNtUXNrTkgwaFF1ay0wcWwwSkNkTENTM3AxM0J5YnY3UFM1Wlg4MjQwc2tvRko2Wl9iVFRFREViMTBxeW5kMXgyNTBZbWJvZWRpUzI2LTlX?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
