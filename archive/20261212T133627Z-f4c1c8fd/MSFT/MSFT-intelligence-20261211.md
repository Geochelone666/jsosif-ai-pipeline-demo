# MSFT Intelligence Report

- ticker: **MSFT**
- Report as_of: **2026-12-11**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/MSFT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MSFT/key-statistics/
- AI analysis snapshot as_of: **2026-12-11**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-12T13:50:47.005505+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 5, 'ai': 11, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261211T133447Z-da411cdc/MSFT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 13 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 20.0%; oldest publication 2026-12-05

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 439.9100 |
| Return 1D (%) | -0.3827 |
| Return 1W (%) | -2.2422 |
| Return 1M (%) | -15.4223 |
| Return YTD (%) | -8.2842 |
| Return 1Y (%) | -8.2557 |
| Annualized volatility (%) | 34.7812 |
| Beta vs SPY | 0.9426 |
| Max drawdown (%) | -27.3798 |
| Sharpe (rf=0) | -0.0780 |
| Downside deviation (rf=0, %) | 22.6753 |
| Sortino (rf=0) | -0.1197 |
| Historical VaR 95% (1D, %) | 3.1721 |
| Historical ES 95% (1D, %) | 4.2637 |
| Correlation vs SPY | 0.4174 |
| Tracking error vs SPY (%) | 31.6191 |
| P/E (trailing) | 22.96 |
| P/B | 6.94 |
| EV/EBITDA | 16.28 |
| Revenue growth (%) | 18.80 |
| Forward P/E (estimate) | 18.18 |
| Gross margin (%) | 67.66 |
| Operating margin (%) | 47.10 |
| Return on equity (%) | 34.22 |
| Free cash flow yield (%) | 0.09 |
| MA50 | 510.3444 |
| Close vs MA50 (%) | -13.8013 |
| MA200 | 447.1248 |
| Close vs MA200 (%) | -1.6136 |
| RSI (14, Wilder) | 31.8792 |
| MACD (12,26) | -18.1216 |
| MACD signal (9) | -14.3418 |
| MACD histogram | -3.7798 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MSFT': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 439.9100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.3827 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.2422 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -15.4223 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -8.2842 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -8.2557 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.7812 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.6753 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.1197 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1721 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.2637 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4174 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.6191 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.9426 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.3798 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0780 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.1753 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 67.6570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 47.1040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 34.2210 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.0917 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.9598 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 31.8792 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -3.7798 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -13.8013 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -1.6136 -> Slightly below the moving-average trend level.

## TAILWINDS

### Microsoft (MSFT) Stock Dips While Market Gains: Key Facts
- Summary: Microsoft (MSFT) Stock Dips While Market Gains: Key Facts
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQWkFMUURWU1NkRHQtT3lpM0N5bF9jQWs4QkxiS2hyRUVoU21RdFEtS1lCQkdXUnNrUlVYRkhhbFVPMV9OREduSUQ3UGF3RWdOYzlTczBteGl1U3NPTXhMOEtXeWhXdmVxQS1lQTZZN1I4c2l3WUVRdW9hNGdMTTBGck5DaUV5a0UtR2tucWFyelpINmtLZG9qMG5DRFM?oc=5>

### Microsoft Stock (MSFT) Rises 4.0% After AI Safety Proposal (Dec 8)
- Summary: Microsoft Stock (MSFT) Rises 4.0% After AI Safety Proposal (Dec 8)
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigwFBVV95cUxNdHRCeWpNdHNHRzFkSHNHX19QeDY1QmVCNmxENjBxQ1lDYmx1V3JiN25CZjludUNYRkNVZFBMbWpfUFR4WHFsNFJpTFNEOEl1Z1FjbWJTMjdLdWhSZ0lUSkd5cGRveHAtOEE0ZnFmMkJoSVJFS1ZUYS1JMEtsWGVFZkljdw?oc=5>

### Microsoft’s Profits Grew 32% Last Quarter, but Its Stock Is Up Just 1.6% Over the Past Year
- Summary: Microsoft’s Profits Grew 32% Last Quarter, but Its Stock Is Up Just 1.6% Over the Past Year
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxQdzJXUng1OHR0Q29fVGxkSm5zUTJlSWNjRi1kUGJtZTNyY2VMc2pFVEthRy1jQXRlNUVib1ZoRjRkejhydWgtZTM0d2psMm5VMTdCS2ptTzZITTY5LXF1eW1SSXd6ZkJxNHhxVzJVSTQtZ3RLUlk5X0FFbGxBUTRiaEpHSnRPclFRV1ljZ214UEtTaGpkZ1lwaXZGRXgxeVJmT0FSSG02RTl3Zk9UNTBzcDhxQlBRVUZsbFgtcnJuNlpBQ0s2c19aSU9qdw?oc=5>

### December 23rd Options Now Available For Microsoft (MSFT)
- Summary: Options for MSFT become available starting December 23.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxPTGhlaFg5anNlSktFa2FOQkF4TzJUcVlfRDB3R0NEMmEya3NKblczengxdFZtcm93d3gzZEJWRFVWVk1ONzRNbUtzS2ZnM0VqMWNYVUFLbmJiRkVhUXBTUWo3TlpuR1ZEbDJ0d2x3NHl3dW5VU0FjSzFOWkpCNnhUVjlFOXA5cTE4MVE?oc=5>

### Microsoft: Government should be able to block 'dangerous' AI models
- Summary: Microsoft advocates for government regulation of risky AI models, positioning itself as a responsible AI leader.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxQNGFPSmVNVy1ta0pXc01GcXczdTIzMkFoN0tNam1UcXJydGN0d014Sm5IYWhuWkZMakJVVi1CdE5zekFYbEJwM1NhMmVOUG5fZFpha0VzYVB4dUhBeWVaTmZKZm5BUEVyLVdyYnpEMi12bHZTQ0ljd3NOZHF2Ry1RdWstOHczYnlUa0doOHg0QWFFbmhNS0hhU0swM3ZfUnE3dTB5djMwOWMxM3dZUTNBeGdtRXRoTUh4OVVRdnA5NXVwQQ?oc=5>

### U.S. Stock Market Movements | Microsoft (MSFT.US) Rises Over 3% in Early Trading; Executives State Proprietary Models Intentionally Lag Behind OpenAI and Anthropic
- Summary: Microsoft shares jump 3% early, executives note proprietary AI lagging competitors.
- Date: 2026-12-08 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOaXNockVhdUpaWlAxY3o3QlBZdUhrTmZpaDI5TVQ0ajlwN0ExS1R5cjVBS05aU1pfcHF0NHVBYWRrWTJPUVlUOXBCT2kyR1lLTkZZYm5EYWVOaGplQmwxMGJWei1RakVhUURvQy1MYlBzc2hBa0hqZWZkLVprY0F5aXI5bWpuQUplSmY3RWNRZWtPTGZTX0toR3A4eTduWEFYZ0VxTQ?oc=5>

## HEADWINDS

### Microsoft shares fall as Cleveland Research highlights Microsoft 365, Copilot concerns (MSFT:NASDAQ)
- Summary: Microsoft shares fall as Cleveland Research highlights Microsoft 365, Copilot concerns (MSFT:NASDAQ)
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOOTZiUndhWk8wVWZLanQ4VllqTjVob2dYQ3E4V2dRUUlUamQxUGFkLTZpeHhrZk4ybkF5Ykl2Nkh0SVY3eVFGcmxMWGZfX3pCQzhjOXZ4LUxpZ19IaGJ6dU5NUFlJU0pzZXV3UHRVVE9udF9OdWUwcnhZQXRMNk00Uk53SmZINDZ3dGFwRlMycGl0eWFZYUtn?oc=5>

### Microsoft Stock Falls Wednesday: What's Going On?
- Summary: Microsoft Stock Falls Wednesday: What's Going On?
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxNaDFuby1VVnFUdl9IVUpsLUI2LV9sQVRGN25kcmdZQmd2dG1uV3ZwdVdMNktEM1N3NHA0WUZ5ckQtRHpTV1d3bXM1ajFMZDhDM2pnNjVUWXhTZnZuS0M1NEJZU0ZCUXJMYmoxVWoxRVY2c1pUSUtLVzRtRzE5R2VtU1NuTTAtUEZLb3lleU0zRWJxZFdUTWNDS1FTcHRXcFBteGN5cEFOSnFhQ1U?oc=5>

## CATALYSTS

### Microsoft Jumps On AI Cloud Safety Roadmap; Is Microsoft A Buy Now?
- Summary: Microsoft announces AI cloud safety roadmap, boosting investor confidence.
- Date: 2026-12-09 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxOYVVZWUVxcDIxZkRSN2JWS2FvanUxOWI1RHRNNjZhcTVNVERuUlJIZGlvTmU3WURKcW9JekRsZUtNcU5vbUNYSHgtclFyRnNqQWV5WGlsdC04NmhHTzM4UFVvRllKeTdzV2sxUXNOR2UxRE1pZnlFcThmRGt6WEdyUGJNeTFuRHc?oc=5>

### Microsoft Stock Could Be Poised for a Strong Comeback in 2027
- Summary: Microsoft may rebound strongly by 2027.
- Date: 2026-12-10 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNVGQwQ2ItM0FmVTFYUzBYQ05pN3p4emJRdlA2c1VSUC13XzhDT3duSWQwekZMalROVmdDeWVMNU5iYTNHVFhIc3hPemRrZTVTNjVoU2dobzlZdzhVTVpLbWJQeThXM2xYUUdwdkktb3R5ODV3OHFyWWc1YWN3TV9GZ2p0Q3dhUUdsY3c4Zi1YZFcxNEtjc01tMHRmVm5ha1FJTFE?oc=5>

### Microsoft Director List Gets a 51-Unit Stock Grant
- Summary: Microsoft granted 51 units of stock to Director List, indicating executive compensation and potential alignment with company performance.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxOSWhtcURMbURxYUFoVW1Ha1VLejR1Rjh2N2Nycks3YlpWRGhCRm9fQV9OSTVmczFFTlJ5LWdCVzI5NDdkOUw5SjQ4Y3c1dHlLT0lDRjVnaFBiQ2xFUFBYbTZNRU8tck1pZWNhY1ZJQXFwZzF5Q2lHUksySEUwOGM0MEdfZWxaTkxnaU93RzNMWkNMRlE4czB5NGdUc2ltZkgzZHBmR25zbjk3Vkw2?oc=5>

### Microsoft Director Di Sibio Gets a 0.608-Unit Stock Grant
- Summary: Microsoft awarded 0.608 units of stock to Director Di Sibio, reflecting executive equity compensation.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPYzFCUlJRdWFIeFRtUXhfT2ZWTHdYdmdUZ01EZWNTYkt2R2V6Wko3UjR3X0NjZmxad2xNREtiMlpFOUxqZVlBS3g4YTFDOHBfVl96d29BbEZyWG1VVnpWbXUwTzlMWS1VUmxFVEdWQ3ZaazhMVUpxYndVaWh2WWFrWllUc0x6YjBOV3VQQ3ZKUlZCT2xtY2ZTaHZvUEs3bVhCTzAtdzdEMktFSVFf?oc=5>

### Microsoft Director Peterson Gets a 59.39-Unit Stock Grant
- Summary: Microsoft granted 59.39 units of stock to Director Peterson, part of executive equity compensation.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQOHotdWlUcVFjek1sZFFxRllUeW5DbGlZelhGSWZNdlRmVmhnc2VNZTdZMVVGVUdXV1VoT3JqZjJVN3E5bUN0QzEtYkdWQlMtN281Q1htSHEtNTRnWE5uOTNEYW1UaFRxVllwaWYtTU0wempPeHVfaFNBcExoVi02Z09sZUxheUV6M0JzdXd4Qy1mVWMtMS1HcDRHNU1pbEdMVTB1Ni1ZaGVjT2RP?oc=5>

### Microsoft Director Johnston Gets a 5.73-Unit Stock Grant
- Summary: Microsoft director receives a 5.73-unit stock grant, indicating internal equity compensation.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxOTm9hWW1fUFVQUm1ES2p6Unc2T3ZCeDQ0YlRpQkc3TXhac1otdEVsMWc2UUc5dG53NDhPNVRSZ2g3RmczUTZILU0ydkpTdEMtR2pUSUlhbnJuZkd2cDBhSFJwRUFYSkZfbk0wWVB3bmZoX2xiV2wxZzhJYzA4WkxZNnlqZHZOYV9faXNhbFluWHkzaHFoaWxGdlBGZU5RX2Rjcnp6MXB4LXp4Q09x?oc=5>

## RISKS

### Why Is Microsoft (NASDAQ:MSFT) Stock Falling Today? Shares Drop Over 4% Amid China AI Access Concerns
- Summary: MSFT shares fell 4% due to China AI access worries.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMifkFVX3lxTFAyYmY5TTExaVVycXAyWlBla0FWYk1qbXBDN0p6QW54eDFwU29SSXlhUkFrNHd2LVI2VWFWczZ6WWNhT1N0Y3JxSVdjVVRJSEVoa1BrNHRxbTU4bkoySFFMaGl2eEs3LUtOX09BNFVuc3Z3N0RhT0FyOThzNnAxUQ?oc=5>

### Microsoft (MSFT) Azure Was Named An EU Gatekeeper Under The DMA
- Summary: Azure designated EU gatekeeper, adding regulatory obligations.
- Date: 2026-12-11 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOOXlJSlFqTXRoVzU1eWdFb1lBdWZjdlRJejBZNGd1TG1WMlp5dEtPdDJoUk42eW1lUlBLWFhWbUpvZWZaNEN2bWFmTzRFTk5JOGtNRWxLNk1lamVnRVl6eHRremRfOW9nbm5oVVU0MTBzdzFPMm1JTHJaUWFUbkFQVHpsMFBWUkdYRTZrUDQxVkZTR0t0R1B4Ng?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MSFT** | **22.96** | **6.94** | **16.28** | **18.80** | **3,266,857,140,224.00 USD** | **-8.26** |
| ORCL | 15.23 | 4.75 | 12.49 | 29.60 | 302,978,859,008.00 USD | -50.48 |
| GOOGL | 14.19 | 5.01 | 17.50 | 24.70 | 3,305,241,837,568.00 USD | -13.71 |
| AMZN | 20.08 | 4.45 | 15.74 | 12.10 | 2,729,127,968,768.00 USD | 9.60 |

Peers fetched as_of: 2026-12-11; MSFT reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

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
- Filing date: 2026-10-28
- Revenue (latest available single quarter): 19,953,000,000.00 USD; period 2010-10-01/2010-12-31; fiscal year/reporting period 2011/Q2
- Net income (latest available single quarter): 36,629,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/789019/000119312526436133/msft-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMinAFBVV95cUxQWkFMUURWU1NkRHQtT3lpM0N5bF9jQWs4QkxiS2hyRUVoU21RdFEtS1lCQkdXUnNrUlVYRkhhbFVPMV9OREduSUQ3UGF3RWdOYzlTczBteGl1U3NPTXhMOEtXeWhXdmVxQS1lQTZZN1I4c2l3WUVRdW9hNGdMTTBGck5DaUV5a0UtR2tucWFyelpINmtLZG9qMG5DRFM?oc=5
- https://news.google.com/rss/articles/CBMigwFBVV95cUxNdHRCeWpNdHNHRzFkSHNHX19QeDY1QmVCNmxENjBxQ1lDYmx1V3JiN25CZjludUNYRkNVZFBMbWpfUFR4WHFsNFJpTFNEOEl1Z1FjbWJTMjdLdWhSZ0lUSkd5cGRveHAtOEE0ZnFmMkJoSVJFS1ZUYS1JMEtsWGVFZkljdw?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxQdzJXUng1OHR0Q29fVGxkSm5zUTJlSWNjRi1kUGJtZTNyY2VMc2pFVEthRy1jQXRlNUVib1ZoRjRkejhydWgtZTM0d2psMm5VMTdCS2ptTzZITTY5LXF1eW1SSXd6ZkJxNHhxVzJVSTQtZ3RLUlk5X0FFbGxBUTRiaEpHSnRPclFRV1ljZ214UEtTaGpkZ1lwaXZGRXgxeVJmT0FSSG02RTl3Zk9UNTBzcDhxQlBRVUZsbFgtcnJuNlpBQ0s2c19aSU9qdw?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxPTGhlaFg5anNlSktFa2FOQkF4TzJUcVlfRDB3R0NEMmEya3NKblczengxdFZtcm93d3gzZEJWRFVWVk1ONzRNbUtzS2ZnM0VqMWNYVUFLbmJiRkVhUXBTUWo3TlpuR1ZEbDJ0d2x3NHl3dW5VU0FjSzFOWkpCNnhUVjlFOXA5cTE4MVE?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxQNGFPSmVNVy1ta0pXc01GcXczdTIzMkFoN0tNam1UcXJydGN0d014Sm5IYWhuWkZMakJVVi1CdE5zekFYbEJwM1NhMmVOUG5fZFpha0VzYVB4dUhBeWVaTmZKZm5BUEVyLVdyYnpEMi12bHZTQ0ljd3NOZHF2Ry1RdWstOHczYnlUa0doOHg0QWFFbmhNS0hhU0swM3ZfUnE3dTB5djMwOWMxM3dZUTNBeGdtRXRoTUh4OVVRdnA5NXVwQQ?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxOaXNockVhdUpaWlAxY3o3QlBZdUhrTmZpaDI5TVQ0ajlwN0ExS1R5cjVBS05aU1pfcHF0NHVBYWRrWTJPUVlUOXBCT2kyR1lLTkZZYm5EYWVOaGplQmwxMGJWei1RakVhUURvQy1MYlBzc2hBa0hqZWZkLVprY0F5aXI5bWpuQUplSmY3RWNRZWtPTGZTX0toR3A4eTduWEFYZ0VxTQ?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxOOTZiUndhWk8wVWZLanQ4VllqTjVob2dYQ3E4V2dRUUlUamQxUGFkLTZpeHhrZk4ybkF5Ykl2Nkh0SVY3eVFGcmxMWGZfX3pCQzhjOXZ4LUxpZ19IaGJ6dU5NUFlJU0pzZXV3UHRVVE9udF9OdWUwcnhZQXRMNk00Uk53SmZINDZ3dGFwRlMycGl0eWFZYUtn?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxNaDFuby1VVnFUdl9IVUpsLUI2LV9sQVRGN25kcmdZQmd2dG1uV3ZwdVdMNktEM1N3NHA0WUZ5ckQtRHpTV1d3bXM1ajFMZDhDM2pnNjVUWXhTZnZuS0M1NEJZU0ZCUXJMYmoxVWoxRVY2c1pUSUtLVzRtRzE5R2VtU1NuTTAtUEZLb3lleU0zRWJxZFdUTWNDS1FTcHRXcFBteGN5cEFOSnFhQ1U?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxOYVVZWUVxcDIxZkRSN2JWS2FvanUxOWI1RHRNNjZhcTVNVERuUlJIZGlvTmU3WURKcW9JekRsZUtNcU5vbUNYSHgtclFyRnNqQWV5WGlsdC04NmhHTzM4UFVvRllKeTdzV2sxUXNOR2UxRE1pZnlFcThmRGt6WEdyUGJNeTFuRHc?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNVGQwQ2ItM0FmVTFYUzBYQ05pN3p4emJRdlA2c1VSUC13XzhDT3duSWQwekZMalROVmdDeWVMNU5iYTNHVFhIc3hPemRrZTVTNjVoU2dobzlZdzhVTVpLbWJQeThXM2xYUUdwdkktb3R5ODV3OHFyWWc1YWN3TV9GZ2p0Q3dhUUdsY3c4Zi1YZFcxNEtjc01tMHRmVm5ha1FJTFE?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOSWhtcURMbURxYUFoVW1Ha1VLejR1Rjh2N2Nycks3YlpWRGhCRm9fQV9OSTVmczFFTlJ5LWdCVzI5NDdkOUw5SjQ4Y3c1dHlLT0lDRjVnaFBiQ2xFUFBYbTZNRU8tck1pZWNhY1ZJQXFwZzF5Q2lHUksySEUwOGM0MEdfZWxaTkxnaU93RzNMWkNMRlE4czB5NGdUc2ltZkgzZHBmR25zbjk3Vkw2?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPYzFCUlJRdWFIeFRtUXhfT2ZWTHdYdmdUZ01EZWNTYkt2R2V6Wko3UjR3X0NjZmxad2xNREtiMlpFOUxqZVlBS3g4YTFDOHBfVl96d29BbEZyWG1VVnpWbXUwTzlMWS1VUmxFVEdWQ3ZaazhMVUpxYndVaWh2WWFrWllUc0x6YjBOV3VQQ3ZKUlZCT2xtY2ZTaHZvUEs3bVhCTzAtdzdEMktFSVFf?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQOHotdWlUcVFjek1sZFFxRllUeW5DbGlZelhGSWZNdlRmVmhnc2VNZTdZMVVGVUdXV1VoT3JqZjJVN3E5bUN0QzEtYkdWQlMtN281Q1htSHEtNTRnWE5uOTNEYW1UaFRxVllwaWYtTU0wempPeHVfaFNBcExoVi02Z09sZUxheUV6M0JzdXd4Qy1mVWMtMS1HcDRHNU1pbEdMVTB1Ni1ZaGVjT2RP?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOTm9hWW1fUFVQUm1ES2p6Unc2T3ZCeDQ0YlRpQkc3TXhac1otdEVsMWc2UUc5dG53NDhPNVRSZ2g3RmczUTZILU0ydkpTdEMtR2pUSUlhbnJuZkd2cDBhSFJwRUFYSkZfbk0wWVB3bmZoX2xiV2wxZzhJYzA4WkxZNnlqZHZOYV9faXNhbFluWHkzaHFoaWxGdlBGZU5RX2Rjcnp6MXB4LXp4Q09x?oc=5
- https://news.google.com/rss/articles/CBMifkFVX3lxTFAyYmY5TTExaVVycXAyWlBla0FWYk1qbXBDN0p6QW54eDFwU29SSXlhUkFrNHd2LVI2VWFWczZ6WWNhT1N0Y3JxSVdjVVRJSEVoa1BrNHRxbTU4bkoySFFMaGl2eEs3LUtOX09BNFVuc3Z3N0RhT0FyOThzNnAxUQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOOXlJSlFqTXRoVzU1eWdFb1lBdWZjdlRJejBZNGd1TG1WMlp5dEtPdDJoUk42eW1lUlBLWFhWbUpvZWZaNEN2bWFmTzRFTk5JOGtNRWxLNk1lamVnRVl6eHRremRfOW9nbm5oVVU0MTBzdzFPMm1JTHJaUWFUbkFQVHpsMFBWUkdYRTZrUDQxVkZTR0t0R1B4Ng?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
