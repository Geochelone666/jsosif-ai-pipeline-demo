# MSFT Intelligence Report

- ticker: **MSFT**
- Report as_of: **2026-12-31**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/MSFT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MSFT/key-statistics/
- AI analysis snapshot as_of: **2026-12-31**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-01T05:18:10.116991+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 1, 'ai': 14, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261231T045607Z-fd6afa06/MSFT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 12 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 28.0%; oldest publication 2026-12-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 457.3100 |
| Return 1D (%) | -1.0516 |
| Return 1W (%) | -1.9973 |
| Return 1M (%) | -6.1351 |
| Return YTD (%) | -4.6565 |
| Return 1Y (%) | -4.6565 |
| Annualized volatility (%) | 35.2708 |
| Beta vs SPY | 0.9732 |
| Max drawdown (%) | -26.7191 |
| Sharpe (rf=0) | 0.0374 |
| Downside deviation (rf=0, %) | 22.8589 |
| Sortino (rf=0) | 0.0577 |
| Historical VaR 95% (1D, %) | 3.1721 |
| Historical ES 95% (1D, %) | 4.2637 |
| Correlation vs SPY | 0.4384 |
| Tracking error vs SPY (%) | 31.7043 |
| P/E (trailing) | 23.87 |
| P/B | 7.22 |
| EV/EBITDA | 16.85 |
| Revenue growth (%) | 18.80 |
| Forward P/E (estimate) | 18.88 |
| Gross margin (%) | 67.66 |
| Operating margin (%) | 47.10 |
| Return on equity (%) | 34.22 |
| Free cash flow yield (%) | 0.09 |
| MA50 | 489.4519 |
| Close vs MA50 (%) | -6.5669 |
| MA200 | 450.3648 |
| Close vs MA200 (%) | 1.5421 |
| RSI (14, Wilder) | 45.2431 |
| MACD (12,26) | -7.0559 |
| MACD signal (9) | -11.1950 |
| MACD histogram | 4.1391 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MSFT': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 457.3100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.0516 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.9973 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.1351 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -4.6565 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -4.6565 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.2708 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.8589 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0577 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1721 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.2637 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4384 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.7043 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.9732 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -26.7191 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0374 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.8754 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 67.6570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 47.1040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 34.2210 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.0882 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.8680 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 45.2431 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 4.1391 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.5669 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 1.5421 -> Slightly above the moving-average trend level.

## TAILWINDS

### Why Microsoft (MSFT) Outpaced the Stock Market Today
- Summary: Microsoft's stock outperformed the broader market, indicating strong investor confidence and positive market sentiment.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNR2FiNDZNa2xhaDR3TUNYZ05LSkc2VjVpNlRpTGwwMjIyUVBPX2FzeFg0dkgteHdWOUZqOXhWaE5RNTdmZUpmZmxaRE9fMlNEMnJRTldFRzhRMWtXQjI4dkoxLVFFTl9Ham4yV2JUd01WMFloVmFrOURDcVppVjRBZm5FTjlDeUVhOUxKUXQweVRnVFZ2SWpjaDhtMEhaNkk?oc=5>

### Better-Than-Expected Earnings Reaffirm Growth Prospects in Microsoft Corp. (MSFT)
- Summary: Microsoft reported better-than-expected earnings, reinforcing growth outlook.
- Date: 2026-12-28 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNdFNSd0JPUnUtbEs3LTd3SlpQNVZ4MUNHNjdZdWNmNElEWXVndDlWNk1vSnNpYWkzMERkdm84bUM5bVlhWlNFcGx6bUtwWFpWMGNaMlU2Ynp5dVI4aF9DWEdvTU1JRmlhblJsTXNWT0o5NG9jNEdwaTQ3SWRHenZJT0JMT0hhSWJwU3huZWVnWlMtZlBXYjhHZmhESTZmS1VrWTZGQ0ZCOVY?oc=5>

### Microsoft (MSFT) Stock Still Looks Like a Bargain Despite a 52% Run
- Summary: Microsoft stock appears undervalued amid strong performance.
- Date: 2026-12-31 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxQVEVPUWpDTTdRdzUwQ2dtd0FmQ1JGS0RNajVmbDBaQnFrMTlWSmRubXdPTkpleUZyN2J6cDVOM1Jrb01HVXBjRTlJUWl6RTFBUmE1RzVVQXVqeGhubFczZ2FhcDdiQ2dpaEUwcU50THVJTjlFV2hUQ3lzYnh6aTJCZTVpamNTbG9QR3RQa3czWm9mZ2FvSEUwdnM3MXQtS1l3QWdqbHd1eG1mUzV2UmJ1TUJjQVBveWNVc2F1MWZ4N3plQ0szbHdJ0gHMAUFVX3lxTFBWd19OQ0tGdXNxS0xGMVdyS25NV3VDNWV1SzNoTDRTM1NaRUgzREJ3QmZxak1wTEZxdUpnMXFDU3Q4RVBvYUkyd2lYS1JpcUpJeWpfUGZDMEVzZ0Z2OVRKc3lObFI5amJVa21lb01TZUtaOWszUjI3NmFoU1JiOU05YUYxeGZLUVpYdW81Y0t5TXZzWWVTM0phSmtWbk91ZC1FNVZfelFXc1UwM3NWazRaV29ZUDZWR1Mwa1ZpVGNSY2VxaFFwUVpqaHdCeA?oc=5>

### Microsoft Corporation (MSFT) Beats Expectations, Powered by Cloud Momentum
- Summary: Microsoft reported earnings surpassing analyst expectations, driven by strong cloud revenue growth.
- Date: 2026-12-31 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxNbDFqNDhPY3hXaHFxeE85eHZ2Wl9BMUFkMjFHU1Q5WVZQMzVQTUNLWHNGc3J4RE5JLXRKN2FtM0lqbngyVklZNG5COTNtUUMwdV9yTHd3RWNvdFdlR18zbWpIdjZNTTBPRWxIa2UyTWpMWk1ldUN5cFNBcS1IRjl5VHRNUWptcHBlT0RPLVdvbzdOb19xM1poaVB5VmVEX291Qm10MGlOWHFteWlkWXBz?oc=5>

### Microsoft Stock (MSFT) Is at $462. Dan Ives Sees Up to 51% Upside, While Wall Street Sees 38%
- Summary: Analyst sees upside, market reacts positively to price level.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxQNmM2SURYYUJLYW5CdFdjaEU0SE1KblVuYjRmT2JqN1R5QWR0enlfU05IN2NhVEl6c2pRcGJUeXpST2s4Zm5YczhHUkhNUlZSOFNVcXd6dnFDTk9fMGswRGlzYnE0ekFGTTgzeDFCOGl6X0xWalczbU80Wl9XNHZjUVExcUhCNVpUek1UaWt0bHF2RUMwd0NTYzF1MEZ0d01wT0ZPMU1yS242M2VJeGJ5Rmlkd1FiSUk?oc=5>

### Microsoft Corp. (MSFT) Surged as Azure Acceleration Calms AI Spending Fears
- Summary: Azure growth eases AI spending concerns, boosting outlook.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQUnBia2hBM2QwV0FIN0dxaFZRLWh5LUdraTJpbFlfSGZJR3h3bGlkTVlnNVJqVmpjNUs5ZUxjX2dNSUpwWjdmdGs4aHZZd1dhOXA5ZVJBNnNTOXhxb1FaUHZSLVVTNUxhNXRrdE91c1lCZ1RlUGpqaklTWVFCZnFFbkdfSnpqNjhTY2tsSHgzdEZBMnE4b0lCYTdvc1k?oc=5>

## HEADWINDS

### Microsoft Stock Is Set to End 2026 Lower: What's Going On?
- Summary: Microsoft Stock Is Set to End 2026 Lower: What's Going On?
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxPd0htNkNUQnZTTlRIckZqaWYtTTI3SFRWRThJMnlDal9DNUlSTk1pY1NVSkd1bHE4WU1Fd2luMnVnMFQ3MGNVTGg5N2xCVllOeDgwUEF5Q3BTQ1lsYUVlRWpiczFtWHAtc2U0Wkl6RGx6YW9rOGZ0Wm5NOHpHN2JzMVhVS2IwdkRMNXplTWdfeVpSVTBoblZVdDlzU1VHV3pOOURmY0dyb09PZzNITklVeDh5ZnhERXM?oc=5>

### Microsoft's Own Leaders Are Worried About AI. Should Stock Investors Be?
- Summary: Leadership concerns about AI pose potential risks to Microsoft’s outlook.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMib0FVX3lxTE95blhvT2M3QVkwZ2ZIdHR2aU5EWVpTbHlwNTN1R09wSlgtYmtMbk9SRTAxVUdKdXFEaWhlZW51M0JDdXVEaUZIc0NhNjRpVVZ3cTB0eFh6TTZDYllNYTJnR1NkZzBoekRfcTRCQVowTQ?oc=5>

### Microsoft (MSFT) Declines More Than Market: Some Information for Investors
- Summary: Microsoft shares fell more than the market, raising concerns.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxObm9xR2FtYWRCa0VnUF9LV25FNTByLXV5YUxwU282ai01QlllZzVjTEpydmlDMmttQXltVVQwTFU0dUtCSkdYdG9UXzd2bXVleGZJNjBBNFBmb1RRamFmSTlFMkFBQ3J2QnZrSi1QUk44WmtiWjRDUUJQSTZQMGVzeHk5NGVqNHk1MnMwWUJkUVduUFkxd3Z6Uk1B?oc=5>

## CATALYSTS

### Can Azure Lift Microsoft Stock as Cloud Growth Faces Scrutiny?
- Summary: Azure’s performance could drive future stock gains amid scrutiny.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxOcUY4ZndyTEFsWmc0Nk96Vi1PeWhrOFdadTFPTHFoZkJiOGg2WG81enRsQkVZUmhLMEhHUTd6Z2xiT0NoRXpmTzZST1VBV1dSaXI5RUFjZ3ZVSHdYVF9KeVF5UDBGVWdNeVdBQnU4bW1vMDZ2MHZuYWNoWUZESzY3QUltRU5RWWRlbGhvVWY3OTVYeE9vYlVWMFNDNUM5MXh3ci1xcXc3RThxOHdGVUNSU0V3YTk1WHhL?oc=5>

### Dan Ives Sees Up to 51% Upside in Microsoft From Here
- Summary: Analyst forecasts significant upside for Microsoft shares.
- Date: 2026-12-31 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNQ0wtZGF3MjRnX3Y0NHV6QUUzaWptcGtnVkZVUnpjcTVMQS1IdzAxcVVkend6Y2hWVXIybDdHd1NJX3lHLTBtZDRIbzB5SXFYblpwdEZLZGdiU2d5aUxjTFBMT1gyNVpMNmtwdERGN2tDaXA3YmprNjhBa2RDTlZ2NnpXVUhpU2gyOUhnbTZ3dW9oZl9VMURyenBDMU8?oc=5>

### Dan Ives Sees Microsoft Stock Reaching $700 as AI Demand Grows
- Summary: Analyst projects Microsoft shares could hit $700 driven by AI demand.
- Date: 2026-12-31 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxNX0tsRHVBQ3ZuRVZxSjE2VUI1Y3Ffdmszam5maDh4emZVdkdYUmZ1S2tGM1h4ZmYwQzhtR1E3QmNxeXdOZ2xuTjFFNDRIbkVGdnJKaFRzWHJMNEVrbHJMT2hkdGpNcXB2YjQtckN0NVlUMGRGcUtmNFZ0bTZJOXMtbTRuX2VDSmQ3ajdHbTRpYWstalNRbGljcE5VNGVPWU9SR2xKRVVMYjkyY2ViYmpTT1lDYlhnaTB4em9ZaHB3?oc=5>

## RISKS

### Microsoft's Valuation Has Compressed For Good Reason (NASDAQ:MSFT)
- Summary: Valuation compression may signal downside risk for investors.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOcURMQzVLUHdwemZrekozR3RpS1FGQ0dwWkp4RWZ5V2VnWEw4UXdWeUpVdFNVQTV0dlY2dlpoVERLdVA0MHZqaU1JZlNVdHQwOUJTSDlpZklaZTNtV21tWHVJSUVnSjBhWXotXzZ5VTJBOHlRQlo3NnlvVzd4WlQ3S0x6dlZ1TnI0RnF2MUFkN0dVV2tSb2hv?oc=5>

### Is Microsoft (MSFT) Undervalued As AI Spending Clouds Cash Flow?
- Summary: Questioning valuation amid AI spending affecting cash flow.
- Date: 2026-12-31 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQTGVBRUhCRGJDM1dlUVJYZ0RKT1BtXzI2WGdYMHpkRWx5SGpSQUJIcHJnN3FXZ0tITmhLV3R2bE5pSS1Ha1BVV2tlRnBVUi1YSmh1VVhwVVNDektleERFSy1JQzl3ZnVIRU5ubVE5S0l3VEFIb1lxcmdGSnVIbklfVVI2TVZ6ZXNlNDhMbERxSlRxbWVFQlBUdkJoN2p0NmllWXhHUE1B?oc=5>

### The Fund Liquidated Microsoft Corporation (MSFT) Following Concerns Over Aggressive Data Center Capex Accounting
- Summary: Investors sold MSFT shares amid worries about high capital expenditures for data centers.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxNRWQ5YXpzVk5fX2VDSk5ySFVhaUxPUWNLVHU3WXcyQS1KTFlmMzQ1Qklfc0lyNy1aU3RzejJyOTFBMnBmbE5nMGtYcnlfZXBycVlzOWNuOTZZMFZLY2RuTzNJZmxwOUxtd2NvaHFFa1JraHVIZ1ZsZ29EaUxvQVFzMjBjQzduSWpaOS1mRnE3d1Q1RmVZeFhwRy1hQl9aTEpUclFZRWR0RQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MSFT** | **23.87** | **7.22** | **16.85** | **18.80** | **3,396,072,898,560.00 USD** | **-4.66** |
| ORCL | 18.95 | 4.57 | 12.79 | 37.60 | 348,604,203,008.00 USD | -42.27 |
| GOOGL | 14.69 | 5.24 | 18.12 | 24.70 | 3,457,687,486,464.00 USD | -9.90 |
| AMZN | 21.83 | 4.76 | 16.93 | 12.10 | 2,919,763,279,872.00 USD | 16.98 |

Peers fetched as_of: 2026-12-31; MSFT reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-31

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

- https://news.google.com/rss/articles/CBMinwFBVV95cUxNR2FiNDZNa2xhaDR3TUNYZ05LSkc2VjVpNlRpTGwwMjIyUVBPX2FzeFg0dkgteHdWOUZqOXhWaE5RNTdmZUpmZmxaRE9fMlNEMnJRTldFRzhRMWtXQjI4dkoxLVFFTl9Ham4yV2JUd01WMFloVmFrOURDcVppVjRBZm5FTjlDeUVhOUxKUXQweVRnVFZ2SWpjaDhtMEhaNkk?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNdFNSd0JPUnUtbEs3LTd3SlpQNVZ4MUNHNjdZdWNmNElEWXVndDlWNk1vSnNpYWkzMERkdm84bUM5bVlhWlNFcGx6bUtwWFpWMGNaMlU2Ynp5dVI4aF9DWEdvTU1JRmlhblJsTXNWT0o5NG9jNEdwaTQ3SWRHenZJT0JMT0hhSWJwU3huZWVnWlMtZlBXYjhHZmhESTZmS1VrWTZGQ0ZCOVY?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxQVEVPUWpDTTdRdzUwQ2dtd0FmQ1JGS0RNajVmbDBaQnFrMTlWSmRubXdPTkpleUZyN2J6cDVOM1Jrb01HVXBjRTlJUWl6RTFBUmE1RzVVQXVqeGhubFczZ2FhcDdiQ2dpaEUwcU50THVJTjlFV2hUQ3lzYnh6aTJCZTVpamNTbG9QR3RQa3czWm9mZ2FvSEUwdnM3MXQtS1l3QWdqbHd1eG1mUzV2UmJ1TUJjQVBveWNVc2F1MWZ4N3plQ0szbHdJ0gHMAUFVX3lxTFBWd19OQ0tGdXNxS0xGMVdyS25NV3VDNWV1SzNoTDRTM1NaRUgzREJ3QmZxak1wTEZxdUpnMXFDU3Q4RVBvYUkyd2lYS1JpcUpJeWpfUGZDMEVzZ0Z2OVRKc3lObFI5amJVa21lb01TZUtaOWszUjI3NmFoU1JiOU05YUYxeGZLUVpYdW81Y0t5TXZzWWVTM0phSmtWbk91ZC1FNVZfelFXc1UwM3NWazRaV29ZUDZWR1Mwa1ZpVGNSY2VxaFFwUVpqaHdCeA?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxNbDFqNDhPY3hXaHFxeE85eHZ2Wl9BMUFkMjFHU1Q5WVZQMzVQTUNLWHNGc3J4RE5JLXRKN2FtM0lqbngyVklZNG5COTNtUUMwdV9yTHd3RWNvdFdlR18zbWpIdjZNTTBPRWxIa2UyTWpMWk1ldUN5cFNBcS1IRjl5VHRNUWptcHBlT0RPLVdvbzdOb19xM1poaVB5VmVEX291Qm10MGlOWHFteWlkWXBz?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxQNmM2SURYYUJLYW5CdFdjaEU0SE1KblVuYjRmT2JqN1R5QWR0enlfU05IN2NhVEl6c2pRcGJUeXpST2s4Zm5YczhHUkhNUlZSOFNVcXd6dnFDTk9fMGswRGlzYnE0ekFGTTgzeDFCOGl6X0xWalczbU80Wl9XNHZjUVExcUhCNVpUek1UaWt0bHF2RUMwd0NTYzF1MEZ0d01wT0ZPMU1yS242M2VJeGJ5Rmlkd1FiSUk?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQUnBia2hBM2QwV0FIN0dxaFZRLWh5LUdraTJpbFlfSGZJR3h3bGlkTVlnNVJqVmpjNUs5ZUxjX2dNSUpwWjdmdGs4aHZZd1dhOXA5ZVJBNnNTOXhxb1FaUHZSLVVTNUxhNXRrdE91c1lCZ1RlUGpqaklTWVFCZnFFbkdfSnpqNjhTY2tsSHgzdEZBMnE4b0lCYTdvc1k?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxPd0htNkNUQnZTTlRIckZqaWYtTTI3SFRWRThJMnlDal9DNUlSTk1pY1NVSkd1bHE4WU1Fd2luMnVnMFQ3MGNVTGg5N2xCVllOeDgwUEF5Q3BTQ1lsYUVlRWpiczFtWHAtc2U0Wkl6RGx6YW9rOGZ0Wm5NOHpHN2JzMVhVS2IwdkRMNXplTWdfeVpSVTBoblZVdDlzU1VHV3pOOURmY0dyb09PZzNITklVeDh5ZnhERXM?oc=5
- https://news.google.com/rss/articles/CBMib0FVX3lxTE95blhvT2M3QVkwZ2ZIdHR2aU5EWVpTbHlwNTN1R09wSlgtYmtMbk9SRTAxVUdKdXFEaWhlZW51M0JDdXVEaUZIc0NhNjRpVVZ3cTB0eFh6TTZDYllNYTJnR1NkZzBoekRfcTRCQVowTQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxObm9xR2FtYWRCa0VnUF9LV25FNTByLXV5YUxwU282ai01QlllZzVjTEpydmlDMmttQXltVVQwTFU0dUtCSkdYdG9UXzd2bXVleGZJNjBBNFBmb1RRamFmSTlFMkFBQ3J2QnZrSi1QUk44WmtiWjRDUUJQSTZQMGVzeHk5NGVqNHk1MnMwWUJkUVduUFkxd3Z6Uk1B?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxOcUY4ZndyTEFsWmc0Nk96Vi1PeWhrOFdadTFPTHFoZkJiOGg2WG81enRsQkVZUmhLMEhHUTd6Z2xiT0NoRXpmTzZST1VBV1dSaXI5RUFjZ3ZVSHdYVF9KeVF5UDBGVWdNeVdBQnU4bW1vMDZ2MHZuYWNoWUZESzY3QUltRU5RWWRlbGhvVWY3OTVYeE9vYlVWMFNDNUM5MXh3ci1xcXc3RThxOHdGVUNSU0V3YTk1WHhL?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNQ0wtZGF3MjRnX3Y0NHV6QUUzaWptcGtnVkZVUnpjcTVMQS1IdzAxcVVkend6Y2hWVXIybDdHd1NJX3lHLTBtZDRIbzB5SXFYblpwdEZLZGdiU2d5aUxjTFBMT1gyNVpMNmtwdERGN2tDaXA3YmprNjhBa2RDTlZ2NnpXVUhpU2gyOUhnbTZ3dW9oZl9VMURyenBDMU8?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxNX0tsRHVBQ3ZuRVZxSjE2VUI1Y3Ffdmszam5maDh4emZVdkdYUmZ1S2tGM1h4ZmYwQzhtR1E3QmNxeXdOZ2xuTjFFNDRIbkVGdnJKaFRzWHJMNEVrbHJMT2hkdGpNcXB2YjQtckN0NVlUMGRGcUtmNFZ0bTZJOXMtbTRuX2VDSmQ3ajdHbTRpYWstalNRbGljcE5VNGVPWU9SR2xKRVVMYjkyY2ViYmpTT1lDYlhnaTB4em9ZaHB3?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxOcURMQzVLUHdwemZrekozR3RpS1FGQ0dwWkp4RWZ5V2VnWEw4UXdWeUpVdFNVQTV0dlY2dlpoVERLdVA0MHZqaU1JZlNVdHQwOUJTSDlpZklaZTNtV21tWHVJSUVnSjBhWXotXzZ5VTJBOHlRQlo3NnlvVzd4WlQ3S0x6dlZ1TnI0RnF2MUFkN0dVV2tSb2hv?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQTGVBRUhCRGJDM1dlUVJYZ0RKT1BtXzI2WGdYMHpkRWx5SGpSQUJIcHJnN3FXZ0tITmhLV3R2bE5pSS1Ha1BVV2tlRnBVUi1YSmh1VVhwVVNDektleERFSy1JQzl3ZnVIRU5ubVE5S0l3VEFIb1lxcmdGSnVIbklfVVI2TVZ6ZXNlNDhMbERxSlRxbWVFQlBUdkJoN2p0NmllWXhHUE1B?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxNRWQ5YXpzVk5fX2VDSk5ySFVhaUxPUWNLVHU3WXcyQS1KTFlmMzQ1Qklfc0lyNy1aU3RzejJyOTFBMnBmbE5nMGtYcnlfZXBycVlzOWNuOTZZMFZLY2RuTzNJZmxwOUxtd2NvaHFFa1JraHVIZ1ZsZ29EaUxvQVFzMjBjQzduSWpaOS1mRnE3d1Q1RmVZeFhwRy1hQl9aTEpUclFZRWR0RQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
