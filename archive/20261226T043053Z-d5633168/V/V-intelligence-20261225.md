# V Intelligence Report

- ticker: **V**
- Report as_of: **2026-12-25**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/V/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/V/key-statistics/
- AI analysis snapshot as_of: **2026-12-25**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-26T04:39:44.588140+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 4, 'ai': 13, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261225T043327Z-982a3ef2/V** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 1, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 15 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 12.5%; oldest publication 2026-12-18

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 447.4100 |
| Return 1D (%) | 1.5088 |
| Return 1W (%) | 5.6109 |
| Return 1M (%) | 7.3492 |
| Return YTD (%) | 28.5763 |
| Return 1Y (%) | 26.9724 |
| Annualized volatility (%) | 22.8694 |
| Beta vs SPY | 0.3417 |
| Max drawdown (%) | -17.1805 |
| Sharpe (rf=0) | 1.1621 |
| Downside deviation (rf=0, %) | 14.7527 |
| Sortino (rf=0) | 1.8015 |
| Historical VaR 95% (1D, %) | 1.9864 |
| Historical ES 95% (1D, %) | 3.0086 |
| Correlation vs SPY | 0.2369 |
| Tracking error vs SPY (%) | 24.5476 |
| P/E (trailing) | 36.32 |
| P/B | 23.34 |
| EV/EBITDA | 26.03 |
| Revenue growth (%) | 13.20 |
| Forward P/E (estimate) | 26.11 |
| Gross margin (%) | 97.68 |
| Operating margin (%) | 66.31 |
| Return on equity (%) | 63.51 |
| Free cash flow yield (%) | 2.52 |
| MA50 | 420.8231 |
| Close vs MA50 (%) | 6.3178 |
| MA200 | 360.8695 |
| Close vs MA200 (%) | 23.9811 |
| RSI (14, Wilder) | 66.6355 |
| MACD (12,26) | 5.5228 |
| MACD signal (9) | 4.5280 |
| MACD histogram | 0.9948 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'V': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 447.4100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.5088 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 5.6109 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 7.3492 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 28.5763 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 26.9724 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.8694 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.7527 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.8015 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.9864 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.0086 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2369 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.5476 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3417 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -17.1805 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1621 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 26.1146 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.6780 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.3070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 63.5070 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.5157 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 36.3157 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 66.6355 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.9948 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 6.3178 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 23.9811 -> Clearly above the moving-average trend level.

## TAILWINDS

### Visa Stock Hits Record High: What's Driving the Rally?
- Summary: Visa Stock Hits Record High: What's Driving the Rally?
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQNTZyeFpoUlpyMTQ1ejBMT3JlRTJqWDVYN3Nwa2xFc0JSS3pqdnF1aGQ3UnM4MGFFWEJRaTFfUjBsRHZXeUNkRERLS2JucUVXNUJlMEc4VWxUbkFpY1ZoTURCNWlqY0o3MF8yaF9wUHd0RVRtS3RpZkhnd3J2enpzOVZQRUhYZ21IZ3BvZXNIWU1GY0tvMFFha0VRRHdaTkt0cTJoWmxsSmY1MWRrdzdwWFpR?oc=5>

### Visa Powers Higher After Earnings Beat; Stock Primed For Agentic Payments
- Summary: Visa Powers Higher After Earnings Beat; Stock Primed For Agentic Payments
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiggFBVV95cUxOZG5EeXRIR1NWMFhjcnR5TDY3UTl2YXdDVE4zUk5ZZGRfZE10S3R1Zms3eFVCS1RveFdSZGEwSFF0bFA3RGNzRmJoUWU3cDIzM1lUek40Uk56djR2dzBWVmQ0ckU2UV94MUY2T2lEWkk5MWlkYWZnTnFiNjAybEpNcHJR?oc=5>

### Visa Stock (V) Gains 1.5% as 2026 U.S. Holiday Spending Grows 5% on 9.8% Online Sales Jump
- Summary: Visa Stock (V) Gains 1.5% as 2026 U.S. Holiday Spending Grows 5% on 9.8% Online Sales Jump
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQbGZLZHFDZzI0MktMUmRJTGtWbWdWcGxac1hlX1B0czBSZnRUNnQ3SUhVU05uNGVMNWh3TTgtcFB6SG1jalJsREZKQUhONjdzbXIydEtnTks3UEdNUjdVV1hxZEhzV2dZS0hRVEI1b1ZOaU00eWUxcnFDMWxOMDcxanJZQ2dHRlQ1VlFKbHdfak13NTd1SUJSOFh1dFpZTEsya1VOOGJpZHZzcXVybUg2clc3cEQ?oc=5>

### Visa (NYSE:V) Stock Trading Up Today: Holiday Spending Beats Forecast and Stablecoin Cards Gain Traction
- Summary: Visa (NYSE:V) Stock Trading Up Today: Holiday Spending Beats Forecast and Stablecoin Cards Gain Traction
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxQMk8ySzVQVGZqOEJUaXlOQ3lvUENwWDBlUUwya1QyRnAwUUZ5VjR0MlpnaGxfa3p5RDN0TW8ySnljZHlPOWhKVUxUTm1wODBKVTU4cWJQeVhkdm9uUDczTmNLZzFDbUZURnZLcDhxSkFsTzJLR0Q0ZkNEc0thV0dBYVJPRjdzUm1mejhDY2NuNUdVVlJGdVpqLUFVMGQ3ZFJ0ZXNEcUhROUd0R3cxSHRvN1lVWnY3UHVGQ25UY1NqRDdSLXlkTTFobkVWUmhvdWFB?oc=5>

### Visa (V) Stock May Be Fully Priced On Fresh AI Commerce News
- Summary: Visa’s stock could be fully priced on new AI commerce developments, suggesting strong upside potential.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxPdlExNFNONG1wUW9GdFM1ZWxFM1pQNkVSY2RBbVBKYVBNOFR2MENWUGloNmI4T2V4UU9pUWRJSUpHampqU2RRVDBlVXU1S1NHbUlvdnRRbm5UWTc5QkJndUxqREhfaTBFQWpvSmNHYUU0OTNNRG1ILURCM0xZOU12S3hZVDlEcE1DSDB4Tk9MV1U?oc=5>

### Visa Inc. (V) Is a Trending Stock: Facts to Know Before Betting on It
- Summary: Highlights Visa’s growth, market position, and investment appeal, encouraging potential investors.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPSEcwdHA5WTczc1pXcVdsZXEyc0piZWRIaG1oY0lWNGExaDQ1YW9BR2NQeF82c0dZWU40LUx1RXE5Z1dESDYxcmFVV1FEZUJqUDU4enl5WkhsRGlzN2t6aEZlQU1HNEVENFNEa08xcDNiejZ1M0VEcUpMeS1BQmxvR0JoVE1aYzB2aE1KNVFzSHg5TUF5?oc=5>

### QUICK SPARK: Visa Stock Hits Record Highs, Heads For Best Quarter Vs. S&P 500 Since 2008
- Summary: Visa’s stock surges to record highs, outperforming S&P 500, signaling strong market confidence.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxNN2R3MC1hZzVOdEkyeEVZSkhqdUxwNV9sMmxfd0VSa1k4eHpYUFZlaTNFWW1YaDJQUk5PTnhmMTNETlNMbGdrdUwzelRVWlpvbnU0QTNZMTVaWTEwbGFiTUZyUjFHTjl4TlJHUTMzODJCbHIxVGZTc2NKQkZzLXlHTW5fT21jUVpDWmUwQVFqbC12NVFIalJRR0lQT19JZzM5aHR4TlBSS0NrN1Z6VmJYSnA1dng?oc=5>

### Which Consumer Stock Among Four Holds the Strongest Holiday Momentum: Visa (NYSE:V), Costco (NASDAQ:COST), Wendy's (NASDAQ:WEN) or Nike (NYSE:NKE)?
- Summary: Visa leads holiday momentum among consumer stocks, implying potential short-term gains.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi-wFBVV95cUxQSXNJbURQLWN0RDhiekhHNnluWTZGbFNFbUx4aDVCTFJDTVR0cmJRdWpoSHRFMlF4VVppNC1ZVmdxSndfT3VncWx3Qy16U0J3WlJNanFYWjJVdTZxOU9sNzRrVWVobnJkOXdEMjc5UHl0WWtpcmZpR01MNFRLV3ptLTIyQXkwU1o3VkttaUpXUFEzYjNuVnV0aFY0V3dGMGUxLVlGQ0I4SnZ5VmFLbjdDQVRvZ2JoMHhfOHpUNkxVTFNFa19hZENTWFVhbWVWd0drTzRTZWlfdmVJY2hWWXY5YjJQSGlmT1pBdUlSZjljNW0yY3k0UHh5ZTN6WQ?oc=5>

### Visa (NYSE:V) Stock Jumps 1.7% - Should You Buy?
- Summary: Visa shares rise 1.7%, prompting buy‑side discussion and positive market sentiment.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQMkU2X3JrUmFlZFFoZ2JQVHlYeTR4M1kySFFSOWdmMHhFMjhvUU1TMXpoWDFnOG10WlhiYzJnaWlJSVVfZnhrTm1YaGozOWdKZzlzZ1Q0SnhtSzlYZ1NKcGIzNDBmWWRDYk90QzI3VVV5V0t2XzBpV2xYU294bFo3VDlSeGVwZDZ6M2h6eFh3YWhzcUJxZkR3UDlfMTNpTEQyRm1v?oc=5>

### Visa: Holiday Cheer With A Side Of Sticker Shock (NYSE:V)
- Summary: Holiday spending boosts Visa, though sticker shock may temper growth.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQdzZyTlRfR3J0ZG11cDBHUVZBUGgyVW5samJPWFVaTnY0cVQ3U1QtTWVVS2lqLWE0ZjZ0RURMSzlSdzVCYVdlRXFPeFhlS0dPTEkxNlNnczJhak1NSlJXLTUtVFhJNk1FM20zem8zVzF5QVYzU3VTbDNueHdFVHFTYjdYT2RzNG1WQ1dzLWFKNkVRQQ?oc=5>

### Visa and Mastercard Stocks Just Hit Records in a Quarter When the S&P 500 Is Down
- Summary: Visa shares hit record highs despite broader market decline.
- Date: 2026-12-25 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxPUWQxR0Zuc0ZlYXVhSURMRlNieGhVTWRFNVQyOVMyanM1Z1RzY25halhZdmFHLWRtTW5icjgxZGxkRElEYWNITV9MaHZyYWtzdF9uenlVb0JDUHE1ZGtoa1Q2RS10SHR5UTRZb1Y5RWNJLXR2MmUwT1prZzdxUlM2eGoyNXJaTnQxNy0xSkxGTGtkbXFURzlVY1NaelhsR0xEdTVLZkdUcTl6Mk5pWTRrY3ROYlZmZDJqTGh3MDlkaFVwUQ?oc=5>

### Visa, Shopify Hit New Highs As Holiday Spending Picks Up
- Summary: Holiday spending lifts Visa and Shopify to new highs.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxNdWVhY0VIVGcwbG0wVEdBS09pejk3MDM3Y1ZzRkZUZXlFbXZ3Sm1yb0didE5qa2pVNGxFM05iOW81V0prVHFuZktIdXlqQndKaHFFbVM2bkl1X09Ra1VrakZrVDBURGd3TzBIUXUzUkhMREFrTEFIV2ZrNERVQkZjV3NUeFlJSEVxcE5jeG1jeno5Z0dybDRJSXBzS013eWk2SHRBOEFoa1pCbVU?oc=5>

## HEADWINDS

### Tech Stocks Slide As Washington Seeks Tighter Grip On Chip Exports; Shopify, Visa Near Buy Points
- Summary: Visa stock near buy points amid tech slide, reflecting potential downside pressure.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQRlJRNk9UbElDbXBWbVp6bmJPYXNhQVpkanVnS0lWX1dnaU9ucXZpUWxsTS1oT1pudWd5V1hCekdNMC1vUm1ZdlZjbHJWZHpnNi0xOHRxUTlmVGJjbWg3MW42R1cyMlg4UjU1czRzSHlLNVQzUGxnMzdDdUt3M0JBckQwVjJzd3BSVEg1WkVwd0VrZVIyRU5Yd0hLTzFqMTRIU0lQd2F3?oc=5>

## CATALYSTS

### Visa Finds U.S. Holiday Retail Spending Rose 5% in 2026
- Summary: Visa reports 5% rise in holiday retail spending, supporting revenue outlook.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxOdi1oalk5bG54WmdrczUxalktSDV5Tm5zZmw1TTE3OTBHd0paZUtncnc4NnEteXlsaWhtLWU2TkpjZ0RYNUs1YW5EOUVkdXFnSExHSFVuZVhIcENURWtmTkZzN0NRWEVYMFlJdXFTVXRvaEtrcGFJRmZvRzBMSlN5YTBlT2RVQ09lVUJSbk53dFBjWjluRVJ5ME45M2ZaRnVvazkzcUpieE4yam96SUVzVXQtUk1UQmdTdnF3?oc=5>

### Visa (V) Stock Could Be 8% Below Fair Value As Data Centre And BioCatch Deal Land
- Summary: Data center and BioCatch partnership may boost value, but current price is below fair value.
- Date: 2026-12-25 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxQVjlNa01HbERmOUttOWRXQzUwWUVORkVrTEZ3S2l6dEpPQWRuUDAyWURRTXoydUw1Qkw3b2M1QnpnLW4tUTB0dWlRRmQwX2hvLWhtQy1UbUVRVG4tLXRmY0lRNmUzVnI5SlU5bk1USEs1eE1zZENxNjN0R3VPSWZfZTgzd1VXeUMzMm10OVYtQmpqMVJrMC1TZTlheXZ1X210a2hmb1RBa0pGazVmUjhYNGJtczJyQmpSV1VMWWNVekpsNEx2Vkt6M1YzONIB0AFBVV95cUxNUmw3aUhza3dVeUQ2RkFOZ2NFa2k2dnVaak9NYWg0T0I0eUJHUVUweHFwZnhKZDhmSXBtMk1renVwYUZEQS11eGpGTXdYZ0k5cVl4SXp1TTk3azJuOHA2dFI5ZV91dE5mNXpWbDNpUVQzQVhlS1dsd0pqcGZRaGJTeXotQkpJWk02NzNacXVITy13NW9KMUZmcks2RUNFSkZYcGRtMWVyMlF4TW1BTzBhU0VUOUlUN0FBSzBiLUZjcFhpcmZnMzg2TnUyVDQ4QnUz?oc=5>

### Visa (NYSE:V) Stock Price Up 1.4% - Time to Buy?
- Summary: Visa shares rise 1.4%, prompting buy‑signal discussion.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPTW1SS3lNNThzUHRVOWxJMFFpVVI0R0hoQzREYWx5Yk5ZeWlUTVo1Mnp1V0JqLU1GNlRUazNKRmxjeU5VTkw4eVdodE04aXp4SW9uSU5hNVJYMkpwd0NyQXNiNU1GS1hPZXFJT0RPNkNUMkpZZVZDM09HUnJyanoxLS1DbXA4VVNfaXRfODVBZ1Q2ZGJmU2NwdWd5MzhIekh5TUdB?oc=5>

## RISKS

### Visa (NYSE:V) Stock Sale Reported by Rep. Kevin Hern
- Summary: Rep. Kevin Hern sells Visa stock, raising concerns.
- Date: 2026-12-24 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQTV8wX2hkVHhkaFJJdWVrQmlkYTlTdGptbzg4d0gzZ3FhNUp2dmZha05ic3ZkYVhmT0hJdnhYWlJjdWRmMGVfQkFiZGtDYkVmVm1EdEYzUllJZVl4UG1OS3k2RjFMWE03T0VQcUZIMWYxVXNmWFdvWUpvMEZuQ1JaU0NJb3I5LVhYeFIyV1FfVk5iQUx1enR1RXRuQVdMY2VYMDlONjkzcVB4QjBaT1I0SXFn?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **V** | **36.32** | **23.34** | **26.03** | **13.20** | **834,106,097,664.00 USD** | **26.97** |
| MA | 35.87 | 88.53 | 26.52 | 14.00 | 597,182,513,152.00 USD | 19.06 |
| PYPL | 10.91 | 2.46 | 7.89 | 2.00 | 47,488,733,184.00 USD | -3.71 |
| AXP | 17.28 | 5.75 | N/A | 11.30 | 205,631,471,616.00 USD | -19.05 |

Peers fetched as_of: 2026-12-25; V reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-01-26 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-25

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
- https://news.google.com/rss/articles/CBMiggFBVV95cUxOZG5EeXRIR1NWMFhjcnR5TDY3UTl2YXdDVE4zUk5ZZGRfZE10S3R1Zms3eFVCS1RveFdSZGEwSFF0bFA3RGNzRmJoUWU3cDIzM1lUek40Uk56djR2dzBWVmQ0ckU2UV94MUY2T2lEWkk5MWlkYWZnTnFiNjAybEpNcHJR?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQbGZLZHFDZzI0MktMUmRJTGtWbWdWcGxac1hlX1B0czBSZnRUNnQ3SUhVU05uNGVMNWh3TTgtcFB6SG1jalJsREZKQUhONjdzbXIydEtnTks3UEdNUjdVV1hxZEhzV2dZS0hRVEI1b1ZOaU00eWUxcnFDMWxOMDcxanJZQ2dHRlQ1VlFKbHdfak13NTd1SUJSOFh1dFpZTEsya1VOOGJpZHZzcXVybUg2clc3cEQ?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxQMk8ySzVQVGZqOEJUaXlOQ3lvUENwWDBlUUwya1QyRnAwUUZ5VjR0MlpnaGxfa3p5RDN0TW8ySnljZHlPOWhKVUxUTm1wODBKVTU4cWJQeVhkdm9uUDczTmNLZzFDbUZURnZLcDhxSkFsTzJLR0Q0ZkNEc0thV0dBYVJPRjdzUm1mejhDY2NuNUdVVlJGdVpqLUFVMGQ3ZFJ0ZXNEcUhROUd0R3cxSHRvN1lVWnY3UHVGQ25UY1NqRDdSLXlkTTFobkVWUmhvdWFB?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPdlExNFNONG1wUW9GdFM1ZWxFM1pQNkVSY2RBbVBKYVBNOFR2MENWUGloNmI4T2V4UU9pUWRJSUpHampqU2RRVDBlVXU1S1NHbUlvdnRRbm5UWTc5QkJndUxqREhfaTBFQWpvSmNHYUU0OTNNRG1ILURCM0xZOU12S3hZVDlEcE1DSDB4Tk9MV1U?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPSEcwdHA5WTczc1pXcVdsZXEyc0piZWRIaG1oY0lWNGExaDQ1YW9BR2NQeF82c0dZWU40LUx1RXE5Z1dESDYxcmFVV1FEZUJqUDU4enl5WkhsRGlzN2t6aEZlQU1HNEVENFNEa08xcDNiejZ1M0VEcUpMeS1BQmxvR0JoVE1aYzB2aE1KNVFzSHg5TUF5?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxNN2R3MC1hZzVOdEkyeEVZSkhqdUxwNV9sMmxfd0VSa1k4eHpYUFZlaTNFWW1YaDJQUk5PTnhmMTNETlNMbGdrdUwzelRVWlpvbnU0QTNZMTVaWTEwbGFiTUZyUjFHTjl4TlJHUTMzODJCbHIxVGZTc2NKQkZzLXlHTW5fT21jUVpDWmUwQVFqbC12NVFIalJRR0lQT19JZzM5aHR4TlBSS0NrN1Z6VmJYSnA1dng?oc=5
- https://news.google.com/rss/articles/CBMi-wFBVV95cUxQSXNJbURQLWN0RDhiekhHNnluWTZGbFNFbUx4aDVCTFJDTVR0cmJRdWpoSHRFMlF4VVppNC1ZVmdxSndfT3VncWx3Qy16U0J3WlJNanFYWjJVdTZxOU9sNzRrVWVobnJkOXdEMjc5UHl0WWtpcmZpR01MNFRLV3ptLTIyQXkwU1o3VkttaUpXUFEzYjNuVnV0aFY0V3dGMGUxLVlGQ0I4SnZ5VmFLbjdDQVRvZ2JoMHhfOHpUNkxVTFNFa19hZENTWFVhbWVWd0drTzRTZWlfdmVJY2hWWXY5YjJQSGlmT1pBdUlSZjljNW0yY3k0UHh5ZTN6WQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQMkU2X3JrUmFlZFFoZ2JQVHlYeTR4M1kySFFSOWdmMHhFMjhvUU1TMXpoWDFnOG10WlhiYzJnaWlJSVVfZnhrTm1YaGozOWdKZzlzZ1Q0SnhtSzlYZ1NKcGIzNDBmWWRDYk90QzI3VVV5V0t2XzBpV2xYU294bFo3VDlSeGVwZDZ6M2h6eFh3YWhzcUJxZkR3UDlfMTNpTEQyRm1v?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQdzZyTlRfR3J0ZG11cDBHUVZBUGgyVW5samJPWFVaTnY0cVQ3U1QtTWVVS2lqLWE0ZjZ0RURMSzlSdzVCYVdlRXFPeFhlS0dPTEkxNlNnczJhak1NSlJXLTUtVFhJNk1FM20zem8zVzF5QVYzU3VTbDNueHdFVHFTYjdYT2RzNG1WQ1dzLWFKNkVRQQ?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxPUWQxR0Zuc0ZlYXVhSURMRlNieGhVTWRFNVQyOVMyanM1Z1RzY25halhZdmFHLWRtTW5icjgxZGxkRElEYWNITV9MaHZyYWtzdF9uenlVb0JDUHE1ZGtoa1Q2RS10SHR5UTRZb1Y5RWNJLXR2MmUwT1prZzdxUlM2eGoyNXJaTnQxNy0xSkxGTGtkbXFURzlVY1NaelhsR0xEdTVLZkdUcTl6Mk5pWTRrY3ROYlZmZDJqTGh3MDlkaFVwUQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQaTNRbEdISS1fZlFQbGxUUklvQ1lHblYzN2p5OThEQmRZM0hCVWttdUZpZlg4UENqRGlfQXQ0WmRHWnZsOVkzbUVWS2psLXpiTzI4QTBINGliei10QnRwV2ZzM0xLUW5ZaE5lRUFacUNDeTBnUnBTT3hSZk1MRGtmejU0aWc4UWRoSkVGam1nYVZwN3pQMUZfcUV2Ul8?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxNdWVhY0VIVGcwbG0wVEdBS09pejk3MDM3Y1ZzRkZUZXlFbXZ3Sm1yb0didE5qa2pVNGxFM05iOW81V0prVHFuZktIdXlqQndKaHFFbVM2bkl1X09Ra1VrakZrVDBURGd3TzBIUXUzUkhMREFrTEFIV2ZrNERVQkZjV3NUeFlJSEVxcE5jeG1jeno5Z0dybDRJSXBzS013eWk2SHRBOEFoa1pCbVU?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQRlJRNk9UbElDbXBWbVp6bmJPYXNhQVpkanVnS0lWX1dnaU9ucXZpUWxsTS1oT1pudWd5V1hCekdNMC1vUm1ZdlZjbHJWZHpnNi0xOHRxUTlmVGJjbWg3MW42R1cyMlg4UjU1czRzSHlLNVQzUGxnMzdDdUt3M0JBckQwVjJzd3BSVEg1WkVwd0VrZVIyRU5Yd0hLTzFqMTRIU0lQd2F3?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxOdi1oalk5bG54WmdrczUxalktSDV5Tm5zZmw1TTE3OTBHd0paZUtncnc4NnEteXlsaWhtLWU2TkpjZ0RYNUs1YW5EOUVkdXFnSExHSFVuZVhIcENURWtmTkZzN0NRWEVYMFlJdXFTVXRvaEtrcGFJRmZvRzBMSlN5YTBlT2RVQ09lVUJSbk53dFBjWjluRVJ5ME45M2ZaRnVvazkzcUpieE4yam96SUVzVXQtUk1UQmdTdnF3?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxQVjlNa01HbERmOUttOWRXQzUwWUVORkVrTEZ3S2l6dEpPQWRuUDAyWURRTXoydUw1Qkw3b2M1QnpnLW4tUTB0dWlRRmQwX2hvLWhtQy1UbUVRVG4tLXRmY0lRNmUzVnI5SlU5bk1USEs1eE1zZENxNjN0R3VPSWZfZTgzd1VXeUMzMm10OVYtQmpqMVJrMC1TZTlheXZ1X210a2hmb1RBa0pGazVmUjhYNGJtczJyQmpSV1VMWWNVekpsNEx2Vkt6M1YzONIB0AFBVV95cUxNUmw3aUhza3dVeUQ2RkFOZ2NFa2k2dnVaak9NYWg0T0I0eUJHUVUweHFwZnhKZDhmSXBtMk1renVwYUZEQS11eGpGTXdYZ0k5cVl4SXp1TTk3azJuOHA2dFI5ZV91dE5mNXpWbDNpUVQzQVhlS1dsd0pqcGZRaGJTeXotQkpJWk02NzNacXVITy13NW9KMUZmcks2RUNFSkZYcGRtMWVyMlF4TW1BTzBhU0VUOUlUN0FBSzBiLUZjcFhpcmZnMzg2TnUyVDQ4QnUz?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPTW1SS3lNNThzUHRVOWxJMFFpVVI0R0hoQzREYWx5Yk5ZeWlUTVo1Mnp1V0JqLU1GNlRUazNKRmxjeU5VTkw4eVdodE04aXp4SW9uSU5hNVJYMkpwd0NyQXNiNU1GS1hPZXFJT0RPNkNUMkpZZVZDM09HUnJyanoxLS1DbXA4VVNfaXRfODVBZ1Q2ZGJmU2NwdWd5MzhIekh5TUdB?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQTV8wX2hkVHhkaFJJdWVrQmlkYTlTdGptbzg4d0gzZ3FhNUp2dmZha05ic3ZkYVhmT0hJdnhYWlJjdWRmMGVfQkFiZGtDYkVmVm1EdEYzUllJZVl4UG1OS3k2RjFMWE03T0VQcUZIMWYxVXNmWFdvWUpvMEZuQ1JaU0NJb3I5LVhYeFIyV1FfVk5iQUx1enR1RXRuQVdMY2VYMDlONjkzcVB4QjBaT1I0SXFn?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
