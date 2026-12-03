# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-12-02**
- Market data as_of: **2026-12-02**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-12-02**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-03T23:48:00.117764+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 3, 'ai': 8, 'unknown': 0, 'irrelevant': 11})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 12 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 22.73%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 457.7500 |
| Return 1D (%) | -1.2832 |
| Return 1W (%) | 12.7380 |
| Return 1M (%) | -1.9471 |
| Return YTD (%) | 113.7421 |
| Return 1Y (%) | 112.6696 |
| Annualized volatility (%) | 75.7786 |
| Beta vs SPY | 3.3047 |
| Max drawdown (%) | -37.7290 |
| Sharpe (rf=0) | 1.3795 |
| Downside deviation (rf=0, %) | 50.1309 |
| Sortino (rf=0) | 2.0853 |
| Historical VaR 95% (1D, %) | 7.1739 |
| Historical ES 95% (1D, %) | 10.2670 |
| Correlation vs SPY | 0.6549 |
| Tracking error vs SPY (%) | 66.9144 |
| P/E (trailing) | 104.79 |
| P/B | 11.76 |
| EV/EBITDA | 66.78 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 27.85 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 0.91 |
| MA50 | 536.9420 |
| Close vs MA50 (%) | -14.7487 |
| MA200 | 437.6791 |
| Close vs MA200 (%) | 4.5858 |
| RSI (14, Wilder) | 46.0029 |
| MACD (12,26) | -25.4252 |
| MACD signal (9) | -23.9013 |
| MACD histogram | -1.5239 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMD': 294, 'SPY': 294}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 457.7500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.2832 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 12.7380 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.9471 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 113.7421 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 112.6696 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 75.7786 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 50.1309 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.0853 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.1739 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.2670 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6549 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 66.9144 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.3047 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.7290 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.3795 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 27.8543 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9064 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 104.7927 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.0029 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.5239 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -14.7487 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 4.5858 -> Slightly above the moving-average trend level.

## TAILWINDS

### How AI Design Gains Will Impact AMD Stock Investors
- Summary: AI design improvements may boost AMD's market perception and investor confidence.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxPV1hqUmNIM3AyRkswYmNYZmREd1hTcEN2N0xQSi1WejktUjBRVS1WdEk4TVhWcDYyc1RQMVVTa0phR3JZOHpfUThmVl92VnVKV002Q2RTb0JoOWtfRm9zTGkxMjJjN0Y2QTMxNXl6V3g1V3NURVFia1hTWUpOcXVEdzd3b1RRTXdPMm5uRkxaUkdMMWxoY2c?oc=5>

### AMD Had a Negative November but It's Up 8% Today: Can the Buyers Get AMD Stock to $600 This Year?
- Summary: Recent stock rally suggests potential upside, though past month was weak.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxOZXpMV25WX0x3cFlncVVUWXdkX0pSbk1KcWpobU1xaTZpd2I4M2QxSlkyU0FBMUNqZU9aU0JwVjRzUWpOSkVZdk5HZW43UHlBUm80SDRVaERReEtmOUpXUjY0NHE3d293NmtTN2hCX3FNVncwb1d3NV9xajZEanZ6TTRFWDVaOTBNb0otQ1BUaUYwbkp1aXR3Zy1UTExiTEs1SEJjRjdkeUx0SVBUVkwtRVcxMXI0V2pidmpjMkRHd1lzUFJNTGhueU51a3BpMFRyS1E?oc=5>

## HEADWINDS

### AMD's Insider Selling May Be Distracting Investors From Its 2027 Growth Potential
- Summary: Insider selling may signal internal concerns, potentially dampening investor confidence in AMD's long-term growth prospects.
- Date: 2026-12-01 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPS0NCYmhRdmVvbE50RTBxTGx5OWNONmJrbkVHaXBKRERaRjNRdTdHQWd0N3FielhIVF8xWnM3NG9icE02dXlOZ1dIVEEwZEJwS1hSa3ZmWXM4dTNPN2R1eGdlVjJ1dW9JSjltU2hQdHdnajFtby1xR0g5ajd1YktqYTcwQ1phSVNvSUsxNXpCY2x0VTA4Y3VWRGJFWjBmTEVjRzFR?oc=5>

## CATALYSTS

### AMD Soars 9% on Multiyear Waymo Chip Deal in One of Physical AI’s “Most Transformative Applications”
- Summary: AMD Soars 9% on Multiyear Waymo Chip Deal in One of Physical AI’s “Most Transformative Applications”
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxOTmFpVGswTWhJLXZaZmc2bklvOG9SRTljaE90c1BDMnNQbFk1QnIwblZWM0RDWU1uQWd4R2Iza0wxbDIzckdxdnA5XzRoXzMydjlCNURDSThCX3ozU2RzUmpWOG5Wd1NVR2RyMEx6enBBV1BqU1NfNC14akN5blZCemwxR2RCMzBnREhVR2VoUkVyeGhqalFtejBhRW1LRm5MWUNfOVpoa2s1R3owdGthSHU1SlFXWGpxQ3JrbmdkNA?oc=5>

### AMD Stock Soars After Waymo Chooses Advanced Micro’s Processors To Power Robotaxi Fleet
- Summary: AMD Stock Soars After Waymo Chooses Advanced Micro’s Processors To Power Robotaxi Fleet
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPWGVTZThaVEdHXzN5MnRiT2dRNmJSb1F3V1lCTkotUDVYZDRGN0pxOHdKaHNQRHdfd0NEWWVrTDNrNkxDa1RSdWQ1T193ckFaazJPYkR5VFphZF8zbjdVRXZidUVqaWczN0VMc3FJdDBIWnhlcl8tRUs4WVFhbFMzOGZhendXeWNuc3h1TXV1Q0F3RGRRdExBZkpR?oc=5>

### AMD's Waymo Deal Is Bigger Than It Looks
- Summary: AMD's Waymo Deal Is Bigger Than It Looks
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOX3NUTkpXNE1KRnRnWVUwWGFHUnNlcXpENUV2ZjBuVVROM3ZIQU05NDFnNWl1YkVhdnBUUVhWV0F5X1dkdWFwZzU2clVxVERXb2JOanFEeGp3aTY4cnFsMXFsSWdzWGtsMFg3VlRkOUZzdF94aTZtaVlhN1FEcFc0NVFJZ1VnUEs3ZXMyNWhmUXlSbVpkWlltcQ?oc=5>

### AMD Stock Spikes Despite US AI Export Rules, Security Scrutiny
- Summary: AMD shares rise amid AI export rule concerns, reflecting market optimism.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQZm1qTWpXQzBhaW1JcmhPYjRxOVpNM0lFVm42TGlTSjZSLVFrTzZINHZINmU4bmpKZnVVbFVjajNTQmZuT25NM3JmTW9mVW9ucEZrcW9jUjdYTGpobzZUX2Q0ZTQtOHlOeEpvRjdUU0VObkpHMjRDQ1VhclZfdWc2Z21pcFVCaEotMTZKb2FBX2ROUmIxa3UwSUh4SmxGb3U1bHNmTHNqWHBleTJTb1AwLXhZM0Q?oc=5>

### Prediction: This Is What Will Happen to AMD Stock in December
- Summary: Speculates on AMD stock performance in December.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNQTR5dlR6Mlg1VG5rZl9ycURFc25BOFQ3NzhuWTlUa0RuQ3Zsd1hfOFFqVVFXU3Vwc2NFRldzRUtuQzVjZzByclpOOW9MeW56aWdaMWU0ZnlZOW1GcGtfVHV0UzllQlZnaHBVZXZ0ajhuYVctdnIyaGwtMHpfTmFsa1R6OC0zM3R5ZW1ad0VUTkFRSVFjQzJweFBnM09DbzFMejFOQ1VR?oc=5>

### $1000 Invested In Advanced Micro Devices 10 Years Ago Would Be Worth This Much Today
- Summary: Shows historical growth of AMD shares over a decade.
- Date: 2026-12-01 | Impact: low | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxPdGRBb2MzSkZ2dzNTWUF6ZmVSUXdfakRBdlhFTThmbk4zR01WNEVRTnFadFNwY214cnZSNGhXX05tTWNWRm1kLXZmbGtzTWREczBBcVp0WjhzUVNwaDlWRHRsZGxQZUdnRk1LaXhkRnhvTFdhVjRtOWliN1hFTFF5VGhISUktODNNVGFWbHIwVzROQzNuV3dBczJjWF8zVE1DajJqR0d2dzRNbmdMbEVMUVF4UExGSTBkWkVBZA?oc=5>

### Bernstein Keeps Their Buy Rating on Advanced Micro Devices (AMD)
- Summary: Bernstein maintains a buy rating for AMD, signaling confidence in the company's prospects.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi3wFBVV95cUxObFBmZlpxSU5mTXZ2d05qcEdzcUt3NktJa0hEenRlNzRRRWxMUThjOTR4QnhzZ2tWem1XWDlqLUpFWlFYT19YS1JlaUN1QlJPQmZmY282a25XX2ZNNGZnSHB1SkRNTlhpTjBvcFJOcmMyM2dJWm1NbEN2aXJZY0VBSnh1cWNRNFF3LTlwMG5UcWcxUC0wMHRRNVlzOUJEMlhySUxZNE5vQ0RuMFFFYnBCWVlYY285SmRmMm5Xd3FCemFiSnlocWRuaVdXM3RRbTdacFRuWTFjRXNLVXNkNzVZ?oc=5>

### AMD and HPE Shares Fall Despite the Reveal of an Expanded Collaboration
- Summary: AMD and HPE announced expanded collaboration, but shares fell, indicating market skepticism.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQcnBwV0tzMWdvZjZIalZCbUZ0UTltNjdrN3VobkJrUnJRbzFkS2N5Ym9iR053Zkx2d01ULWFCUGoxTlNKZFdURjNIUnB0cGVRYWtxdUtLSEdfd0hjazZQLTItTXJDV1ZhY3pFeVp5RTZkTXU4ZFc5dk9fREY2aGJ1NUtRQnRzNi0xZ2xuZlB1ZWZhOXdxM0R6Sk5USTJZd3JMQm5v?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **104.79** | **11.76** | **66.78** | **44.70** | **811,693,834,240.00 USD** | **112.67** |
| NVDA | 16.17 | 13.61 | 14.79 | 103.20 | 3,635,813,810,176.00 USD | -16.06 |
| INTC | N/A | 2.91 | 18.18 | 20.90 | 335,163,883,520.00 USD | 39.18 |
| AVGO | 43.94 | 16.48 | 32.11 | 85.50 | 1,642,510,548,992.00 USD | -10.14 |

Peers fetched as_of: 2026-12-02; AMD reuses existing data (market data as_of: 2026-12-02); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-02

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

- https://news.google.com/rss/articles/CBMilgFBVV95cUxPV1hqUmNIM3AyRkswYmNYZmREd1hTcEN2N0xQSi1WejktUjBRVS1WdEk4TVhWcDYyc1RQMVVTa0phR3JZOHpfUThmVl92VnVKV002Q2RTb0JoOWtfRm9zTGkxMjJjN0Y2QTMxNXl6V3g1V3NURVFia1hTWUpOcXVEdzd3b1RRTXdPMm5uRkxaUkdMMWxoY2c?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxOZXpMV25WX0x3cFlncVVUWXdkX0pSbk1KcWpobU1xaTZpd2I4M2QxSlkyU0FBMUNqZU9aU0JwVjRzUWpOSkVZdk5HZW43UHlBUm80SDRVaERReEtmOUpXUjY0NHE3d293NmtTN2hCX3FNVncwb1d3NV9xajZEanZ6TTRFWDVaOTBNb0otQ1BUaUYwbkp1aXR3Zy1UTExiTEs1SEJjRjdkeUx0SVBUVkwtRVcxMXI0V2pidmpjMkRHd1lzUFJNTGhueU51a3BpMFRyS1E?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPS0NCYmhRdmVvbE50RTBxTGx5OWNONmJrbkVHaXBKRERaRjNRdTdHQWd0N3FielhIVF8xWnM3NG9icE02dXlOZ1dIVEEwZEJwS1hSa3ZmWXM4dTNPN2R1eGdlVjJ1dW9JSjltU2hQdHdnajFtby1xR0g5ajd1YktqYTcwQ1phSVNvSUsxNXpCY2x0VTA4Y3VWRGJFWjBmTEVjRzFR?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxOTmFpVGswTWhJLXZaZmc2bklvOG9SRTljaE90c1BDMnNQbFk1QnIwblZWM0RDWU1uQWd4R2Iza0wxbDIzckdxdnA5XzRoXzMydjlCNURDSThCX3ozU2RzUmpWOG5Wd1NVR2RyMEx6enBBV1BqU1NfNC14akN5blZCemwxR2RCMzBnREhVR2VoUkVyeGhqalFtejBhRW1LRm5MWUNfOVpoa2s1R3owdGthSHU1SlFXWGpxQ3JrbmdkNA?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOUndHUkZtNjhZMXVOZFM5MlhzNW1neXIxa3BqSnExZ0U2TUstS1V4SE5Pd015VjVGSFdTS0pPd2x5dWdRNmtaZmYxd0dhcDhWeks4ejNKOWJDQkpQNU9vTXlHQVNucUV4ajE0bm9mXzVEcDlzNlQ5OGhld2FwN3pUVUlSa0pxSHA4T1FiNkM0Sk5uWlQzWkE?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPWGVTZThaVEdHXzN5MnRiT2dRNmJSb1F3V1lCTkotUDVYZDRGN0pxOHdKaHNQRHdfd0NEWWVrTDNrNkxDa1RSdWQ1T193ckFaazJPYkR5VFphZF8zbjdVRXZidUVqaWczN0VMc3FJdDBIWnhlcl8tRUs4WVFhbFMzOGZhendXeWNuc3h1TXV1Q0F3RGRRdExBZkpR?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOX3NUTkpXNE1KRnRnWVUwWGFHUnNlcXpENUV2ZjBuVVROM3ZIQU05NDFnNWl1YkVhdnBUUVhWV0F5X1dkdWFwZzU2clVxVERXb2JOanFEeGp3aTY4cnFsMXFsSWdzWGtsMFg3VlRkOUZzdF94aTZtaVlhN1FEcFc0NVFJZ1VnUEs3ZXMyNWhmUXlSbVpkWlltcQ?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQZm1qTWpXQzBhaW1JcmhPYjRxOVpNM0lFVm42TGlTSjZSLVFrTzZINHZINmU4bmpKZnVVbFVjajNTQmZuT25NM3JmTW9mVW9ucEZrcW9jUjdYTGpobzZUX2Q0ZTQtOHlOeEpvRjdUU0VObkpHMjRDQ1VhclZfdWc2Z21pcFVCaEotMTZKb2FBX2ROUmIxa3UwSUh4SmxGb3U1bHNmTHNqWHBleTJTb1AwLXhZM0Q?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNQTR5dlR6Mlg1VG5rZl9ycURFc25BOFQ3NzhuWTlUa0RuQ3Zsd1hfOFFqVVFXU3Vwc2NFRldzRUtuQzVjZzByclpOOW9MeW56aWdaMWU0ZnlZOW1GcGtfVHV0UzllQlZnaHBVZXZ0ajhuYVctdnIyaGwtMHpfTmFsa1R6OC0zM3R5ZW1ad0VUTkFRSVFjQzJweFBnM09DbzFMejFOQ1VR?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxPdGRBb2MzSkZ2dzNTWUF6ZmVSUXdfakRBdlhFTThmbk4zR01WNEVRTnFadFNwY214cnZSNGhXX05tTWNWRm1kLXZmbGtzTWREczBBcVp0WjhzUVNwaDlWRHRsZGxQZUdnRk1LaXhkRnhvTFdhVjRtOWliN1hFTFF5VGhISUktODNNVGFWbHIwVzROQzNuV3dBczJjWF8zVE1DajJqR0d2dzRNbmdMbEVMUVF4UExGSTBkWkVBZA?oc=5
- https://news.google.com/rss/articles/CBMi3wFBVV95cUxObFBmZlpxSU5mTXZ2d05qcEdzcUt3NktJa0hEenRlNzRRRWxMUThjOTR4QnhzZ2tWem1XWDlqLUpFWlFYT19YS1JlaUN1QlJPQmZmY282a25XX2ZNNGZnSHB1SkRNTlhpTjBvcFJOcmMyM2dJWm1NbEN2aXJZY0VBSnh1cWNRNFF3LTlwMG5UcWcxUC0wMHRRNVlzOUJEMlhySUxZNE5vQ0RuMFFFYnBCWVlYY285SmRmMm5Xd3FCemFiSnlocWRuaVdXM3RRbTdacFRuWTFjRXNLVXNkNzVZ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQcnBwV0tzMWdvZjZIalZCbUZ0UTltNjdrN3VobkJrUnJRbzFkS2N5Ym9iR053Zkx2d01ULWFCUGoxTlNKZFdURjNIUnB0cGVRYWtxdUtLSEdfd0hjazZQLTItTXJDV1ZhY3pFeVp5RTZkTXU4ZFc5dk9fREY2aGJ1NUtRQnRzNi0xZ2xuZlB1ZWZhOXdxM0R6Sk5USTJZd3JMQm5v?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
