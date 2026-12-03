# DIS Intelligence Report

- ticker: **DIS**
- Report as_of: **2026-12-02**
- Market data as_of: **2026-12-02**
- Quant sources: https://finance.yahoo.com/quote/DIS/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/DIS/key-statistics/
- AI analysis snapshot as_of: **2026-12-02**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-03T23:53:20.698082+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 2, 'ai': 12, 'unknown': 0, 'irrelevant': 11})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **14** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/DIS** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **10**; {'directional_claim_without_event_type': 5, 'low_uncalibrated_model_confidence': 5}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 15 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 12.0%; oldest publication 2026-11-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 131.3500 |
| Return 1D (%) | 0.2825 |
| Return 1W (%) | 4.5780 |
| Return 1M (%) | 16.1259 |
| Return YTD (%) | 16.3369 |
| Return 1Y (%) | 27.1124 |
| Annualized volatility (%) | 26.5126 |
| Beta vs SPY | 0.5421 |
| Max drawdown (%) | -20.2451 |
| Sharpe (rf=0) | 1.0408 |
| Downside deviation (rf=0, %) | 17.4162 |
| Sortino (rf=0) | 1.5844 |
| Historical VaR 95% (1D, %) | 2.3418 |
| Historical ES 95% (1D, %) | 3.3566 |
| Correlation vs SPY | 0.3071 |
| Tracking error vs SPY (%) | 26.1518 |
| P/E (trailing) | 23.08 |
| P/B | 2.02 |
| EV/EBITDA | 11.98 |
| Revenue growth (%) | 15.50 |
| Forward P/E (estimate) | 15.18 |
| Gross margin (%) | 38.02 |
| Operating margin (%) | 16.57 |
| Return on equity (%) | 9.13 |
| Free cash flow yield (%) | 3.36 |
| MA50 | 113.5560 |
| Close vs MA50 (%) | 15.6698 |
| MA200 | 104.4146 |
| Close vs MA200 (%) | 25.7966 |
| RSI (14, Wilder) | 75.5227 |
| MACD (12,26) | 4.4761 |
| MACD signal (9) | 3.5465 |
| MACD histogram | 0.9296 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'DIS': 294, 'SPY': 294}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 131.3500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.2825 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.5780 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 16.1259 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 16.3369 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 27.1124 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 26.5126 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.4162 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.5844 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.3418 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.3566 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3071 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.1518 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5421 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -20.2451 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0408 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.1770 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 38.0230 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.5650 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.1270 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.3571 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.0817 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 75.5227 -> Overbought momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.9296 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 15.6698 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 25.7966 -> Clearly above the moving-average trend level.

## TAILWINDS

### Walt Disney Stock Climbs 11% On A 6-Day Winning Streak
- Summary: Walt Disney Stock Climbs 11% On A 6-Day Winning Streak
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQSGV6NDkzVXF4akRjSV9GM3FPMTY5TTNrSkR2cHdKb2FlVEdQNkJMLXBLQTZfRzJUS1BMblVOZXBUNExzTFU4VmJ3emJIdGZRaWtrWnhteTVsRlZUaFJ5d04tUF9kOEZNWDR2aVU0X1o2SGlzNFVUVElSSzhUbWVDQ2otWm5yTWxwM3NrZndNWFI0TVJLMFJlaExUVEZJc3NwYkNmRUMtNlc2czlMZHFPbVpfUQ?oc=5>

### DIS Stock Breaks Above $125 For First Time Since 2022: Disney Retail Bulls Are Talking About A ‘Santa Claus Rally’
- Summary: DIS Stock Breaks Above $125 For First Time Since 2022: Disney Retail Bulls Are Talking About A ‘Santa Claus Rally’
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxPby1uRjFTNUhkdFNyQVA0eHVERC1ldE1XMG1qdlYxcHNNUkNaaXZDaGJ1MXB2QWdGeUN2NUVTZUpMNWdFOVZLU0lSQ0JLbWpHSlNMNDRIM1NuT3hfZGl1cG05UlNmVF93QUJka3l3aDlaQmJtOHd2U015SXZjeFdtOXpGVFVhQTg0cWZMVHJNdkpwdnJXblE?oc=5>

### Disney Stock Hits 52-Week High: What's Happening?
- Summary: Disney shares reach a 52‑week peak, indicating strong investor confidence.
- Date: 2026-11-25 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxOOHcyQU1Vd05lbmZJbkJTSEpJcTdGVDN2WDdhQ2I0anBXUU01eEN2RDBjcXhvcmZQY2l6cml0bnFwQWhiTTRnSTdMR0N2aFBJbWo0bmlGcjJPWS16SHB2Rmk0UkktWDEtcTRzOWw3MU01TEZXZnZkSFo3T0lxNjYxUHdwOWFVZGhiQ3EyMUttMzlHUkZGSnpOZW9jWGRuMlE2ckt4dUtGV1pyYjg?oc=5>

### DIS Stock Quote Price and Forecast
- Summary: Provides current price and future outlook for Disney stock.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMiT0FVX3lxTE5DcVFEeFNVVDJxcjFqb0VhYlQ3d2VjZVg2SWU1cGFCMUVnUDN5dEdfaGZEMXlmbDJhSTh2T1ItTlpUVl8yb1BoXzNsMnFEeDA?oc=5>

### Walt Disney continues gains for seven straight sessions
- Summary: Reports Disney shares rising for seven consecutive trading days.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxORzczamQyQmtGX19jc3MxTjYyZDZ2eWd2WFlTQk81a2RSTElpUnZSc1hiMFdaM0R1MmYtdmNtd0tfQVJ6SVZ5NlFLekprcWkwdVlmT284OUFkTkF3LVZMNndzUnBsTmpCZ09MbFd1Q2lNVllEUXRKSVk1RTkyWjl4RklfVkFUb0FzbXdadUROSWpJQVFsaTJRbmtpMl9PUkwxOEdqS2VPQU1FZ1BOYlNHZzRYWlh0SC1GbVE?oc=5>

### Walt Disney vs. Netflix: Netflix Is Growing Faster, but Disney Is Cheaper. Which Stock Wins in 2027?
- Summary: Compares growth and valuation of Disney and Netflix stocks.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxQeDZkNl9oYWZpMTlRZ05SMnE1NWo1aFV5NGVPX1o3OERIckt0Ymh5VFd6TkpaQ2JDWW51T2NDbnJKRnY4UFdYQ0xmU3RqUDRHSF9VWld2VGl3WDk1SmNrdUM3d2pEUFNxUVl2VUJnMkpYLTBrcFJTU3M2dElnT3FsTS14MVhFRVIzTE5SOUh6Qy1vMmI1Yk40MDlnY3FObjZ5ZVkxcG5wWHpzSURjOVd0MGhmUlN0NWZPUlhpMV9NdUo4NDN1TEdmRjFrZlpxZWkxSHoyM0xzSTBDZlJqZzhLdmFn?oc=5>

### Disney Climbs 15.2% Year to Date: Should You Hold the Stock Now?
- Summary: Highlights Disney's year-to-date gain and poses a holding question.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMi4AFBVV95cUxNUkZVbG9yUXNISDJUX1NBSzRUbmEtUTdoWmtDcEpHT3VGbF95VmoyU0x6NDU5ZDJ4VndOZU9HbXFjSXRaR0RwU3FYZ3pBSjNGZUlQWGVjY2FPU3Z1eVM5dkhHNHlwa0NiS3BHejNVWmNnS1B1dzlsMVZveW1ySVFDdjVuMXFiS3UyV1lDTHVMenh0UjF1SWotNFBHOFFnWWMyZW42R0pLcW9sckVROFVzT01TX0oyWHd3dzVGRmk2aG92Zy1PU29vTHZ5Q28tM0JBQ2Z1dl8yZEdxMTdVMUdSTw?oc=5>

### Disney Stock Just Hit a 4-Year High, But I Like This Stock Better Instead
- Summary: Notes Disney shares reaching a four-year peak and personal preference.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQWG1MYXVhbDNxaTdYMlVvWjJsOVIyRzI0MThSRGV1RFp6RWp4WHZzcVJtNXdTSkdkdmFYTklRUmd1MlBseTY2OUdGSVhBX1lrN0NXVUg0VmhmY2VQcGMzNXUtWGQ2anNrXzZ6UHI5YVFxQTM0ai1tMHM4VFRYUDZDV0h2Rm5Vd0RQc2N4dVNaVndldw?oc=5>

## HEADWINDS

### Court blocks FCC move on ABC licenses in free speech ruling for Disney (DIS:NYSE)
- Summary: Court blocks FCC action on ABC licenses, a regulatory setback for Disney.
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxOR09HOHFJR3lVYWxYM2puRVptUzBnNDJKNXltaEdhZHBZLTYwNk5CNDlRU0d5VzZ5d2tYMTJPRjk0SDNnck03U3RWRmFJdlBRa0RTZjFfU2FxQ09sdkU1YUZMb3hIdjdpb1U5Q0d6ZzFJNUl0VVA4ZGdPd3dLcHBIRHFLeklsVFZISkJEREU2MWlQZ2s0cWlJbTEtS0lRekFzdTJYTzVxMW91ZkRk?oc=5>

## CATALYSTS

### Disney: Even After Its 26% Rally, I Am Still Calling It A Strong Buy (NYSE:DIS)
- Summary: Analyst maintains strong buy rating after rally.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQNVFmdkRSTXNKTzltTGNrZ3J5Q0tLWmdBbjVvSXRuM1A4TWswV09qR0M5QXNMdUtPakFfNFdiNnZ1QTMyRUdaY1FvXzRtLUMtTW9BMFBfQzJvT0tha2Z6UTQ1Ymd0WUlGZE93YmJxLUdreHZsTHJKR2xjSXhvWlJHcGdTaHNFVTVhSmEwTmtJVnA5aTUtMS1WNml4aXpnU2tYakU4VlJTdHRGUFBBUmtHZGZnNHM?oc=5>

### Dividend Increase Might Change The Case For Investing In Disney (DIS)
- Summary: Disney may raise its dividend, potentially boosting investor appeal.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxQdjdXWmF4UzNCRFk3V25OeFVpOThmWTNTV2dSblQ1WkpGcjJ3WHRKUmNSUFZrMlNrdU5EdUM0a0RfRzk4ZzBsRHFOXzRFWjhUQnA5S2QzZW9uLVZ3RkdCc1FWUHVQdWVqTVExaFZNMHNUQTFUd3U4WG4wOHlLUmR0ajBVZmxkRWZ3eElIWVhvYTdMdjhoazVqdGRXMmNfNDRyOHNpSHZVR0FPNnkzZmZpYmNVdU12b1BFQ3NLVlNEcERPUQ?oc=5>

### Walt Disney (NYSE:DIS) Hits New 1-Year High - Should You Buy?
- Summary: Disney shares reach new 1-year high, prompting buy considerations.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxPaUJaUlcyOHpJUUp5ZGdlNTRBM0p1YTZ3VkR1V3ZZWFpQWXR0dDlvSVlTWTlZTXQ5YVRwbkxPZ0N1VTh1Ry0welRid29YcUliSUhYSDF4TTgyM1pqbjJVaTl0WmMxQjlPODdoWFBwR2t0dUNwd3M4SHN5Wnh2UE1nVWZVYjlXcDdwTURMTmhWZG5LdktVSkdMSVl4TTVJMlV1enhBQzItVkhFVGY0aGgzdTBQUmFxYUU?oc=5>

### Walt Disney (DIS) Could Be 4% Undervalued On Its FCC Court Win
- Summary: Disney may be undervalued by 4% following its FCC court victory, suggesting a potential upside.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQUnBJazEtcUQxVm10Y3VncXFpUks3SmNyTUJ0a09rRG9pRG1fVVlfMU5NYlJkc29FTjNVV3hxWG5laUlzbmhLV0FIRjI1SG11cWxpd0JqNDJ6NlZZdWlkY2VGTk44YU5uRDducTdWRWhZazhLcUF4UTZLQThfN1ZqY3pjX2xrZ2M3WGlpOHRkMnJpOEp6eWU4bUtVTkM1NXlZU2Q5RU0tSjNJRk1VSjRfaHFQbVVXWUFwX1pjNWpELTbSAcYBQVVfeXFMUHNSYjREMGFHOFhqZHZ4T0s4bkZKazJBWlh5SDc1ZUh1ZXdXc0I3amkwa3FyT2dzVTRubXZOc2lfVVpqRmp3NUNqaVowS1hoUmxXaDRFN0dyWGt0eGNEU3BJYVV4UUpJNHM0TTl4cS0xRFdMTDd4SlRpdFpBdmxTLWd5eE1zRDhmZjN4X3o4b1pMWm9iRWl5S3gzSGc1dE9YOVVwUDVUX0x0Rmt4cE82VW5Rc1pLUThLbjIxWW1mVjdRbDduYkd3?oc=5>

## RISKS

### Brent Woodford exercised Disney (DIS) options at $111.58 a share and sold 2,400 shares on each of two days.
- Summary: Executive option exercise and sale of shares could signal insider confidence or liquidity needs.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQWDBWMmRCdlNraW1KQ01Xd05sTVJOV1pTWlJYQS13NS1OS1JHSVdScFl4bE9oUXFybE91OEdGOHM2d2ZvMnRZWXJSdUtrMDVqU1l1REJZZl9HNVkybF9QTjQ1bG1BTTkyNkRNbXkzRWN2QTlkYU5CcWZ3UG1uaTZvRnR2SXE1Z3k4Q2JhQlkzLXVzSkUzZjdDODlzcGt0aG40YTZVNmNOSXZFbGs?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **DIS** | **23.08** | **2.02** | **11.98** | **15.50** | **221,958,455,296.00 USD** | **27.11** |
| NFLX | 17.28 | 8.38 | 16.07 | 11.80 | 245,476,163,584.00 USD | -44.95 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| PSKY | N/A | 0.93 | 7.95 | 0.90 | 10,992,190,464.00 USD | N/A |

Peers fetched as_of: 2026-12-02; DIS reuses existing data (market data as_of: 2026-12-02); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-02

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-17
- Revenue (latest available single quarter): 25,248,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 2,638,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1744489/000174448926000066/dis-20261003.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiswFBVV95cUxQSGV6NDkzVXF4akRjSV9GM3FPMTY5TTNrSkR2cHdKb2FlVEdQNkJMLXBLQTZfRzJUS1BMblVOZXBUNExzTFU4VmJ3emJIdGZRaWtrWnhteTVsRlZUaFJ5d04tUF9kOEZNWDR2aVU0X1o2SGlzNFVUVElSSzhUbWVDQ2otWm5yTWxwM3NrZndNWFI0TVJLMFJlaExUVEZJc3NwYkNmRUMtNlc2czlMZHFPbVpfUQ?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPby1uRjFTNUhkdFNyQVA0eHVERC1ldE1XMG1qdlYxcHNNUkNaaXZDaGJ1MXB2QWdGeUN2NUVTZUpMNWdFOVZLU0lSQ0JLbWpHSlNMNDRIM1NuT3hfZGl1cG05UlNmVF93QUJka3l3aDlaQmJtOHd2U015SXZjeFdtOXpGVFVhQTg0cWZMVHJNdkpwdnJXblE?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxOOHcyQU1Vd05lbmZJbkJTSEpJcTdGVDN2WDdhQ2I0anBXUU01eEN2RDBjcXhvcmZQY2l6cml0bnFwQWhiTTRnSTdMR0N2aFBJbWo0bmlGcjJPWS16SHB2Rmk0UkktWDEtcTRzOWw3MU01TEZXZnZkSFo3T0lxNjYxUHdwOWFVZGhiQ3EyMUttMzlHUkZGSnpOZW9jWGRuMlE2ckt4dUtGV1pyYjg?oc=5
- https://news.google.com/rss/articles/CBMiT0FVX3lxTE5DcVFEeFNVVDJxcjFqb0VhYlQ3d2VjZVg2SWU1cGFCMUVnUDN5dEdfaGZEMXlmbDJhSTh2T1ItTlpUVl8yb1BoXzNsMnFEeDA?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxORzczamQyQmtGX19jc3MxTjYyZDZ2eWd2WFlTQk81a2RSTElpUnZSc1hiMFdaM0R1MmYtdmNtd0tfQVJ6SVZ5NlFLekprcWkwdVlmT284OUFkTkF3LVZMNndzUnBsTmpCZ09MbFd1Q2lNVllEUXRKSVk1RTkyWjl4RklfVkFUb0FzbXdadUROSWpJQVFsaTJRbmtpMl9PUkwxOEdqS2VPQU1FZ1BOYlNHZzRYWlh0SC1GbVE?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxQeDZkNl9oYWZpMTlRZ05SMnE1NWo1aFV5NGVPX1o3OERIckt0Ymh5VFd6TkpaQ2JDWW51T2NDbnJKRnY4UFdYQ0xmU3RqUDRHSF9VWld2VGl3WDk1SmNrdUM3d2pEUFNxUVl2VUJnMkpYLTBrcFJTU3M2dElnT3FsTS14MVhFRVIzTE5SOUh6Qy1vMmI1Yk40MDlnY3FObjZ5ZVkxcG5wWHpzSURjOVd0MGhmUlN0NWZPUlhpMV9NdUo4NDN1TEdmRjFrZlpxZWkxSHoyM0xzSTBDZlJqZzhLdmFn?oc=5
- https://news.google.com/rss/articles/CBMi4AFBVV95cUxNUkZVbG9yUXNISDJUX1NBSzRUbmEtUTdoWmtDcEpHT3VGbF95VmoyU0x6NDU5ZDJ4VndOZU9HbXFjSXRaR0RwU3FYZ3pBSjNGZUlQWGVjY2FPU3Z1eVM5dkhHNHlwa0NiS3BHejNVWmNnS1B1dzlsMVZveW1ySVFDdjVuMXFiS3UyV1lDTHVMenh0UjF1SWotNFBHOFFnWWMyZW42R0pLcW9sckVROFVzT01TX0oyWHd3dzVGRmk2aG92Zy1PU29vTHZ5Q28tM0JBQ2Z1dl8yZEdxMTdVMUdSTw?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQWG1MYXVhbDNxaTdYMlVvWjJsOVIyRzI0MThSRGV1RFp6RWp4WHZzcVJtNXdTSkdkdmFYTklRUmd1MlBseTY2OUdGSVhBX1lrN0NXVUg0VmhmY2VQcGMzNXUtWGQ2anNrXzZ6UHI5YVFxQTM0ai1tMHM4VFRYUDZDV0h2Rm5Vd0RQc2N4dVNaVndldw?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOR09HOHFJR3lVYWxYM2puRVptUzBnNDJKNXltaEdhZHBZLTYwNk5CNDlRU0d5VzZ5d2tYMTJPRjk0SDNnck03U3RWRmFJdlBRa0RTZjFfU2FxQ09sdkU1YUZMb3hIdjdpb1U5Q0d6ZzFJNUl0VVA4ZGdPd3dLcHBIRHFLeklsVFZISkJEREU2MWlQZ2s0cWlJbTEtS0lRekFzdTJYTzVxMW91ZkRk?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQNVFmdkRSTXNKTzltTGNrZ3J5Q0tLWmdBbjVvSXRuM1A4TWswV09qR0M5QXNMdUtPakFfNFdiNnZ1QTMyRUdaY1FvXzRtLUMtTW9BMFBfQzJvT0tha2Z6UTQ1Ymd0WUlGZE93YmJxLUdreHZsTHJKR2xjSXhvWlJHcGdTaHNFVTVhSmEwTmtJVnA5aTUtMS1WNml4aXpnU2tYakU4VlJTdHRGUFBBUmtHZGZnNHM?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxQdjdXWmF4UzNCRFk3V25OeFVpOThmWTNTV2dSblQ1WkpGcjJ3WHRKUmNSUFZrMlNrdU5EdUM0a0RfRzk4ZzBsRHFOXzRFWjhUQnA5S2QzZW9uLVZ3RkdCc1FWUHVQdWVqTVExaFZNMHNUQTFUd3U4WG4wOHlLUmR0ajBVZmxkRWZ3eElIWVhvYTdMdjhoazVqdGRXMmNfNDRyOHNpSHZVR0FPNnkzZmZpYmNVdU12b1BFQ3NLVlNEcERPUQ?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxPaUJaUlcyOHpJUUp5ZGdlNTRBM0p1YTZ3VkR1V3ZZWFpQWXR0dDlvSVlTWTlZTXQ5YVRwbkxPZ0N1VTh1Ry0welRid29YcUliSUhYSDF4TTgyM1pqbjJVaTl0WmMxQjlPODdoWFBwR2t0dUNwd3M4SHN5Wnh2UE1nVWZVYjlXcDdwTURMTmhWZG5LdktVSkdMSVl4TTVJMlV1enhBQzItVkhFVGY0aGgzdTBQUmFxYUU?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQUnBJazEtcUQxVm10Y3VncXFpUks3SmNyTUJ0a09rRG9pRG1fVVlfMU5NYlJkc29FTjNVV3hxWG5laUlzbmhLV0FIRjI1SG11cWxpd0JqNDJ6NlZZdWlkY2VGTk44YU5uRDducTdWRWhZazhLcUF4UTZLQThfN1ZqY3pjX2xrZ2M3WGlpOHRkMnJpOEp6eWU4bUtVTkM1NXlZU2Q5RU0tSjNJRk1VSjRfaHFQbVVXWUFwX1pjNWpELTbSAcYBQVVfeXFMUHNSYjREMGFHOFhqZHZ4T0s4bkZKazJBWlh5SDc1ZUh1ZXdXc0I3amkwa3FyT2dzVTRubXZOc2lfVVpqRmp3NUNqaVowS1hoUmxXaDRFN0dyWGt0eGNEU3BJYVV4UUpJNHM0TTl4cS0xRFdMTDd4SlRpdFpBdmxTLWd5eE1zRDhmZjN4X3o4b1pMWm9iRWl5S3gzSGc1dE9YOVVwUDVUX0x0Rmt4cE82VW5Rc1pLUThLbjIxWW1mVjdRbDduYkd3?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQWDBWMmRCdlNraW1KQ01Xd05sTVJOV1pTWlJYQS13NS1OS1JHSVdScFl4bE9oUXFybE91OEdGOHM2d2ZvMnRZWXJSdUtrMDVqU1l1REJZZl9HNVkybF9QTjQ1bG1BTTkyNkRNbXkzRWN2QTlkYU5CcWZ3UG1uaTZvRnR2SXE1Z3k4Q2JhQlkzLXVzSkUzZjdDODlzcGt0aG40YTZVNmNOSXZFbGs?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
