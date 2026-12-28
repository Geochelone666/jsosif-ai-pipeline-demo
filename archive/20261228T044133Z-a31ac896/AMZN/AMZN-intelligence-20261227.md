# AMZN Intelligence Report

- ticker: **AMZN**
- Report as_of: **2026-12-27**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/AMZN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMZN/key-statistics/
- AI analysis snapshot as_of: **2026-12-27**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-28T04:54:46.046377+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 2, 'ai': 14, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **19** exact headline/source/date matches; prior report **20261227T041147Z-f08cca7a/AMZN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 2}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 15 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 16.0%; oldest publication 2026-12-22

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 274.2100 |
| Return 1D (%) | 0.3550 |
| Return 1W (%) | 5.6971 |
| Return 1M (%) | 8.6884 |
| Return YTD (%) | 18.7982 |
| Return 1Y (%) | 18.0007 |
| Annualized volatility (%) | 35.0131 |
| Beta vs SPY | 1.2177 |
| Max drawdown (%) | -19.6419 |
| Sharpe (rf=0) | 0.6460 |
| Downside deviation (rf=0, %) | 21.5563 |
| Sortino (rf=0) | 1.0493 |
| Historical VaR 95% (1D, %) | 3.2284 |
| Historical ES 95% (1D, %) | 4.1300 |
| Correlation vs SPY | 0.5514 |
| Tracking error vs SPY (%) | 29.4135 |
| P/E (trailing) | 22.17 |
| P/B | 4.83 |
| EV/EBITDA | 17.18 |
| Revenue growth (%) | 12.10 |
| Forward P/E (estimate) | 25.08 |
| Gross margin (%) | 51.37 |
| Operating margin (%) | 13.09 |
| Return on equity (%) | 27.42 |
| Free cash flow yield (%) | -1.17 |
| MA50 | 257.6982 |
| Close vs MA50 (%) | 6.4074 |
| MA200 | 250.8883 |
| Close vs MA200 (%) | 9.2956 |
| RSI (14, Wilder) | 63.6927 |
| MACD (12,26) | 3.6807 |
| MACD signal (9) | 1.3627 |
| MACD histogram | 2.3180 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMZN': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 274.2100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.3550 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 5.6971 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 8.6884 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 18.7982 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 18.0007 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.0131 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.5563 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.0493 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2284 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1300 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5514 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.4135 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2177 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.6419 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6460 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.0847 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 51.3740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 13.0870 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 27.4160 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: -1.1714 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.1673 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 63.6927 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.3180 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 6.4074 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 9.2956 -> Clearly above the moving-average trend level.

## TAILWINDS

### Amazon Stock Edges Higher Tuesday: What's Going On?
- Summary: Amazon Stock Edges Higher Tuesday: What's Going On?
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxNMnVpOUVVRk1vUl9MMFJ3QTRweWlOVENqbzV5MXJabmF5cTJGWlk3ckpXVDlwOTFLcUtxRWNqTldYVXl2RGRkWjdHUHNpLThqRndEVTh0TE1FNFZYU1kyM3dKWUpJVEpDb0drc3l4cmVBa1p0Z1l3LXFfaEZ4a0tYajNZSW92ZWhrM3o0M0htWDB5VGtTcG9ZbGVuRGdValJOamp1N1h3Rm9kSUVZbWc?oc=5>

### Amazon.com (AMZN), Why Is It Getting Fresh Attention Today?
- Summary: Amazon receives increased media focus, potentially boosting investor interest.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQX3hrSHl6NVFXbUd6UThiMm53dkxmdmk5MFp0Ym1tLUNvRWJ1VVg1UmdicHNvcjlhbEdsSmphLTM1RVlOaklLRk5lbnl5UC1oa01VYkplcV84NUFwaVZKdHFqMUo2NHFLa2lWb2ZsZXM5QW1ybTVWVjN3WDFjSG9EV3N1Y1Zzam9iNTU1QUJMd0dVQTFCVDMw?oc=5>

### Why Is Amazon Stock Up? AMZN Rises 1.2% to $272.83 (Dec 22)
- Summary: Amazon shares increased 1.2% to $272.83 on Dec 22, reflecting a short‑term positive market move.
- Date: 2026-12-23 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxOcFdTOWVfQ01tZ21Kc3ZRRzkzSnlOOHJsTl94aUNrVjYtUTc4elpNTC1BdHd4MHdoV2l3bnRiZGxmSDdWNU9iOHVDOUtvUEFvT2pDOEh5MTVfcF9sZnl5MVZ2ZktyZW1DZlZMSTRJZTlHSVN4RjBYVlVFVU1FSU9paw?oc=5>

### How Nuclear Power Plans Will Impact Amazon (AMZN) Stock
- Summary: Nuclear power plans could boost Amazon’s operations and reduce costs, potentially benefiting its stock.
- Date: 2026-12-23 | Impact: medium | Horizon: medium | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxQRmpvcm9VTGdTNDRZc2F6a210cHNIWVVSenU1N3JuQTFNSXpjekYycm5rdXYyVU8xSzhKWE9XRnYteEt1UmN1dXVXUDBVUmt4eVNvQi1FRlhTeS1FWFBWNnp5X0ZnWldrTG5iNHhsc3JrTm1pV2cwSVF0VUZqYi1yLTlrNUdRdlF0eGQ2X3JValN2YzAxYVNZSUNFcUZFZWFtbEh3dHB1YmVSdDBUZFZZYzZ4eUJHdHJSTHhB?oc=5>

### Amazon Stock Has Been In a Trading Range - How to Play AMZN Here
- Summary: Amazon shares remain within a trading range, offering potential entry points for investors.
- Date: 2026-12-27 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxPdTlZTnR2bzJsN0JCQm0zUXZDaEJLSmxWb3NlWVVBWkc3SWxDTHlKVl94NjdFYmtBNml0SDhHYUk1emoxczRIRjA2S1RHVmZlNERRVW5JbWJYM3UwV0RNUHQxVXI0bUZNcnpnMDRYTDNyZk9VWkY5Um9EWlMxVm84N2dNZElVcV9qX08tek80WmVKUlh6SWZnOXI0MTlHb0hDYm5zRGlHSWp4UQ?oc=5>

### Amazon Stock Has Been In A Trading Range - How To Play AMZN Here - TalkMarkets
- Summary: TalkMarkets discusses Amazon's trading range and strategies for investors.
- Date: 2026-12-27 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiO0FVX3lxTE1yd1htLTRJaWxKM3BKMGdJaXBFNHowOUJLbWRPa2kwZXFsYzRZcGZzcmlDT1VFUnlhYXpJ?oc=5>

### Amazon (AMZN) Stock Price Today: Pre-Market, Overnight & 24/7
- Summary: Current pre-market and overnight price data for Amazon stock.
- Date: 2026-12-24 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiUkFVX3lxTE5zT3ppa3BKTldMWlFKa2h5Ukdwa3poNlFSbkZBTUZpa2djZ3g2X3NQNU1NTDdtX2owTzFQSV9qbmR3RmY0N3pFMmN5TVBldDkzcWc?oc=5>

### Is Now a Good Time to Buy Amazon Stock?
- Summary: Analysis of whether current conditions favor purchasing Amazon shares.
- Date: 2026-12-23 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNZkNfNTJicmg0UDBES0RmNVdqTjQ4SXZyczF0SENzNnRiRGJJLWE5QUZpZi1xRzlFY01fZkNqSGROcmtIV1VqbzgxY2JGYWlhQUtTeUw1NGx5OGtNR2RkVzhtZHNRbnFZTlBXdHE4MFBWM1VRQ2xCM2xZLXdtbUFzazA5b3h3ZkEzTXA3Sy11bjlSa00?oc=5>

## HEADWINDS

### Amazon.com (AMZN) Shares Rose Even As Profit Fell
- Summary: Amazon.com (AMZN) Shares Rose Even As Profit Fell
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPTTZNMzVham1sYmpBNXdIRnFRTlJYZTNUbmpOUXFTWUgtMlpGMG1hemxpaDd2Q2JuYURVOE1YVUMzeDVvcWYyQkkzY0ktLWxuNzNadlU3TnpuRzFObFhwVHBhTHZwMWVhQ213RlE2eWR4VGpKa1Y4U3BudmVwUDdGckNXSDVRbVpXREw2MEJVanNaOHZWcHRR?oc=5>

### Amazon $AMZN Confronts NYC Delivery Law as Other Cities Look On
- Summary: NYC delivery law poses regulatory challenges for Amazon.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxOWTdfRWZfRW1Hd2JPTXV6bk1HOFJZdEk2ejRPRDd2N251NHJYRzV1UEVHd19hMU5fSGxTcTdtd0ZmSV9yYlNGQ2ptc3dHbHpDWm1qRW5BVEphODBFT1UyZTNtajZYNTNEVU9JSlJodUtWRDl4RFEtX0h4aDRYaEVjREdCUDdCYmdtUUc5SHY2OVp1TU1KbXVuanc1aU9BaDRYVHVZTjJiakh5ZTdxUlpEZG9zLW4wWmlRUGRzUmhuWnFaTkJyRjNOQkxMeFBCTlJqTDE3Uw?oc=5>

## CATALYSTS

### Amazon's Chip Business Is Becoming a Moat of Its Own
- Summary: Amazon’s chip business is growing, potentially strengthening its competitive moat.
- Date: 2026-12-26 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxOS0xySUtvYWk2b0JRUGNvTTlrNURyQnFLcGZBVEYzTTZreU43NE13Q3hzbmpsQWg1OFZzd1hudzRheHdBY190NHJNMk9VamNwLTcyVzJqd3JrR29LUFFMcXFzLU1HSGlzRG1NNWc1RlRHNFphN215YjgtS2U2aUJTQw?oc=5>

### Prediction: Here's What a $1,000 Investment in Amazon Could Be Worth by 2036
- Summary: Long‑term forecast projects significant growth for Amazon, suggesting a strong future value for investors.
- Date: 2026-12-23 | Impact: high | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxNWHFYXzRJNHpPNE5DRzhHVURVd3hneF9VSGhXT1RyZEVqT2FINU5MVnp4YjlrWGN1cjFKU21EOUF6QjJYV3ZMNUNWdDFVYnZqOEM5NWV2bnpLcU9tcTVFS2xYdFFQajdhaGRrV0w2cU5RR1FoVXF2TGotQWlhZVE4THJ6bmZoWlI4VFVwLTB6MVo0QlVrNWNOYzFza2ZuZUVtRHlHdU9vMHJmVHJwdVh2QUFYMWJKUQ?oc=5>

### Amazon said to be eyeing Meta, OpenAI for AI shopping assistants
- Summary: Amazon may partner with Meta or OpenAI for AI shopping assistants.
- Date: 2026-12-26 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxOODJSMkl3RUtNeTZQQ251VnZ5V1JNWG1WSWJHd2FtdU5MMWhrMElVMDEtZHRfLUhnTEpDZEJUU0VxTnkwVEZNVllyRmxWM0pOSjVtMElma3ctcDJDVWxFNEZwYkVhMWlFWVBWME1temx5LXpSaUlsRDNycWR0NUNDZnNkTXI1bGkwZjVHQlpGbw?oc=5>

### Amazon: Accelerating AWS Growth, Custom Silicon, Improving Retail Margins, And An Attractive Valuation
- Summary: Amazon highlights AWS growth, custom silicon, retail margin improvement, and valuation attractiveness.
- Date: 2026-12-26 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxNMTBwWXBvRVNydUFBQ1hnQ0J2RklGSEItYlBOdFJSRDRaUmpWUUNjYnduT19FaUp3bWh6R3VNMDhHQ0p5S2RSalhJclhxNHdDc2VWMjlwbFp3M1NoRmNaOGJrQmVyZU5kSDFhb0I1N0hQSUM1YTFXMkpnZkxuMXcxbGxYcWo2V0QzUVNoRC1BYm5lcW4zemRhSWR4YmVUaF9pU05PZzRSd3RvR2tWWGxQbnFOaFR0c2w0YTU3QTFmTlYwdW83R0xhanY3M1pQS0hJMzNDbHB3?oc=5>

### Amazon Stock Forecast: Could Nuclear Energy Help AMZN Reach $350 in 2027?
- Summary: Forecast links nuclear energy adoption to a potential $350 price target by 2027.
- Date: 2026-12-23 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQQUF6eXp3VHJxOHI2R1F2RTNIWXBHWW1iQjNrTzRoRDNqb3ZPUDA4MUt6U3djd3c5QTROLUxfQmszS3NSNDNiUG9ObkJxVC1NNFNHVk13cjZ0MTVwNFBHLUdZaDlwRUdxdGQ0aTZUcDdlbDJXMlVFbV9NT0p1VmtYTU1JZ0xEbmU4bG10R0RocUYyd3ZDWHRsWHoxSFoxbnM?oc=5>

## RISKS

### Shareholder Lawsuit Alleges Jeff Bezos Sold Nearly $37 Billion Of Amazon Stock At Prices Inflated By Prime "Dark Patterns"
- Summary: Shareholder lawsuit alleges Bezos sold $37B stock at inflated prices.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi9gFBVV95cUxNZUxGQ2JHN0hMUm9FQUFRWXYwamtsVWNkR0JNV0ZnWkZQRUR4REg1LU5oejdkQm1UVmlSd3BFN1VfODVJNHBkNU5YUlg4TTJhNm00cGRnVnBjUGRqZHdlNHNnbVV2RG81Nml5RnpfeFd6Y2pQNk5sWC1qYjQ5MjF1UlZmVXFFdzBUaWU4a3ZzTjJCNnhvaHFYTjBERmoxN2pYaV8zWVpNMTk0Z3lvUTNjVHJiLWRjazViQy0xNzZBbXBjRzNlLTRlS1FJZjMyZjlWdEpuNmdKOHUzRkpPTDVkQUpReDRISXNCeHVqcnUxZ3VBY2NRRnc?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMZN** | **22.17** | **4.83** | **17.18** | **12.10** | **2,965,070,413,824.00 USD** | **18.00** |
| WMT | 47.60 | 9.86 | 23.18 | 5.20 | 987,512,373,248.00 USD | 12.67 |
| MSFT | 24.35 | 7.37 | 17.18 | 18.80 | 3,465,285,206,016.00 USD | -3.59 |
| GOOGL | 15.31 | 5.46 | 18.89 | 24.70 | 3,601,035,427,840.00 USD | -6.49 |

Peers fetched as_of: 2026-12-27; AMZN reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-27

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-30
- Revenue (latest available single quarter): 201,944,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 20,685,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1018724/000101872426000040/amzn-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMirgFBVV95cUxNMnVpOUVVRk1vUl9MMFJ3QTRweWlOVENqbzV5MXJabmF5cTJGWlk3ckpXVDlwOTFLcUtxRWNqTldYVXl2RGRkWjdHUHNpLThqRndEVTh0TE1FNFZYU1kyM3dKWUpJVEpDb0drc3l4cmVBa1p0Z1l3LXFfaEZ4a0tYajNZSW92ZWhrM3o0M0htWDB5VGtTcG9ZbGVuRGdValJOamp1N1h3Rm9kSUVZbWc?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQX3hrSHl6NVFXbUd6UThiMm53dkxmdmk5MFp0Ym1tLUNvRWJ1VVg1UmdicHNvcjlhbEdsSmphLTM1RVlOaklLRk5lbnl5UC1oa01VYkplcV84NUFwaVZKdHFqMUo2NHFLa2lWb2ZsZXM5QW1ybTVWVjN3WDFjSG9EV3N1Y1Zzam9iNTU1QUJMd0dVQTFCVDMw?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxOcFdTOWVfQ01tZ21Kc3ZRRzkzSnlOOHJsTl94aUNrVjYtUTc4elpNTC1BdHd4MHdoV2l3bnRiZGxmSDdWNU9iOHVDOUtvUEFvT2pDOEh5MTVfcF9sZnl5MVZ2ZktyZW1DZlZMSTRJZTlHSVN4RjBYVlVFVU1FSU9paw?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxQRmpvcm9VTGdTNDRZc2F6a210cHNIWVVSenU1N3JuQTFNSXpjekYycm5rdXYyVU8xSzhKWE9XRnYteEt1UmN1dXVXUDBVUmt4eVNvQi1FRlhTeS1FWFBWNnp5X0ZnWldrTG5iNHhsc3JrTm1pV2cwSVF0VUZqYi1yLTlrNUdRdlF0eGQ2X3JValN2YzAxYVNZSUNFcUZFZWFtbEh3dHB1YmVSdDBUZFZZYzZ4eUJHdHJSTHhB?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPdTlZTnR2bzJsN0JCQm0zUXZDaEJLSmxWb3NlWVVBWkc3SWxDTHlKVl94NjdFYmtBNml0SDhHYUk1emoxczRIRjA2S1RHVmZlNERRVW5JbWJYM3UwV0RNUHQxVXI0bUZNcnpnMDRYTDNyZk9VWkY5Um9EWlMxVm84N2dNZElVcV9qX08tek80WmVKUlh6SWZnOXI0MTlHb0hDYm5zRGlHSWp4UQ?oc=5
- https://news.google.com/rss/articles/CBMiO0FVX3lxTE1yd1htLTRJaWxKM3BKMGdJaXBFNHowOUJLbWRPa2kwZXFsYzRZcGZzcmlDT1VFUnlhYXpJ?oc=5
- https://news.google.com/rss/articles/CBMiUkFVX3lxTE5zT3ppa3BKTldMWlFKa2h5Ukdwa3poNlFSbkZBTUZpa2djZ3g2X3NQNU1NTDdtX2owTzFQSV9qbmR3RmY0N3pFMmN5TVBldDkzcWc?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNZkNfNTJicmg0UDBES0RmNVdqTjQ4SXZyczF0SENzNnRiRGJJLWE5QUZpZi1xRzlFY01fZkNqSGROcmtIV1VqbzgxY2JGYWlhQUtTeUw1NGx5OGtNR2RkVzhtZHNRbnFZTlBXdHE4MFBWM1VRQ2xCM2xZLXdtbUFzazA5b3h3ZkEzTXA3Sy11bjlSa00?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPTTZNMzVham1sYmpBNXdIRnFRTlJYZTNUbmpOUXFTWUgtMlpGMG1hemxpaDd2Q2JuYURVOE1YVUMzeDVvcWYyQkkzY0ktLWxuNzNadlU3TnpuRzFObFhwVHBhTHZwMWVhQ213RlE2eWR4VGpKa1Y4U3BudmVwUDdGckNXSDVRbVpXREw2MEJVanNaOHZWcHRR?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxOWTdfRWZfRW1Hd2JPTXV6bk1HOFJZdEk2ejRPRDd2N251NHJYRzV1UEVHd19hMU5fSGxTcTdtd0ZmSV9yYlNGQ2ptc3dHbHpDWm1qRW5BVEphODBFT1UyZTNtajZYNTNEVU9JSlJodUtWRDl4RFEtX0h4aDRYaEVjREdCUDdCYmdtUUc5SHY2OVp1TU1KbXVuanc1aU9BaDRYVHVZTjJiakh5ZTdxUlpEZG9zLW4wWmlRUGRzUmhuWnFaTkJyRjNOQkxMeFBCTlJqTDE3Uw?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxOS0xySUtvYWk2b0JRUGNvTTlrNURyQnFLcGZBVEYzTTZreU43NE13Q3hzbmpsQWg1OFZzd1hudzRheHdBY190NHJNMk9VamNwLTcyVzJqd3JrR29LUFFMcXFzLU1HSGlzRG1NNWc1RlRHNFphN215YjgtS2U2aUJTQw?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxNWHFYXzRJNHpPNE5DRzhHVURVd3hneF9VSGhXT1RyZEVqT2FINU5MVnp4YjlrWGN1cjFKU21EOUF6QjJYV3ZMNUNWdDFVYnZqOEM5NWV2bnpLcU9tcTVFS2xYdFFQajdhaGRrV0w2cU5RR1FoVXF2TGotQWlhZVE4THJ6bmZoWlI4VFVwLTB6MVo0QlVrNWNOYzFza2ZuZUVtRHlHdU9vMHJmVHJwdVh2QUFYMWJKUQ?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOODJSMkl3RUtNeTZQQ251VnZ5V1JNWG1WSWJHd2FtdU5MMWhrMElVMDEtZHRfLUhnTEpDZEJUU0VxTnkwVEZNVllyRmxWM0pOSjVtMElma3ctcDJDVWxFNEZwYkVhMWlFWVBWME1temx5LXpSaUlsRDNycWR0NUNDZnNkTXI1bGkwZjVHQlpGbw?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxNMTBwWXBvRVNydUFBQ1hnQ0J2RklGSEItYlBOdFJSRDRaUmpWUUNjYnduT19FaUp3bWh6R3VNMDhHQ0p5S2RSalhJclhxNHdDc2VWMjlwbFp3M1NoRmNaOGJrQmVyZU5kSDFhb0I1N0hQSUM1YTFXMkpnZkxuMXcxbGxYcWo2V0QzUVNoRC1BYm5lcW4zemRhSWR4YmVUaF9pU05PZzRSd3RvR2tWWGxQbnFOaFR0c2w0YTU3QTFmTlYwdW83R0xhanY3M1pQS0hJMzNDbHB3?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQQUF6eXp3VHJxOHI2R1F2RTNIWXBHWW1iQjNrTzRoRDNqb3ZPUDA4MUt6U3djd3c5QTROLUxfQmszS3NSNDNiUG9ObkJxVC1NNFNHVk13cjZ0MTVwNFBHLUdZaDlwRUdxdGQ0aTZUcDdlbDJXMlVFbV9NT0p1VmtYTU1JZ0xEbmU4bG10R0RocUYyd3ZDWHRsWHoxSFoxbnM?oc=5
- https://news.google.com/rss/articles/CBMi9gFBVV95cUxNZUxGQ2JHN0hMUm9FQUFRWXYwamtsVWNkR0JNV0ZnWkZQRUR4REg1LU5oejdkQm1UVmlSd3BFN1VfODVJNHBkNU5YUlg4TTJhNm00cGRnVnBjUGRqZHdlNHNnbVV2RG81Nml5RnpfeFd6Y2pQNk5sWC1qYjQ5MjF1UlZmVXFFdzBUaWU4a3ZzTjJCNnhvaHFYTjBERmoxN2pYaV8zWVpNMTk0Z3lvUTNjVHJiLWRjazViQy0xNzZBbXBjRzNlLTRlS1FJZjMyZjlWdEpuNmdKOHUzRkpPTDVkQUpReDRISXNCeHVqcnUxZ3VBY2NRRnc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
