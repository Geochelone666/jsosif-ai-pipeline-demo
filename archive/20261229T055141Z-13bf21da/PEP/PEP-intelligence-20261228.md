# PEP Intelligence Report

- ticker: **PEP**
- Report as_of: **2026-12-28**
- Market data as_of: **2026-12-28**
- Quant sources: https://finance.yahoo.com/quote/PEP/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PEP/key-statistics/
- AI analysis snapshot as_of: **2026-12-28**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-29T05:57:29.690365+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 14, 'rule': 1, 'ai': 8, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261228T044133Z-a31ac896/PEP** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **4**; {'directional_claim_without_event_type': 2, 'low_uncalibrated_model_confidence': 2}
- RSS source audit (metadata only, not article fact-checking): 14 unique headlines; 10 named publishers; 2 exact duplicates; 14 HTTPS source links; largest publisher share 28.57%; oldest publication 2026-12-21

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 141.3400 |
| Return 1D (%) | -0.4157 |
| Return 1W (%) | 3.2961 |
| Return 1M (%) | -1.2064 |
| Return YTD (%) | 2.5670 |
| Return 1Y (%) | 2.3815 |
| Annualized volatility (%) | 22.3622 |
| Beta vs SPY | -0.1210 |
| Max drawdown (%) | -25.2176 |
| Sharpe (rf=0) | 0.2027 |
| Downside deviation (rf=0, %) | 14.9217 |
| Sortino (rf=0) | 0.3038 |
| Historical VaR 95% (1D, %) | 2.2001 |
| Historical ES 95% (1D, %) | 2.6966 |
| Correlation vs SPY | -0.0859 |
| Tracking error vs SPY (%) | 28.5190 |
| P/E (trailing) | 17.71 |
| P/B | 8.65 |
| EV/EBITDA | 12.18 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 16.53 |
| Gross margin (%) | 54.33 |
| Operating margin (%) | 16.05 |
| Return on equity (%) | 52.19 |
| Free cash flow yield (%) | 4.70 |
| MA50 | 138.0458 |
| Close vs MA50 (%) | 2.3863 |
| MA200 | 139.3901 |
| Close vs MA200 (%) | 1.3989 |
| RSI (14, Wilder) | 57.2155 |
| MACD (12,26) | 0.5574 |
| MACD signal (9) | 0.1319 |
| MACD histogram | 0.4255 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PEP': 311, 'SPY': 311}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 141.3400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.4157 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.2961 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.2064 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 2.5670 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 2.3815 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.3622 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.9217 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3038 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.2001 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6966 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0859 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 28.5190 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1210 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -25.2176 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2027 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.5250 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3270 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.0460 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 52.1870 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.6956 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.7118 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 57.2155 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.4255 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.3863 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 1.3989 -> Slightly above the moving-average trend level.

## TAILWINDS

### PepsiCo (PEP) Stock Could Trade At A Discount On Its 7% Slide
- Summary: Analysts suggest PEP may trade at a discount following a 7% decline, indicating potential undervaluation.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQakZtc1p4bkwyWGJ3STJHZkVBMENjdmp1bzg0Y0ZPWC0wTHlndnk0SXBwdDlic1lsLU9sRkh6UUlRbVphVldwNlFWLW9RZzUyc0NDRUM3Vmw3Q19wckQxRGdmU2tTQ1ZDeXpndFk1VG9HT29BeUVBV1ROcm43Zzhwd1RONGdOeXE4STFsM2hSWndRM0N6dXVwSnhB?oc=5>

### PepsiCo Vs. Coca-Cola: Buy The Coke Hiding Inside Pepsi (NASDAQ:PEP)
- Summary: Analysis of PepsiCo’s hidden Coca-Cola-like value for investors.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPTVVOYVBHTEFfNWI5bkVLS0dyNlZSeUtQdTE4cjl3Uy1OeGZOOG5zWnRsVHVPeEFlV1hJQ0dvUlpWVVRNZ0ZoZDFpLUhEWnJ3ci1fMWZDbDBla2pLVzdEOThWemxSd192cDRfV3FwVnlmMWM4bmFQNklPZ3VoV2p6Nnk1ZTdHVzcyUW92U0RpM0VROVRfVXJkWktR?oc=5>

### Better Buy in 2027: Coca-Cola (KO) or PepsiCo (PEP)?
- Summary: Comparison of PepsiCo and Coca-Cola for 2027 investment decisions.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxOemxvb3J1RDVnT0pxN2lMcklESWRoNkZIN091M2FOYzB5alN0WHUxdWhITlpRVVVSMkJnOW9ZNHNkdXdZQmRDQ0NVNnEtenVLdFVjTGVuR1c4N0xoMWZISWEya25OQS1LRUNhbHAyLUhSenB4Rm1ydk84SW9tQzBEZ003Zk1kcV8wUWdSR3JVM2ZhdFU?oc=5>

### Coke Is Crushing Pepsi in 2026. Which Stock Should You Own in 2027?
- Summary: Comparison of Coke and PEP performance in 2026, advising investors on 2027 holdings.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxNc2d4OXZKc1A3Smhtb0JZNWdHcTZ3UWRrRWpoQlB1Sjl5SEU2enRVVEZiNGVfdFhsTy1BVlNEdkhMNHB5SFhublA0eFFTc0JjYVh1NFdsZ1FfNFg5YVlHaWktVTFLN2ZyNFBCM0k0aEtrU2RRQnlrcEZVYTcyVFpwQUFjd1BoZjJrcU5ILTRpdnJjaVBzOW5NRGtVcXVwSkVsVTFqVkpyQUt3cmY2M1E?oc=5>

## HEADWINDS

### PepsiCo Downgraded, Coca-Cola Price Target Raised As Freedom Broker Plays Down Weight-Loss Drug Fears
- Summary: PepsiCo Downgraded, Coca-Cola Price Target Raised As Freedom Broker Plays Down Weight-Loss Drug Fears
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOaVR5azNXbEJIZWI3cmRKRENaUTZGRFl2WktBZTFGVFAxVU5hcXRkWk52YllqYnN4Tkk2RXowb1ZGTUhVU0pmclZmdVBINlZ2NmM2Q2JZWW5RMGd5cTdsMzBZeTkzcGR3V2lPam04SVFUOXI5WHExTndwOVo0LUFGU2Qtemc1cXdETnQxNkpKWGdjdEZFRm44QlFYTjU1Rkd1?oc=5>

## CATALYSTS

### PEP Stock Heads For Worst Month Since May: PepsiCo Commits $1B To Colombia Expansion, Targets Higher Prices Ahead Of Q3 Earnings
- Summary: PepsiCo commits $1B to Colombia expansion and higher prices ahead of Q3 earnings.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwJBVV95cUxOYXN4eFhFSTdPUGdSYUcyc2tuSXpqaE45RUVnYnpzc2dKWDFDUVhLY3RDckNDcU5vMFk5YWRxVnZGNW1PUFhmYXVoSGpUbGdYQk14SDNGSk5UV1JvSlN1ZWRXUkNrNnRSVEtJcjRlRnVDR1pETkZBdnplZ0tzOVdmaTVWbDQwYm50RXgxMkswTTJWYkl1RmEtWnBxNXZyVUhlUG1aa3pubkZmQk1TUTNKUWRNWHZveHJUQ2dyQkN2U1BzTGFmZzNqVk9iYzUzOWFEeFZkUUZXR1RTOGs2MVRwekM4VWhGRjhFc24zazlyaXBPMjZkdWxCMWFTM2xUbjRYekpxMGpmaXFDSmJMaktUNlpTdC1LWTFlVHpn?oc=5>

### Should You Buy PepsiCo Stock At A Discount?
- Summary: Guidance on buying PepsiCo shares at a discount.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOVXNmUV9tbi11UHprQjlNY18yc2g0aGdONTFDd0piTFZyRHk5dW5tTFZSenBRYVlfUGJvc0YwV25xeGdydnFWUFl6SkRRZEowYnRUMEdnM2RELWJUb3Zoc3hWQ1ZSOVFJTkJLSTBfb01Ld0ticXZvQmY1TDFfa3ViOW9HR0plVHpyNzRtaVpLTFpVX1JQT2ZnZG00aEZqeUtndEVUVw?oc=5>

## RISKS

### Elliott Is Turning Up the Pressure on PepsiCo. Should You Buy PEP Stock Now?
- Summary: Elliott hedge fund increases pressure on PepsiCo, potentially affecting board and CEO stability.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxQaDFCUWZHVjVURHVvMF9iMFdiQUtIb2xQTGdkZXhVRWp6aWs1ZzgwN2Z3QmYtenVYYWE0YVZ4QVhxdGU1blJabTZrOE5KNlY2WlBPSFBsUUpkQS1nLWJkcGxwZTVTRFN3eWoyZ2lUYnE3VVMzTWxERnVsWXJlNExSdXhPdXk3QTd5S3oxV3IzTDh1MW9JYkx1VnJ4bUNud1lYc0lkeEtrWmk1T2w5SW9MZUlnSnNnS3V4aUE?oc=5>

### PepsiCo Has Lost Its Fizz—Can a 4% Dividend and Activist Pressure Bring It Back?
- Summary: Dividend and activist pressure may impact PepsiCo.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPdmd2MnpqN2JuU0RicUhNVVl6NFBCNHk5dFVGRkNCaEljMFBmVUNDTUk3bXViM1RCWjdXR1NJeldEU0FqMlIxVy1yRjFjMW44S3ZqQ0ctUU92ZEN1QkhxeHJuemdoYVlvcmw5eV9fRkR4MFRXaWdQMGIxLS1VQk1wbHQ0QVdCNXVXR2xwMHBBanh1WVdITHk3MQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PEP** | **17.71** | **8.65** | **12.18** | **5.60** | **192,609,828,864.00 USD** | **2.38** |
| KO | 27.82 | 10.92 | 25.00 | 7.40 | 408,078,450,688.00 USD | 39.17 |
| MNST | 40.32 | 8.82 | 27.93 | 16.70 | 86,815,653,888.00 USD | 14.73 |
| KDP | 30.05 | 1.79 | 15.87 | 70.60 | 47,610,957,824.00 USD | 22.46 |

Peers fetched as_of: 2026-12-28; PEP reuses existing data (market data as_of: 2026-12-28); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-08
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-28

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-08
- Revenue (latest available single quarter): 25,274,000,000.00 USD; period 2026-06-14/2026-09-05; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,048,000,000.00 USD; period 2026-06-14/2026-09-05; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/77476/000007747626000048/pep-20260905.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimgFBVV95cUxQakZtc1p4bkwyWGJ3STJHZkVBMENjdmp1bzg0Y0ZPWC0wTHlndnk0SXBwdDlic1lsLU9sRkh6UUlRbVphVldwNlFWLW9RZzUyc0NDRUM3Vmw3Q19wckQxRGdmU2tTQ1ZDeXpndFk1VG9HT29BeUVBV1ROcm43Zzhwd1RONGdOeXE4STFsM2hSWndRM0N6dXVwSnhB?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPTVVOYVBHTEFfNWI5bkVLS0dyNlZSeUtQdTE4cjl3Uy1OeGZOOG5zWnRsVHVPeEFlV1hJQ0dvUlpWVVRNZ0ZoZDFpLUhEWnJ3ci1fMWZDbDBla2pLVzdEOThWemxSd192cDRfV3FwVnlmMWM4bmFQNklPZ3VoV2p6Nnk1ZTdHVzcyUW92U0RpM0VROVRfVXJkWktR?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxOemxvb3J1RDVnT0pxN2lMcklESWRoNkZIN091M2FOYzB5alN0WHUxdWhITlpRVVVSMkJnOW9ZNHNkdXdZQmRDQ0NVNnEtenVLdFVjTGVuR1c4N0xoMWZISWEya25OQS1LRUNhbHAyLUhSenB4Rm1ydk84SW9tQzBEZ003Zk1kcV8wUWdSR3JVM2ZhdFU?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxOa0x6NnAzRkZ2V3hpUTR2Sldva3pGTXZtOU5XdFpWMnBpM3pLVTVzWjlMZ3pRdnFQbms3TXZrUEoyRUVxbTFEeWwzUlI4RGI4Q2ZGTktvQWlpWkt5UDVvQW5YOFZuRnB6aFVONUd6R1VGUk9rUFpJdHlTZklZNmIybDdHX05aVlpCQXZjdm9jY3Ytb3NRb25KNmEyNXQ3bEo1bUtWdUVPOUpuajRqTmJOU0ZMWXFqR2cwa3VseDEzTzZaX1FST2FfUW9n?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxNc2d4OXZKc1A3Smhtb0JZNWdHcTZ3UWRrRWpoQlB1Sjl5SEU2enRVVEZiNGVfdFhsTy1BVlNEdkhMNHB5SFhublA0eFFTc0JjYVh1NFdsZ1FfNFg5YVlHaWktVTFLN2ZyNFBCM0k0aEtrU2RRQnlrcEZVYTcyVFpwQUFjd1BoZjJrcU5ILTRpdnJjaVBzOW5NRGtVcXVwSkVsVTFqVkpyQUt3cmY2M1E?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOaVR5azNXbEJIZWI3cmRKRENaUTZGRFl2WktBZTFGVFAxVU5hcXRkWk52YllqYnN4Tkk2RXowb1ZGTUhVU0pmclZmdVBINlZ2NmM2Q2JZWW5RMGd5cTdsMzBZeTkzcGR3V2lPam04SVFUOXI5WHExTndwOVo0LUFGU2Qtemc1cXdETnQxNkpKWGdjdEZFRm44QlFYTjU1Rkd1?oc=5
- https://news.google.com/rss/articles/CBMimwJBVV95cUxOYXN4eFhFSTdPUGdSYUcyc2tuSXpqaE45RUVnYnpzc2dKWDFDUVhLY3RDckNDcU5vMFk5YWRxVnZGNW1PUFhmYXVoSGpUbGdYQk14SDNGSk5UV1JvSlN1ZWRXUkNrNnRSVEtJcjRlRnVDR1pETkZBdnplZ0tzOVdmaTVWbDQwYm50RXgxMkswTTJWYkl1RmEtWnBxNXZyVUhlUG1aa3pubkZmQk1TUTNKUWRNWHZveHJUQ2dyQkN2U1BzTGFmZzNqVk9iYzUzOWFEeFZkUUZXR1RTOGs2MVRwekM4VWhGRjhFc24zazlyaXBPMjZkdWxCMWFTM2xUbjRYekpxMGpmaXFDSmJMaktUNlpTdC1LWTFlVHpn?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxOVXNmUV9tbi11UHprQjlNY18yc2g0aGdONTFDd0piTFZyRHk5dW5tTFZSenBRYVlfUGJvc0YwV25xeGdydnFWUFl6SkRRZEowYnRUMEdnM2RELWJUb3Zoc3hWQ1ZSOVFJTkJLSTBfb01Ld0ticXZvQmY1TDFfa3ViOW9HR0plVHpyNzRtaVpLTFpVX1JQT2ZnZG00aEZqeUtndEVUVw?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxQaDFCUWZHVjVURHVvMF9iMFdiQUtIb2xQTGdkZXhVRWp6aWs1ZzgwN2Z3QmYtenVYYWE0YVZ4QVhxdGU1blJabTZrOE5KNlY2WlBPSFBsUUpkQS1nLWJkcGxwZTVTRFN3eWoyZ2lUYnE3VVMzTWxERnVsWXJlNExSdXhPdXk3QTd5S3oxV3IzTDh1MW9JYkx1VnJ4bUNud1lYc0lkeEtrWmk1T2w5SW9MZUlnSnNnS3V4aUE?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPdmd2MnpqN2JuU0RicUhNVVl6NFBCNHk5dFVGRkNCaEljMFBmVUNDTUk3bXViM1RCWjdXR1NJeldEU0FqMlIxVy1yRjFjMW44S3ZqQ0ctUU92ZEN1QkhxeHJuemdoYVlvcmw5eV9fRkR4MFRXaWdQMGIxLS1VQk1wbHQ0QVdCNXVXR2xwMHBBanh1WVdITHk3MQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
