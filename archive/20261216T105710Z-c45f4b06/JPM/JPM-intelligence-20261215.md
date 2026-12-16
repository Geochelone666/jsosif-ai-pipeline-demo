# JPM Intelligence Report

- ticker: **JPM**
- Report as_of: **2026-12-15**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/JPM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/JPM/key-statistics/
- AI analysis snapshot as_of: **2026-12-15**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-16T11:06:39.099660+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 1, 'ai': 14, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **14** exact headline/source/date matches; prior report **20261215T181208Z-367edbe2/JPM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 13 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 30.43%; oldest publication 2026-12-08

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 294.0900 |
| Return 1D (%) | -2.9085 |
| Return 1W (%) | -6.5728 |
| Return 1M (%) | -15.0495 |
| Return YTD (%) | -6.9722 |
| Return 1Y (%) | -5.8916 |
| Annualized volatility (%) | 22.6668 |
| Beta vs SPY | 0.7712 |
| Max drawdown (%) | -19.0653 |
| Sharpe (rf=0) | -0.1777 |
| Downside deviation (rf=0, %) | 16.7345 |
| Sortino (rf=0) | -0.2407 |
| Historical VaR 95% (1D, %) | 2.5063 |
| Historical ES 95% (1D, %) | 3.2748 |
| Correlation vs SPY | 0.5251 |
| Tracking error vs SPY (%) | 19.6108 |
| P/E (trailing) | 12.34 |
| P/B | 2.20 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 10.20 |
| Forward P/E (estimate) | 11.31 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 44.79 |
| Return on equity (%) | 18.01 |
| Free cash flow yield (%) | N/A |
| MA50 | 329.1820 |
| Close vs MA50 (%) | -10.6604 |
| MA200 | 323.7390 |
| Close vs MA200 (%) | -9.1583 |
| RSI (14, Wilder) | 25.3981 |
| MACD (12,26) | -8.1763 |
| MACD signal (9) | -6.0792 |
| MACD histogram | -2.0971 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'JPM': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 294.0900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.9085 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -6.5728 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -15.0495 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -6.9722 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -5.8916 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.6668 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.7345 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.2407 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5063 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.2748 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5251 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 19.6108 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7712 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.0653 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.1777 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.3120 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 44.7880 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 18.0130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 12.3369 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 25.3981 -> Oversold momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.0971 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -10.6604 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -9.1583 -> Clearly below the moving-average trend level.

## TAILWINDS

### JPMorgan Chase: Preferred Yields Now Rival Common Stock Earnings Yields
- Summary: Preferred yields match common stock earnings, boosting investor appeal.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxOMkFLMXRxMVVub1lZQTRteVA2LTVUbTZFbHVEN05udU1vWXpkZG9feFJXSEdUdGlCaWNiZnhKbGFJZlhTRU5YR1Q4R2d0eHBpZ1AxSzRQN3N0am5rQzlyTzdUTDF3WFNJSGVPeDhtdlNKWEVoSHhhMHVScXhvQUJONS1NOXpvcTJZUDVJNHIwQXpUNkMwamFnZkpJNVZIbU1sZHZlM0R6WDNEcVNwcENtbA?oc=5>

### Rep. David Taylor Adds To JPMorgan Chase & Position Again, Buying Up To $15,000 Of JPM
- Summary: Rep. David Taylor increased his JPM holdings, signaling confidence in the bank.
- Date: 2026-12-14 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxNVGpaV2gtUkJkM0F5TDNrR3c3UEF1QlRTR2xuenRrdHM0a2NXdFcwRVRvbTZyOEplcmlJRFZXNjB4bm9DQk5NUzNXd3lVWUM0TWF6ajV1dm5OcjVBY0hqXzc0VjJtN1U2dkRYdkxDcmVqNXdSREJucldTTUVxTWpWR21ZSEFyemx1TnN3S0owSnZCSmIyNGRtSlUwT09vYzVmd1FSdkFjOFZ1QTZQQnlPc3V3QXBMT2ZLdnZKWjIxX3N0RUgzZlhMYzczVkcyTk0?oc=5>

### President Trump drops Jamie Dimon from lawsuit against JPMorgan - report (JPM)
- Summary: Trump removes Dimon from lawsuit, potentially easing legal pressure on JPM.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxOMVhZZUV1ek41aElHOHNaRzI2MkM0ZmRhQTgtMkVtRER3OTJPb1g4WTdERWxjTVVsNEpNMmlIREpESWQ0WHM4blJGN05DN0pjYTFWSGEwc2UwNGktMnlXUXRLczViekd1am82X0pjdVZlUVZIN09BYjYwZnNJUlVNX3Y3WHZHZTNYVDhMYnNER0YxRnpVcWU0MHp2Wkd6S1dFbFY3NWxLc2gxWlZfNWNv?oc=5>

## HEADWINDS

### Why is JPMorgan Chase stock sliding today?
- Summary: JPM stock is experiencing a slide today, raising concerns among investors.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQenBVQ205bmVaNFk4T3MtQlB3a1QxQ0IzTVBnT2g5Ty01MTMxZ2E5Ym04WG1ya2NRdHdnVmhNMzUxYThiemJkWGl5RzBCTUJiNDJ2aHl2eWJQazBQelhVTEthbkhSam52bmRwbVJNd2FFRXIxUERhNXdzVF90MkQxeUdLblFBNFJOdkdDVGQyM054MFd3RmNlTnNBdW1GRkhpQmxjTWpB?oc=5>

### JPMorgan Stock Nears a Bear Market After Plunging 19% From Its August High
- Summary: JPM stock fell 19% from its August peak, approaching bear market territory.
- Date: 2026-12-14 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxORHVyNXozczZic2dvVi1ISEdId1ZUbDBxUG1sV2F3cnUzSWstMXJmRVlyQUFPWnFOYzZWWmdrR1FjYVp4VWIta3dWRi0xZ1dHcTctckxrTUpYZER0QVRfbzBHemVOem5CeFRfdXhXajZDMHp6YnJNMzl6cEF3RUI4V3BfdHd4c2VuZkFrVjZtdzZESmFUUnhwM3M4ZUFQdw?oc=5>

### JPMorgan Chase & Co. (JPM) Falls More Steeply Than Broader Market: What Investors Need to Know
- Summary: JPM stock declined more sharply than the broader market, raising concerns among investors.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPSWpHc1BSWFJEcjE0dmxLQzc1N25rYm9FRlVpVGFXeDJ3aVRHblROR281WnBnRUt2dEhVM2E3ZnFPcjdWZU1GZlhjVmRCT09MQ01jOC1yQVB1Rks1TUhTSkE2U01JWlhyM3poZ3ZWR3BUSURoSV9kOTdKWFV6cGQ2eVp1aWp4STlZUi1pMkEtSzBjUlo5WWJJ?oc=5>

### JPMorgan Chase (JPM) Faces New Defamation Claim Over Trump Account Closures
- Summary: JPM faces a defamation lawsuit regarding Trump account closures, potentially impacting reputation and legal costs.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNS05Zd1JEVkhodnRtdmRpekV0RjA1UHpMVk0tdUIxSGxSUmEzWFlIUHhVWVdMMmVSUTl1TnVVbjdEbzZ2Y1diV0hoLThrS0Zvb3RkUkdjZzdocHhRcGRjenYzdzIzR0l0Z2h0cnFhQlFhclA2aGJvZDBiaE41dU44eklkZVdpc29uSjhzTEJBS3Q2bkdEWW9lZ0Q2TXg2WTlRd1E?oc=5>

### JPMorgan’s longtime No. 2 exec to exit with $115M bonus — as bank still seeks successor to Jamie Dimon
- Summary: Key executive departure with large bonus may signal leadership transition challenges and affect stability.
- Date: 2026-12-10 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQOHpDdHRKMHZ3WUZiTVFsZWZxUWJ6Y0xXVTc2anJiM2FGNW16eXZOQkxLTnlhRDBqSnEtdzVWMEUxcVRNT3EwVjFVRUVLLW1hM1FxMVFWUUZyd2RwTFk2NG5qVng5OEtjS2hhVnNtX0l0c25TUngzSHFvb3BaclhsUUJySjh4RFhmWWZEVWpIdWlUZHdOU1Q4?oc=5>

## CATALYSTS

### JPMorgan Chase & Co. (JPM) Declares Series CC Preferred Stock Dividends
- Summary: JPMorgan Chase & Co. (JPM) Declares Series CC Preferred Stock Dividends
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxOQWJxQmZxUHFLY2gxVFRJRi1QR3UxUUdyT3JKZzlaTFlLd1Q1cTIxaGltRTRDN3owOVZSV0pOdVF4R1F3M2QxdThibUFWaXRVcmNMWk12LVRLVDJHck9HSzdpX1dhcjlVb0tYakd5WmRfd0o4ZUdZV3JkMDhFVlVrLWQ3cUtSRmdNTEFLOUlqSzkzbDhOQjBLSlhsbFFueGlLWTJxUS0yTmVOZzRUVXhlTV9YOXFXcmo2V3N1ZURBamh1QmZIVi1n?oc=5>

### JPMorgan (JPM) Stock Could Be A Bargain As Settlement Questions Linger
- Summary: JPM stock seen as bargain amid settlement concerns.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNbGNUUDM4dk9RM1ZkdXh1Rml6Vng0elBzNXlkOHB6XzBWTl9tVVhZcGQyNlJuSjRwSHNIdENDVzk0SEt5RkZtSVFHX0hyeVRQWDlfQVJqZ1NCOHo3RWdRWHBNNGFDYlhramM1X3czeDRNcV94REpKWWxwZ0dzME42MnUxUW9faDZLR20xZzlaMVB5eUs5eXh1NFVUTjBBUQ?oc=5>

### JPMorgan Chase (JPM) Adds Paul Ryan To Board And Risk Committee
- Summary: JPMorgan expands its board and risk committee by adding former U.S. Representative Paul Ryan, signaling a strategic governance move.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxNZk5fLVE0b1Q4bjUyeXNkMFFEay1Ga0JZNy14eHc1WVR1Mk9mcjJlU3hEOWhhOVFSd1Y3d3FUVzBEdUpveEJMblpDa1gydmZObmg1S0QweWpDZmVKWVpGbmR4V0pHb2YwcC1MRnY1dDl6WXVsakRRSlNwT1MzdWw4YkRMZDFQeHJSeFFMaTZicE54Ym9MSU9KWVdhbVU1SDhiTUVKV3ZmX3ppemJCdElaam5aY2tWeUEtQ19IVHdDdUt5MFZhZ2fSAcsBQVVfeXFMTXhmMzJpbnB5UXV1X1ZqV1EyMWNxeGxMQ3ltY0FDRk50N3hXZlJ0eElycTJ4Y2l6eUZrOE5MLTNSQUVhMTZGbE45V1oyTVpoVWVrNTROLUE5NnhWY0llcVBrTGlvaGprRWY0QlNxSkNTVVJrOHVMM2tsdWNHOWJsZE1LSWMxR0hUcmxVamJ1akdYUUc3NVdBN2F0YXZ3SzYtRjAxejIxV1N4MVBfdVN6SE9Db0VMMTFyLXpsaV9WWjBTN2Z6bVlQWktya1U?oc=5>

### JPMorganChase Declares Preferred Stock Dividends
- Summary: JPM declares preferred stock dividends, providing income to shareholders.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQU2pCYVgtZG9udmpMbmlHdFk1ZmlqQTRqaTBEc2psSTdvbU5yUE8xMVZiU3Q4c05JT0dpVmNPeG1rVU1vYU1WQkpBdjVaTVdyTUZ5UnlvVVVhaXB2ZlY0cllvSnJsd0V0cHYxNVpwcG9OVVV5Z0hEa2lraGItamloeEhUaENaTWd4R3pNZWpnNWZvWHdVTlNVX2d6MjkwV3dKc2lQUmZIMUU?oc=5>

### Jamie Dimon: JPMorgan Has “Walked Away From a Lot of Data Center Deals.” Its Bank-Stock Slump Looks Misplaced
- Summary: JPMorgan CEO comments on missed data center deals and market perception.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxPcFRvN3BKV0ZBOEFleE12NlpSM1IwVGpkOU9FcWRIZkpVYVdscnE0cmd2ZndZdWIwYl9TODVhWXZvQWsyMjc3MmEzblVhQTB6ZVhsZFU1Zi1ES0g0Z09UV2tVSDNXcGFnallqaE12SGZuZXlmdHRzcnZrUE5BRlV3Mlo1WUl1RTF2TkRIYm02d3YwN1Z5YmN6S1N0WGJNNzVXX0hqekxfTzlPU3Viam1HdVJzVkowblhmZ0haeC1WdmlIM2NEOVREdVlRbw?oc=5>

## RISKS

### JPMorgan Chase (JPM) Says Fed Likely to Hike Rates Only Once in 2027
- Summary: Fed rate hike forecast may influence long-term strategy.
- Date: 2026-12-11 | Impact: low | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPajRDZVdydmhtUDdCaEZ3NDd0QnY1Q2JTTWhTTVZkMG5ISDZVd08xOXEzV0x4RlhreUMwZGtzWHJMX284TXR6dkNhRy02X3hJd3c3b3BIeWdiNEpUNHlUN21QdFJFY3h3NXplMWVRR2t2VXBhamxXLVNYN0hTZFZzZV9oOXhPSHdwTVhuazM1U1NfYmdVeEpYV2kyNko?oc=5>

### Chase Sets Freedom’s Q1 2027 5% Cash Back Categories
- Summary: Chase introduces new cash back categories for Freedom card.
- Date: 2026-12-15 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNU1JBZ2I0Ri1HRmxNNHJHNl9CQmRfNFlpbnkwWlFCTEl0cC1TWFNEblpRSTJHcWxSUVlTMXZCb29FejREalNXQi1mZE1jUHBLa1V0ZzFjdUNXd2xjeWExd09BT3FQM1FvTGlSY2Q0LUE0X1RobklvUGUzWWRpNDBnNWstRWdsS2Z0OWJlN1BwLUU4MlZ6Mkd0UkR5N3dtaFFiMzM2djZLeXpuWm1pQlhYNDROSEpONDUtT2l1VnZrZw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **JPM** | **12.34** | **2.20** | **N/A** | **10.20** | **771,215,589,376.00 USD** | **-5.89** |
| BAC | 10.55 | 1.13 | N/A | 3.40 | 305,058,250,752.00 USD | -17.89 |
| C | 10.16 | 0.90 | N/A | 8.00 | 172,621,283,328.00 USD | -2.94 |
| WFC | 10.27 | 1.39 | N/A | 0.40 | 219,825,520,640.00 USD | -18.50 |

Peers fetched as_of: 2026-12-15; JPM reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-13
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-15

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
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

- https://news.google.com/rss/articles/CBMisAFBVV95cUxOMkFLMXRxMVVub1lZQTRteVA2LTVUbTZFbHVEN05udU1vWXpkZG9feFJXSEdUdGlCaWNiZnhKbGFJZlhTRU5YR1Q4R2d0eHBpZ1AxSzRQN3N0am5rQzlyTzdUTDF3WFNJSGVPeDhtdlNKWEVoSHhhMHVScXhvQUJONS1NOXpvcTJZUDVJNHIwQXpUNkMwamFnZkpJNVZIbU1sZHZlM0R6WDNEcVNwcENtbA?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxNVGpaV2gtUkJkM0F5TDNrR3c3UEF1QlRTR2xuenRrdHM0a2NXdFcwRVRvbTZyOEplcmlJRFZXNjB4bm9DQk5NUzNXd3lVWUM0TWF6ajV1dm5OcjVBY0hqXzc0VjJtN1U2dkRYdkxDcmVqNXdSREJucldTTUVxTWpWR21ZSEFyemx1TnN3S0owSnZCSmIyNGRtSlUwT09vYzVmd1FSdkFjOFZ1QTZQQnlPc3V3QXBMT2ZLdnZKWjIxX3N0RUgzZlhMYzczVkcyTk0?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxOMVhZZUV1ek41aElHOHNaRzI2MkM0ZmRhQTgtMkVtRER3OTJPb1g4WTdERWxjTVVsNEpNMmlIREpESWQ0WHM4blJGN05DN0pjYTFWSGEwc2UwNGktMnlXUXRLczViekd1am82X0pjdVZlUVZIN09BYjYwZnNJUlVNX3Y3WHZHZTNYVDhMYnNER0YxRnpVcWU0MHp2Wkd6S1dFbFY3NWxLc2gxWlZfNWNv?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQenBVQ205bmVaNFk4T3MtQlB3a1QxQ0IzTVBnT2g5Ty01MTMxZ2E5Ym04WG1ya2NRdHdnVmhNMzUxYThiemJkWGl5RzBCTUJiNDJ2aHl2eWJQazBQelhVTEthbkhSam52bmRwbVJNd2FFRXIxUERhNXdzVF90MkQxeUdLblFBNFJOdkdDVGQyM054MFd3RmNlTnNBdW1GRkhpQmxjTWpB?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxORHVyNXozczZic2dvVi1ISEdId1ZUbDBxUG1sV2F3cnUzSWstMXJmRVlyQUFPWnFOYzZWWmdrR1FjYVp4VWIta3dWRi0xZ1dHcTctckxrTUpYZER0QVRfbzBHemVOem5CeFRfdXhXajZDMHp6YnJNMzl6cEF3RUI4V3BfdHd4c2VuZkFrVjZtdzZESmFUUnhwM3M4ZUFQdw?oc=5
- https://news.google.com/rss/articles/CBMiZ0FVX3lxTFBSUVl2Yi04RzNuZ0FBZXE4eF9IdFBhSDcyUzlnQmpGbFl5aTRTaVpLRkxkeDN4ZlZEenJBVGNQRnhwOEZuSXkzLXNGVnMtckxyX1ZGNEJEbEVjZjk1MzV4VnIweU9sVWs?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPSWpHc1BSWFJEcjE0dmxLQzc1N25rYm9FRlVpVGFXeDJ3aVRHblROR281WnBnRUt2dEhVM2E3ZnFPcjdWZU1GZlhjVmRCT09MQ01jOC1yQVB1Rks1TUhTSkE2U01JWlhyM3poZ3ZWR3BUSURoSV9kOTdKWFV6cGQ2eVp1aWp4STlZUi1pMkEtSzBjUlo5WWJJ?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNS05Zd1JEVkhodnRtdmRpekV0RjA1UHpMVk0tdUIxSGxSUmEzWFlIUHhVWVdMMmVSUTl1TnVVbjdEbzZ2Y1diV0hoLThrS0Zvb3RkUkdjZzdocHhRcGRjenYzdzIzR0l0Z2h0cnFhQlFhclA2aGJvZDBiaE41dU44eklkZVdpc29uSjhzTEJBS3Q2bkdEWW9lZ0Q2TXg2WTlRd1E?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQOHpDdHRKMHZ3WUZiTVFsZWZxUWJ6Y0xXVTc2anJiM2FGNW16eXZOQkxLTnlhRDBqSnEtdzVWMEUxcVRNT3EwVjFVRUVLLW1hM1FxMVFWUUZyd2RwTFk2NG5qVng5OEtjS2hhVnNtX0l0c25TUngzSHFvb3BaclhsUUJySjh4RFhmWWZEVWpIdWlUZHdOU1Q4?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxOQWJxQmZxUHFLY2gxVFRJRi1QR3UxUUdyT3JKZzlaTFlLd1Q1cTIxaGltRTRDN3owOVZSV0pOdVF4R1F3M2QxdThibUFWaXRVcmNMWk12LVRLVDJHck9HSzdpX1dhcjlVb0tYakd5WmRfd0o4ZUdZV3JkMDhFVlVrLWQ3cUtSRmdNTEFLOUlqSzkzbDhOQjBLSlhsbFFueGlLWTJxUS0yTmVOZzRUVXhlTV9YOXFXcmo2V3N1ZURBamh1QmZIVi1n?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNbGNUUDM4dk9RM1ZkdXh1Rml6Vng0elBzNXlkOHB6XzBWTl9tVVhZcGQyNlJuSjRwSHNIdENDVzk0SEt5RkZtSVFHX0hyeVRQWDlfQVJqZ1NCOHo3RWdRWHBNNGFDYlhramM1X3czeDRNcV94REpKWWxwZ0dzME42MnUxUW9faDZLR20xZzlaMVB5eUs5eXh1NFVUTjBBUQ?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNZk5fLVE0b1Q4bjUyeXNkMFFEay1Ga0JZNy14eHc1WVR1Mk9mcjJlU3hEOWhhOVFSd1Y3d3FUVzBEdUpveEJMblpDa1gydmZObmg1S0QweWpDZmVKWVpGbmR4V0pHb2YwcC1MRnY1dDl6WXVsakRRSlNwT1MzdWw4YkRMZDFQeHJSeFFMaTZicE54Ym9MSU9KWVdhbVU1SDhiTUVKV3ZmX3ppemJCdElaam5aY2tWeUEtQ19IVHdDdUt5MFZhZ2fSAcsBQVVfeXFMTXhmMzJpbnB5UXV1X1ZqV1EyMWNxeGxMQ3ltY0FDRk50N3hXZlJ0eElycTJ4Y2l6eUZrOE5MLTNSQUVhMTZGbE45V1oyTVpoVWVrNTROLUE5NnhWY0llcVBrTGlvaGprRWY0QlNxSkNTVVJrOHVMM2tsdWNHOWJsZE1LSWMxR0hUcmxVamJ1akdYUUc3NVdBN2F0YXZ3SzYtRjAxejIxV1N4MVBfdVN6SE9Db0VMMTFyLXpsaV9WWjBTN2Z6bVlQWktya1U?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQU2pCYVgtZG9udmpMbmlHdFk1ZmlqQTRqaTBEc2psSTdvbU5yUE8xMVZiU3Q4c05JT0dpVmNPeG1rVU1vYU1WQkpBdjVaTVdyTUZ5UnlvVVVhaXB2ZlY0cllvSnJsd0V0cHYxNVpwcG9OVVV5Z0hEa2lraGItamloeEhUaENaTWd4R3pNZWpnNWZvWHdVTlNVX2d6MjkwV3dKc2lQUmZIMUU?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxPcFRvN3BKV0ZBOEFleE12NlpSM1IwVGpkOU9FcWRIZkpVYVdscnE0cmd2ZndZdWIwYl9TODVhWXZvQWsyMjc3MmEzblVhQTB6ZVhsZFU1Zi1ES0g0Z09UV2tVSDNXcGFnallqaE12SGZuZXlmdHRzcnZrUE5BRlV3Mlo1WUl1RTF2TkRIYm02d3YwN1Z5YmN6S1N0WGJNNzVXX0hqekxfTzlPU3Viam1HdVJzVkowblhmZ0haeC1WdmlIM2NEOVREdVlRbw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPajRDZVdydmhtUDdCaEZ3NDd0QnY1Q2JTTWhTTVZkMG5ISDZVd08xOXEzV0x4RlhreUMwZGtzWHJMX284TXR6dkNhRy02X3hJd3c3b3BIeWdiNEpUNHlUN21QdFJFY3h3NXplMWVRR2t2VXBhamxXLVNYN0hTZFZzZV9oOXhPSHdwTVhuazM1U1NfYmdVeEpYV2kyNko?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNU1JBZ2I0Ri1HRmxNNHJHNl9CQmRfNFlpbnkwWlFCTEl0cC1TWFNEblpRSTJHcWxSUVlTMXZCb29FejREalNXQi1mZE1jUHBLa1V0ZzFjdUNXd2xjeWExd09BT3FQM1FvTGlSY2Q0LUE0X1RobklvUGUzWWRpNDBnNWstRWdsS2Z0OWJlN1BwLUU4MlZ6Mkd0UkR5N3dtaFFiMzM2djZLeXpuWm1pQlhYNDROSEpONDUtT2l1VnZrZw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
