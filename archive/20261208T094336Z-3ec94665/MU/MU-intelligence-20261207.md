# MU Intelligence Report

- ticker: **MU**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/MU/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MU/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T09:48:10.330569+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 0, 'ai': 13, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/MU** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 8 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 40.91%; oldest publication 2026-12-01

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 678.1200 |
| Return 1D (%) | -6.7338 |
| Return 1W (%) | -1.7872 |
| Return 1M (%) | -1.7217 |
| Return YTD (%) | 137.7688 |
| Return 1Y (%) | 186.1859 |
| Annualized volatility (%) | 88.5615 |
| Beta vs SPY | 3.5183 |
| Max drawdown (%) | -50.9958 |
| Sharpe (rf=0) | 1.5899 |
| Downside deviation (rf=0, %) | 55.3933 |
| Sortino (rf=0) | 2.5418 |
| Historical VaR 95% (1D, %) | 7.6856 |
| Historical ES 95% (1D, %) | 10.8711 |
| Correlation vs SPY | 0.6019 |
| Tracking error vs SPY (%) | 80.3586 |
| P/E (trailing) | 9.12 |
| P/B | 5.54 |
| EV/EBITDA | 6.70 |
| Revenue growth (%) | 379.30 |
| Forward P/E (estimate) | 3.31 |
| Gross margin (%) | 80.72 |
| Operating margin (%) | 74.59 |
| Return on equity (%) | 88.26 |
| Free cash flow yield (%) | 3.79 |
| MA50 | 847.1695 |
| Close vs MA50 (%) | -19.9546 |
| MA200 | 786.5746 |
| Close vs MA200 (%) | -13.7882 |
| RSI (14, Wilder) | 43.9016 |
| MACD (12,26) | -36.6589 |
| MACD signal (9) | -49.6999 |
| MACD histogram | 13.0410 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MU': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 678.1200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -6.7338 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.7872 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.7217 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 137.7688 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 186.1859 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 88.5615 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 55.3933 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.5418 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.6856 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.8711 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6019 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 80.3586 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.5183 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.9958 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.5899 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 3.3124 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 80.7160 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 74.5860 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 88.2600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.7863 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 9.1231 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 43.9016 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 13.0410 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -19.9546 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -13.7882 -> Clearly below the moving-average trend level.

## TAILWINDS

### Micron (MU) Stock Gets Fair Value Trim As Analysts Split On AI Memory Demand
- Summary: Analysts debate AI memory demand, leading to a fair value trim for Micron shares.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNWTN1X1gzZk5ibDVrX3BNWEtuaEpWaFBBWnNkTE5DLWpPd2pKR3k5ZjVNWjFzOWpqcm0yOGxnUTBIZklYSXdIRldnbjZZdkhFalJWSDFGWHB2WDREaW1kT2xtdERJTThxcFhXOVIyMHhiRlIwekhSSk1pOHNzX3VtcE4wYzdoUVJ2MnVpUGtYUUlucFJt?oc=5>

## HEADWINDS

### China Is Claiming More of the Memory Market. What That Means for Micron Stock.
- Summary: China's increased market share poses competitive pressure on Micron.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxPQTE2OVctNTRHTUQzOFF6c1BycngxbTlzNGpUVFRtQmhjUVhXZWp5eHVVNWRTbUE2ODZVZ3ZjVEdIT1RqNmFVenRTQW5yS3lYS2tjdE11QmZQa3JFWjJENWRsWkFwLWJkT3o3TG5DZTZZYzF2N18yNmtoZ2w3TjhwM0NXby1MUQ?oc=5>

### Micron’s stock set to fall as Bernstein warns its memory-chip advantage could flip
- Summary: Bernstein warns Micron’s memory‑chip advantage may reverse, predicting a stock decline.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxPS3JTR1F0RnAweTctb20yZzVoNXE5VWJ3bFBsVndVTnd4QlktdFY4My1tcDJzdWNvOUloYXJpUktOUFJtTjFSd3ZWMGRvM0pPSTVQWG5BdHB0ODE5aENOc09xVWxtN1RZMHRYbXQwUkZTVjZ1OU9HcDhoRGxKZ1owanVXNU5oY0lLNFc4N1ZNRDVPOU5qLWEydGlPcDlYOXgxSTIzMk84QU93aE9tNjNTakxFSEsycEVXNHh1ekpmZ3Z4QQ?oc=5>

### Micron Technology sheds 8% as chip stocks decline (MU:NASDAQ)
- Summary: Micron shares fell 8% amid broader chip market downturn.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQWmo5cFJ6MFdtT2xpS0hQUWU4WUJJdzBsUGJyem9nVnFTRW1nenUzdW9YOVFpU25FV05tVVlLVHd4SnFmSHNMQjhxV0tQTWQyLUtsaDlYek9ZRk0yR245NXpOd1lhTWZzQzVUVVlpcV91VEVaQmZueER0cWtpS0FhWXBFS25MM0ZQUk1FcEptUmx4aUo3QXJxUzJn?oc=5>

## CATALYSTS

### Micron Technology (MU) Leaves Mobile NAND To Focus On AI Data Center SSDs
- Summary: Micron shifts focus from mobile NAND to AI data center SSDs, signaling strategic realignment toward high-growth AI market.
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOT2EwM3pDN1Q3a1JDUWVOZnJyTTJuWXhDQVA1QzRTSHZlMkpNOXFaU0ZWMEFSRm5nR1J3RENFUG1vaEg1ZU9ZR0tlT1ZkVGpXSnJfWDM4TUJaTjJndy1ibDM0bGZzWDJUNmM5YXptQXhMcWxVNHZHQTlYOWpjZFl2bHpoWF9UTlFLeHFtbkx2X0hNMmhreFNPamVFQk9fN1E?oc=5>

### Micron Stock Is Waiting on Buybacks. What Happens When They Come.
- Summary: Micron awaiting buybacks, potential positive impact on stock price.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMieEFVX3lxTFBwVkxmdlRDaWtteHlJci1mSmZoWWM0WkNlVWlQVG5yUEpZdzNXQ3g4VUwybEE2aHprVVhRZXBscTk3XzI1TW9BTlVVaElaM1FZMUxEbjFGVHAxRUpTZnFNUWZHZm94cUtwYjdKZFJBM0NLaS1aSUFDWQ?oc=5>

### Micron is ‘the canary in the AI coal mine,’ raising the stakes for next week’s earnings
- Summary: Micron’s AI focus may boost earnings expectations.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNdllGMU5JZmE0UjdCR3RIazNDU1RjNUlWZjVkVjlTbGJXTW85a3B1dk9qTEZzZ0xXelhWaDBpQjNBamhhbUFFajJJR2QtcHBhcW50ell0ODFTX1dPS20zTUZKOGU3MzVHdTUtNW5WVHpHMXQ5ZzdLUS1yVWtqejhqWnhYdnE4a0hwaml5Mk9qREhkRXZDS2k4dkVmXzRBMktZdXZ1Um5ESjBKTDFQTDdIRE9pcDZQd3VyUm1PalREYWowSXhw?oc=5>

### Micron's CEO Just Delivered Great News to Investors. Should You Buy The Stock Before Dec. 9?
- Summary: Micron CEO announces favorable outlook, potentially boosting investor confidence.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOcGY5TFo0dHlkYkpRTTNodkgyS2ZVU2dPT0toUFpWRVRBaVB1V1VyWWJ6Q2w4WG84RzY4cjZwel9hM2UzTE1rY19TSl9rV2ZObTlqOTVNWG5YMXpxeHRfSTA0OFNadm5NWkJIQ1d4VkNrLW9ZdGNkVlNTcEhzcnBRZ0FJalFURDc5TDlveEdDNGFpdlpyQzdRS2lxamtqdw?oc=5>

### Nvidia stock leads chip sector lower as Micron gets a downgrade
- Summary: Micron receives analyst downgrade amid sector decline.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxNcEdETFVqbnRSOG1HV3VoejA5TjZFMkFucm5qejNhb1FQdWZINFBUUm1EUFVIWGZFX1pQV3o5elg0OE1ReGtXVlFNWjQ0RDAtSGpLNU5Za2ZOblEzM1F2UjZkLWk3SE1Ea3FoYlg1VnRWeTlMdzl4VFE1OEgwMmM4cUYzOTNka0Y5Y0ZqUlhjbmtNaFcyUlk0cjN4QmdDWG4tQXZVUmNRYUZuOFBlVldpSQ?oc=5>

### Micron Gets Cut As Memory Boom Peaks: Bernstein
- Summary: Bernstein cuts Micron rating during memory market peak.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxQM2JEbk5VdUtmV2FxWmJPbFI3TlRMYmJvam82SVZDSm1IVUtrYURQRTRJVGxSb05BcHNWXzlOQUpaNlBYblc5X2RKeExhWDBrX0czSTdjWERhbTBQcW40UUwzcnpVdXZsY3A0aF9nOE1HY2h1RGVaZkNJVHFzckZ2bmd5UmF1Y1RTZWZNZjJXLXZDcDlEOW5JYWdRMmNUdkxCVTEwTzUwcFBqTTlfS3RqbWtKM0hBZENDTTVZ?oc=5>

### December 21st Options Now Available For Micron Technology (MU)
- Summary: Options for MU become available on December 21, offering new trading opportunities for investors.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxPeDFFMGtqb204ZTlMS1lKLUdBZ3MycFpTRGhGcldqNW11QUE1eGlxblFZbzBpQUM5UEVRN29lUFIzUnpITUJna3FHUnRidEttbUtUUlJnSExGcWtDVWM4TzVtY2w5bUdvU3c1LXl6Mmt6NHVXRTk4T3RqYVF6bGlYYnR0R3k4ZDJ5QlRFMDJFcWRTQQ?oc=5>

### Should You Buy Micron Stock Before It Reports Earnings on Dec. 17?
- Summary: Investors consider buying MU before its earnings release on December 17 to potentially benefit from earnings surprise.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxOOEhnbWJJVnBhVWx1UnpaXzNwRzZYYUUzNUhTS3NFUkRwZkNlbEg5WFRDdzd6Mk90NUxHWVZRMkt5dkEzY0RtY2x5a3B6bUJkMXZpYU8xY2lQUEJld21wcktTYlhCY0tRMzlsUUdlUTBWQVkwUTQ0MTFQczJwRURoNVJhN0ZUdGJzYkExRjltcw?oc=5>

## RISKS

### Micron Technology (MU) is Amongst the Names That Will Make You Rich in 2027
- Summary: Long‑term speculation about future gains.
- Date: 2026-12-07 | Impact: low | Horizon: long | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQZDFSRHlGUkUtaVBMRXU1WW1zT3NoR0xUS2NYS2cwMExmd2J5cWpaT1NWWkhtWTNyazhhX3dyaGZTaHpFNXRXNkdCV0ljbUZLVjh6SVYwSGF6RFpMU2dJNGJkNmRaMEdWRDlqMGFwUHBLeWtCbUdSNHJhRjZTVVNjV3d0NjdBaWhrMEVtVDlCZzk4aDBQcXRrYnpUZmhoT0V3?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MU** | **9.12** | **5.54** | **6.70** | **379.30** | **769,621,622,784.00 USD** | **186.19** |
| WDC | 10.51 | 11.96 | 17.66 | 55.50 | 111,859,015,680.00 USD | 77.22 |
| STX | 26.72 | 33.90 | 20.18 | 61.00 | 116,991,229,952.00 USD | 83.88 |
| NXPI | 20.32 | 5.39 | 13.46 | 19.30 | 65,095,208,960.00 USD | 15.30 |

Peers fetched as_of: 2026-12-07; MU reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-09-30
- Next expected earnings: 2026-12-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-07

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-10-09
- Revenue (latest available single quarter): 8,440,000,000.00 USD; period 2018-06-01/2018-08-30; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 28,243,000,000.00 USD; period 2026-02-27/2026-05-28; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMilAFBVV95cUxNWTN1X1gzZk5ibDVrX3BNWEtuaEpWaFBBWnNkTE5DLWpPd2pKR3k5ZjVNWjFzOWpqcm0yOGxnUTBIZklYSXdIRldnbjZZdkhFalJWSDFGWHB2WDREaW1kT2xtdERJTThxcFhXOVIyMHhiRlIwekhSSk1pOHNzX3VtcE4wYzdoUVJ2MnVpUGtYUUlucFJt?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPQTE2OVctNTRHTUQzOFF6c1BycngxbTlzNGpUVFRtQmhjUVhXZWp5eHVVNWRTbUE2ODZVZ3ZjVEdIT1RqNmFVenRTQW5yS3lYS2tjdE11QmZQa3JFWjJENWRsWkFwLWJkT3o3TG5DZTZZYzF2N18yNmtoZ2w3TjhwM0NXby1MUQ?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxPS3JTR1F0RnAweTctb20yZzVoNXE5VWJ3bFBsVndVTnd4QlktdFY4My1tcDJzdWNvOUloYXJpUktOUFJtTjFSd3ZWMGRvM0pPSTVQWG5BdHB0ODE5aENOc09xVWxtN1RZMHRYbXQwUkZTVjZ1OU9HcDhoRGxKZ1owanVXNU5oY0lLNFc4N1ZNRDVPOU5qLWEydGlPcDlYOXgxSTIzMk84QU93aE9tNjNTakxFSEsycEVXNHh1ekpmZ3Z4QQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQWmo5cFJ6MFdtT2xpS0hQUWU4WUJJdzBsUGJyem9nVnFTRW1nenUzdW9YOVFpU25FV05tVVlLVHd4SnFmSHNMQjhxV0tQTWQyLUtsaDlYek9ZRk0yR245NXpOd1lhTWZzQzVUVVlpcV91VEVaQmZueER0cWtpS0FhWXBFS25MM0ZQUk1FcEptUmx4aUo3QXJxUzJn?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOT2EwM3pDN1Q3a1JDUWVOZnJyTTJuWXhDQVA1QzRTSHZlMkpNOXFaU0ZWMEFSRm5nR1J3RENFUG1vaEg1ZU9ZR0tlT1ZkVGpXSnJfWDM4TUJaTjJndy1ibDM0bGZzWDJUNmM5YXptQXhMcWxVNHZHQTlYOWpjZFl2bHpoWF9UTlFLeHFtbkx2X0hNMmhreFNPamVFQk9fN1E?oc=5
- https://news.google.com/rss/articles/CBMieEFVX3lxTFBwVkxmdlRDaWtteHlJci1mSmZoWWM0WkNlVWlQVG5yUEpZdzNXQ3g4VUwybEE2aHprVVhRZXBscTk3XzI1TW9BTlVVaElaM1FZMUxEbjFGVHAxRUpTZnFNUWZHZm94cUtwYjdKZFJBM0NLaS1aSUFDWQ?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNdllGMU5JZmE0UjdCR3RIazNDU1RjNUlWZjVkVjlTbGJXTW85a3B1dk9qTEZzZ0xXelhWaDBpQjNBamhhbUFFajJJR2QtcHBhcW50ell0ODFTX1dPS20zTUZKOGU3MzVHdTUtNW5WVHpHMXQ5ZzdLUS1yVWtqejhqWnhYdnE4a0hwaml5Mk9qREhkRXZDS2k4dkVmXzRBMktZdXZ1Um5ESjBKTDFQTDdIRE9pcDZQd3VyUm1PalREYWowSXhw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOcGY5TFo0dHlkYkpRTTNodkgyS2ZVU2dPT0toUFpWRVRBaVB1V1VyWWJ6Q2w4WG84RzY4cjZwel9hM2UzTE1rY19TSl9rV2ZObTlqOTVNWG5YMXpxeHRfSTA0OFNadm5NWkJIQ1d4VkNrLW9ZdGNkVlNTcEhzcnBRZ0FJalFURDc5TDlveEdDNGFpdlpyQzdRS2lxamtqdw?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQYV9oM1lKeC1tRElva1BfNXBtZkFLSEhMd0NJUVFSMWJsOU9DcUlKT2ZLaVUtVUZvZXB6Z2hFMWt3bmdxUnlQOVl2Zm1NVzNVTXRCT0h0OTEzRktVbjhZYVBDMi1qc2J5Q19TVC1HY3FHWUlLZmVCTzdyMjk4dWxqalhrWUhDTk9QbmY0WmRkdy10S0VfUXMyYzYwd3VNdTQ3bXY5QjBQRHkzZw?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxNcEdETFVqbnRSOG1HV3VoejA5TjZFMkFucm5qejNhb1FQdWZINFBUUm1EUFVIWGZFX1pQV3o5elg0OE1ReGtXVlFNWjQ0RDAtSGpLNU5Za2ZOblEzM1F2UjZkLWk3SE1Ea3FoYlg1VnRWeTlMdzl4VFE1OEgwMmM4cUYzOTNka0Y5Y0ZqUlhjbmtNaFcyUlk0cjN4QmdDWG4tQXZVUmNRYUZuOFBlVldpSQ?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxQM2JEbk5VdUtmV2FxWmJPbFI3TlRMYmJvam82SVZDSm1IVUtrYURQRTRJVGxSb05BcHNWXzlOQUpaNlBYblc5X2RKeExhWDBrX0czSTdjWERhbTBQcW40UUwzcnpVdXZsY3A0aF9nOE1HY2h1RGVaZkNJVHFzckZ2bmd5UmF1Y1RTZWZNZjJXLXZDcDlEOW5JYWdRMmNUdkxCVTEwTzUwcFBqTTlfS3RqbWtKM0hBZENDTTVZ?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxPeDFFMGtqb204ZTlMS1lKLUdBZ3MycFpTRGhGcldqNW11QUE1eGlxblFZbzBpQUM5UEVRN29lUFIzUnpITUJna3FHUnRidEttbUtUUlJnSExGcWtDVWM4TzVtY2w5bUdvU3c1LXl6Mmt6NHVXRTk4T3RqYVF6bGlYYnR0R3k4ZDJ5QlRFMDJFcWRTQQ?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOOEhnbWJJVnBhVWx1UnpaXzNwRzZYYUUzNUhTS3NFUkRwZkNlbEg5WFRDdzd6Mk90NUxHWVZRMkt5dkEzY0RtY2x5a3B6bUJkMXZpYU8xY2lQUEJld21wcktTYlhCY0tRMzlsUUdlUTBWQVkwUTQ0MTFQczJwRURoNVJhN0ZUdGJzYkExRjltcw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQZDFSRHlGUkUtaVBMRXU1WW1zT3NoR0xUS2NYS2cwMExmd2J5cWpaT1NWWkhtWTNyazhhX3dyaGZTaHpFNXRXNkdCV0ljbUZLVjh6SVYwSGF6RFpMU2dJNGJkNmRaMEdWRDlqMGFwUHBLeWtCbUdSNHJhRjZTVVNjV3d0NjdBaWhrMEVtVDlCZzk4aDBQcXRrYnpUZmhoT0V3?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
