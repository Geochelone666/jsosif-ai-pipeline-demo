# VRTX Intelligence Report

- ticker: **VRTX**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/VRTX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/VRTX/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T09:55:33.506221+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 12, 'rule': 2, 'ai': 5, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/VRTX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'negative_sentiment_in_tailwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 12 unique headlines; 10 named publishers; 0 exact duplicates; 12 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 546.0500 |
| Return 1D (%) | -0.2357 |
| Return 1W (%) | 5.4700 |
| Return 1M (%) | -0.1901 |
| Return YTD (%) | 20.4451 |
| Return 1Y (%) | 19.8845 |
| Annualized volatility (%) | 30.2717 |
| Beta vs SPY | 0.4018 |
| Max drawdown (%) | -15.2113 |
| Sharpe (rf=0) | 0.8535 |
| Downside deviation (rf=0, %) | 18.9482 |
| Sortino (rf=0) | 1.3636 |
| Historical VaR 95% (1D, %) | 2.9212 |
| Historical ES 95% (1D, %) | 3.6618 |
| Correlation vs SPY | 0.2011 |
| Tracking error vs SPY (%) | 31.0074 |
| P/E (trailing) | 35.14 |
| P/B | 6.62 |
| EV/EBITDA | 27.18 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 27.42 |
| Gross margin (%) | 54.81 |
| Operating margin (%) | 37.79 |
| Return on equity (%) | 20.80 |
| Free cash flow yield (%) | 1.69 |
| MA50 | 527.5654 |
| Close vs MA50 (%) | 3.5038 |
| MA200 | 488.2829 |
| Close vs MA200 (%) | 11.8307 |
| RSI (14, Wilder) | 53.8474 |
| MACD (12,26) | 2.3166 |
| MACD signal (9) | 2.3893 |
| MACD histogram | -0.0728 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'VRTX': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 546.0500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.2357 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 5.4700 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.1901 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 20.4451 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 19.8845 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 30.2717 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 18.9482 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.3636 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9212 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.6618 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2011 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.0074 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4018 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.2113 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.8535 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 27.4161 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.8090 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7920 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 20.8020 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.6886 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 35.1384 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 53.8474 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0728 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.5038 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 11.8307 -> Clearly above the moving-average trend level.

## TAILWINDS

### Vertex Pharmaceuticals (VRTX) Stock Looks Undervalued After A 153% Five Year Gain
- Summary: Vertex Pharmaceuticals (VRTX) Stock Looks Undervalued After A 153% Five Year Gain
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi6wFBVV95cUxPdVp6dlRyRlkyNjdiTE5BTVI4QWk1aUl4Y0M0RnhCaDEteGd4WFlwUldST2JpOXo1R1lYbWd1R2dyZFA2amRMQmtONmJjSmphTVRTVG5KUTVUczIzb29IZlViWm1uOS05R2tXV0MxSEhNWVJsWm5ZWEc4VlNDU0ZndUV6N1N2T2xaZDlkaFJvT3RNdURTdW1kOHpUV0dfNFBzOUJpZk9OSXp1VHVqaDRpd2lLTUd2bjJqa3lSSWxYeVlsSFg4S3FPU3Yya19rMldDWXZmbGF6ZzRJNkw1OF8wWG9ub25ZcF9uN0xz0gHwAUFVX3lxTE9qNUZTMHU2YkM5T3ZxYXVxUUVqX1VXcUdHd3lZQWRaZlJxdWVoVGlRWndUako2dGxPS2NPWFM3UEFONV94ZDNRcS1CY1VlMEtDc3d0SkJYTDdHbno1bDVoYzl3TUF6TWtJUTg4NlF0NVNpRGZ3TGVVdW16Tjc2eTdwSHl1ZEtoWmlaR3FKck5DMTVSUS1jTkdRRXB0SEhUT3VJUGJMa1NPQ3c1ZU1UTFJQd2NnUWJkeTFtbk10aXZHVlNEZDhaRVFMV1RfMTd1NDhpN1JENkFUYXRYMzEwQzFlRkw5VS1rampZd0FJeUs5SQ?oc=5>

### Vertex Analysis - Is VRTX Going Lower? - Vertex Pharmaceuticals (NASDAQ:VRTX)
- Summary: Analyst review questions future upside, suggesting potential downside risk.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPU04yckdPMkExWG5ZOHRrY2dDQnpibHNLZlkyc2RoV19VampLZDFHSWNwWVIwVzR4b2JyMV9pN1pHZDZCeUZZVXdEVTcyb1RTWTFKSDZjalFMVE5HRDhEaXEtY2FKSVRGNUtFb3FRTzQ0YzUycld1b0pyUGNLNl90Z190UG5iQ19Sd0NUYnFuV3l0X2NzWlFCSVc2M0dkSzU5NlNKOXU5OHFadW1MQzBlWmJwSVlDXzdDN1BCaVlR?oc=5>

### Vertex Pharmaceuticals Up 22% in 6 Months: How to Play the Stock?
- Summary: Stock surged 22% over six months, attracting investor interest.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxNc3VWTGxCOU9la2dsSHZJVzk1WTlDNzhuc25YdGRSRFpFLTBnaVhtdjZnaVJzRFBiQTRlWFBGSmpKdUJkNi1hUThXdHo3alk1cmVVZG81cjBNLTRtVjBqdU5ULXhSV0hRREl5TE03eWFwdlJyUWdYVEN1cnhFVklQWEpQWUptNnktWFNRbTljXzdKenFYSGkzaTJQU0lvNld3dXVJNTFRcXpvRmszQWhlUWR0VXlEdVVNSUE?oc=5>

### 5 Big Funds Bought Vertex Pharmaceuticals Last Quarter, While 6 Sold. Who’s Right?
- Summary: Large funds increased holdings in Vertex, indicating confidence, while others reduced positions, reflecting mixed sentiment.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxPcDRLZTRPbmpwNHRnd2RyeXk3Y2g3RTVLaFpWOXJrS2JvekQ4MlpHa1l2aXBKV01TcXhiX2FfSjVQU1VZckNSLWo1cmNoYW9NdUxyMjB4LUFFVUpsazdQRUtnbmhQMmt5STloYUFMLURnQUJXbXhXQTFudUdvYUtYTEFwYndtRnZiRG1WYWRtZEcxUmFtcWpxOVlsa0RmRXpITVp4cmM2djI?oc=5>

## HEADWINDS

### VRTX Stock Continues To Slide On FDA Review Delay For Kidney Drug: Canaccord Terms It ‘Incrementally Negative’
- Summary: VRTX Stock Continues To Slide On FDA Review Delay For Kidney Drug: Canaccord Terms It ‘Incrementally Negative’
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigAJBVV95cUxOUHIxRDBOeF9MS1JWanhzVFoxdVY0MGFjOFRQNm9PVkZUOWxfUExHOFhKQ0tKeE1meGxJeVdiR1U1OW1pWk5UbVBFUlEtMDFoZlhKd2Z2cnFVME9GWm9obUdhb0NxcUozaU13dkt3c0RUQm9VMnNORmdKTGRrM3ZTV2Q3NUZkMmQ1TkZXckhEbldCaktlZkpVdWlQYm5QNm1fbHRFNWxCZUtFdmVBc2M0dmo4MDFocjYwMWxnUmJPYzZuMldVWWxxS0o2SW9BR1ZTOWVxbjhtQ2w5WHcyNGxoWnllNzB5MkxFZXJNT3JhZ1lYUk5iLUFBeDMwMmEyMVNY?oc=5>

### Vertex (VRTX) Down 2.1% Since Last Earnings Report: Can It Rebound?
- Summary: Stock fell 2.1% post-earnings, questioning rebound potential.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxPZ0MwX1RCcjdHNzF4cVVxa1BkVDZ5V1ZXVTR5UE9ON1Fyd1dvWVNHUWU4NnJialkwWG84dUZGVnoyYTl2a0dkQmpMcGxJQ0pkRzZqUTRzeWY2RzZUTGpjYjJjN2I2VnNzNE5EcFpkWmV3RVpMdjBYcFR2Q3FrRFpDYTFnZVpFajVRUTYxS1B1cG8?oc=5>

## CATALYSTS

### Analysts Are Bullish on Top Healthcare Stocks: Palvella Therapeutics (PVLA), Vertex Pharmaceuticals (VRTX)
- Summary: Analysts express positive outlook for Vertex, indicating potential upside.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgJBVV95cUxOSTFDcC1VOVc3S0laNU5rRnNVLVo4U1c5UnN6TjZ2VjlmRC1uZFY3M3RVanp6ekpKRTBYLTdUVUVvUFBFUk1rd0xMallPcU5WbTBNZ1lNLU4wblJULWxYTDE5bXNhdFYzdmJmZGhQTUZ0aEstdk92M3pUaEFyV1B5Si1oNUU4eG5HTGdUYVZTc01fUFZYQ2ViRVhyendvVW9RNm5sQWJYUXZid3AwYzVoS3M2XzVmTUNWb2duODFKNzZ5QVA3VWoyTUVYX0xRVDBZd2dtRUpCQXlHSzExQlE5dGFCTGp6U2MyMUZVcG8wQnZQdXJVa0oyWUhDZnBGSkRSSjdYMElEcXBpSlUzWVZpRzNPNUsxZw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **VRTX** | **35.14** | **6.62** | **27.18** | **11.80** | **138,444,242,944.00 USD** | **19.88** |
| REGN | 22.88 | 3.10 | 17.23 | 36.30 | 107,092,320,256.00 USD | 44.82 |
| BIIB | 127.70 | 2.30 | 15.17 | 10.60 | 43,605,487,616.00 USD | 62.71 |
| AMGN | 27.90 | 18.14 | 17.08 | 8.50 | 260,319,068,160.00 USD | 49.73 |

Peers fetched as_of: 2026-12-07; VRTX reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-02-11 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-07

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 640,799,000.00 USD; period 2018-01-01/2018-03-31; fiscal year/reporting period 2018/Q1
- Net income (latest available single quarter): 653,600,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/875320/000087532026000291/vrtx-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi6wFBVV95cUxPdVp6dlRyRlkyNjdiTE5BTVI4QWk1aUl4Y0M0RnhCaDEteGd4WFlwUldST2JpOXo1R1lYbWd1R2dyZFA2amRMQmtONmJjSmphTVRTVG5KUTVUczIzb29IZlViWm1uOS05R2tXV0MxSEhNWVJsWm5ZWEc4VlNDU0ZndUV6N1N2T2xaZDlkaFJvT3RNdURTdW1kOHpUV0dfNFBzOUJpZk9OSXp1VHVqaDRpd2lLTUd2bjJqa3lSSWxYeVlsSFg4S3FPU3Yya19rMldDWXZmbGF6ZzRJNkw1OF8wWG9ub25ZcF9uN0xz0gHwAUFVX3lxTE9qNUZTMHU2YkM5T3ZxYXVxUUVqX1VXcUdHd3lZQWRaZlJxdWVoVGlRWndUako2dGxPS2NPWFM3UEFONV94ZDNRcS1CY1VlMEtDc3d0SkJYTDdHbno1bDVoYzl3TUF6TWtJUTg4NlF0NVNpRGZ3TGVVdW16Tjc2eTdwSHl1ZEtoWmlaR3FKck5DMTVSUS1jTkdRRXB0SEhUT3VJUGJMa1NPQ3c1ZU1UTFJQd2NnUWJkeTFtbk10aXZHVlNEZDhaRVFMV1RfMTd1NDhpN1JENkFUYXRYMzEwQzFlRkw5VS1rampZd0FJeUs5SQ?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPU04yckdPMkExWG5ZOHRrY2dDQnpibHNLZlkyc2RoV19VampLZDFHSWNwWVIwVzR4b2JyMV9pN1pHZDZCeUZZVXdEVTcyb1RTWTFKSDZjalFMVE5HRDhEaXEtY2FKSVRGNUtFb3FRTzQ0YzUycld1b0pyUGNLNl90Z190UG5iQ19Sd0NUYnFuV3l0X2NzWlFCSVc2M0dkSzU5NlNKOXU5OHFadW1MQzBlWmJwSVlDXzdDN1BCaVlR?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxNc3VWTGxCOU9la2dsSHZJVzk1WTlDNzhuc25YdGRSRFpFLTBnaVhtdjZnaVJzRFBiQTRlWFBGSmpKdUJkNi1hUThXdHo3alk1cmVVZG81cjBNLTRtVjBqdU5ULXhSV0hRREl5TE03eWFwdlJyUWdYVEN1cnhFVklQWEpQWUptNnktWFNRbTljXzdKenFYSGkzaTJQU0lvNld3dXVJNTFRcXpvRmszQWhlUWR0VXlEdVVNSUE?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPcDRLZTRPbmpwNHRnd2RyeXk3Y2g3RTVLaFpWOXJrS2JvekQ4MlpHa1l2aXBKV01TcXhiX2FfSjVQU1VZckNSLWo1cmNoYW9NdUxyMjB4LUFFVUpsazdQRUtnbmhQMmt5STloYUFMLURnQUJXbXhXQTFudUdvYUtYTEFwYndtRnZiRG1WYWRtZEcxUmFtcWpxOVlsa0RmRXpITVp4cmM2djI?oc=5
- https://news.google.com/rss/articles/CBMigAJBVV95cUxOUHIxRDBOeF9MS1JWanhzVFoxdVY0MGFjOFRQNm9PVkZUOWxfUExHOFhKQ0tKeE1meGxJeVdiR1U1OW1pWk5UbVBFUlEtMDFoZlhKd2Z2cnFVME9GWm9obUdhb0NxcUozaU13dkt3c0RUQm9VMnNORmdKTGRrM3ZTV2Q3NUZkMmQ1TkZXckhEbldCaktlZkpVdWlQYm5QNm1fbHRFNWxCZUtFdmVBc2M0dmo4MDFocjYwMWxnUmJPYzZuMldVWWxxS0o2SW9BR1ZTOWVxbjhtQ2w5WHcyNGxoWnllNzB5MkxFZXJNT3JhZ1lYUk5iLUFBeDMwMmEyMVNY?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPZ0MwX1RCcjdHNzF4cVVxa1BkVDZ5V1ZXVTR5UE9ON1Fyd1dvWVNHUWU4NnJialkwWG84dUZGVnoyYTl2a0dkQmpMcGxJQ0pkRzZqUTRzeWY2RzZUTGpjYjJjN2I2VnNzNE5EcFpkWmV3RVpMdjBYcFR2Q3FrRFpDYTFnZVpFajVRUTYxS1B1cG8?oc=5
- https://news.google.com/rss/articles/CBMilgJBVV95cUxOSTFDcC1VOVc3S0laNU5rRnNVLVo4U1c5UnN6TjZ2VjlmRC1uZFY3M3RVanp6ekpKRTBYLTdUVUVvUFBFUk1rd0xMallPcU5WbTBNZ1lNLU4wblJULWxYTDE5bXNhdFYzdmJmZGhQTUZ0aEstdk92M3pUaEFyV1B5Si1oNUU4eG5HTGdUYVZTc01fUFZYQ2ViRVhyendvVW9RNm5sQWJYUXZid3AwYzVoS3M2XzVmTUNWb2duODFKNzZ5QVA3VWoyTUVYX0xRVDBZd2dtRUpCQXlHSzExQlE5dGFCTGp6U2MyMUZVcG8wQnZQdXJVa0oyWUhDZnBGSkRSSjdYMElEcXBpSlUzWVZpRzNPNUsxZw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
