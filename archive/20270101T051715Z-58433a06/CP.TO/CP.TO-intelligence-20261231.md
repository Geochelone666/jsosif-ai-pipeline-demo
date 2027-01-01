# CP.TO Intelligence Report

- ticker: **CP.TO**
- Report as_of: **2026-12-31**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/CP.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CP.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-31**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-01T05:35:17.387698+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 7, 'rule': 0, 'ai': 4, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261231T045607Z-fd6afa06/CP.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 1, 'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 7 unique headlines; 5 named publishers; 0 exact duplicates; 7 HTTPS source links; largest publisher share 28.57%; oldest publication 2026-12-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 132.0900 |
| Return 1D (%) | -0.9983 |
| Return 1W (%) | -0.9316 |
| Return 1M (%) | -0.8203 |
| Return YTD (%) | 31.8245 |
| Return 1Y (%) | 31.8245 |
| Annualized volatility (%) | 22.3316 |
| Beta vs SPY | 0.3647 |
| Max drawdown (%) | -11.9692 |
| Sharpe (rf=0) | 1.3540 |
| Downside deviation (rf=0, %) | 14.9132 |
| Sortino (rf=0) | 2.0276 |
| Historical VaR 95% (1D, %) | 1.8884 |
| Historical ES 95% (1D, %) | 3.0271 |
| Correlation vs SPY | 0.2589 |
| Tracking error vs SPY (%) | 24.0001 |
| P/E (trailing) | 30.16 |
| P/B | 2.51 |
| EV/EBITDA | 16.73 |
| Revenue growth (%) | 15.20 |
| Forward P/E (estimate) | 22.35 |
| Gross margin (%) | 52.76 |
| Operating margin (%) | 39.78 |
| Return on equity (%) | 8.27 |
| Free cash flow yield (%) | 2.38 |
| MA50 | 130.6575 |
| Close vs MA50 (%) | 1.0964 |
| MA200 | 123.5009 |
| Close vs MA200 (%) | 6.9547 |
| RSI (14, Wilder) | 53.0359 |
| MACD (12,26) | 0.4238 |
| MACD signal (9) | 0.0592 |
| MACD histogram | 0.3646 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CP.TO': 313, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 132.0900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.9983 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.9316 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.8203 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 31.8245 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 31.8245 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.3316 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.9132 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.0276 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8884 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.0271 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2589 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.0001 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3647 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -11.9692 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.3540 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.3547 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 52.7640 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 39.7760 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 8.2680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.3829 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 30.1575 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 53.0359 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.3646 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.0964 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 6.9547 -> Clearly above the moving-average trend level.

## TAILWINDS

### North American freight momentum puts Canadian Pacific Kansas City Limited under the spotlight (TSX:CP)
- Summary: Freight momentum boosts CP.TO visibility.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxQWHI1NzBEa1VJblR5TXNPQTFfejNuMnl2dEpfTmo4TTF6aTllUVB1VG83LTEtY1hWeE91MUlyMU1naC1waTdWaDFCSkRUTDE2VHdoMFF2ZkxUcmNXdEZJT0NPSUFOTkw1MHV1VWR0S19fWkRmZkoxSWdxMjh3aUdUVWw1UGpCSHF3aVNFc2lST0RUNkFmUkIwTkRuX3Jxa1lQNGJvOWlUN3RwbjZvMm11c01vOXRBelBjdGptU3NpYnI5bjhCeXduQzBLZG91eHph?oc=5>

### Canadian Pacific Kansas City (TSX:CP), What Is Drawing Attention Now?
- Summary: Article discusses current market focus on CP without specific event details.
- Date: 2026-12-31 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNU29TNFdwM20zRTBObUhQQ0cwdHpRa21pRVRieWZleDZfRmdBbnA0RUZqSFFpUkRqSlVmcUlLb1hka3FfMHZjcFNTR2FVTDQxeHZqRE5mQzVhSGE3VEZVZkdDbjdEeGxyWEl2TUVTUHFYTjM1M2JVa1c3amFtOEtQMEU2R2toVUl4SkdMNnB4Y3pTcGdHUzQ2dHlYbDVSdw?oc=5>

### Canadian Pacific Kansas City Ltd. stock outperforms market despite losses on the day
- Summary: CP stock outperformed market despite daily losses, indicating positive market sentiment.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2wFBVV95cUxOSXc2TkstcXE5aWwxcVdCVk9NOFFFRFhEdFp1bjBROC1MdXduWjFMVnVmckkwcEhlQVdBWmRWemJ0dzVtUnpkN1czU3dkdDlXS0xTbG80OHN3RURJRWJDRmQ5RF9ad1BOR25Oc0cwWEs3SkdYRHZfTUswS1lJT3VkYmtSZ3ZWOTlvanlQTWdEMnFSbi1XX3NlaERMUzFKd2pRN1pqWTlXaDhHTmNLZmJUNE5TcjFLMjc4Yl9PT3BQZjl6Q2JyX2RUSWVHU2FnSG5hQ2RjUUZQeWVKUm8?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Canadian Pacific Kansas City stock holds steady amid consolidation near C$136.58 resistance
- Summary: Stock price remains flat near resistance level.
- Date: 2026-12-24 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxQQVNTTmpfSDRoNDVZemxFbFRoWTdGcWNlYmRPWFNfVFdMN3QwTDhGTzNLdml2NmR4eGZCSXlrcUFkc0gtSHNVcW5HdkFNdmNFQmlBUTVNZG1TZFJNaW1CVVFBaUFQTGZQYUFFTFFrNU5TOUFBRzZJZGNObndDeWVHaTg1bzVPUlN6aGc?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CP.TO** | **30.16** | **2.51** | **16.73** | **15.20** | **114,968,289,280.00 CAD** | **31.82** |
| CNR.TO | 22.14 | 4.83 | 13.72 | 14.60 | 105,709,117,440.00 CAD | 32.77 |
| UNP | 22.52 | 7.79 | 15.03 | 15.30 | 171,601,690,624.00 USD | 27.32 |
| NSC | 27.60 | 4.42 | 15.46 | 13.60 | 73,970,769,920.00 USD | 15.99 |

Peers fetched as_of: 2026-12-31; CP.TO reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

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
- Filing date: 2026-10-29
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: https://www.sec.gov/Archives/edgar/data/16875/000001687526000033/cp-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi0AFBVV95cUxQWHI1NzBEa1VJblR5TXNPQTFfejNuMnl2dEpfTmo4TTF6aTllUVB1VG83LTEtY1hWeE91MUlyMU1naC1waTdWaDFCSkRUTDE2VHdoMFF2ZkxUcmNXdEZJT0NPSUFOTkw1MHV1VWR0S19fWkRmZkoxSWdxMjh3aUdUVWw1UGpCSHF3aVNFc2lST0RUNkFmUkIwTkRuX3Jxa1lQNGJvOWlUN3RwbjZvMm11c01vOXRBelBjdGptU3NpYnI5bjhCeXduQzBLZG91eHph?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNU29TNFdwM20zRTBObUhQQ0cwdHpRa21pRVRieWZleDZfRmdBbnA0RUZqSFFpUkRqSlVmcUlLb1hka3FfMHZjcFNTR2FVTDQxeHZqRE5mQzVhSGE3VEZVZkdDbjdEeGxyWEl2TUVTUHFYTjM1M2JVa1c3amFtOEtQMEU2R2toVUl4SkdMNnB4Y3pTcGdHUzQ2dHlYbDVSdw?oc=5
- https://news.google.com/rss/articles/CBMi2wFBVV95cUxOSXc2TkstcXE5aWwxcVdCVk9NOFFFRFhEdFp1bjBROC1MdXduWjFMVnVmckkwcEhlQVdBWmRWemJ0dzVtUnpkN1czU3dkdDlXS0xTbG80OHN3RURJRWJDRmQ5RF9ad1BOR25Oc0cwWEs3SkdYRHZfTUswS1lJT3VkYmtSZ3ZWOTlvanlQTWdEMnFSbi1XX3NlaERMUzFKd2pRN1pqWTlXaDhHTmNLZmJUNE5TcjFLMjc4Yl9PT3BQZjl6Q2JyX2RUSWVHU2FnSG5hQ2RjUUZQeWVKUm8?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxQQVNTTmpfSDRoNDVZemxFbFRoWTdGcWNlYmRPWFNfVFdMN3QwTDhGTzNLdml2NmR4eGZCSXlrcUFkc0gtSHNVcW5HdkFNdmNFQmlBUTVNZG1TZFJNaW1CVVFBaUFQTGZQYUFFTFFrNU5TOUFBRzZJZGNObndDeWVHaTg1bzVPUlN6aGc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
