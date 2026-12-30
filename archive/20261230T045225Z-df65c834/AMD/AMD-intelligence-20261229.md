# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-12-29**
- Market data as_of: **2026-12-29**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-12-29**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-30T04:58:19.928482+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 2, 'ai': 14, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261229T055141Z-13bf21da/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'directional_claim_without_event_type': 1}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 13 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 476.9500 |
| Return 1D (%) | -1.4831 |
| Return 1W (%) | 0.2754 |
| Return 1M (%) | 12.3451 |
| Return YTD (%) | 122.7073 |
| Return 1Y (%) | 121.2096 |
| Annualized volatility (%) | 78.3889 |
| Beta vs SPY | 3.2586 |
| Max drawdown (%) | -37.7290 |
| Sharpe (rf=0) | 1.4093 |
| Downside deviation (rf=0, %) | 51.4770 |
| Sortino (rf=0) | 2.1461 |
| Historical VaR 95% (1D, %) | 7.3972 |
| Historical ES 95% (1D, %) | 10.3214 |
| Correlation vs SPY | 0.6591 |
| Tracking error vs SPY (%) | 68.9784 |
| P/E (trailing) | 101.91 |
| P/B | 11.44 |
| EV/EBITDA | 69.61 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 27.02 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 0.93 |
| MA50 | 482.8464 |
| Close vs MA50 (%) | -1.2212 |
| MA200 | 460.9277 |
| Close vs MA200 (%) | 3.4761 |
| RSI (14, Wilder) | 51.0967 |
| MACD (12,26) | 2.5116 |
| MACD signal (9) | -3.9136 |
| MACD histogram | 6.4253 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMD': 312, 'SPY': 312}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 476.9500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.4831 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.2754 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 12.3451 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 122.7073 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 121.2096 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 78.3889 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 51.4770 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.1461 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.3972 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.3214 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6591 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 68.9784 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.2586 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.7290 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.4093 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 27.0183 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9320 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 101.9124 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 51.0967 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 6.4253 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.2212 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 3.4761 -> Slightly above the moving-average trend level.

## TAILWINDS

### Advanced Micro Devices (AMD), Why Is Fresh Attention Building Around It?
- Summary: Explores growing investor interest in AMD, highlighting factors driving renewed focus.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQVUY2SVVkWV84Z1Z1MWNDcHhqb0YtaEpUNm9KbG43WUUyc1lkZGZYZldrMjJmUGtMblFWMWZRS0VZOU5vc0gxek1seXRsdDVuZ09KU3FrMHZybURyVE12NmR3QzEzbXVkM1JQN0tTWTNGaG5XQUd1VS1nenptYnpTLTdqaFg4MF80QkJkOTJDYjlLZ2hrTVRyb1ZUSQ?oc=5>

### Advanced Micro Devices, Inc. (AMD) is Attracting Investor Attention: Here is What You Should Know
- Summary: Summarizes key points drawing investor focus to AMD.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQNmlydHNKQllPeGhaZkJvZFRqZ1duZllhRThaRUtoXy13M09KaFBfYmVyelZTeG1CWm5VTU1EcWdlZWxrTFY4Mm1UbHJKd1c3ZUx1akMtbmRUNmZuWjFtYThSbncwSXNFWFVCclE3Tkw5NklfSDNveWEzeG0taDFDdXhiT3dMRXFfVnZCQjZvTkREdDg0dElVd0Jsbw?oc=5>

### Advanced Micro Devices (AMD) Positioned to Benefit from Expanding GPU Opportunities
- Summary: AMD stands to gain from growing GPU demand, potentially boosting revenue and market share.
- Date: 2026-12-25 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNdmtpa2U5V3VTNmd0UWxRVEFtZVcxVHE2b2ZwdndDaVExX2JrNjNqZUVYUlFmSnhCa19JdlBsd3htYlJHdW8xS3J0OXUtWjNMS3hQQXRxOHVWVzd0Z2NpTmNTYmdxbEpzS2RQTWxNQ0VoZG9ZY1hBcF9tSExrS0hqRks0NV9EMXJyVXJmeHNuMmFJZU54YUJqNHJ0N0dhYW8?oc=5>

### OpenAI's Warrant on AMD Stock Is Worth $77 Billion. What Does AMD Get?
- Summary: OpenAI’s $77B warrant on AMD stock could boost liquidity and investor interest, potentially supporting the share price.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxNY3JIWm0yVVBjREYyVU4wWVVLaXB0a2tXdmpaOVFOSWprS0JFUW00eHMyT3J0bXctN2pfYXB0Wm5nRF9tdEFwZGlhQTNNVlZLLVVfbjBzX2JVRDYxWVQwMUtQRWx4a2lsaGxmS3A5S1BnbVYxT1lXc1dUOGtibXJqVjhaVXJpTFlKQXc1TldiVkVPR0FuTGF6cGM1Yl9NQURjcnFneWtDWmRsX3E4aFA1bXlwQm1Zck9zY1dOUVgxRk9YVVA1Z3c?oc=5>

### AMD: A Broader AI Opportunity Makes The Pullback Attractive (NASDAQ:AMD)
- Summary: AMD highlights expanding AI prospects, suggesting the recent price dip may be a buying opportunity for investors.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPRllvZzRfTTZVZEhWR2RwQUpJbEpuMEpETnpzc1d2Y1RzMnZTNW1UWVNDc0R5eDY4WGNOZ0xjRnRCRVhsdlc2VTRjZTBMeEFmSGdnY3c2dEMwTjRHaHlRTU1MdUZ2aHpLSmYwcXotZ3NTZVYyTGpGRm9RaG5ucXlRMXFBeUtsdnNBMHJwUmFkallsdWNtVU41RGNncDQxZC00?oc=5>

## HEADWINDS

### Advanced Micro Devices (AMD) Stock Is Down 26% Heading Into 2027. Should You Buy the Dip, or Run for the Hills?
- Summary: Advanced Micro Devices (AMD) Stock Is Down 26% Heading Into 2027. Should You Buy the Dip, or Run for the Hills?
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNQnJyZzY1VTVSMVBHbFhoektvV2J3RWNhelJfbmhacG40YjV4Q19VME14am94VE84YXRmaS00Q29KWUd5elBxUnRqUVgtRnZIeVFaRzRuWGFvNFh0ZHZmdmx0eVp3cFhibnJEd2tOODJsQnFCYjZSVjEyVjBhMjEwZFNaVm1PdXV0d2NLaG9LVDVGNVNUWkVBNDBrWS1JZw?oc=5>

### Advanced Micro Devices (NASDAQ:AMD) Shares Down 1.5% - Here's What Happened
- Summary: Advanced Micro Devices (NASDAQ:AMD) Shares Down 1.5% - Here's What Happened
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxNc1BRNmZMSVd3bDdNTEk3TUVRd05nY1pJRFRnUXQ1aUsxblo1bzdUNU9vZ29fZFQ4OG56ckcyUm1QbVdIWWNNSktvN0NYbWE0OVBpbDRNc1pjTkR2SXB1a0RleTl1b2NzNVF3TnpSLWRLLTM5bVJ2OERYY1JBM3V1VE94cDVFdzZvaHVyS3VKQXhJVWpwUmlldUZlVXNxOFM2dGhBc054TzJDOHdxNWozM2hSN1BiRTRzN2xUUUY4dXlRMnVyQXJJ?oc=5>

### Chip Stocks SanDisk, Micron, Nvidia, and AMD Are Falling in Premarket Today. Here’s Why
- Summary: Premarket decline affecting AMD shares.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPRHZIRl9QTmg2dHVKUHpsTFdXYUFxdlBLc0hlM09xZ21qUzFxa2VyYzBpX2o5SjRFUDRiMkJfMTlPTzBxZ2g0ZG9FM2V5OVZLWTRZa1BKNWljLTVmRFkwQXJleWUxc2xOMGZMUVA1UllkY01oNUJhZmR2aEVQT3NNQmxtWnN2ZHZxMy1FajFUcDBVLVJqNGc1Q3JSWHh2VWpJZzB0bTZlTXdNalNCSlhjTk9ZTUVseVB0b1pSQXpR?oc=5>

### Export Curbs To China Change The Bull Case For AMD Stock?
- Summary: Chinese export restrictions could weaken AMD’s growth prospects, potentially dampening the bullish outlook for the company’s shares.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNbDhIenhXY1B0VDd4YXg3Zm1JY0FiTWRGOFdwN1B5ZEkzTjM3bEluem1laF94Ym10a1hQdFFqRVlkclYxSjZFdVY4NmdqTHc0NW8zRmIzRGRCdlo5SnVEUzdLZ3RnN0pYSk5wUFZ4SWQ4SkJtTWRJSFNObXhXaEZDMHVKaE9rbjcyQUUwOHVvOEVva0FsX3VNT1p3?oc=5>

## CATALYSTS

### “Another 100x” in AI Compute Over 4 to 5 Years, Says AMD CEO Lisa Su. Time to Buy AMD?
- Summary: AMD CEO Lisa Su projects a 100x AI compute growth over 4-5 years, signaling strong future demand for AMD products.
- Date: 2026-12-27 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOMDlEcU44MzZjWldiY184cTcwRHY1ZjR4dE8wODYyUEMzNndDdG1WRmtsREdkckstSTdvaGFMUHpvOWNQMXJObWVmbXlUSXlfZGhOaU5OY3NISnFVM3oyZXpmMUxlUzIybGxDUElzdEE1Tm0zYUNUTW92TGNQS0ZpdG1IRnNkLUZ5R2Uwb3pfa2RTMDFOTG9J?oc=5>

### AMD’s Data Center Opportunity Could Be Bigger Than Its CPU Business
- Summary: AMD may grow its data center segment beyond CPU sales, indicating potential revenue expansion.
- Date: 2026-12-27 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxQRVlaUG8yMzhjV3ZFa3M3RmN0M3pPazE1Vi03eUtBVlBUaXdNSDdkbEJuMTRKTHdNMnJuM3ItS0gzRHhLV1BhSFRHN3RlWTVXNHhoZ3pZMnBNTGhXSFBraDhhUXh5eWUtN19FZFdkYVRzVkQyZVNvM1l4cFBTVEJaQ1BaQkFQdXUzU2dCai1kS0ZHd1p0bFBfSEFON0NpVDZ1d3VHU0sxMFcxcjRtR1ZR?oc=5>

### OpenAI Could Own $77 Billion of AMD for Almost Nothing
- Summary: OpenAI may acquire a significant stake in AMD, potentially influencing ownership structure.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOM1BKYVRTQlhLSkg4ZEZaTHc2WVJ2YTlnYnQ3UjZOVUpnYVg0VGJlMmcxN3dIbXgxS0JZZDR6MzgzcVdvcEZHeHBwcVVtV3V0T0VNSXMtZHRxYmJnUktGOGs3emZ6ZlVQdUotdDRwVTF2clFLeU42VE5qNFBmMm5CeE01SURzNjRoTGp4Q1liM0hhNENzRnJOZmRfaGtyQQ?oc=5>

### What's Going On With AMD Stock Tuesday?
- Summary: Analysis of AMD's recent stock performance and market factors.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNRHZvU2VnSnZFQll6X2FWVktza05Kdm9Pc0lYMjdXYzZ2T3I3NVBycGxRTGx6ZmtTT1pUczdvb2c4QmJWRVRxYldMQjJJdDJvamRTb3dqa2k5dWVvYkhlaThhT1F0Z1M4Wi1xVVB2Y2JhaURaQkZVVklhTmZsVjdRRGx0UDNyUW9Uc09WM21PdFFGYmNzS3F2YTBEVzdUclBYVWpN?oc=5>

### Rosen Law Firm Encourages Advanced Micro Devices, Inc. Investors to Inquire About Securities Class Action Investigation
- Summary: Potential securities class action investigation involving AMD investors.
- Date: 2026-12-29 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiigJBVV95cUxOcWVvRFBEYzNNV3RzZGM3M2R3WDFwZ2VKR2tUMFdMdUx4dmxaWkkycHpINVZ0Z182amk3MjZBelpLbTkyMlRvbzFrYzA0azFvMEJHSXVLd2t6ZTB2dkxrVkFCX1c0aUFYTGdPaXlJM0hFSXczSHc1VnNWM1Z3enlpM1JhOW5BclBzanJQd0loR2s5NGZVMFBDaW1Gc2FyVnVqWmhJZVQ0ZUZOWlFSejMwMGVXenVfSlVwYkltV01Sd0owVmZ1Xy1OU0MwdzlidXRzTHBkSzE4ZHh0WC0yZXpIcUFGbnBwdEZRZ2dBYngxQzNMakxEUndIRHhMMlI4MlZOSnR1bVNxc3RjZw?oc=5>

### AMD Stock Quote Price and Forecast
- Summary: Current AMD stock price and future price forecast.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiT0FVX3lxTFBndUxfbjJEeVZYMi1wd2lPajZ3LTVYZkF0NVZ2Q1RuNDBPWkhGN184UlFoQ09FdmNBdl8wNFYtMURTNUU0Qm14aWVwcXFuV28?oc=5>

### Is AMD Stock a Buy for 2027?
- Summary: Analyst perspective on AMD's long-term investment potential.
- Date: 2026-12-29 | Impact: medium | Horizon: long | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMiX0FVX3lxTFBRVGJzRGtrRVV2bDF3SW9GQXdRTGY2aFNBNGhDbUlET3NMNHpvTFRyRjBRQXNRTnN3QzM2R2ctbW1kTWJsd3NVMzRtSWZTMmdSa3BnWlF2Y2U1WTZwV3M0?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **101.91** | **11.44** | **69.61** | **44.70** | **789,383,544,832.00 USD** | **121.21** |
| NVDA | 15.05 | 12.64 | 13.67 | 103.20 | 3,362,640,101,376.00 USD | -25.27 |
| INTC | N/A | 2.66 | 16.64 | 20.90 | 305,612,488,704.00 USD | 56.76 |
| AVGO | 42.75 | 16.93 | 30.25 | 96.70 | 1,903,926,968,320.00 USD | 14.75 |

Peers fetched as_of: 2026-12-29; AMD reuses existing data (market data as_of: 2026-12-29); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-29

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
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

- https://news.google.com/rss/articles/CBMimwFBVV95cUxQVUY2SVVkWV84Z1Z1MWNDcHhqb0YtaEpUNm9KbG43WUUyc1lkZGZYZldrMjJmUGtMblFWMWZRS0VZOU5vc0gxek1seXRsdDVuZ09KU3FrMHZybURyVE12NmR3QzEzbXVkM1JQN0tTWTNGaG5XQUd1VS1nenptYnpTLTdqaFg4MF80QkJkOTJDYjlLZ2hrTVRyb1ZUSQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQNmlydHNKQllPeGhaZkJvZFRqZ1duZllhRThaRUtoXy13M09KaFBfYmVyelZTeG1CWm5VTU1EcWdlZWxrTFY4Mm1UbHJKd1c3ZUx1akMtbmRUNmZuWjFtYThSbncwSXNFWFVCclE3Tkw5NklfSDNveWEzeG0taDFDdXhiT3dMRXFfVnZCQjZvTkREdDg0dElVd0Jsbw?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNdmtpa2U5V3VTNmd0UWxRVEFtZVcxVHE2b2ZwdndDaVExX2JrNjNqZUVYUlFmSnhCa19JdlBsd3htYlJHdW8xS3J0OXUtWjNMS3hQQXRxOHVWVzd0Z2NpTmNTYmdxbEpzS2RQTWxNQ0VoZG9ZY1hBcF9tSExrS0hqRks0NV9EMXJyVXJmeHNuMmFJZU54YUJqNHJ0N0dhYW8?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNY3JIWm0yVVBjREYyVU4wWVVLaXB0a2tXdmpaOVFOSWprS0JFUW00eHMyT3J0bXctN2pfYXB0Wm5nRF9tdEFwZGlhQTNNVlZLLVVfbjBzX2JVRDYxWVQwMUtQRWx4a2lsaGxmS3A5S1BnbVYxT1lXc1dUOGtibXJqVjhaVXJpTFlKQXc1TldiVkVPR0FuTGF6cGM1Yl9NQURjcnFneWtDWmRsX3E4aFA1bXlwQm1Zck9zY1dOUVgxRk9YVVA1Z3c?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPRllvZzRfTTZVZEhWR2RwQUpJbEpuMEpETnpzc1d2Y1RzMnZTNW1UWVNDc0R5eDY4WGNOZ0xjRnRCRVhsdlc2VTRjZTBMeEFmSGdnY3c2dEMwTjRHaHlRTU1MdUZ2aHpLSmYwcXotZ3NTZVYyTGpGRm9RaG5ucXlRMXFBeUtsdnNBMHJwUmFkallsdWNtVU41RGNncDQxZC00?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNQnJyZzY1VTVSMVBHbFhoektvV2J3RWNhelJfbmhacG40YjV4Q19VME14am94VE84YXRmaS00Q29KWUd5elBxUnRqUVgtRnZIeVFaRzRuWGFvNFh0ZHZmdmx0eVp3cFhibnJEd2tOODJsQnFCYjZSVjEyVjBhMjEwZFNaVm1PdXV0d2NLaG9LVDVGNVNUWkVBNDBrWS1JZw?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxQY0p6aV9IT1B1aVI5Q1VsRl80bmQ3V3Bybm83Unh3WXpPOUhPdnc3MHNCNEt5QjE4cTJsdEdzcHV6a2V4MXlDclZhUU5USzJ4cVluZFJrTXVLelNVcy11RVowYzFNalY2YWlUVTk3TVFCS1BxQ2VObTdiWVZrS3VOX0ZTczRzb19mR1dpUVpLT2dHenpPVDJRRnc0WmJXREdjVzByMXBlX2JiZVhLNjhwYjI2TnJnMmRm?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxNc1BRNmZMSVd3bDdNTEk3TUVRd05nY1pJRFRnUXQ1aUsxblo1bzdUNU9vZ29fZFQ4OG56ckcyUm1QbVdIWWNNSktvN0NYbWE0OVBpbDRNc1pjTkR2SXB1a0RleTl1b2NzNVF3TnpSLWRLLTM5bVJ2OERYY1JBM3V1VE94cDVFdzZvaHVyS3VKQXhJVWpwUmlldUZlVXNxOFM2dGhBc054TzJDOHdxNWozM2hSN1BiRTRzN2xUUUY4dXlRMnVyQXJJ?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPRHZIRl9QTmg2dHVKUHpsTFdXYUFxdlBLc0hlM09xZ21qUzFxa2VyYzBpX2o5SjRFUDRiMkJfMTlPTzBxZ2g0ZG9FM2V5OVZLWTRZa1BKNWljLTVmRFkwQXJleWUxc2xOMGZMUVA1UllkY01oNUJhZmR2aEVQT3NNQmxtWnN2ZHZxMy1FajFUcDBVLVJqNGc1Q3JSWHh2VWpJZzB0bTZlTXdNalNCSlhjTk9ZTUVseVB0b1pSQXpR?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNbDhIenhXY1B0VDd4YXg3Zm1JY0FiTWRGOFdwN1B5ZEkzTjM3bEluem1laF94Ym10a1hQdFFqRVlkclYxSjZFdVY4NmdqTHc0NW8zRmIzRGRCdlo5SnVEUzdLZ3RnN0pYSk5wUFZ4SWQ4SkJtTWRJSFNObXhXaEZDMHVKaE9rbjcyQUUwOHVvOEVva0FsX3VNT1p3?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxOMDlEcU44MzZjWldiY184cTcwRHY1ZjR4dE8wODYyUEMzNndDdG1WRmtsREdkckstSTdvaGFMUHpvOWNQMXJObWVmbXlUSXlfZGhOaU5OY3NISnFVM3oyZXpmMUxlUzIybGxDUElzdEE1Tm0zYUNUTW92TGNQS0ZpdG1IRnNkLUZ5R2Uwb3pfa2RTMDFOTG9J?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxQRVlaUG8yMzhjV3ZFa3M3RmN0M3pPazE1Vi03eUtBVlBUaXdNSDdkbEJuMTRKTHdNMnJuM3ItS0gzRHhLV1BhSFRHN3RlWTVXNHhoZ3pZMnBNTGhXSFBraDhhUXh5eWUtN19FZFdkYVRzVkQyZVNvM1l4cFBTVEJaQ1BaQkFQdXUzU2dCai1kS0ZHd1p0bFBfSEFON0NpVDZ1d3VHU0sxMFcxcjRtR1ZR?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOM1BKYVRTQlhLSkg4ZEZaTHc2WVJ2YTlnYnQ3UjZOVUpnYVg0VGJlMmcxN3dIbXgxS0JZZDR6MzgzcVdvcEZHeHBwcVVtV3V0T0VNSXMtZHRxYmJnUktGOGs3emZ6ZlVQdUotdDRwVTF2clFLeU42VE5qNFBmMm5CeE01SURzNjRoTGp4Q1liM0hhNENzRnJOZmRfaGtyQQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNRHZvU2VnSnZFQll6X2FWVktza05Kdm9Pc0lYMjdXYzZ2T3I3NVBycGxRTGx6ZmtTT1pUczdvb2c4QmJWRVRxYldMQjJJdDJvamRTb3dqa2k5dWVvYkhlaThhT1F0Z1M4Wi1xVVB2Y2JhaURaQkZVVklhTmZsVjdRRGx0UDNyUW9Uc09WM21PdFFGYmNzS3F2YTBEVzdUclBYVWpN?oc=5
- https://news.google.com/rss/articles/CBMiigJBVV95cUxOcWVvRFBEYzNNV3RzZGM3M2R3WDFwZ2VKR2tUMFdMdUx4dmxaWkkycHpINVZ0Z182amk3MjZBelpLbTkyMlRvbzFrYzA0azFvMEJHSXVLd2t6ZTB2dkxrVkFCX1c0aUFYTGdPaXlJM0hFSXczSHc1VnNWM1Z3enlpM1JhOW5BclBzanJQd0loR2s5NGZVMFBDaW1Gc2FyVnVqWmhJZVQ0ZUZOWlFSejMwMGVXenVfSlVwYkltV01Sd0owVmZ1Xy1OU0MwdzlidXRzTHBkSzE4ZHh0WC0yZXpIcUFGbnBwdEZRZ2dBYngxQzNMakxEUndIRHhMMlI4MlZOSnR1bVNxc3RjZw?oc=5
- https://news.google.com/rss/articles/CBMiT0FVX3lxTFBndUxfbjJEeVZYMi1wd2lPajZ3LTVYZkF0NVZ2Q1RuNDBPWkhGN184UlFoQ09FdmNBdl8wNFYtMURTNUU0Qm14aWVwcXFuV28?oc=5
- https://news.google.com/rss/articles/CBMiX0FVX3lxTFBRVGJzRGtrRVV2bDF3SW9GQXdRTGY2aFNBNGhDbUlET3NMNHpvTFRyRjBRQXNRTnN3QzM2R2ctbW1kTWJsd3NVMzRtSWZTMmdSa3BnWlF2Y2U1WTZwV3M0?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTE1YQ1gtNjNhWGV2REI3VVg0eTZBLUZNNkI0ZHp1dXRneWQ4REtpWnNkX0VGNFBsLXphVXNtSjl4eXlHX2xQaFpHS3RlQzRXM0JWZU0zMDVFWlBpaVpTejVENmo0QWFxZEJEdnF3M3pxcDQyU0RJOTZjRUt3?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
