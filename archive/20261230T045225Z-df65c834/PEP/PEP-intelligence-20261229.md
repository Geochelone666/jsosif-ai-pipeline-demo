# PEP Intelligence Report

- ticker: **PEP**
- Report as_of: **2026-12-29**
- Market data as_of: **2026-12-29**
- Quant sources: https://finance.yahoo.com/quote/PEP/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PEP/key-statistics/
- AI analysis snapshot as_of: **2026-12-29**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-30T05:19:01.770242+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 17, 'rule': 4, 'ai': 8, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261229T055141Z-13bf21da/PEP** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 17 unique headlines; 9 named publishers; 1 exact duplicates; 17 HTTPS source links; largest publisher share 47.06%; oldest publication 2026-12-22

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 141.8500 |
| Return 1D (%) | 0.3608 |
| Return 1W (%) | 1.8964 |
| Return 1M (%) | -0.8500 |
| Return YTD (%) | 2.9371 |
| Return 1Y (%) | 2.4233 |
| Annualized volatility (%) | 22.3200 |
| Beta vs SPY | -0.1214 |
| Max drawdown (%) | -25.2176 |
| Sharpe (rf=0) | 0.2185 |
| Downside deviation (rf=0, %) | 14.8919 |
| Sortino (rf=0) | 0.3275 |
| Historical VaR 95% (1D, %) | 2.1996 |
| Historical ES 95% (1D, %) | 2.6966 |
| Correlation vs SPY | -0.0862 |
| Tracking error vs SPY (%) | 28.4704 |
| P/E (trailing) | 17.84 |
| P/B | 8.68 |
| EV/EBITDA | 12.22 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 16.58 |
| Gross margin (%) | 54.33 |
| Operating margin (%) | 16.05 |
| Return on equity (%) | 52.19 |
| Free cash flow yield (%) | 4.68 |
| MA50 | 138.2809 |
| Close vs MA50 (%) | 2.5811 |
| MA200 | 139.3250 |
| Close vs MA200 (%) | 1.8123 |
| RSI (14, Wilder) | 58.2731 |
| MACD (12,26) | 0.7409 |
| MACD signal (9) | 0.2537 |
| MACD histogram | 0.4872 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PEP': 312, 'SPY': 312}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 141.8500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.3608 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.8964 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.8500 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 2.9371 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 2.4233 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.3200 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.8919 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3275 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1996 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6966 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0862 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 28.4704 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1214 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -25.2176 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2185 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.5846 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3270 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.0460 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 52.1870 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.6787 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.8428 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 58.2731 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.4872 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.5811 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 1.8123 -> Slightly above the moving-average trend level.

## TAILWINDS

### PepsiCo Vs. Coca-Cola: Buy The Coke Hiding Inside Pepsi (NASDAQ:PEP)
- Summary: Analysis of PepsiCo’s hidden Coca-Cola-like value for investors.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPTVVOYVBHTEFfNWI5bkVLS0dyNlZSeUtQdTE4cjl3Uy1OeGZOOG5zWnRsVHVPeEFlV1hJQ0dvUlpWVVRNZ0ZoZDFpLUhEWnJ3ci1fMWZDbDBla2pLVzdEOThWemxSd192cDRfV3FwVnlmMWM4bmFQNklPZ3VoV2p6Nnk1ZTdHVzcyUW92U0RpM0VROVRfVXJkWktR?oc=5>

## HEADWINDS

### PepsiCo Stock Has Little Room to Run -- Wall Street Slaps It With a Downgrade
- Summary: PepsiCo Stock Has Little Room to Run -- Wall Street Slaps It With a Downgrade
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxPS05JV2M0cHA0SUhoR1lZQURjM21KRzhJYVBIT1hmUmpEeGRGU2JpRGxUZlRqSWhrZGhKR1lEbGRqNG1CaVpDWm9tVEVEeEZ5RmhKZFh5cWFzbVhPOURVTDVfcUY3QkUzYVdUSWk5NXl6ckRoWWlCNFcxMERsZXV5Z2xpaWE2VlRMV2ZxdmlweVo3Q2huNW4wX0N2bGRBSVBVMk5HX0xWeXB1UFpROS12c0NRRVRrd3lCT3dIMFNvaDhiRlhvejVsVW0wbEE5cGc?oc=5>

### PepsiCo Downgraded, Coca-Cola Price Target Raised As Freedom Broker Plays Down Weight-Loss Drug Fears
- Summary: PepsiCo Downgraded, Coca-Cola Price Target Raised As Freedom Broker Plays Down Weight-Loss Drug Fears
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOaVR5azNXbEJIZWI3cmRKRENaUTZGRFl2WktBZTFGVFAxVU5hcXRkWk52YllqYnN4Tkk2RXowb1ZGTUhVU0pmclZmdVBINlZ2NmM2Q2JZWW5RMGd5cTdsMzBZeTkzcGR3V2lPam04SVFUOXI5WHExTndwOVo0LUFGU2Qtemc1cXdETnQxNkpKWGdjdEZFRm44QlFYTjU1Rkd1?oc=5>

### PepsiCo Stock Gets a Downgrade amid ‘Expanding Adoption of GLP-1 Medications’
- Summary: PepsiCo Stock Gets a Downgrade amid ‘Expanding Adoption of GLP-1 Medications’
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNU3JwMF9jcndvMGxqMnl1UkJHaENXTnVNdGdCNmY3VEFYMGpOVVFIb0U3d2NseEZialczS1h1VGZzdTN4Nmt5VzFqaEJCOGNkNk1WdF80SmpKdFlldm42ZTE5NC1PMDJRRC0xVFNBYjYwRVVSQjhYSm9Wd2l2VDVrNXgxbHpUMTRfVkgwd1NmUXJnTkJsNFVUSVZzSDdmNUVOcm9DM3R3?oc=5>

## CATALYSTS

### PepsiCo Trades at 17x Earnings, Below Its 21x Average. Is Freedom Broker Wrong to Downgrade It?
- Summary: PepsiCo Trades at 17x Earnings, Below Its 21x Average. Is Freedom Broker Wrong to Downgrade It?
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxOZ2NkdUVtMTExTGlQZEpIRGpMamJLeUV2cDQ3WDJxWFo0Xy1ia2F2OURfalFhajBwaVhBU2s3emRzTFNMNXQxUlBfTVp4VDdPYWlxV280Ry1mSW9WaTF6aEJTSnF2c2lTTEtkTmd1cF9aRFR5LWF3ZGlSTmVhamRpWm5xM2FnbEdFNFlkUTZxQ3NxSFljUVBQQTNXWEdrZG9tZTVyNW4zeTlERmc1dmtZb2I0VlB3dHB3b1N6bk0zMU9LTmEyU3hDbVR3QQ?oc=5>

### Should You Buy PepsiCo Stock At A Discount?
- Summary: Guidance on buying PepsiCo shares at a discount.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOVXNmUV9tbi11UHprQjlNY18yc2g0aGdONTFDd0piTFZyRHk5dW5tTFZSenBRYVlfUGJvc0YwV25xeGdydnFWUFl6SkRRZEowYnRUMEdnM2RELWJUb3Zoc3hWQ1ZSOVFJTkJLSTBfb01Ld0ticXZvQmY1TDFfa3ViOW9HR0plVHpyNzRtaVpLTFpVX1JQT2ZnZG00aEZqeUtndEVUVw?oc=5>

### PepsiCo (PEP) Laps the Stock Market: Here's Why
- Summary: Analysis of PepsiCo’s recent market performance and potential upside.
- Date: 2026-12-24 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOMXFLRDV3WkxnZk5OTFB2Wjc4UGNQS1lzd2ZXeU85Y1FNbHAzN3phcVdkZ3U2eVhkekFUeTBPZFdfU1BOTjIzdGdmOWcxRlNXbWVmMXd1NW5wZ1pqN0l3Z3BFaGwxSHFJRE9sSUs2RllDVDVUaE1CSGtlbGVuRzdiZ2JOYUFOQ3h5dkE5V3Z2MllpRmpNa1VHTmdn?oc=5>

### Does Elliott Pressure Change The Bull Case For PepsiCo Stock (PEP)?
- Summary: Elliott’s commentary on PepsiCo’s valuation and future prospects.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQbzRabzhQbC1iMEZmdTcyLTVsOVdtOVZPejJ4U2tPc2FJbko0MW0xYXVVRFJWNDBldUNreXRuRTJyRmczR3F0R1BPUW5LZFMxV28xcU9KZFNPZFQya1VsLW5SQ1UwUGdoSldYMVAyb0s0andCWUQ2aUd3TFpZMjRZRVhQMjFXalFGc0hGR05qbV9hMHM5di1KUzlYVE4wNm8?oc=5>

### PepsiCo vs. Coca-Cola: Which Giant Has the Competitive Edge?
- Summary: Comparative review of PepsiCo and Coca-Cola’s market positions.
- Date: 2026-12-28 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOblRYU3dncTRoU1o0MkhjZDdlT0IzWlBSUDlxdzZ2MC1icXBNUEpGcEt5YjhOZUhrNkJMVWRidm1RY0ZGcjgzOVVrSnJPaW84eWhYQUNLdHd1MFRmbmNENy1uTkxmem90RGpCaFR2eWVkQUZ3Y1hfdXRkRFV5RW9lcHJoWUI2cXpTMUY1RldSRW5UbDAwbUE?oc=5>

### Elliott Is Turning Up the Pressure on PepsiCo. Should You Buy PEP Stock Now?
- Summary: Elliott’s assessment of PepsiCo’s stock and buying recommendation.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOSlp1TnVRTl9kQmNGZ3hPQUxCRDZRZGpsWVUwUGthRkhHWmZ6aE44dnVheElORGFENEl4dFEyTFVZNEVXdE5rcFFGUFAyTWo2cllWdTB4M2tMazlfblAxNGZ6dFNlQU9DM2M2YmtwcjlyVE5GUThaOW1wb0d1YjRXWktqelhBWE5jTWRtTDhQcFEzS0dJYmpYMHVtYlZlaWNfZFhR?oc=5>

### Better Dividend Stock for Retirees: PepsiCo vs. Constellation Brands
- Summary: Dividend comparison between PepsiCo and Constellation Brands for retirees.
- Date: 2026-12-26 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQMllPZjBFbEc4dHFOQlozVHk2bjJGSGNSS0U4SW9ramR0bzRqTk9kYWFrd096YXI3YTFzb3dlR0NnMW9VbGFVMEUzSWJSSU0za0RNbDNTTWJuTWxzaTlsSHIyZU91MzZoVUFMdnFmbjhZUW1jRnM2emF4b2g1RktmWG1sNjYyOExDc1NpeGJDU0RJUTZoVWVJSE5TUF9DQkRSS3dHZHpB?oc=5>

## RISKS

### PepsiCo Has Lost Its Fizz—Can a 4% Dividend and Activist Pressure Bring It Back?
- Summary: Dividend and activist pressure may impact PepsiCo.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPdmd2MnpqN2JuU0RicUhNVVl6NFBCNHk5dFVGRkNCaEljMFBmVUNDTUk3bXViM1RCWjdXR1NJeldEU0FqMlIxVy1yRjFjMW44S3ZqQ0ctUU92ZEN1QkhxeHJuemdoYVlvcmw5eV9fRkR4MFRXaWdQMGIxLS1VQk1wbHQ0QVdCNXVXR2xwMHBBanh1WVdITHk3MQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PEP** | **17.84** | **8.68** | **12.22** | **5.60** | **193,304,838,144.00 USD** | **2.42** |
| KO | 27.77 | 10.90 | 24.96 | 7.40 | 407,390,126,080.00 USD | 38.36 |
| MNST | 40.28 | 8.81 | 27.91 | 16.70 | 86,737,354,752.00 USD | 14.16 |
| KDP | 30.18 | 1.79 | 15.91 | 70.60 | 47,825,100,800.00 USD | 22.75 |

Peers fetched as_of: 2026-12-29; PEP reuses existing data (market data as_of: 2026-12-29); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-08
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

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
- Filing date: 2026-10-08
- Revenue (latest available single quarter): 25,274,000,000.00 USD; period 2026-06-14/2026-09-05; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,048,000,000.00 USD; period 2026-06-14/2026-09-05; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/77476/000007747626000048/pep-20260905.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimgFBVV95cUxPTVVOYVBHTEFfNWI5bkVLS0dyNlZSeUtQdTE4cjl3Uy1OeGZOOG5zWnRsVHVPeEFlV1hJQ0dvUlpWVVRNZ0ZoZDFpLUhEWnJ3ci1fMWZDbDBla2pLVzdEOThWemxSd192cDRfV3FwVnlmMWM4bmFQNklPZ3VoV2p6Nnk1ZTdHVzcyUW92U0RpM0VROVRfVXJkWktR?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxPS05JV2M0cHA0SUhoR1lZQURjM21KRzhJYVBIT1hmUmpEeGRGU2JpRGxUZlRqSWhrZGhKR1lEbGRqNG1CaVpDWm9tVEVEeEZ5RmhKZFh5cWFzbVhPOURVTDVfcUY3QkUzYVdUSWk5NXl6ckRoWWlCNFcxMERsZXV5Z2xpaWE2VlRMV2ZxdmlweVo3Q2huNW4wX0N2bGRBSVBVMk5HX0xWeXB1UFpROS12c0NRRVRrd3lCT3dIMFNvaDhiRlhvejVsVW0wbEE5cGc?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOaVR5azNXbEJIZWI3cmRKRENaUTZGRFl2WktBZTFGVFAxVU5hcXRkWk52YllqYnN4Tkk2RXowb1ZGTUhVU0pmclZmdVBINlZ2NmM2Q2JZWW5RMGd5cTdsMzBZeTkzcGR3V2lPam04SVFUOXI5WHExTndwOVo0LUFGU2Qtemc1cXdETnQxNkpKWGdjdEZFRm44QlFYTjU1Rkd1?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNU3JwMF9jcndvMGxqMnl1UkJHaENXTnVNdGdCNmY3VEFYMGpOVVFIb0U3d2NseEZialczS1h1VGZzdTN4Nmt5VzFqaEJCOGNkNk1WdF80SmpKdFlldm42ZTE5NC1PMDJRRC0xVFNBYjYwRVVSQjhYSm9Wd2l2VDVrNXgxbHpUMTRfVkgwd1NmUXJnTkJsNFVUSVZzSDdmNUVOcm9DM3R3?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxOZ2NkdUVtMTExTGlQZEpIRGpMamJLeUV2cDQ3WDJxWFo0Xy1ia2F2OURfalFhajBwaVhBU2s3emRzTFNMNXQxUlBfTVp4VDdPYWlxV280Ry1mSW9WaTF6aEJTSnF2c2lTTEtkTmd1cF9aRFR5LWF3ZGlSTmVhamRpWm5xM2FnbEdFNFlkUTZxQ3NxSFljUVBQQTNXWEdrZG9tZTVyNW4zeTlERmc1dmtZb2I0VlB3dHB3b1N6bk0zMU9LTmEyU3hDbVR3QQ?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxOVXNmUV9tbi11UHprQjlNY18yc2g0aGdONTFDd0piTFZyRHk5dW5tTFZSenBRYVlfUGJvc0YwV25xeGdydnFWUFl6SkRRZEowYnRUMEdnM2RELWJUb3Zoc3hWQ1ZSOVFJTkJLSTBfb01Ld0ticXZvQmY1TDFfa3ViOW9HR0plVHpyNzRtaVpLTFpVX1JQT2ZnZG00aEZqeUtndEVUVw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOMXFLRDV3WkxnZk5OTFB2Wjc4UGNQS1lzd2ZXeU85Y1FNbHAzN3phcVdkZ3U2eVhkekFUeTBPZFdfU1BOTjIzdGdmOWcxRlNXbWVmMXd1NW5wZ1pqN0l3Z3BFaGwxSHFJRE9sSUs2RllDVDVUaE1CSGtlbGVuRzdiZ2JOYUFOQ3h5dkE5V3Z2MllpRmpNa1VHTmdn?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxOa25yZ2hlTUNQNXNmN2ZSME5EMVNBUnU1ZlVJRk9rZlA0bWEwbFVidjBtUFhKQjFNNEgxOEYwSGtBVmVkRkdOQWVuYnkzTS1CcWpzVDJpc0xreTN4YTZfS0d3cWFZX281dWxiSU9oekxzUnI0TkluUk5GYS1WMjFLVWFhaWEwbE5KWFVfeFdOV0hDZVNuWDZDLWdTbHlwTnFTWWtLNWdhZzlOc1g4UHFvLXNObmVEX0NUaHFBXw?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQbzRabzhQbC1iMEZmdTcyLTVsOVdtOVZPejJ4U2tPc2FJbko0MW0xYXVVRFJWNDBldUNreXRuRTJyRmczR3F0R1BPUW5LZFMxV28xcU9KZFNPZFQya1VsLW5SQ1UwUGdoSldYMVAyb0s0andCWUQ2aUd3TFpZMjRZRVhQMjFXalFGc0hGR05qbV9hMHM5di1KUzlYVE4wNm8?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOblRYU3dncTRoU1o0MkhjZDdlT0IzWlBSUDlxdzZ2MC1icXBNUEpGcEt5YjhOZUhrNkJMVWRidm1RY0ZGcjgzOVVrSnJPaW84eWhYQUNLdHd1MFRmbmNENy1uTkxmem90RGpCaFR2eWVkQUZ3Y1hfdXRkRFV5RW9lcHJoWUI2cXpTMUY1RldSRW5UbDAwbUE?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOSlp1TnVRTl9kQmNGZ3hPQUxCRDZRZGpsWVUwUGthRkhHWmZ6aE44dnVheElORGFENEl4dFEyTFVZNEVXdE5rcFFGUFAyTWo2cllWdTB4M2tMazlfblAxNGZ6dFNlQU9DM2M2YmtwcjlyVE5GUThaOW1wb0d1YjRXWktqelhBWE5jTWRtTDhQcFEzS0dJYmpYMHVtYlZlaWNfZFhR?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQMllPZjBFbEc4dHFOQlozVHk2bjJGSGNSS0U4SW9ramR0bzRqTk9kYWFrd096YXI3YTFzb3dlR0NnMW9VbGFVMEUzSWJSSU0za0RNbDNTTWJuTWxzaTlsSHIyZU91MzZoVUFMdnFmbjhZUW1jRnM2emF4b2g1RktmWG1sNjYyOExDc1NpeGJDU0RJUTZoVWVJSE5TUF9DQkRSS3dHZHpB?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPdmd2MnpqN2JuU0RicUhNVVl6NFBCNHk5dFVGRkNCaEljMFBmVUNDTUk3bXViM1RCWjdXR1NJeldEU0FqMlIxVy1yRjFjMW44S3ZqQ0ctUU92ZEN1QkhxeHJuemdoYVlvcmw5eV9fRkR4MFRXaWdQMGIxLS1VQk1wbHQ0QVdCNXVXR2xwMHBBanh1WVdITHk3MQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
