# V Intelligence Report

- ticker: **V**
- Report as_of: **2026-12-28**
- Market data as_of: **2026-12-28**
- Quant sources: https://finance.yahoo.com/quote/V/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/V/key-statistics/
- AI analysis snapshot as_of: **2026-12-28**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-29T06:00:58.846741+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 16, 'rule': 3, 'ai': 7, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261228T044133Z-a31ac896/V** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 16 unique headlines; 10 named publishers; 0 exact duplicates; 16 HTTPS source links; largest publisher share 12.5%; oldest publication 2026-12-21

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 447.0800 |
| Return 1D (%) | -0.0738 |
| Return 1W (%) | 3.3233 |
| Return 1M (%) | 4.0786 |
| Return YTD (%) | 28.4814 |
| Return 1Y (%) | 26.9288 |
| Annualized volatility (%) | 22.9145 |
| Beta vs SPY | 0.3416 |
| Max drawdown (%) | -17.1805 |
| Sharpe (rf=0) | 1.1678 |
| Downside deviation (rf=0, %) | 14.7819 |
| Sortino (rf=0) | 1.8103 |
| Historical VaR 95% (1D, %) | 1.9972 |
| Historical ES 95% (1D, %) | 3.0086 |
| Correlation vs SPY | 0.2368 |
| Tracking error vs SPY (%) | 24.5962 |
| P/E (trailing) | 36.29 |
| P/B | 23.33 |
| EV/EBITDA | 26.01 |
| Revenue growth (%) | 13.20 |
| Forward P/E (estimate) | 26.10 |
| Gross margin (%) | 97.68 |
| Operating margin (%) | 66.31 |
| Return on equity (%) | 63.51 |
| Free cash flow yield (%) | 2.52 |
| MA50 | 421.7845 |
| Close vs MA50 (%) | 5.9973 |
| MA200 | 361.5812 |
| Close vs MA200 (%) | 23.6458 |
| RSI (14, Wilder) | 66.2709 |
| MACD (12,26) | 6.2074 |
| MACD signal (9) | 4.8639 |
| MACD histogram | 1.3435 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'V': 311, 'SPY': 311}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 447.0800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.0738 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.3233 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 4.0786 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 28.4814 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 26.9288 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.9145 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.7819 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.8103 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.9972 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.0086 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2368 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.5962 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3416 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -17.1805 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1678 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 26.0953 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.6780 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.3070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 63.5070 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.5175 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 36.2890 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 66.2709 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.3435 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 5.9973 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 23.6458 -> Clearly above the moving-average trend level.

## TAILWINDS

### Visa Stock Hits Record High: What's Driving the Rally?
- Summary: Visa Stock Hits Record High: What's Driving the Rally?
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQNTZyeFpoUlpyMTQ1ejBMT3JlRTJqWDVYN3Nwa2xFc0JSS3pqdnF1aGQ3UnM4MGFFWEJRaTFfUjBsRHZXeUNkRERLS2JucUVXNUJlMEc4VWxUbkFpY1ZoTURCNWlqY0o3MF8yaF9wUHd0RVRtS3RpZkhnd3J2enpzOVZQRUhYZ21IZ3BvZXNIWU1GY0tvMFFha0VRRHdaTkt0cTJoWmxsSmY1MWRrdzdwWFpR?oc=5>

### Visa Stock (V) Gains 1.5% as 2026 U.S. Holiday Spending Grows 5% on 9.8% Online Sales Jump
- Summary: Visa Stock (V) Gains 1.5% as 2026 U.S. Holiday Spending Grows 5% on 9.8% Online Sales Jump
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQbGZLZHFDZzI0MktMUmRJTGtWbWdWcGxac1hlX1B0czBSZnRUNnQ3SUhVU05uNGVMNWh3TTgtcFB6SG1jalJsREZKQUhONjdzbXIydEtnTks3UEdNUjdVV1hxZEhzV2dZS0hRVEI1b1ZOaU00eWUxcnFDMWxOMDcxanJZQ2dHRlQ1VlFKbHdfak13NTd1SUJSOFh1dFpZTEsya1VOOGJpZHZzcXVybUg2clc3cEQ?oc=5>

### Visa, Shopify Hit New Highs As Holiday Spending Picks Up
- Summary: Holiday spending lifts Visa and Shopify to new highs.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxNdWVhY0VIVGcwbG0wVEdBS09pejk3MDM3Y1ZzRkZUZXlFbXZ3Sm1yb0didE5qa2pVNGxFM05iOW81V0prVHFuZktIdXlqQndKaHFFbVM2bkl1X09Ra1VrakZrVDBURGd3TzBIUXUzUkhMREFrTEFIV2ZrNERVQkZjV3NUeFlJSEVxcE5jeG1jeno5Z0dybDRJSXBzS013eWk2SHRBOEFoa1pCbVU?oc=5>

### Visa (V) Stock May Be Fully Priced On Fresh AI Commerce News
- Summary: Visa’s stock could be fully priced on new AI commerce developments, suggesting strong upside potential.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxPdlExNFNONG1wUW9GdFM1ZWxFM1pQNkVSY2RBbVBKYVBNOFR2MENWUGloNmI4T2V4UU9pUWRJSUpHampqU2RRVDBlVXU1S1NHbUlvdnRRbm5UWTc5QkJndUxqREhfaTBFQWpvSmNHYUU0OTNNRG1ILURCM0xZOU12S3hZVDlEcE1DSDB4Tk9MV1U?oc=5>

### Visa: Holiday Cheer With A Side Of Sticker Shock (NYSE:V)
- Summary: Holiday spending boosts Visa, though sticker shock may temper growth.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQdzZyTlRfR3J0ZG11cDBHUVZBUGgyVW5samJPWFVaTnY0cVQ3U1QtTWVVS2lqLWE0ZjZ0RURMSzlSdzVCYVdlRXFPeFhlS0dPTEkxNlNnczJhak1NSlJXLTUtVFhJNk1FM20zem8zVzF5QVYzU3VTbDNueHdFVHFTYjdYT2RzNG1WQ1dzLWFKNkVRQQ?oc=5>

### QUICK SPARK: Visa Stock Hits Record Highs, Heads For Best Quarter Vs. S&P 500 Since 2008
- Summary: Visa’s stock surges to record highs, outperforming S&P 500, signaling strong market confidence.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxNN2R3MC1hZzVOdEkyeEVZSkhqdUxwNV9sMmxfd0VSa1k4eHpYUFZlaTNFWW1YaDJQUk5PTnhmMTNETlNMbGdrdUwzelRVWlpvbnU0QTNZMTVaWTEwbGFiTUZyUjFHTjl4TlJHUTMzODJCbHIxVGZTc2NKQkZzLXlHTW5fT21jUVpDWmUwQVFqbC12NVFIalJRR0lQT19JZzM5aHR4TlBSS0NrN1Z6VmJYSnA1dng?oc=5>

## HEADWINDS

### Tech Stocks Slide As Washington Seeks Tighter Grip On Chip Exports; Shopify, Visa Near Buy Points
- Summary: Visa stock near buy points amid tech slide, reflecting potential downside pressure.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQRlJRNk9UbElDbXBWbVp6bmJPYXNhQVpkanVnS0lWX1dnaU9ucXZpUWxsTS1oT1pudWd5V1hCekdNMC1vUm1ZdlZjbHJWZHpnNi0xOHRxUTlmVGJjbWg3MW42R1cyMlg4UjU1czRzSHlLNVQzUGxnMzdDdUt3M0JBckQwVjJzd3BSVEg1WkVwd0VrZVIyRU5Yd0hLTzFqMTRIU0lQd2F3?oc=5>

## CATALYSTS

### Visa (V) Renews PriceSmart Deal But Is The Stock Already Fully Valued
- Summary: Visa (V) Renews PriceSmart Deal But Is The Stock Already Fully Valued
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxQZ1h2Yy1FeVVGS2ZVc2NlOFdLUkMxVVNZQ2JkOG8tbEh6ME02VXAtdFNyVEJqTFB6enpMTVBZbXo1TmZxYzRjRjNRMWpfR0hxeU82b1JnRkh0UW5WUE5HbHZ6OWYzN0xyU05Id2ZBb2lGdnNXSnRpMzd4dkV5VE5kMkdQRkxrUXRva1p1eXJ5ZTZQUTN5TndCUjNRN1Bna1h2QTBVaUtSQU9Ob0tFQ0NweVhrcWk5cFRGX2MydTh5cE1nX2JLSE5JX0hTSEPSAdIBQVVfeXFMTXYxYkcwVng5bnc0MHhndTRrVHFmbTVIWU51SkRQVS1Henl1VmhHTXA3MXNPWWRZd3F3NTZzeXJXaDloQVlwVjFPZm1hZ0NYd3BxS0g3TmhPTzd4a1FKampLN3pvR0ZnVmw3UHUyVlVoQVYxQVQ2dWlwZC1pY1JKYXBYalU4eHcwbEVHQ3lkQXFLWjJfSGs4VVJ6N3BQakdadjlyRFg3QTdBOVlVUEFnZHlxLWFGTmNrM3UwUUdIX0p3OFlHUGkyWk9yZkhKZ3A4dVZ3?oc=5>

### Visa and Mastercard Stocks Just Hit Records in a Quarter When the S&P 500 Is Down
- Summary: Visa and Mastercard reached record highs during a quarter despite a falling S&P 500, indicating strong performance.
- Date: 2026-12-25 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxPUWQxR0Zuc0ZlYXVhSURMRlNieGhVTWRFNVQyOVMyanM1Z1RzY25halhZdmFHLWRtTW5icjgxZGxkRElEYWNITV9MaHZyYWtzdF9uenlVb0JDUHE1ZGtoa1Q2RS10SHR5UTRZb1Y5RWNJLXR2MmUwT1prZzdxUlM2eGoyNXJaTnQxNy0xSkxGTGtkbXFURzlVY1NaelhsR0xEdTVLZkdUcTl6Mk5pWTRrY3ROYlZmZDJqTGh3MDlkaFVwUQ?oc=5>

### Visa (V) Stock Could Be 8% Below Fair Value As Data Centre And BioCatch Deal Land
- Summary: Data center and BioCatch partnership may boost value, but current price is below fair value.
- Date: 2026-12-25 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxQVjlNa01HbERmOUttOWRXQzUwWUVORkVrTEZ3S2l6dEpPQWRuUDAyWURRTXoydUw1Qkw3b2M1QnpnLW4tUTB0dWlRRmQwX2hvLWhtQy1UbUVRVG4tLXRmY0lRNmUzVnI5SlU5bk1USEs1eE1zZENxNjN0R3VPSWZfZTgzd1VXeUMzMm10OVYtQmpqMVJrMC1TZTlheXZ1X210a2hmb1RBa0pGazVmUjhYNGJtczJyQmpSV1VMWWNVekpsNEx2Vkt6M1YzONIB0AFBVV95cUxNUmw3aUhza3dVeUQ2RkFOZ2NFa2k2dnVaak9NYWg0T0I0eUJHUVUweHFwZnhKZDhmSXBtMk1renVwYUZEQS11eGpGTXdYZ0k5cVl4SXp1TTk3azJuOHA2dFI5ZV91dE5mNXpWbDNpUVQzQVhlS1dsd0pqcGZRaGJTeXotQkpJWk02NzNacXVITy13NW9KMUZmcks2RUNFSkZYcGRtMWVyMlF4TW1BTzBhU0VUOUlUN0FBSzBiLUZjcFhpcmZnMzg2TnUyVDQ4QnUz?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **V** | **36.29** | **23.33** | **26.01** | **13.20** | **833,490,845,696.00 USD** | **26.93** |
| MA | 35.69 | 88.08 | 26.39 | 14.00 | 594,150,817,792.00 USD | 18.43 |
| PYPL | 10.84 | 2.44 | 7.85 | 2.00 | 47,189,700,608.00 USD | -4.20 |
| AXP | 17.29 | 5.75 | N/A | 11.30 | 205,765,574,656.00 USD | -18.56 |

Peers fetched as_of: 2026-12-28; V reuses existing data (market data as_of: 2026-12-28); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-01-26 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-28

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-05
- Revenue (latest available single quarter): 5,840,000,000.00 USD; period 2019-04-01/2019-06-30; fiscal year/reporting period 2019/Q3
- Net income (latest available single quarter): 5,628,000,000.00 USD; period 2026-04-01/2026-06-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1403161/000140316126000134/v-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMisgFBVV95cUxQNTZyeFpoUlpyMTQ1ejBMT3JlRTJqWDVYN3Nwa2xFc0JSS3pqdnF1aGQ3UnM4MGFFWEJRaTFfUjBsRHZXeUNkRERLS2JucUVXNUJlMEc4VWxUbkFpY1ZoTURCNWlqY0o3MF8yaF9wUHd0RVRtS3RpZkhnd3J2enpzOVZQRUhYZ21IZ3BvZXNIWU1GY0tvMFFha0VRRHdaTkt0cTJoWmxsSmY1MWRrdzdwWFpR?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQbGZLZHFDZzI0MktMUmRJTGtWbWdWcGxac1hlX1B0czBSZnRUNnQ3SUhVU05uNGVMNWh3TTgtcFB6SG1jalJsREZKQUhONjdzbXIydEtnTks3UEdNUjdVV1hxZEhzV2dZS0hRVEI1b1ZOaU00eWUxcnFDMWxOMDcxanJZQ2dHRlQ1VlFKbHdfak13NTd1SUJSOFh1dFpZTEsya1VOOGJpZHZzcXVybUg2clc3cEQ?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxNdWVhY0VIVGcwbG0wVEdBS09pejk3MDM3Y1ZzRkZUZXlFbXZ3Sm1yb0didE5qa2pVNGxFM05iOW81V0prVHFuZktIdXlqQndKaHFFbVM2bkl1X09Ra1VrakZrVDBURGd3TzBIUXUzUkhMREFrTEFIV2ZrNERVQkZjV3NUeFlJSEVxcE5jeG1jeno5Z0dybDRJSXBzS013eWk2SHRBOEFoa1pCbVU?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPdlExNFNONG1wUW9GdFM1ZWxFM1pQNkVSY2RBbVBKYVBNOFR2MENWUGloNmI4T2V4UU9pUWRJSUpHampqU2RRVDBlVXU1S1NHbUlvdnRRbm5UWTc5QkJndUxqREhfaTBFQWpvSmNHYUU0OTNNRG1ILURCM0xZOU12S3hZVDlEcE1DSDB4Tk9MV1U?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQdzZyTlRfR3J0ZG11cDBHUVZBUGgyVW5samJPWFVaTnY0cVQ3U1QtTWVVS2lqLWE0ZjZ0RURMSzlSdzVCYVdlRXFPeFhlS0dPTEkxNlNnczJhak1NSlJXLTUtVFhJNk1FM20zem8zVzF5QVYzU3VTbDNueHdFVHFTYjdYT2RzNG1WQ1dzLWFKNkVRQQ?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxNN2R3MC1hZzVOdEkyeEVZSkhqdUxwNV9sMmxfd0VSa1k4eHpYUFZlaTNFWW1YaDJQUk5PTnhmMTNETlNMbGdrdUwzelRVWlpvbnU0QTNZMTVaWTEwbGFiTUZyUjFHTjl4TlJHUTMzODJCbHIxVGZTc2NKQkZzLXlHTW5fT21jUVpDWmUwQVFqbC12NVFIalJRR0lQT19JZzM5aHR4TlBSS0NrN1Z6VmJYSnA1dng?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQRlJRNk9UbElDbXBWbVp6bmJPYXNhQVpkanVnS0lWX1dnaU9ucXZpUWxsTS1oT1pudWd5V1hCekdNMC1vUm1ZdlZjbHJWZHpnNi0xOHRxUTlmVGJjbWg3MW42R1cyMlg4UjU1czRzSHlLNVQzUGxnMzdDdUt3M0JBckQwVjJzd3BSVEg1WkVwd0VrZVIyRU5Yd0hLTzFqMTRIU0lQd2F3?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxQZ1h2Yy1FeVVGS2ZVc2NlOFdLUkMxVVNZQ2JkOG8tbEh6ME02VXAtdFNyVEJqTFB6enpMTVBZbXo1TmZxYzRjRjNRMWpfR0hxeU82b1JnRkh0UW5WUE5HbHZ6OWYzN0xyU05Id2ZBb2lGdnNXSnRpMzd4dkV5VE5kMkdQRkxrUXRva1p1eXJ5ZTZQUTN5TndCUjNRN1Bna1h2QTBVaUtSQU9Ob0tFQ0NweVhrcWk5cFRGX2MydTh5cE1nX2JLSE5JX0hTSEPSAdIBQVVfeXFMTXYxYkcwVng5bnc0MHhndTRrVHFmbTVIWU51SkRQVS1Henl1VmhHTXA3MXNPWWRZd3F3NTZzeXJXaDloQVlwVjFPZm1hZ0NYd3BxS0g3TmhPTzd4a1FKampLN3pvR0ZnVmw3UHUyVlVoQVYxQVQ2dWlwZC1pY1JKYXBYalU4eHcwbEVHQ3lkQXFLWjJfSGs4VVJ6N3BQakdadjlyRFg3QTdBOVlVUEFnZHlxLWFGTmNrM3UwUUdIX0p3OFlHUGkyWk9yZkhKZ3A4dVZ3?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxPUWQxR0Zuc0ZlYXVhSURMRlNieGhVTWRFNVQyOVMyanM1Z1RzY25halhZdmFHLWRtTW5icjgxZGxkRElEYWNITV9MaHZyYWtzdF9uenlVb0JDUHE1ZGtoa1Q2RS10SHR5UTRZb1Y5RWNJLXR2MmUwT1prZzdxUlM2eGoyNXJaTnQxNy0xSkxGTGtkbXFURzlVY1NaelhsR0xEdTVLZkdUcTl6Mk5pWTRrY3ROYlZmZDJqTGh3MDlkaFVwUQ?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxQVjlNa01HbERmOUttOWRXQzUwWUVORkVrTEZ3S2l6dEpPQWRuUDAyWURRTXoydUw1Qkw3b2M1QnpnLW4tUTB0dWlRRmQwX2hvLWhtQy1UbUVRVG4tLXRmY0lRNmUzVnI5SlU5bk1USEs1eE1zZENxNjN0R3VPSWZfZTgzd1VXeUMzMm10OVYtQmpqMVJrMC1TZTlheXZ1X210a2hmb1RBa0pGazVmUjhYNGJtczJyQmpSV1VMWWNVekpsNEx2Vkt6M1YzONIB0AFBVV95cUxNUmw3aUhza3dVeUQ2RkFOZ2NFa2k2dnVaak9NYWg0T0I0eUJHUVUweHFwZnhKZDhmSXBtMk1renVwYUZEQS11eGpGTXdYZ0k5cVl4SXp1TTk3azJuOHA2dFI5ZV91dE5mNXpWbDNpUVQzQVhlS1dsd0pqcGZRaGJTeXotQkpJWk02NzNacXVITy13NW9KMUZmcks2RUNFSkZYcGRtMWVyMlF4TW1BTzBhU0VUOUlUN0FBSzBiLUZjcFhpcmZnMzg2TnUyVDQ4QnUz?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
