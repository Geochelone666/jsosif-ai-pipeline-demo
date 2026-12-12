# CAT Intelligence Report

- ticker: **CAT**
- Report as_of: **2026-12-11**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/CAT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CAT/key-statistics/
- AI analysis snapshot as_of: **2026-12-11**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-12T13:44:16.583699+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 17, 'rule': 5, 'ai': 7, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261211T133447Z-da411cdc/CAT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'directional_claim_without_event_type': 1}
- RSS source audit (metadata only, not article fact-checking): 17 unique headlines; 12 named publishers; 0 exact duplicates; 17 HTTPS source links; largest publisher share 17.65%; oldest publication 2026-12-04

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 530.0000 |
| Return 1D (%) | -0.0377 |
| Return 1W (%) | -9.6242 |
| Return 1M (%) | -11.9031 |
| Return YTD (%) | -6.6966 |
| Return 1Y (%) | -14.5623 |
| Annualized volatility (%) | 43.6417 |
| Beta vs SPY | 1.8390 |
| Max drawdown (%) | -51.8628 |
| Sharpe (rf=0) | -0.1441 |
| Downside deviation (rf=0, %) | 31.5035 |
| Sortino (rf=0) | -0.1996 |
| Historical VaR 95% (1D, %) | 4.6084 |
| Historical ES 95% (1D, %) | 6.1296 |
| Correlation vs SPY | 0.6490 |
| Tracking error vs SPY (%) | 35.6282 |
| P/E (trailing) | 20.80 |
| P/B | 11.29 |
| EV/EBITDA | 16.56 |
| Revenue growth (%) | 17.30 |
| Forward P/E (estimate) | 16.49 |
| Gross margin (%) | 29.54 |
| Operating margin (%) | 18.76 |
| Return on equity (%) | 56.14 |
| Free cash flow yield (%) | 1.64 |
| MA50 | 645.2558 |
| Close vs MA50 (%) | -17.8620 |
| MA200 | 787.8633 |
| Close vs MA200 (%) | -32.7294 |
| RSI (14, Wilder) | 35.9267 |
| MACD (12,26) | -22.6505 |
| MACD signal (9) | -25.5282 |
| MACD histogram | 2.8777 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CAT': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 530.0000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.0377 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -9.6242 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -11.9031 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -6.6966 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -14.5623 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 43.6417 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 31.5035 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.1996 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.6084 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.1296 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6490 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 35.6282 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.8390 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -51.8628 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.1441 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.4873 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 29.5420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 18.7610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 56.1350 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.6383 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 20.8006 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 35.9267 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.8777 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -17.8620 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -32.7294 -> Clearly below the moving-average trend level.

## TAILWINDS

### Caterpillar (CAT) Stock May Be 38% Undervalued As Safety Tech Rolls Out
- Summary: Investors see potential upside as safety technology adoption may boost future earnings.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxOa2hUMHR6MnhZQlBsREtCc0tQQklwM1BZdk9wa1ZyT3ctYVpxdW40TEFRM2t6bDQtQkt4VENtNzZKUFRqaGtrclRHRVh4MGVETlRNeFZQZWI5c3BzQmcxU0Rocnlta1RJVXRQRzRrVnNFZXpKaUlUZ1ZKb2dhaDFENEhOVTM2M3NJUEZBYnpZZ0x4Y1RHRHJFOXIwcmZZa2plczFjZ2V4ZWh4WXVyV25ITVRBY1dfamJyV0NTMkszN1BfZUMxdWpxcmVKMWo?oc=5>

## HEADWINDS

### Caterpillar Shares Drop as Nscale Pause Raises AI Trade Fears
- Summary: Caterpillar Shares Drop as Nscale Pause Raises AI Trade Fears
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQSHZsN2NnRXQ2ellRS2Q5cWFfdDR0VjVxQ1RWaDJmVTFWQUJxZHp5b3VxYm1jOF9tTkRaOVlTUEYyMFlMS1ExMTdfeGp5S2tETVBoUEV3WUdjblNzZ1pSc3JHZHdtZGtXMFBzZEEtUlFKR1QySWxfNkxldm9OeHhTMF9wTWlGRWpyanFsc0d3by1zSkgyR0xSeGIzb2s1alI0NFV5alJhcFh0amszcndTZkZn?oc=5>

### Caterpillar stock slides after data center developer halted construction on financing woes
- Summary: Caterpillar stock slides after data center developer halted construction on financing woes
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE5OczI5cjNXSU52Sk9DZDlmelRiVjdYazhaSVIweUk3NVhyX3o0TkNhTndtSl9hakVhOHBhME5lZC12UXlsekRBdWNZNkVLY3o2SFhnUGNzRXNJa1owZG82WV90YXJ3MllrY2FPVWE4aG1pWHJVcHBHNFpUa2NocnM?oc=5>

### Caterpillar Stock Is Down 45% From Its High. Jefferies Says It’s a Solid Entry Point
- Summary: Caterpillar Stock Is Down 45% From Its High. Jefferies Says It’s a Solid Entry Point
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNVWEwMWFfalFQZkVMaGFLNV9ZSjJULUFENjMtWGN0MFNCc1daRGJobUF4dkRXNG11UjV5cDc0MmRDbXAtTDRya3lwR1pnS0tieXFWbGh1OERhQ1hmMXhTRXNCMHVaOVRwdXR5NDgzQ3hwclFWb0szQml6c29pdWpISmxLWUxQLXFPcS1GVVdwWlZWOVc5UTlpWGZZRUJXbGh1Zk84dnh5ZGViekktMEpkaDE1eU9IbG13NFc2NkFFLUM0Y2s?oc=5>

### Caterpillar Stock Tumbles as Cracks Begin to Appear in the AI Spending Boom
- Summary: Caterpillar Stock Tumbles as Cracks Begin to Appear in the AI Spending Boom
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNZjN6Wi1OMXhKTWtORV9WYXVTWkRNc1pZQWg0VW1ERmIzaEFYQmotQS1CeFI5QllOV1RvdGp2Yy1xY1lnTzdNR21lVUtkU2FlN2NxLXBua2tZeHZHaXRhalBNWGZwZzN0dWU5ZTNySlp2TWhRUENUdUREckJZWnpFTnNHZ1dwTGRFdzZERWxWcjFEZnUtaDVocElLM3JmMzNWNzdxcTlOdmg?oc=5>

### Caterpillar Stock Plunges 8% as an AI Data Center Hits Pause
- Summary: Caterpillar shares fell 8% after an AI data center project was paused, signaling operational uncertainty.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNOEkyTFRQdThraEFka2p5dThrMlEyRHJDRk9LR1lnSEdNSVc1cDZvSkxEc3hKZUdqMkJxUGNrOGZVRlIzQzdzaUpPVmVzTmxtYkh6VnlQN0RGdjZzNWhYVWpMaUh4OGhIY1EyTkRBNVpBODdRdWo0TlFVbTdRMzNXUzF5cHpvWi1oXzZ4MzdFVEc3SHNrb1lKZm5EMHhZclNhUkY1aGNR?oc=5>

### Why Caterpillar (CAT) Stock Is Down Today
- Summary: The stock declined today due to market volatility and concerns over future earnings.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxNeUliOGsxeFk1UXZmT2RkNWw0bndIMWVZcnN2a2lfaXlfUV9kdENvVXZJTlFQR24waXJqU19JMFJ3MTB0eElpb2trc0xiS1RMc21pNWpfZmNiMTVmc2swR0JhaUpfSjhHbTNQQkZaNHM5a1dvS0JTY3phVTB6bERkNXJ6Yko?oc=5>

## CATALYSTS

### Caterpillar Stock Plunges Nearly 8% Amid $45bn AI Deal Concerns
- Summary: Caterpillar Stock Plunges Nearly 8% Amid $45bn AI Deal Concerns
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE5uVkRHVGtEbUhWWDBEbWdvZHZqOG05Mlk0REJ3MFVXVk5vQ1VPRGh2Q2hWZVFfajhSYk13Vmh4ZWRJbGxkeVl4aVNyZWhHeXZRUFB2Sjc0RFVmczh1M0V0M1VaMHZQdlpyRGE0RzFMaTV2UWJBVWktQ09uVjVDV0U?oc=5>

### Caterpillar (CAT) Could Be 31% Undervalued After Recent Selloff
- Summary: Market perception suggests CAT may be undervalued after a recent selloff.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPZm83X2hucWYtOE1RcUI4YWZoUE5VQ21sNjhTaTdZWUdDSFJtZk1ZNURjRzNaNmREZmRsZDliRlNYM2VkSVI5cnh5Zm9RQnBMTG1qWXJvajY5dnYyZjhKWk1nQ1FmbTdadWpNenI3WE5EUFA3Uy1NNHRobnQ2RVpYNmpjbHNxczVmaW5yVkhTMTFnLTcwb3dQM3FSMVBCY25uVW9V?oc=5>

### Caterpillar: Healthy Backlog, Strong Earnings Growth And A Compelling Valuation (NYSE:CAT)
- Summary: Highlights strong backlog and earnings growth, indicating positive outlook.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNcThmS2ZEeUVLdHM4cE4xNG9rdDZJNGp1em5WM2dMR1VFcWF1VW5rNEdkUGttdmM5ZG83c0tIZldnNmd1NkNDWGs2ODQwVVU0Yy1pdHdidk92bjl1cTZvaWFKQmJYMnB3b3hjSGpKT3NlVVhSZHlMQ0tIMUxydWViTnFoTmREeExqSkVIQWNPXzZTLXp3VXFOU3JSNzgySlNkODZVb0xfNTlVRDVjQXhsYld5THJSUFVhclNVUlZ6OA?oc=5>

### Manufacturing made up 46% of Georgia's new jobs announced in 2025. Caterpillar will fund worker training.
- Summary: Caterpillar will fund worker training for new Georgia jobs.
- Date: 2026-12-08 | Impact: low | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNemtPaEJPTi13SHFuVG1WTjV0cDJxWVNtUXRscWpKenhva0pIZE9CLW5fUDJWYkYzV2VBeVdBVVdrdDZQcDM0WlZHVzdBRnN0dDJvTjhEZTRVd3I4bk12SkpmdzlyaUJtdVFneG5kQnl5MFJqbkVrY0ZaaXlqZGlzR3NvOTRvYXpSYmhDRXgzMHd1WHBKRmxFY1AzeVVvYlVZQkE?oc=5>

## RISKS

### CAT Stock In Focus: Wells Fargo Flags Monarch Project Financing Risks, Barclays Sees Potential Backlog Impact
- Summary: Wells Fargo highlights financing risks for Monarch project; Barclays warns of potential backlog impact on Caterpillar’s operations.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi_AFBVV95cUxOc3NPTkJFUTZHQ25NdDJ0VzBrcGVOMzZZOGM3MTRva3JkWk5VMUdZenFWSy1vRGo0Z0lCSXVSTkZwQnhyTFoybjF1dkJNc0NtV2syX1g1Vmh1V3JsbzViSG9YczVuNjBFTUJlS1VxRlA1WXF2WTh4THIzTVNCS09HazlPX2Z2dVlSZ3ZSOHA0NVR3cnJ1RDhENy1QYkpOLV9nQkJ5dlhuZ21mUEZOdTZYOHEtaWc5YXo4OGRmamJ1ZHR4c0l1UlNhNGVMMlJVNUFkQ25yenBCc1pBSjdEeDJDclNPT3BnOGVORVI5Qkg1aUpETVRmRDdjbmhoeWI?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CAT** | **20.80** | **11.29** | **16.56** | **17.30** | **242,524,913,664.00 USD** | **-14.56** |
| DE | 35.51 | 6.01 | 25.34 | -1.80 | 169,653,698,560.00 USD | 33.71 |
| CNH | 55.67 | 1.85 | 35.45 | -1.00 | 18,772,344,832.00 USD | 18.98 |
| CMI | 17.75 | 4.38 | 11.73 | 13.50 | 58,300,346,368.00 USD | -17.43 |

Peers fetched as_of: 2026-12-11; CAT reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-11

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 20,682,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 1,141,000,000.00 USD; period 2011-07-01/2011-09-30; fiscal year/reporting period 2011/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/18230/000001823026000057/cat-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMizAFBVV95cUxOa2hUMHR6MnhZQlBsREtCc0tQQklwM1BZdk9wa1ZyT3ctYVpxdW40TEFRM2t6bDQtQkt4VENtNzZKUFRqaGtrclRHRVh4MGVETlRNeFZQZWI5c3BzQmcxU0Rocnlta1RJVXRQRzRrVnNFZXpKaUlUZ1ZKb2dhaDFENEhOVTM2M3NJUEZBYnpZZ0x4Y1RHRHJFOXIwcmZZa2plczFjZ2V4ZWh4WXVyV25ITVRBY1dfamJyV0NTMkszN1BfZUMxdWpxcmVKMWo?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQSHZsN2NnRXQ2ellRS2Q5cWFfdDR0VjVxQ1RWaDJmVTFWQUJxZHp5b3VxYm1jOF9tTkRaOVlTUEYyMFlMS1ExMTdfeGp5S2tETVBoUEV3WUdjblNzZ1pSc3JHZHdtZGtXMFBzZEEtUlFKR1QySWxfNkxldm9OeHhTMF9wTWlGRWpyanFsc0d3by1zSkgyR0xSeGIzb2s1alI0NFV5alJhcFh0amszcndTZkZn?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE5OczI5cjNXSU52Sk9DZDlmelRiVjdYazhaSVIweUk3NVhyX3o0TkNhTndtSl9hakVhOHBhME5lZC12UXlsekRBdWNZNkVLY3o2SFhnUGNzRXNJa1owZG82WV90YXJ3MllrY2FPVWE4aG1pWHJVcHBHNFpUa2NocnM?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNVWEwMWFfalFQZkVMaGFLNV9ZSjJULUFENjMtWGN0MFNCc1daRGJobUF4dkRXNG11UjV5cDc0MmRDbXAtTDRya3lwR1pnS0tieXFWbGh1OERhQ1hmMXhTRXNCMHVaOVRwdXR5NDgzQ3hwclFWb0szQml6c29pdWpISmxLWUxQLXFPcS1GVVdwWlZWOVc5UTlpWGZZRUJXbGh1Zk84dnh5ZGViekktMEpkaDE1eU9IbG13NFc2NkFFLUM0Y2s?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNZjN6Wi1OMXhKTWtORV9WYXVTWkRNc1pZQWg0VW1ERmIzaEFYQmotQS1CeFI5QllOV1RvdGp2Yy1xY1lnTzdNR21lVUtkU2FlN2NxLXBua2tZeHZHaXRhalBNWGZwZzN0dWU5ZTNySlp2TWhRUENUdUREckJZWnpFTnNHZ1dwTGRFdzZERWxWcjFEZnUtaDVocElLM3JmMzNWNzdxcTlOdmg?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNOEkyTFRQdThraEFka2p5dThrMlEyRHJDRk9LR1lnSEdNSVc1cDZvSkxEc3hKZUdqMkJxUGNrOGZVRlIzQzdzaUpPVmVzTmxtYkh6VnlQN0RGdjZzNWhYVWpMaUh4OGhIY1EyTkRBNVpBODdRdWo0TlFVbTdRMzNXUzF5cHpvWi1oXzZ4MzdFVEc3SHNrb1lKZm5EMHhZclNhUkY1aGNR?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxNeUliOGsxeFk1UXZmT2RkNWw0bndIMWVZcnN2a2lfaXlfUV9kdENvVXZJTlFQR24waXJqU19JMFJ3MTB0eElpb2trc0xiS1RMc21pNWpfZmNiMTVmc2swR0JhaUpfSjhHbTNQQkZaNHM5a1dvS0JTY3phVTB6bERkNXJ6Yko?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE5uVkRHVGtEbUhWWDBEbWdvZHZqOG05Mlk0REJ3MFVXVk5vQ1VPRGh2Q2hWZVFfajhSYk13Vmh4ZWRJbGxkeVl4aVNyZWhHeXZRUFB2Sjc0RFVmczh1M0V0M1VaMHZQdlpyRGE0RzFMaTV2UWJBVWktQ09uVjVDV0U?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPZm83X2hucWYtOE1RcUI4YWZoUE5VQ21sNjhTaTdZWUdDSFJtZk1ZNURjRzNaNmREZmRsZDliRlNYM2VkSVI5cnh5Zm9RQnBMTG1qWXJvajY5dnYyZjhKWk1nQ1FmbTdadWpNenI3WE5EUFA3Uy1NNHRobnQ2RVpYNmpjbHNxczVmaW5yVkhTMTFnLTcwb3dQM3FSMVBCY25uVW9V?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNcThmS2ZEeUVLdHM4cE4xNG9rdDZJNGp1em5WM2dMR1VFcWF1VW5rNEdkUGttdmM5ZG83c0tIZldnNmd1NkNDWGs2ODQwVVU0Yy1pdHdidk92bjl1cTZvaWFKQmJYMnB3b3hjSGpKT3NlVVhSZHlMQ0tIMUxydWViTnFoTmREeExqSkVIQWNPXzZTLXp3VXFOU3JSNzgySlNkODZVb0xfNTlVRDVjQXhsYld5THJSUFVhclNVUlZ6OA?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNemtPaEJPTi13SHFuVG1WTjV0cDJxWVNtUXRscWpKenhva0pIZE9CLW5fUDJWYkYzV2VBeVdBVVdrdDZQcDM0WlZHVzdBRnN0dDJvTjhEZTRVd3I4bk12SkpmdzlyaUJtdVFneG5kQnl5MFJqbkVrY0ZaaXlqZGlzR3NvOTRvYXpSYmhDRXgzMHd1WHBKRmxFY1AzeVVvYlVZQkE?oc=5
- https://news.google.com/rss/articles/CBMi_AFBVV95cUxOc3NPTkJFUTZHQ25NdDJ0VzBrcGVOMzZZOGM3MTRva3JkWk5VMUdZenFWSy1vRGo0Z0lCSXVSTkZwQnhyTFoybjF1dkJNc0NtV2syX1g1Vmh1V3JsbzViSG9YczVuNjBFTUJlS1VxRlA1WXF2WTh4THIzTVNCS09HazlPX2Z2dVlSZ3ZSOHA0NVR3cnJ1RDhENy1QYkpOLV9nQkJ5dlhuZ21mUEZOdTZYOHEtaWc5YXo4OGRmamJ1ZHR4c0l1UlNhNGVMMlJVNUFkQ25yenBCc1pBSjdEeDJDclNPT3BnOGVORVI5Qkg1aUpETVRmRDdjbmhoeWI?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
