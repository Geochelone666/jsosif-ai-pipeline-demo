# MU Intelligence Report

- ticker: **MU**
- Report as_of: **2026-12-20**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/MU/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MU/key-statistics/
- AI analysis snapshot as_of: **2026-12-20**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-21T04:09:48.152855+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 3, 'ai': 12, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261220T033421Z-fda1d68b/MU** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 17 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-16

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 806.3700 |
| Return 1D (%) | -6.2153 |
| Return 1W (%) | 6.5570 |
| Return 1M (%) | 14.3349 |
| Return YTD (%) | 182.7371 |
| Return 1Y (%) | 224.7982 |
| Annualized volatility (%) | 89.1281 |
| Beta vs SPY | 3.2634 |
| Max drawdown (%) | -50.9958 |
| Sharpe (rf=0) | 1.7692 |
| Downside deviation (rf=0, %) | 55.2695 |
| Sortino (rf=0) | 2.8530 |
| Historical VaR 95% (1D, %) | 7.6794 |
| Historical ES 95% (1D, %) | 10.8711 |
| Correlation vs SPY | 0.5802 |
| Tracking error vs SPY (%) | 80.9687 |
| P/E (trailing) | 7.76 |
| P/B | 4.97 |
| EV/EBITDA | 5.40 |
| Revenue growth (%) | 366.30 |
| Forward P/E (estimate) | 3.91 |
| Gross margin (%) | 84.64 |
| Operating margin (%) | 79.70 |
| Return on equity (%) | 104.48 |
| Free cash flow yield (%) | 5.19 |
| MA50 | 791.8361 |
| Close vs MA50 (%) | 1.8355 |
| MA200 | 802.2659 |
| Close vs MA200 (%) | 0.5116 |
| RSI (14, Wilder) | 54.6958 |
| MACD (12,26) | 6.8511 |
| MACD signal (9) | -14.4625 |
| MACD histogram | 21.3136 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MU': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 806.3700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -6.2153 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 6.5570 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 14.3349 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 182.7371 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 224.7982 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 89.1281 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 55.2695 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.8530 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.6794 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.8711 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5802 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 80.9687 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.2634 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.9958 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.7692 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 3.9136 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 84.6390 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 79.6950 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 104.4760 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 5.1911 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 7.7558 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 54.6958 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 21.3136 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.8355 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 0.5116 -> Slightly above the moving-average trend level.

## TAILWINDS

### Micron Technology Posts Record $63.61 Billion Revenue, Guides Higher
- Summary: Micron Technology Posts Record $63.61 Billion Revenue, Guides Higher
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxNc1lsdHJZMmg2azBMbk53WEV0NEhLQjZqOTBtQXEybFlYZ2M3OXc4Um5fa3pHb2dsMlpFVEtPUU9hSlc5dlVyZUQzVXg3ME1ScDZzdWhMbDMwUDM0dVoyTEc4amliYkJDYjA3YVdwa3N5MlZ5dFY1YUpnYy02OWlKRDVrYmx0MENWNVNvWi1nN1M2VFphd3RlcHZMNkxRS250VEt6S2FfLWlCcUhvbHpkRmpiUVUwcWlTTjBZNWdqVmhRUk9pc1BZ?oc=5>

### Micron beats on earnings as revenue more than quadruples. Stock still drops
- Summary: Micron reports earnings beat with revenue quadrupling, indicating strong performance.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTFB2UzVxZ2I0Znk5ZHVyR1ZMV3hHX1d4d3NWaWRLUVhZbEs2bVFhT0pFT1poMmJsenFwaUtHSjZCS0h1eDB2OXNITlZzZGpyQ2hTZUtEOFhLZzFaWnNneGdYTm92ZUJqUzBrVmhBejdzekpfcE54V0RNaUdB0gF_QVVfeXFMTTZzaG1qNlItenNsbjd6ZVBaU1dGRFBaNjViXzJwRlcyVTBjVjJRaUwtMkJzOXhYWVpyMERDaTdUa3Z3ajJMUkRoZG9pcURnTnE5X3hjMGZmRm5OMkpqSnJhSXFSR3I4Y0RLN2g4dzY0Q1ZCekExSmtlYjhjaDRvSQ?oc=5>

### Micron Posts Record $63.61 Billion in Fiscal Q1 2027 Revenue
- Summary: Micron reports record Q1 revenue of $63.61B, boosting investor confidence.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxPX19pVXp4Xy1uUG5IVVNSTWF3M01VUUVhc0VCa3F0RTlUUTZ0Q2pDSVRoQWk3WXFLNEhmLWdnRnh2c25wbi0yZEI4anAyLTZMV3p1azlLZF9nY09qTWktVjQ5cW5uTWRoamFpaFFiODMxazN2NnpVQkU5dlpPc200Z1dJMHk3Y3RzYU1uZTR3dUpqdlMyXzd4RFp3YjJSQ3dzRVdTMW9TVmVORVJhNkYxZktITU5JLV9IRjZN?oc=5>

## HEADWINDS

### MU Stock Drops 5% After-Hours: Micron Posts Another Record Quarter, But $68B Revenue Outlook And Near-Term Demand Concerns Spook Wall Street
- Summary: MU Stock Drops 5% After-Hours: Micron Posts Another Record Quarter, But $68B Revenue Outlook And Near-Term Demand Concerns Spook Wall Street
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxONmhsb3c2cFRhSzhVRFBqeU16Y2pOU1NkaG9Oc1NFLUQ5cEgxaHBHYzZhZzdkS1pjZ3JFTXpjeXhac2FmNVU1N3hlTHp0Ym12ZlpiVUdLSGZhbGhvRnBaMnZQa0ZCMUx0SkJPUnNGWEdGVWtiZUZJaF9EWHpCWmlqTEJMREtuc3pLR3dlRDdTNlg?oc=5>

### Micron stock falls despite handily topping estimates amid high expectations
- Summary: Micron's stock fell despite earnings beating estimates, reflecting high expectations.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxPanhINTgweExfc3N4VTFrWXRkSEg4czB2dVdjZGpVamUtcHlUX1N1M2dRVVByakhWRG44MU9EUDBZcjVXcWl0ZF9meld2RkdPUkxKV0FvV3ppMmZ4cmxOX3pLR1NPRDM0TjVZb2FtZ1BQc01FanFHTzBpeUN3WWtKYmpITkpfQTFhRFlrR2dVUE85QlBJelRnd09OeFp4aDlBRk5NTXNRQjBlWFR3ZW56allPZU9Ud2tfcmxuQWthTkJ1NXR0ZHJFTXQyRHdoUG5ZdUpfaEdR?oc=5>

### Micron Stock Slips Despite Record Q1 Earnings, Revenue: Details
- Summary: Despite record Q1 earnings, Micron's stock slipped, indicating market skepticism.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxOQ2k0RE1qQTZZUjNac21ObFpKMmpFR2I2LXVLYUtsckl0UmhPWmRDWEJsNlJFWi1wcFAtZURDMGNvVWdrQWVXbElIOHIyMU95N3RCWnZja1AyOS1QVnFLLXFOb09VLUZzNmN0SmhWTF9jZHY3Yjg3OFk1MEpBd2M2dG1Ua1o1RzBBclE?oc=5>

### Micron (MU) Stock Could Trade At A Discount On Cash Flow
- Summary: Micron shares may trade at discount relative to cash flow, indicating valuation risk.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxNOC1Ua0NyYzFSWUpOM2diYzFhdEFHZGV1UzEwZTVEWGtBSWk2cjVhdkZuWG5lQklwQUZJQ0FpVnM4b2s3bG1OUW1EamhzUmM0a1ppb3JsWC1xM2RrVGoxUEN3V1VlbWtvLUIzWXRkNTFFMDkxbW93ZWJuQUVxTlBiSTNneVROUGQ1Rm1LVmlDTGFiUzFGRHBV?oc=5>

### Micron Slides After Sales Outlook Fails to Impress Investors
- Summary: Sales outlook disappoints investors, causing stock slide.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxPbTVGSXNERTVZNDJTRnk1S2o1bnlBQWNUYWNMMDdEbjhLZVBhRDhEMVZvR2YtZWMteGVTMUh0MEd2VUF5TzVtbW9KaVgtQWJpd2Qza09EblBRUk1ydEJxbG1iQk1sYThQOUhGV3JvVEZSMVNuNFpDUXFZdUZBU2JFQ3lLQkdsTnhHTmpEZXlyOTBkdUNqTUwyWUVfaFVtS200Ny1iZ3AyUGhiSFZhVWtDbVpra2kzZw?oc=5>

### Why Micron Stock Is Falling Friday
- Summary: Stock falls on Friday due to negative market sentiment.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxON2dzOThfdTNZM01Nb0FDRXZRVWRXZ2lZdmVFczFKN1gxMTBWUjMtSEREZWxQRDJET3hFUXRTT1hMNFlpMktvVE5yVEkwdHlFQThOeXRYQi1wSUk4NXRza1BVeGY1MDMzSl8wSEc1d1pDM1lXSmZxUXFOaHh6cGE4ZG1lMzBrSVlEVk93OWVrcDk?oc=5>

### Micron retreats 6% after hours following earnings, giving back some recent gains (MU)
- Summary: Micron shares fell 6% post-earnings, erasing recent gains.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxOVURiSFBGZ0VJZ0N6ZG5JbFA5VGd5RnpmWjY1TklvLUFDRmwyaFNLUTRVQ1lIUUZoWDRlNWUxaWRZRW5qUTJpY3EzUGZiNm1ZUWtDQ3MyU3hQRWRfbjgwdm9iWGQxOGtEVlAwMkY0XzBsSldvZEpXaWtvLVhldWozLTFTTi10X1lvNUtSdHBTclRLbk8tYk1VNklLQ1VUN0Y4ejRUUUloZzF5LWR3b0NBSDEwSmpVOE0?oc=5>

### Micron Stock Is Down 34% From Its Record. Time to Buy the Dip?
- Summary: Micron shares dropped 34% from record, indicating a market decline.
- Date: 2026-12-20 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPVnU2eWMxVFozczFwaDdpVm9iSVNXWm5VZVVXclNEU2c4RzV0NGNwZ2JpNmhRTkFYQWpJamViNWRMX0pxNFFzZlhibW93WGh3SXNMX3lmODdweVU3WnhWeEFJLXVXT3BycU5EYU9QbEItRndpZDZ4R0FRYWp3UGM0c3Y2d28zQzZ3bmN0V3RlTU80ODJ5QWIzQVg0UXh5ZXZteW5URHJn?oc=5>

## CATALYSTS

### Micron Technology (MU) Stock Gets Fair Value Trim As Analysts Split On AI Memory Demand
- Summary: Micron Technology (MU) Stock Gets Fair Value Trim As Analysts Split On AI Memory Demand
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOQ0JqR21BYmtSbUwydnVYa3dvWkQ5d0NlMnJBY2UxcWFLXzdMVFhGZ2hVNGhqR3hOazV2UjRYaU5xYXJpdjM4cFhOekFlZXZROWltT2QxSko3VUxucnZlRUlaVTE4dlEwck1ULWtoV1Q0My0waDJrWUtFeGwwMEUxMy1OeXA1cGdUMEw4bnUyNEJ0bGpQQ0RHeS01OHg?oc=5>

### Micron Tops Views On AI-Driven Demand, But Stock Drops Late
- Summary: Micron reports strong AI demand but shares fall later in the session.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxQOVJjdU5Uc09kcHQteVZRYmJ3R3A4MlcxTHVPcjNwUl9JdWZHSHNNSXFaZnM5OVBjQVVHRklyRHVUdVpWeERVZjQzeFVjNjFJd2xlcUxlZWFNVHRMaGhrV290amVHZlFxcTB1Tk44bF9ydUsyQWlxUmtQUEY4ZXpEOUZMMDh0SjBMZEE?oc=5>

### Apple Has Given Micron an $8.5 Billion Opportunity. 3 Missing Details Matter for MU Stock.
- Summary: Apple’s partnership offers Micron a $8.5B opportunity, potentially boosting revenue and market presence.
- Date: 2026-12-20 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxQNHduVVVQSGQzRnlWbFBGZW9pQ0Y3T09Rdm9LT09WeW5SWTZMcG9GWS1VZWktMmc1anVXa3cyVUozbURyZFV5V0laaHR0NWtoTnlrd2ZsbXdzS1lvX0cwU1piTXFYUDIwR2lOUmNwR3FXNFRsLXVMRnBRLURtY1FCdld4QVI4bE82eEp1TXFoQWhXWHctX1dqWTlCREJuLVF2MFFleFhSZ2VDdmVOZFFQcFIxdk4zdE05UWdXdnlUa3o4dWxDci1oSUZkMA?oc=5>

### Micron CEO drops a bombshell after Micron’s huge earnings beat
- Summary: Micron CEO announces significant development following strong earnings performance.
- Date: 2026-12-20 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxQNjg4LU9FMmJ0aDEwX1BiMjVDVkU0Rlp4U2dFN0ZUNU1UamdWSjMwUDdocGFCT3V3THFWUGZBZGp2WmpOU2JTUXdKbllHOGdIdk04aXlTQVRnRTVjdDUzSFdVZDBUeElndnRoZGpWaEFERk8yc20tUXl0OUFwZEJRUm50cm1EVWgtTnBMSHR2dHZXaERieHJkRzJ2Sjh0UUJJU2lGNmtWVXQyMHI2dFVIMFdpcktFYUxFdlA3SmI5NGRPcE5oUlRsUUhNcVFRUENT?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MU** | **7.76** | **4.97** | **5.40** | **366.30** | **911,726,346,240.00 USD** | **224.80** |
| WDC | 13.37 | 14.61 | 21.59 | 55.50 | 136,665,423,872.00 USD | 108.95 |
| STX | 32.17 | 40.82 | 24.25 | 61.00 | 140,851,806,208.00 USD | 111.37 |
| NXPI | 21.42 | 5.70 | 14.18 | 19.30 | 68,959,174,656.00 USD | 25.31 |

Peers fetched as_of: 2026-12-20; MU reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-17
- Next expected earnings: 2027-03-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-20

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-12-18
- Revenue (latest available single quarter): 8,440,000,000.00 USD; period 2018-06-01/2018-08-30; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 47,211,000,000.00 USD; period 2026-09-04/2026-12-03; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/723125/000072312526000044/mu-20261203.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMixwFBVV95cUxNc1lsdHJZMmg2azBMbk53WEV0NEhLQjZqOTBtQXEybFlYZ2M3OXc4Um5fa3pHb2dsMlpFVEtPUU9hSlc5dlVyZUQzVXg3ME1ScDZzdWhMbDMwUDM0dVoyTEc4amliYkJDYjA3YVdwa3N5MlZ5dFY1YUpnYy02OWlKRDVrYmx0MENWNVNvWi1nN1M2VFphd3RlcHZMNkxRS250VEt6S2FfLWlCcUhvbHpkRmpiUVUwcWlTTjBZNWdqVmhRUk9pc1BZ?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTFB2UzVxZ2I0Znk5ZHVyR1ZMV3hHX1d4d3NWaWRLUVhZbEs2bVFhT0pFT1poMmJsenFwaUtHSjZCS0h1eDB2OXNITlZzZGpyQ2hTZUtEOFhLZzFaWnNneGdYTm92ZUJqUzBrVmhBejdzekpfcE54V0RNaUdB0gF_QVVfeXFMTTZzaG1qNlItenNsbjd6ZVBaU1dGRFBaNjViXzJwRlcyVTBjVjJRaUwtMkJzOXhYWVpyMERDaTdUa3Z3ajJMUkRoZG9pcURnTnE5X3hjMGZmRm5OMkpqSnJhSXFSR3I4Y0RLN2g4dzY0Q1ZCekExSmtlYjhjaDRvSQ?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxPX19pVXp4Xy1uUG5IVVNSTWF3M01VUUVhc0VCa3F0RTlUUTZ0Q2pDSVRoQWk3WXFLNEhmLWdnRnh2c25wbi0yZEI4anAyLTZMV3p1azlLZF9nY09qTWktVjQ5cW5uTWRoamFpaFFiODMxazN2NnpVQkU5dlpPc200Z1dJMHk3Y3RzYU1uZTR3dUpqdlMyXzd4RFp3YjJSQ3dzRVdTMW9TVmVORVJhNkYxZktITU5JLV9IRjZN?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxONmhsb3c2cFRhSzhVRFBqeU16Y2pOU1NkaG9Oc1NFLUQ5cEgxaHBHYzZhZzdkS1pjZ3JFTXpjeXhac2FmNVU1N3hlTHp0Ym12ZlpiVUdLSGZhbGhvRnBaMnZQa0ZCMUx0SkJPUnNGWEdGVWtiZUZJaF9EWHpCWmlqTEJMREtuc3pLR3dlRDdTNlg?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxPanhINTgweExfc3N4VTFrWXRkSEg4czB2dVdjZGpVamUtcHlUX1N1M2dRVVByakhWRG44MU9EUDBZcjVXcWl0ZF9meld2RkdPUkxKV0FvV3ppMmZ4cmxOX3pLR1NPRDM0TjVZb2FtZ1BQc01FanFHTzBpeUN3WWtKYmpITkpfQTFhRFlrR2dVUE85QlBJelRnd09OeFp4aDlBRk5NTXNRQjBlWFR3ZW56allPZU9Ud2tfcmxuQWthTkJ1NXR0ZHJFTXQyRHdoUG5ZdUpfaEdR?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxOQ2k0RE1qQTZZUjNac21ObFpKMmpFR2I2LXVLYUtsckl0UmhPWmRDWEJsNlJFWi1wcFAtZURDMGNvVWdrQWVXbElIOHIyMU95N3RCWnZja1AyOS1QVnFLLXFOb09VLUZzNmN0SmhWTF9jZHY3Yjg3OFk1MEpBd2M2dG1Ua1o1RzBBclE?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxNOC1Ua0NyYzFSWUpOM2diYzFhdEFHZGV1UzEwZTVEWGtBSWk2cjVhdkZuWG5lQklwQUZJQ0FpVnM4b2s3bG1OUW1EamhzUmM0a1ppb3JsWC1xM2RrVGoxUEN3V1VlbWtvLUIzWXRkNTFFMDkxbW93ZWJuQUVxTlBiSTNneVROUGQ1Rm1LVmlDTGFiUzFGRHBV?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxPbTVGSXNERTVZNDJTRnk1S2o1bnlBQWNUYWNMMDdEbjhLZVBhRDhEMVZvR2YtZWMteGVTMUh0MEd2VUF5TzVtbW9KaVgtQWJpd2Qza09EblBRUk1ydEJxbG1iQk1sYThQOUhGV3JvVEZSMVNuNFpDUXFZdUZBU2JFQ3lLQkdsTnhHTmpEZXlyOTBkdUNqTUwyWUVfaFVtS200Ny1iZ3AyUGhiSFZhVWtDbVpra2kzZw?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxON2dzOThfdTNZM01Nb0FDRXZRVWRXZ2lZdmVFczFKN1gxMTBWUjMtSEREZWxQRDJET3hFUXRTT1hMNFlpMktvVE5yVEkwdHlFQThOeXRYQi1wSUk4NXRza1BVeGY1MDMzSl8wSEc1d1pDM1lXSmZxUXFOaHh6cGE4ZG1lMzBrSVlEVk93OWVrcDk?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxOVURiSFBGZ0VJZ0N6ZG5JbFA5VGd5RnpmWjY1TklvLUFDRmwyaFNLUTRVQ1lIUUZoWDRlNWUxaWRZRW5qUTJpY3EzUGZiNm1ZUWtDQ3MyU3hQRWRfbjgwdm9iWGQxOGtEVlAwMkY0XzBsSldvZEpXaWtvLVhldWozLTFTTi10X1lvNUtSdHBTclRLbk8tYk1VNklLQ1VUN0Y4ejRUUUloZzF5LWR3b0NBSDEwSmpVOE0?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPVnU2eWMxVFozczFwaDdpVm9iSVNXWm5VZVVXclNEU2c4RzV0NGNwZ2JpNmhRTkFYQWpJamViNWRMX0pxNFFzZlhibW93WGh3SXNMX3lmODdweVU3WnhWeEFJLXVXT3BycU5EYU9QbEItRndpZDZ4R0FRYWp3UGM0c3Y2d28zQzZ3bmN0V3RlTU80ODJ5QWIzQVg0UXh5ZXZteW5URHJn?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOQ0JqR21BYmtSbUwydnVYa3dvWkQ5d0NlMnJBY2UxcWFLXzdMVFhGZ2hVNGhqR3hOazV2UjRYaU5xYXJpdjM4cFhOekFlZXZROWltT2QxSko3VUxucnZlRUlaVTE4dlEwck1ULWtoV1Q0My0waDJrWUtFeGwwMEUxMy1OeXA1cGdUMEw4bnUyNEJ0bGpQQ0RHeS01OHg?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxQOVJjdU5Uc09kcHQteVZRYmJ3R3A4MlcxTHVPcjNwUl9JdWZHSHNNSXFaZnM5OVBjQVVHRklyRHVUdVpWeERVZjQzeFVjNjFJd2xlcUxlZWFNVHRMaGhrV290amVHZlFxcTB1Tk44bF9ydUsyQWlxUmtQUEY4ZXpEOUZMMDh0SjBMZEE?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxQNHduVVVQSGQzRnlWbFBGZW9pQ0Y3T09Rdm9LT09WeW5SWTZMcG9GWS1VZWktMmc1anVXa3cyVUozbURyZFV5V0laaHR0NWtoTnlrd2ZsbXdzS1lvX0cwU1piTXFYUDIwR2lOUmNwR3FXNFRsLXVMRnBRLURtY1FCdld4QVI4bE82eEp1TXFoQWhXWHctX1dqWTlCREJuLVF2MFFleFhSZ2VDdmVOZFFQcFIxdk4zdE05UWdXdnlUa3o4dWxDci1oSUZkMA?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxQNjg4LU9FMmJ0aDEwX1BiMjVDVkU0Rlp4U2dFN0ZUNU1UamdWSjMwUDdocGFCT3V3THFWUGZBZGp2WmpOU2JTUXdKbllHOGdIdk04aXlTQVRnRTVjdDUzSFdVZDBUeElndnRoZGpWaEFERk8yc20tUXl0OUFwZEJRUm50cm1EVWgtTnBMSHR2dHZXaERieHJkRzJ2Sjh0UUJJU2lGNmtWVXQyMHI2dFVIMFdpcktFYUxFdlA3SmI5NGRPcE5oUlRsUUhNcVFRUENT?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
