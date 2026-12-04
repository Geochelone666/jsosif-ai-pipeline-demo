# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-12-03**
- Market data as_of: **2026-12-03**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-12-03**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-04T12:53:47.522148+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 4, 'ai': 11, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261203T233837Z-aa635912/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 12 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 490.4300 |
| Return 1D (%) | 7.1393 |
| Return 1W (%) | 20.7866 |
| Return 1M (%) | 1.3495 |
| Return YTD (%) | 129.0017 |
| Return 1Y (%) | 125.3814 |
| Annualized volatility (%) | 76.0747 |
| Beta vs SPY | 3.3052 |
| Max drawdown (%) | -37.7290 |
| Sharpe (rf=0) | 1.4539 |
| Downside deviation (rf=0, %) | 50.1309 |
| Sortino (rf=0) | 2.2064 |
| Historical VaR 95% (1D, %) | 7.1739 |
| Historical ES 95% (1D, %) | 10.2670 |
| Correlation vs SPY | 0.6523 |
| Tracking error vs SPY (%) | 67.2517 |
| P/E (trailing) | 104.79 |
| P/B | 11.76 |
| EV/EBITDA | 71.59 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 27.80 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 0.91 |
| MA50 | 534.4584 |
| Close vs MA50 (%) | -8.2379 |
| MA200 | 439.1307 |
| Close vs MA200 (%) | 11.6820 |
| RSI (14, Wilder) | 50.7267 |
| MACD (12,26) | -20.9682 |
| MACD signal (9) | -23.3147 |
| MACD histogram | 2.3465 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMD': 295, 'SPY': 295}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 490.4300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 7.1393 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 20.7866 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.3495 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 129.0017 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 125.3814 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 76.0747 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 50.1309 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.2064 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.1739 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.2670 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6523 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 67.2517 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.3052 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.7290 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.4539 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 27.8049 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9064 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 104.7927 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 50.7267 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.3465 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -8.2379 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 11.6820 -> Clearly above the moving-average trend level.

## TAILWINDS

### Advanced Micro Devices (NASDAQ:AMD) Shares Up 7.1% - Here's Why
- Summary: Advanced Micro Devices (NASDAQ:AMD) Shares Up 7.1% - Here's Why
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxPeXpnV2JjZDVsYXpIY3RlSlY5NV9rdkpCc3NRa2sxTWJjLS1pb1RueU9jcXFEMGQ2VEdBV3pEQVFHZ0Y0eGpPMFRvWnVhSE1sWm4wS3RmUW83WmVZT0NETVRqaFVPVEczMUdBRU0tMmk2N01BSWZfXzYydnduWUw3cTYzQU5YalFhbWppc0JsX1VpRTZsMEtJa0tBNEVSeV9BTVpsSHhULVhtaVJxbC1rbzV1UHNwVVk?oc=5>

### How AI Design Gains Will Impact AMD Stock Investors
- Summary: AI design improvements may boost AMD's market perception and investor confidence.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxPV1hqUmNIM3AyRkswYmNYZmREd1hTcEN2N0xQSi1WejktUjBRVS1WdEk4TVhWcDYyc1RQMVVTa0phR3JZOHpfUThmVl92VnVKV002Q2RTb0JoOWtfRm9zTGkxMjJjN0Y2QTMxNXl6V3g1V3NURVFia1hTWUpOcXVEdzd3b1RRTXdPMm5uRkxaUkdMMWxoY2c?oc=5>

### AMD Vs. Nvidia Stock: A Look At Who Has The Edge Heading Into 2027 (NASDAQ:AMD)
- Summary: Compares AMD and Nvidia performance, highlighting AMD’s potential advantage through 2027.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNcVNIcUpwQUVRZEtCamVPXzRCaUZ0WDh2blYwSWl6SGsyVkRYSzBzb0JzYndBbXRrTmxxMnNQMDBZZk1oY250WFJjS0FGTmdUUGxfenRpdFNlUTlpcGVRUHpXWTVUUkEyNjg4MHRGbGFfWl9YWjdmdFltQ1lYQ3JVOHpUWWE4LVB1ZHFhYy10cEZMT1ZLbGgxVFZSVks2SW8wbDZ1V3dkZkI?oc=5>

### AMD (AMD) Stock Could Trade Below Fair Value As Its 292% Run Continues
- Summary: Suggests AMD stock may be undervalued despite strong recent gains.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxOU1ZYVWNhR1VrUGJpNFpMSVJaWkFaR0RfTkctRHR3TnczclVnNXE2UzRpb01ZZ2JSQUFOUXFCUmMtSk4wdnhranV2d0VldFFJU08wU0J3R1BMaS1mN2dkS1N2TEl4S012UlFOUnJzWFBOYXp1WGNHc1oyR1VrUGVuRndQYzUxX3YtSTBmNTlIS1UxVDJL?oc=5>

### Why AMD and Intel stocks are rising today?
- Summary: Explains factors driving recent gains in AMD and Intel shares.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOdXNvSWJUdTVPam52WHRWRWRGWGJuQnpxM1J4Z3liOHRSaHpManpNUjZMdjd4VVc1SkFGV01SZ2hReExqdzVvdXBLdHdUOGQzR0p4RFl3UHQzWXpMQ2prVjkySFo2OWRVdFc4VF9vU2JZWnBZbW9nOGcxb002c3MxcG54eUFMTWs3SVdBd09LeU4yUHBhbzk1ODc1RmpveXc?oc=5>

### AMD: January 10 Is The Date That Actually Matters (NASDAQ:AMD)
- Summary: Highlights key upcoming event on January 10 impacting AMD’s outlook.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNRkUzQ0hVVDRIV2txQldoSGtIWDRZNVVIdGpyWFFDcXI3YTBCMmJ3elBFeGFoaGZzTEdBQy1xcml1U3NqVEx0NVBqRmtzSG1GTDNRc1NpVWlxaVVaY1g2eUFVUEZPdHNtU2MyUzJWQ05hWHl2WDlOa1NfcmotV0Fic1BRQVd3SU94cG1tWXFvLW5ucXc?oc=5>

### Don't Panic Over the AI Sell-Off: 4 Chip Stocks to Buy on the Dip
- Summary: Recommends AMD among chip stocks to buy during AI market dip.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxNQ0pySnhMbTFxcF9va1JxTkFIRjRQa2RKWko4LUNES2VvSG5rX3M0S184cnQ5VS1SclZMN29RaXdyZDIwLTNsY3hBMUhnRVRKZFJvZ0drRW1SWllSV29IalhnRGJ0T1I5dzJfWXBPaGhicUVWUmU1UG5Oa0ZNYUttS2tJUmYzOHN5MTMzZlZWQTgzSklZYXZwamhaajRWLS1fNUctbFVEQWtMZm9oVzJ2dWJZWQ?oc=5>

### Greg Brockman Says OpenAI’s Model Gave AMD “a Year’s Worth” of Gains in Five Months. That’s a Huge Warning for Nvidia
- Summary: OpenAI model boosts AMD’s gains, benefiting the company.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxQd3cwVFRoS2loU3V6V0pfWVU0dnFrcnRabUUwNWtJME50MURhUnRaT1JHMUtZMExUOTItT0hwVGw1ZjlqYjk4WWxFYkpPVURtcHRGWEJrZUNqNjZCMGRtalM1RHdHQlFOUEt6ejlkODFiWUU0U2dOMlB3V2l5QjVHTDBtdG9MbThHNmVJWjI1b2oyWDJCUzZRQTFGYTFObUVCN1AzRmZDOXpHOTlmRUZsQkdpN3hJZGVZcUFhNFI4OW9LaTBFNG5uLWQ2R2N6WXFKbXB0OG95QndsVVBUYmdfa0hiMWg?oc=5>

### Why AMD Stock Is Up Today
- Summary: AMD shares rise today, reflecting investor optimism and positive market sentiment.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMid0FVX3lxTFBlTngtdFdGNWpJU0tRNzFNR0F4TVNSWW5kZ2xZb216aHlDWlhFbHB2UTJHZ0RVb3J1dUM3bVhNOXhZOWF6dHdIUUdXOHhqd2Ruc0NfcFFYeV8xelVZNmR1UWFHZmQtU0dkUnMwZmh6SHpyZTRZSnJr?oc=5>

## HEADWINDS

### Advanced Micro (AMD) Down 6.4% Since Last Earnings Report: Can It Rebound?
- Summary: AMD shares fell 6.4% post-earnings, raising rebound concerns.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE1kN2gzb3BTS0tnNDV1ZXIwYUdnYUtZaVJjVVhwMFJvQlZpWFkwRlRrM1ZGOWhWQjM2cTZrOHNHUEdqcUo0QS10MkYyYUZsVGFJeHVqYm1Zc2VVc0lhRVRndzhJV3h1MDEyeVpLMDIyNWtyWmFjTGdIdlNCNEk2c0k?oc=5>

## CATALYSTS

### AMD's Waymo Deal Is Bigger Than It Looks
- Summary: AMD's Waymo Deal Is Bigger Than It Looks
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOX3NUTkpXNE1KRnRnWVUwWGFHUnNlcXpENUV2ZjBuVVROM3ZIQU05NDFnNWl1YkVhdnBUUVhWV0F5X1dkdWFwZzU2clVxVERXb2JOanFEeGp3aTY4cnFsMXFsSWdzWGtsMFg3VlRkOUZzdF94aTZtaVlhN1FEcFc0NVFJZ1VnUEs3ZXMyNWhmUXlSbVpkWlltcQ?oc=5>

### AMD Stock Soars After Waymo Chooses Advanced Micro’s Processors To Power Robotaxi Fleet
- Summary: AMD Stock Soars After Waymo Chooses Advanced Micro’s Processors To Power Robotaxi Fleet
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPWGVTZThaVEdHXzN5MnRiT2dRNmJSb1F3V1lCTkotUDVYZDRGN0pxOHdKaHNQRHdfd0NEWWVrTDNrNkxDa1RSdWQ1T193ckFaazJPYkR5VFphZF8zbjdVRXZidUVqaWczN0VMc3FJdDBIWnhlcl8tRUs4WVFhbFMzOGZhendXeWNuc3h1TXV1Q0F3RGRRdExBZkpR?oc=5>

### AMD Soars 9% on Multiyear Waymo Chip Deal in One of Physical AI’s “Most Transformative Applications”
- Summary: AMD Soars 9% on Multiyear Waymo Chip Deal in One of Physical AI’s “Most Transformative Applications”
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOUndHUkZtNjhZMXVOZFM5MlhzNW1neXIxa3BqSnExZ0U2TUstS1V4SE5Pd015VjVGSFdTS0pPd2x5dWdRNmtaZmYxd0dhcDhWeks4ejNKOWJDQkpQNU9vTXlHQVNucUV4ajE0bm9mXzVEcDlzNlQ5OGhld2FwN3pUVUlSa0pxSHA4T1FiNkM0Sk5uWlQzWkE?oc=5>

### $1000 Invested In Advanced Micro Devices 10 Years Ago Would Be Worth This Much Today
- Summary: Shows historical growth of AMD shares over a decade.
- Date: 2026-12-01 | Impact: low | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxPdGRBb2MzSkZ2dzNTWUF6ZmVSUXdfakRBdlhFTThmbk4zR01WNEVRTnFadFNwY214cnZSNGhXX05tTWNWRm1kLXZmbGtzTWREczBBcVp0WjhzUVNwaDlWRHRsZGxQZUdnRk1LaXhkRnhvTFdhVjRtOWliN1hFTFF5VGhISUktODNNVGFWbHIwVzROQzNuV3dBczJjWF8zVE1DajJqR0d2dzRNbmdMbEVMUVF4UExGSTBkWkVBZA?oc=5>

### AMD and HPE Shares Fall Despite the Reveal of an Expanded Collaboration
- Summary: AMD and HPE announced expanded collaboration, but shares fell, indicating market skepticism.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQcnBwV0tzMWdvZjZIalZCbUZ0UTltNjdrN3VobkJrUnJRbzFkS2N5Ym9iR053Zkx2d01ULWFCUGoxTlNKZFdURjNIUnB0cGVRYWtxdUtLSEdfd0hjazZQLTItTXJDV1ZhY3pFeVp5RTZkTXU4ZFc5dk9fREY2aGJ1NUtRQnRzNi0xZ2xuZlB1ZWZhOXdxM0R6Sk5USTJZd3JMQm5v?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **104.79** | **11.76** | **71.59** | **44.70** | **811,693,834,240.00 USD** | **125.38** |
| NVDA | 16.30 | 13.61 | 14.68 | 103.20 | 3,635,813,810,176.00 USD | -15.82 |
| INTC | N/A | 2.91 | 18.18 | 20.90 | 335,163,883,520.00 USD | 44.10 |
| AVGO | 41.71 | 16.48 | 32.11 | 85.50 | 1,642,510,548,992.00 USD | -8.93 |

Peers fetched as_of: 2026-12-03; AMD reuses existing data (market data as_of: 2026-12-03); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-03

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 1,584,000,000.00 USD; period 2017-07-02/2017-09-30; fiscal year/reporting period 2018/Q3
- Net income (latest available single quarter): 2,428,000,000.00 USD; period 2026-06-28/2026-09-26; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/2488/000000248826000191/amd-20260926.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMitwFBVV95cUxPeXpnV2JjZDVsYXpIY3RlSlY5NV9rdkpCc3NRa2sxTWJjLS1pb1RueU9jcXFEMGQ2VEdBV3pEQVFHZ0Y0eGpPMFRvWnVhSE1sWm4wS3RmUW83WmVZT0NETVRqaFVPVEczMUdBRU0tMmk2N01BSWZfXzYydnduWUw3cTYzQU5YalFhbWppc0JsX1VpRTZsMEtJa0tBNEVSeV9BTVpsSHhULVhtaVJxbC1rbzV1UHNwVVk?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPV1hqUmNIM3AyRkswYmNYZmREd1hTcEN2N0xQSi1WejktUjBRVS1WdEk4TVhWcDYyc1RQMVVTa0phR3JZOHpfUThmVl92VnVKV002Q2RTb0JoOWtfRm9zTGkxMjJjN0Y2QTMxNXl6V3g1V3NURVFia1hTWUpOcXVEdzd3b1RRTXdPMm5uRkxaUkdMMWxoY2c?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNcVNIcUpwQUVRZEtCamVPXzRCaUZ0WDh2blYwSWl6SGsyVkRYSzBzb0JzYndBbXRrTmxxMnNQMDBZZk1oY250WFJjS0FGTmdUUGxfenRpdFNlUTlpcGVRUHpXWTVUUkEyNjg4MHRGbGFfWl9YWjdmdFltQ1lYQ3JVOHpUWWE4LVB1ZHFhYy10cEZMT1ZLbGgxVFZSVks2SW8wbDZ1V3dkZkI?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOU1ZYVWNhR1VrUGJpNFpMSVJaWkFaR0RfTkctRHR3TnczclVnNXE2UzRpb01ZZ2JSQUFOUXFCUmMtSk4wdnhranV2d0VldFFJU08wU0J3R1BMaS1mN2dkS1N2TEl4S012UlFOUnJzWFBOYXp1WGNHc1oyR1VrUGVuRndQYzUxX3YtSTBmNTlIS1UxVDJL?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOdXNvSWJUdTVPam52WHRWRWRGWGJuQnpxM1J4Z3liOHRSaHpManpNUjZMdjd4VVc1SkFGV01SZ2hReExqdzVvdXBLdHdUOGQzR0p4RFl3UHQzWXpMQ2prVjkySFo2OWRVdFc4VF9vU2JZWnBZbW9nOGcxb002c3MxcG54eUFMTWs3SVdBd09LeU4yUHBhbzk1ODc1RmpveXc?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNRkUzQ0hVVDRIV2txQldoSGtIWDRZNVVIdGpyWFFDcXI3YTBCMmJ3elBFeGFoaGZzTEdBQy1xcml1U3NqVEx0NVBqRmtzSG1GTDNRc1NpVWlxaVVaY1g2eUFVUEZPdHNtU2MyUzJWQ05hWHl2WDlOa1NfcmotV0Fic1BRQVd3SU94cG1tWXFvLW5ucXc?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxNQ0pySnhMbTFxcF9va1JxTkFIRjRQa2RKWko4LUNES2VvSG5rX3M0S184cnQ5VS1SclZMN29RaXdyZDIwLTNsY3hBMUhnRVRKZFJvZ0drRW1SWllSV29IalhnRGJ0T1I5dzJfWXBPaGhicUVWUmU1UG5Oa0ZNYUttS2tJUmYzOHN5MTMzZlZWQTgzSklZYXZwamhaajRWLS1fNUctbFVEQWtMZm9oVzJ2dWJZWQ?oc=5
- https://news.google.com/rss/articles/CBMi5AFBVV95cUxQd3cwVFRoS2loU3V6V0pfWVU0dnFrcnRabUUwNWtJME50MURhUnRaT1JHMUtZMExUOTItT0hwVGw1ZjlqYjk4WWxFYkpPVURtcHRGWEJrZUNqNjZCMGRtalM1RHdHQlFOUEt6ejlkODFiWUU0U2dOMlB3V2l5QjVHTDBtdG9MbThHNmVJWjI1b2oyWDJCUzZRQTFGYTFObUVCN1AzRmZDOXpHOTlmRUZsQkdpN3hJZGVZcUFhNFI4OW9LaTBFNG5uLWQ2R2N6WXFKbXB0OG95QndsVVBUYmdfa0hiMWg?oc=5
- https://news.google.com/rss/articles/CBMid0FVX3lxTFBlTngtdFdGNWpJU0tRNzFNR0F4TVNSWW5kZ2xZb216aHlDWlhFbHB2UTJHZ0RVb3J1dUM3bVhNOXhZOWF6dHdIUUdXOHhqd2Ruc0NfcFFYeV8xelVZNmR1UWFHZmQtU0dkUnMwZmh6SHpyZTRZSnJr?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxPR05oSzZjU0NqZnBKMlVKWTUxbV9NbDY1NmxpZUlKRGlBYUc3TXc4RjJiT3doemk4VC1hMW9LV1FJbllDZEc2VXpaR0liNVZMZ2pzeFU1cDZQcTZ5YlUwMTNBU1JVa1hZSnZpSVlhMFphUWZqb1QyakJFNlZCNjVyR1M0emIxRXkyeEJsaQ?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE1kN2gzb3BTS0tnNDV1ZXIwYUdnYUtZaVJjVVhwMFJvQlZpWFkwRlRrM1ZGOWhWQjM2cTZrOHNHUEdqcUo0QS10MkYyYUZsVGFJeHVqYm1Zc2VVc0lhRVRndzhJV3h1MDEyeVpLMDIyNWtyWmFjTGdIdlNCNEk2c0k?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOX3NUTkpXNE1KRnRnWVUwWGFHUnNlcXpENUV2ZjBuVVROM3ZIQU05NDFnNWl1YkVhdnBUUVhWV0F5X1dkdWFwZzU2clVxVERXb2JOanFEeGp3aTY4cnFsMXFsSWdzWGtsMFg3VlRkOUZzdF94aTZtaVlhN1FEcFc0NVFJZ1VnUEs3ZXMyNWhmUXlSbVpkWlltcQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPWGVTZThaVEdHXzN5MnRiT2dRNmJSb1F3V1lCTkotUDVYZDRGN0pxOHdKaHNQRHdfd0NEWWVrTDNrNkxDa1RSdWQ1T193ckFaazJPYkR5VFphZF8zbjdVRXZidUVqaWczN0VMc3FJdDBIWnhlcl8tRUs4WVFhbFMzOGZhendXeWNuc3h1TXV1Q0F3RGRRdExBZkpR?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOUndHUkZtNjhZMXVOZFM5MlhzNW1neXIxa3BqSnExZ0U2TUstS1V4SE5Pd015VjVGSFdTS0pPd2x5dWdRNmtaZmYxd0dhcDhWeks4ejNKOWJDQkpQNU9vTXlHQVNucUV4ajE0bm9mXzVEcDlzNlQ5OGhld2FwN3pUVUlSa0pxSHA4T1FiNkM0Sk5uWlQzWkE?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxPdGRBb2MzSkZ2dzNTWUF6ZmVSUXdfakRBdlhFTThmbk4zR01WNEVRTnFadFNwY214cnZSNGhXX05tTWNWRm1kLXZmbGtzTWREczBBcVp0WjhzUVNwaDlWRHRsZGxQZUdnRk1LaXhkRnhvTFdhVjRtOWliN1hFTFF5VGhISUktODNNVGFWbHIwVzROQzNuV3dBczJjWF8zVE1DajJqR0d2dzRNbmdMbEVMUVF4UExGSTBkWkVBZA?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQcnBwV0tzMWdvZjZIalZCbUZ0UTltNjdrN3VobkJrUnJRbzFkS2N5Ym9iR053Zkx2d01ULWFCUGoxTlNKZFdURjNIUnB0cGVRYWtxdUtLSEdfd0hjazZQLTItTXJDV1ZhY3pFeVp5RTZkTXU4ZFc5dk9fREY2aGJ1NUtRQnRzNi0xZ2xuZlB1ZWZhOXdxM0R6Sk5USTJZd3JMQm5v?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
