# DIS Intelligence Report

- ticker: **DIS**
- Report as_of: **2026-12-04**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/DIS/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/DIS/key-statistics/
- AI analysis snapshot as_of: **2026-12-04**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-05T06:16:04.321193+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 1, 'ai': 8, 'unknown': 0, 'irrelevant': 16})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **17** exact headline/source/date matches; prior report **20261204T125203Z-1528874f/DIS** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **6**; {'directional_claim_without_event_type': 3, 'low_uncalibrated_model_confidence': 3}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 16 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 20.0%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 130.0300 |
| Return 1D (%) | 0.0616 |
| Return 1W (%) | 2.1927 |
| Return 1M (%) | 9.3148 |
| Return YTD (%) | 15.1678 |
| Return 1Y (%) | 25.0714 |
| Annualized volatility (%) | 26.5252 |
| Beta vs SPY | 0.5360 |
| Max drawdown (%) | -20.2451 |
| Sharpe (rf=0) | 0.9791 |
| Downside deviation (rf=0, %) | 17.4470 |
| Sortino (rf=0) | 1.4885 |
| Historical VaR 95% (1D, %) | 2.3418 |
| Historical ES 95% (1D, %) | 3.3566 |
| Correlation vs SPY | 0.3050 |
| Tracking error vs SPY (%) | 26.2145 |
| P/E (trailing) | 23.10 |
| P/B | 2.02 |
| EV/EBITDA | 11.99 |
| Revenue growth (%) | 15.50 |
| Forward P/E (estimate) | 15.19 |
| Gross margin (%) | 38.02 |
| Operating margin (%) | 16.57 |
| Return on equity (%) | 9.13 |
| Free cash flow yield (%) | 3.36 |
| MA50 | 114.5752 |
| Close vs MA50 (%) | 13.4888 |
| MA200 | 104.6571 |
| Close vs MA200 (%) | 24.2438 |
| RSI (14, Wilder) | 71.1081 |
| MACD (12,26) | 4.5648 |
| MACD signal (9) | 3.9110 |
| MACD histogram | 0.6538 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'DIS': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 130.0300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.0616 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.1927 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 9.3148 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 15.1678 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 25.0714 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 26.5252 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.4470 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.4885 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.3418 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.3566 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3050 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.2145 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5360 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -20.2451 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9791 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.1864 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 38.0230 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.5650 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.1270 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.3550 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.0959 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 71.1081 -> Overbought momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.6538 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 13.4888 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 24.2438 -> Clearly above the moving-average trend level.

## TAILWINDS

### Walt Disney Stock Climbs 11% On A 6-Day Winning Streak
- Summary: Walt Disney Stock Climbs 11% On A 6-Day Winning Streak
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQSGV6NDkzVXF4akRjSV9GM3FPMTY5TTNrSkR2cHdKb2FlVEdQNkJMLXBLQTZfRzJUS1BMblVOZXBUNExzTFU4VmJ3emJIdGZRaWtrWnhteTVsRlZUaFJ5d04tUF9kOEZNWDR2aVU0X1o2SGlzNFVUVElSSzhUbWVDQ2otWm5yTWxwM3NrZndNWFI0TVJLMFJlaExUVEZJc3NwYkNmRUMtNlc2czlMZHFPbVpfUQ?oc=5>

### Walt Disney continues gains for seven straight sessions
- Summary: Reports Disney shares rising for seven consecutive trading days.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxORzczamQyQmtGX19jc3MxTjYyZDZ2eWd2WFlTQk81a2RSTElpUnZSc1hiMFdaM0R1MmYtdmNtd0tfQVJ6SVZ5NlFLekprcWkwdVlmT284OUFkTkF3LVZMNndzUnBsTmpCZ09MbFd1Q2lNVllEUXRKSVk1RTkyWjl4RklfVkFUb0FzbXdadUROSWpJQVFsaTJRbmtpMl9PUkwxOEdqS2VPQU1FZ1BOYlNHZzRYWlh0SC1GbVE?oc=5>

### Walt Disney vs. Netflix: Netflix Is Growing Faster, but Disney Is Cheaper. Which Stock Wins in 2027?
- Summary: Compares growth and valuation of Disney and Netflix stocks.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxQeDZkNl9oYWZpMTlRZ05SMnE1NWo1aFV5NGVPX1o3OERIckt0Ymh5VFd6TkpaQ2JDWW51T2NDbnJKRnY4UFdYQ0xmU3RqUDRHSF9VWld2VGl3WDk1SmNrdUM3d2pEUFNxUVl2VUJnMkpYLTBrcFJTU3M2dElnT3FsTS14MVhFRVIzTE5SOUh6Qy1vMmI1Yk40MDlnY3FObjZ5ZVkxcG5wWHpzSURjOVd0MGhmUlN0NWZPUlhpMV9NdUo4NDN1TEdmRjFrZlpxZWkxSHoyM0xzSTBDZlJqZzhLdmFn?oc=5>

### Disney Stock Just Hit a 4-Year High, But I Like This Stock Better Instead
- Summary: Notes Disney shares reaching a four-year peak and personal preference.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQWG1MYXVhbDNxaTdYMlVvWjJsOVIyRzI0MThSRGV1RFp6RWp4WHZzcVJtNXdTSkdkdmFYTklRUmd1MlBseTY2OUdGSVhBX1lrN0NXVUg0VmhmY2VQcGMzNXUtWGQ2anNrXzZ6UHI5YVFxQTM0ai1tMHM4VFRYUDZDV0h2Rm5Vd0RQc2N4dVNaVndldw?oc=5>

### Dana Walden acquired 18,865 units at Disney (DIS) after meeting award conditions. They convert 1-for-1 into stock.
- Summary: Dana Walden converted 18,865 units into Disney shares after meeting award conditions.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxNV2d5R1ljNlFHT010YmtpRDZkN1REMDJTWlN5SUc4bjRDNGpCZXJqZUVGSDFySkItWVJuNmtVVTBGV3QycTNwb0JyeXJpc1dMTVA0R0ZJNVQxRU45bm16SE11OHJvWEJBaERJaVp2UVBMb1JNMG14aGN4Rzk4alZYdVNEb2JsdHBianF2d0ZvaFdhQWFxZklKR3FqaHlySnN1WjRubXRabkc4MmM?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### DIS: Amendment: Walt Disney Company filed SEC Form 8-K: Leadership Update, Financial Statements and Exhibits
- Summary: Disney filed an 8-K with leadership updates and financial statements, providing transparency to investors.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPWFVsdUxCMk8yS3U5eFplampLaEktMlRFaEctOEpnTG92cmJiVTBBTGRkMGY2RV8xeW9hbmZ4VVRJZDh4cGM2SGVoVEw5MnJyaEIwb2E1cjluZDlnY0ctZXcyV1lOVzI4elJLLTRtSzI5TEd6bElNZmpGdERFTjZ1ZU55ZEVVdU5PZS1Uay1fRmQzcUpTN21HZnpGeHFCV0hpTkRWSjFIVC1KNll6cXc?oc=5>

### Walmart's former CEO takes a Disney board seat Feb. 2
- Summary: Former Walmart CEO joins Disney board, potentially enhancing corporate governance.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxOaEZTcEhxTUFjOEd4bl8wUEd4NGwteUlIUlZTQkJjajg3Rm5qSFBPR3Z5anFnUVJTTkstTnlHVjNZQ180ckdpSnNBd2dIbzgwYTVMZmpudXgzNEttWXo3QTRGUXV4SlNUN3pQRHd2NndIX0pHUUQwUWdvaTF3MTFnbThXdWZMcGtnc2UyM2k3WVB5aER0VnNwd0Q3WjN5RXFySENBUTJTajl0WnJUQnVRREpjNTQ?oc=5>

### A fiscal 2024 award nets Walt Disney (DIS) executive Gutierrez 39,410 stock units after goals are met.
- Summary: Executive receives 39,410 stock units as incentive award.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxNZFNONjZScjRXLWJrNVBuUmJsZTFZNlFZTUs4VWZRSFdNQU9qTTM5b2xYY0ZVNXVxYlFWa09NWHZkM09xVkM5eUVvU0otOEh2dkVVQlNZQUpKaUkzd1lRSlZiYzFSRE1rd1NPbW9FQW1BQ2lHMTN0ZmZsZm95WFpMSHhXREpkb3hFVWlOeGFvY0lUSnJxVVV4d2J6NVFJOUx0WGs0Yy13S0xYMlU?oc=5>

### Robert Iger receives stock units from a fiscal 2024 Disney (DIS) award after performance conditions are met.
- Summary: Robert Iger receives stock units from Disney's fiscal 2024 award after meeting performance conditions.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxOUFRMazVvQWNSTEpWR3VNeEY1c2huLUt5ejZzcU5Ed1BIdmI1X01rVjVWVWF1VHZiVC1mVHBnV1ZRLV9oWjNucjgzS1JJdF80SDNNNnE1WEU5bzgxaG1vNEpua1VuR1BXcTlidE0yTEZfTzItbGdwQnBfbWZnYmpnQXF6SlVVY3hmZWdZUGE1UTlLVVlVMkZxU0JMZ09hdzBBSmU3M2ZBMUkzR0E?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **DIS** | **23.10** | **2.02** | **11.99** | **15.50** | **222,095,097,856.00 USD** | **25.07** |
| NFLX | 17.26 | 8.13 | 15.50 | 11.80 | 238,084,784,128.00 USD | -43.83 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| PSKY | N/A | 0.93 | 7.95 | 0.90 | 10,992,190,464.00 USD | N/A |

Peers fetched as_of: 2026-12-04; DIS reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-04

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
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
- https://news.google.com/rss/articles/CBMiugFBVV95cUxORzczamQyQmtGX19jc3MxTjYyZDZ2eWd2WFlTQk81a2RSTElpUnZSc1hiMFdaM0R1MmYtdmNtd0tfQVJ6SVZ5NlFLekprcWkwdVlmT284OUFkTkF3LVZMNndzUnBsTmpCZ09MbFd1Q2lNVllEUXRKSVk1RTkyWjl4RklfVkFUb0FzbXdadUROSWpJQVFsaTJRbmtpMl9PUkwxOEdqS2VPQU1FZ1BOYlNHZzRYWlh0SC1GbVE?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxQeDZkNl9oYWZpMTlRZ05SMnE1NWo1aFV5NGVPX1o3OERIckt0Ymh5VFd6TkpaQ2JDWW51T2NDbnJKRnY4UFdYQ0xmU3RqUDRHSF9VWld2VGl3WDk1SmNrdUM3d2pEUFNxUVl2VUJnMkpYLTBrcFJTU3M2dElnT3FsTS14MVhFRVIzTE5SOUh6Qy1vMmI1Yk40MDlnY3FObjZ5ZVkxcG5wWHpzSURjOVd0MGhmUlN0NWZPUlhpMV9NdUo4NDN1TEdmRjFrZlpxZWkxSHoyM0xzSTBDZlJqZzhLdmFn?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQWG1MYXVhbDNxaTdYMlVvWjJsOVIyRzI0MThSRGV1RFp6RWp4WHZzcVJtNXdTSkdkdmFYTklRUmd1MlBseTY2OUdGSVhBX1lrN0NXVUg0VmhmY2VQcGMzNXUtWGQ2anNrXzZ6UHI5YVFxQTM0ai1tMHM4VFRYUDZDV0h2Rm5Vd0RQc2N4dVNaVndldw?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxNV2d5R1ljNlFHT010YmtpRDZkN1REMDJTWlN5SUc4bjRDNGpCZXJqZUVGSDFySkItWVJuNmtVVTBGV3QycTNwb0JyeXJpc1dMTVA0R0ZJNVQxRU45bm16SE11OHJvWEJBaERJaVp2UVBMb1JNMG14aGN4Rzk4alZYdVNEb2JsdHBianF2d0ZvaFdhQWFxZklKR3FqaHlySnN1WjRubXRabkc4MmM?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPWFVsdUxCMk8yS3U5eFplampLaEktMlRFaEctOEpnTG92cmJiVTBBTGRkMGY2RV8xeW9hbmZ4VVRJZDh4cGM2SGVoVEw5MnJyaEIwb2E1cjluZDlnY0ctZXcyV1lOVzI4elJLLTRtSzI5TEd6bElNZmpGdERFTjZ1ZU55ZEVVdU5PZS1Uay1fRmQzcUpTN21HZnpGeHFCV0hpTkRWSjFIVC1KNll6cXc?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxOaEZTcEhxTUFjOEd4bl8wUEd4NGwteUlIUlZTQkJjajg3Rm5qSFBPR3Z5anFnUVJTTkstTnlHVjNZQ180ckdpSnNBd2dIbzgwYTVMZmpudXgzNEttWXo3QTRGUXV4SlNUN3pQRHd2NndIX0pHUUQwUWdvaTF3MTFnbThXdWZMcGtnc2UyM2k3WVB5aER0VnNwd0Q3WjN5RXFySENBUTJTajl0WnJUQnVRREpjNTQ?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxNZFNONjZScjRXLWJrNVBuUmJsZTFZNlFZTUs4VWZRSFdNQU9qTTM5b2xYY0ZVNXVxYlFWa09NWHZkM09xVkM5eUVvU0otOEh2dkVVQlNZQUpKaUkzd1lRSlZiYzFSRE1rd1NPbW9FQW1BQ2lHMTN0ZmZsZm95WFpMSHhXREpkb3hFVWlOeGFvY0lUSnJxVVV4d2J6NVFJOUx0WGs0Yy13S0xYMlU?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxOUFRMazVvQWNSTEpWR3VNeEY1c2huLUt5ejZzcU5Ed1BIdmI1X01rVjVWVWF1VHZiVC1mVHBnV1ZRLV9oWjNucjgzS1JJdF80SDNNNnE1WEU5bzgxaG1vNEpua1VuR1BXcTlidE0yTEZfTzItbGdwQnBfbWZnYmpnQXF6SlVVY3hmZWdZUGE1UTlLVVlVMkZxU0JMZ09hdzBBSmU3M2ZBMUkzR0E?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
