# META Intelligence Report

- ticker: **META**
- Report as_of: **2026-12-02**
- Market data as_of: **2026-12-02**
- Quant sources: https://finance.yahoo.com/quote/META/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/META/key-statistics/
- AI analysis snapshot as_of: **2026-12-02**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-03T23:59:03.032387+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 9, 'ai': 7, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/META** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 12 named publishers; 0 exact duplicates; 22 HTTPS source links; largest publisher share 22.73%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 646.3000 |
| Return 1D (%) | -0.2577 |
| Return 1W (%) | 5.9699 |
| Return 1M (%) | 6.5218 |
| Return YTD (%) | -1.8370 |
| Return 1Y (%) | 0.2152 |
| Annualized volatility (%) | 42.7209 |
| Beta vs SPY | 1.3991 |
| Max drawdown (%) | -28.7332 |
| Sharpe (rf=0) | 0.2163 |
| Downside deviation (rf=0, %) | 28.3288 |
| Sortino (rf=0) | 0.3263 |
| Historical VaR 95% (1D, %) | 3.8950 |
| Historical ES 95% (1D, %) | 5.8049 |
| Correlation vs SPY | 0.4918 |
| Tracking error vs SPY (%) | 37.6777 |
| P/E (trailing) | 21.41 |
| P/B | 5.89 |
| EV/EBITDA | 14.50 |
| Revenue growth (%) | 26.10 |
| Forward P/E (estimate) | 17.59 |
| Gross margin (%) | 81.03 |
| Operating margin (%) | 37.78 |
| Return on equity (%) | 32.26 |
| Free cash flow yield (%) | 1.05 |
| MA50 | 667.0326 |
| Close vs MA50 (%) | -3.1082 |
| MA200 | 626.6869 |
| Close vs MA200 (%) | 3.1296 |
| RSI (14, Wilder) | 54.2754 |
| MACD (12,26) | -6.0348 |
| MACD signal (9) | -13.1302 |
| MACD histogram | 7.0954 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'META': 294, 'SPY': 294}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 646.3000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.2577 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 5.9699 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 6.5218 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -1.8370 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 0.2152 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 42.7209 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 28.3288 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3263 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.8950 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8049 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4918 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 37.6777 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3991 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.7332 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2163 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 17.5895 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 81.0340 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7770 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 32.2640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.0504 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 21.4094 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 54.2754 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 7.0954 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -3.1082 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 3.1296 -> Slightly above the moving-average trend level.

## TAILWINDS

### Meta Stock Climbs: What's Going On? - Meta Platforms (NASDAQ:META)
- Summary: Meta Stock Climbs: What's Going On? - Meta Platforms (NASDAQ:META)
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNbjFJTkRlT3l6WjFMc3hyNWNISGpoemg3S0FROWtKRnU3ck5YY2hTSzRQdnVVTnpabVR4M3d4NEdoVXMtdmdJU0ZkYk45cVBKdjNfSkpXX3VFQjhiZ3dtNVFYOVBtS2xJWFk4OHNxaXNnUWx5Vnh6WVZCUkhnSUx1eWo2UVJjdlMzR2d1R1pmRVJvM0tCNnJ0ZA?oc=5>

### Meta Stocks Gain 2.05% as Scotiabank Upgrade Lifts Target to $750
- Summary: Meta Stocks Gain 2.05% as Scotiabank Upgrade Lifts Target to $750
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxNeXp2cDlfNGxEMm94SktDanJ0UUhCOFd3UlNCUG13NnByVWJqTGs5N242dHUxXy1aR3JmNFBTQWxpUUxFWDNXQV9QUDBmS3FSX0Y5YzNldC14dG5WNmt0aU9PS2M0VFlKbXpmcW52cTlzLTJlU3o2aDFPMVloNU5GaC1UVTZuczNLaUpScGRtNk9zQlJYT25Qb3F4Ni1YT3FlQkw0UlJEOEVGcWs1Z2xvOVRQYjJ5OHY2eThSbXR2TEw?oc=5>

### Meta Platforms (NASDAQ:META) Stock Jumps 2.3% Following Analyst Upgrade
- Summary: Meta Platforms (NASDAQ:META) Stock Jumps 2.3% Following Analyst Upgrade
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQZHhDYnFkR0lHN1hacWQyUFZVWGkzeXpObFRvNWI1ekVzNDlpazR0Y1hHMDNaOWRRWGZ1OE1fVVJQWWtIMEdVOWhSZXk3cE9ONDJuTUlVaGtIT2luZUw2WHo4NE5YalBULU1iUFJ4ZmRfZ0JxelphUkRnV1ZjbDVVaG1GUTYxby01OUYxRjA2SnJBNEVmMUE4VnJpLVNGUjU5bnpibGlPUE41dDZzbHlaVmRIOXFXVko4WFBXUld4RGZ2NXVZSkE?oc=5>

### Meta Platforms (NASDAQ:META) Stock Ticks Up Pre-Market Today on Scotiabank's Upgrade and Fast Muse AI Adoption
- Summary: Meta Platforms (NASDAQ:META) Stock Ticks Up Pre-Market Today on Scotiabank's Upgrade and Fast Muse AI Adoption
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxQVnhzOERJQXRpZFIzZEwxdElmQW9adUtseEZmaHRva3M3bEp1b25PN3lfTjZIc0lzcTRrUWUtRGRSbE1CbTNuQkNGZXlpbE1Ea3ZSVy1pOGdzdFlhZGdTdWxEQTFlSEJVcDNXWW41dlE3Z1lrUWxJakQ0dnRRVy1rYWhKODhmUkdkYjFDOUZHZ21reWJqZU90VkhKLXZUbjIzYUl5V1ZBbFFsTl9OcEppODFkODg1SjNhSEtWNFkyUGF2ZVJ5Z3dJaktjVjhLYU9QMzRqdjNhWDg4eHRyZmc?oc=5>

## HEADWINDS

### Meta stock: Scotiabank says AI risk-reward has flipped
- Summary: Scotiabank warns AI risk-reward flipped.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxOVTM1QzZ4SDZaNkhXdk9kd0R5blRNQVhScVp1c3lGclB1b09TTWNlN1lQellCWXlPZVRRaHNpN05IN05lTWlCRGFtdFpDajViZkdLYmtNMmo4ZmFueGlySFFaMmRJUG9GSm9iY3BxZmZMbXlwT292eFRIZ2dSM0k1ZGY4QUZjRGlldVdpMU54eVBYUzg4WVpPVVVoRVdvc2VoMmVKUjRZck9iTHI1bHc?oc=5>

## CATALYSTS

### Meta Stock: Why the Class C Dividend Is Suddenly on Hold
- Summary: Meta Stock: Why the Class C Dividend Is Suddenly on Hold
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQLW9TWmZrYWFDRzhiMFlSalR6YnlFekhNQ2FlSXExUFNMak5uWlZ0OUpWMmFwQThvR1M4VWFEcTN5Wk1hUmI4Rk44cU1UU2xQWDExQ1BjMHdnNkdOcWpScWVqT2hwTzRDazVNY3M0bzB0aGlTNlRCVlQyYzQwMHpuMTItdXl4MmxDcS1Zek9WUkhBZXhjeTlmSFRHNVlZWXRa?oc=5>

### Meta Stock And 2 AI Infrastructure Picks With Quality Growth Earnings
- Summary: Meta Stock And 2 AI Infrastructure Picks With Quality Growth Earnings
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTFA2Nm9fOTVOWWc2dElhbVJMcU1qc0h5MElNanFDdUh2UVhQWm1RTUZWZTNLb3BJQWVDTmpZRXVOdlFVUXY4bnZERk4yYi1qd3N0TEd1SzAybkk?oc=5>

### Meta Has Shed 4% Year-to-Date: Multiple Analysts Predict 50% Gains Within 12 Months
- Summary: Meta Has Shed 4% Year-to-Date: Multiple Analysts Predict 50% Gains Within 12 Months
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxPTjhWX20tdW5Rb0lhR3NWZEdnbWU2T1Y5d1oybTJ4RmRRUWpMTmNxbTJVREMyUmpZTHBvVDlOWjU2WlFKRmdDQXlNZE9IcURiVFJFZHZIS1FyRUJtRWx4QjE5djd3TFQxWXlLdU1uWkJqc1Y1ODh2VUpxOE80QThlQ1NCc2J5ZkMzMTN6TlhLdjFaaTF4NHAxZG5WVlNmTE9SakZ3RmVhOU9fdzFVRHJ2aGpQVjBudXROUDA3MGFEbG5tdw?oc=5>

### Meta plans to rent capacity from Crux AI in multi-billion dollar deal: report
- Summary: Meta plans to rent capacity from Crux AI in multi-billion dollar deal: report
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxOdlZzbXZBSXdlVzBnX0xmM3hKZmw0Z0llSHB6SDFIa2ZNeWRaRkRUQ1BrTUFnb05UV1FCSVJYemFhTURKMU1ydkNHUXl5RGRRZnlxZWpfQldNYVQycVluMlNTY2hCai13ek9mTkRLeUN2TFBPWXlfM0pPNWdGMU5aT1g3dDN5bXJraUF4dUxsdHQwNDh4ZWNLeEFzd1haa2pNVmdpVEFtb1QzYnptWFJTcHlOREI?oc=5>

### Meta Platforms, Inc. $META Stock Sold by Diversify Advisory Services LLC
- Summary: Meta Platforms, Inc. $META Stock Sold by Diversify Advisory Services LLC
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxOcmp2NHV0R19LcEN0REFYOXBQUUNWdDhpYjdzUmxJWkVTS2VIMjVJQnJhYWlCalBXM3E1cF90VS02ZXF4QXZYazFRSTNJdmZDMjJTeDVJNmpnaEJQd3AxOFpkcEhtVHBfbjZVd1hyQUdyaXV2Y29tVkhlSlZJdnZISkZYR3FpbmZpMWQzWlBscDExZDdMNVloV2NzLXVYZS0wWWNzTG1OSjRCMmNPUHRXTDdIa3NkTVBwUzFzWDBCXzRZNHN5eU1rcmR3?oc=5>

### Meta Platforms (NASDAQ:META) Stock Bumped Up to "Sector Outperform" by Scotiabank
- Summary: Scotiabank upgrades Meta to sector outperform.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxNbFlUVFY3dllzQzZ0ZVk1QWUzOWpZV3RldlQ3N3VaR2hTOUpLVXh6cHp0V1dxaExrdUUtTzEydlAxUjVwQkxySDlGN2U1RHd5TkxMaUpVQlk3NmIzdFFmU0JZbVgwLXliUUxzc2xINXlZVzdRSmNZbTZOdU84c1JEVmV1QlR0OXAzcW01Z3p2LThhQ0Vlck55aFNhR1dsanR5S2RHUmdmYmV5LWY0UGY5RzBIZ2Z3S0hEcmd5T2JfTGZ3S3NZNDRpLXJMWVBELXpxanlQSFVB?oc=5>

### Launch of Agentic AI Tool ‘Muse’ Validates Meta Platforms’ (META) Heavy AI Infrastructure Investments
- Summary: Meta launches AI tool Muse, underscoring its heavy AI infrastructure investment.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxPbXcwak96bkxfc3BSU1J0Qk9uYVpRazlpWmZfQllVc2ZEbENUMWQyTGFmV2o0cl84ZUVuV2wxY1FqRWgyc1gzMDk4UlRzYnBHY3dnU3Z4dHdhLWItZlppMGs0M1oxZHJoUFF6SWFzdXF3SzMtcnRrRkE2SkdSVmxlRXJ3elBXaUh0X29xcFJHQWVfQmwwZmc?oc=5>

### Meta Platforms, Inc. $META Stock: MRP Capital Investments LLC Trims Stake
- Summary: MRP Capital Investments LLC reduces its stake in Meta Platforms, indicating a minor share sale.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxNMWtFcTBVdEpmeGloZDhHSUZRUmlKYUk3UEN1eXRLcS1MSHdHb2pDNFlPU0F2RU5OVERvd19EOWFTWWJWVjlzVG1BRlUzUDNDY2RtTlI0NWZiVFF5OUpUaVJPYXQ4RUpPREVzVzZHTFFyaGlrWWdOeldTRVN3dnhTdEluUmdLOHRBT1hyMjdScld2eWRYSmxHa09DM091SlM0OXRCT3Q5WFh4d2tMWWpNR1Zlakc4Ymk3MXotNXpiTzQtOG5qbzB0Q09R?oc=5>

### Meta Platforms, Inc. $META Stock: Integrated Wealth Concepts LLC Grows Stake
- Summary: Integrated Wealth Concepts LLC increases its holdings in Meta Platforms, reflecting a modest share purchase.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxPeGVMU3N1U2h3X1pTYWpESkhzMFpMTUdTdHpMU0JxSUQyLWFTWVVrQVNoMEd6VmZscjMyS3RrLUFNYXB6Q3VIQWxTUTRsRnl5U1ZPeFdCWWJneWsxa2V6a3UtYlpQRE93ekhzWmM4Mkk3TkpNTkJ1d2NIZm5vdFROMW9Ha2w2UFJtWVpyNjZBRGdXam1wN2NONWNXdUY0VEhwdHhDRzBHZEsyTkw0dFBNM2pYcHVGbGNRbDFHRnh0LWY1MDVKQWlmS0hiQXgtZw?oc=5>

## RISKS

### Do You Really Understand Meta Stock’s Risk?
- Summary: Highlights potential risks associated with Meta’s stock, prompting investors to reassess exposure.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNbHd6ck5QMXNUS2R2ZldzaHBLOU1Ubng2R01wQmV2Tm5hdjkyRkdXcnZOQzFtZ1RJNDk5Vlo5NEJmMlVqMmp1YkYtSkpIdVpmdUt6YzZrOEdIU2h6RW1KTHAwVm4tbDVQel9lMmFSaU1hSWFFRGZtWklDbXFzeWt3ejM0cDg3c3JpRFFmRV9nT1BROHhzSTlQOWZqbjhwdTNQNkhRXw?oc=5>

### Nvidia, Alphabet, Oracle, and Meta Platforms Are Rattling Wall Street With This $20 Billion Warning
- Summary: Meta’s warning signals significant market concerns, possibly affecting investor sentiment.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxNSFJiYWZacGdmYkJCdlE0SllyeHEwMFNTRU1fR1VVM3NWU3dHZnRBOGpfYm1HTzF5aDA1Q3lYNVN3RWVaSURCa21MNm1HVkU0cy1GMi1PWllZUGNVT2NFLW5ocWtBUmpUT0J4Wk1DV2VES0RNOTZWZmtLdWdaT0p4ZkMzQm5zVjh3c3NtUzhrQmxGdEdvbE4tdExjSEpaZlRXclNrcHlBQ0FtbmxtZE5mdl9ycWZUQk1EX1NMdTQ0ektyVDdsWVE?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **META** | **21.41** | **5.89** | **14.50** | **26.10** | **1,604,066,869,248.00 USD** | **0.22** |
| GOOGL | 15.13 | 5.44 | 18.80 | 24.70 | 3,586,282,487,808.00 USD | -7.42 |
| SNAP | N/A | 4.32 | 60.03 | 14.30 | 9,686,095,872.00 USD | -23.88 |
| PINS | 89.71 | 3.97 | 40.56 | 11.90 | 12,347,624,448.00 USD | -20.34 |

Peers fetched as_of: 2026-12-02; META reuses existing data (market data as_of: 2026-12-02); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-02

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-22
- Revenue (latest available single quarter): 13,727,000,000.00 USD; period 2018-07-01/2018-09-30; fiscal year/reporting period 2018/Q3
- Net income (latest available single quarter): 9,860,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1326801/000162828026066773/meta-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimAFBVV95cUxNbjFJTkRlT3l6WjFMc3hyNWNISGpoemg3S0FROWtKRnU3ck5YY2hTSzRQdnVVTnpabVR4M3d4NEdoVXMtdmdJU0ZkYk45cVBKdjNfSkpXX3VFQjhiZ3dtNVFYOVBtS2xJWFk4OHNxaXNnUWx5Vnh6WVZCUkhnSUx1eWo2UVJjdlMzR2d1R1pmRVJvM0tCNnJ0ZA?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxNeXp2cDlfNGxEMm94SktDanJ0UUhCOFd3UlNCUG13NnByVWJqTGs5N242dHUxXy1aR3JmNFBTQWxpUUxFWDNXQV9QUDBmS3FSX0Y5YzNldC14dG5WNmt0aU9PS2M0VFlKbXpmcW52cTlzLTJlU3o2aDFPMVloNU5GaC1UVTZuczNLaUpScGRtNk9zQlJYT25Qb3F4Ni1YT3FlQkw0UlJEOEVGcWs1Z2xvOVRQYjJ5OHY2eThSbXR2TEw?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQZHhDYnFkR0lHN1hacWQyUFZVWGkzeXpObFRvNWI1ekVzNDlpazR0Y1hHMDNaOWRRWGZ1OE1fVVJQWWtIMEdVOWhSZXk3cE9ONDJuTUlVaGtIT2luZUw2WHo4NE5YalBULU1iUFJ4ZmRfZ0JxelphUkRnV1ZjbDVVaG1GUTYxby01OUYxRjA2SnJBNEVmMUE4VnJpLVNGUjU5bnpibGlPUE41dDZzbHlaVmRIOXFXVko4WFBXUld4RGZ2NXVZSkE?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxQVnhzOERJQXRpZFIzZEwxdElmQW9adUtseEZmaHRva3M3bEp1b25PN3lfTjZIc0lzcTRrUWUtRGRSbE1CbTNuQkNGZXlpbE1Ea3ZSVy1pOGdzdFlhZGdTdWxEQTFlSEJVcDNXWW41dlE3Z1lrUWxJakQ0dnRRVy1rYWhKODhmUkdkYjFDOUZHZ21reWJqZU90VkhKLXZUbjIzYUl5V1ZBbFFsTl9OcEppODFkODg1SjNhSEtWNFkyUGF2ZVJ5Z3dJaktjVjhLYU9QMzRqdjNhWDg4eHRyZmc?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxOVTM1QzZ4SDZaNkhXdk9kd0R5blRNQVhScVp1c3lGclB1b09TTWNlN1lQellCWXlPZVRRaHNpN05IN05lTWlCRGFtdFpDajViZkdLYmtNMmo4ZmFueGlySFFaMmRJUG9GSm9iY3BxZmZMbXlwT292eFRIZ2dSM0k1ZGY4QUZjRGlldVdpMU54eVBYUzg4WVpPVVVoRVdvc2VoMmVKUjRZck9iTHI1bHc?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQLW9TWmZrYWFDRzhiMFlSalR6YnlFekhNQ2FlSXExUFNMak5uWlZ0OUpWMmFwQThvR1M4VWFEcTN5Wk1hUmI4Rk44cU1UU2xQWDExQ1BjMHdnNkdOcWpScWVqT2hwTzRDazVNY3M0bzB0aGlTNlRCVlQyYzQwMHpuMTItdXl4MmxDcS1Zek9WUkhBZXhjeTlmSFRHNVlZWXRa?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTFA2Nm9fOTVOWWc2dElhbVJMcU1qc0h5MElNanFDdUh2UVhQWm1RTUZWZTNLb3BJQWVDTmpZRXVOdlFVUXY4bnZERk4yYi1qd3N0TEd1SzAybkk?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxPTjhWX20tdW5Rb0lhR3NWZEdnbWU2T1Y5d1oybTJ4RmRRUWpMTmNxbTJVREMyUmpZTHBvVDlOWjU2WlFKRmdDQXlNZE9IcURiVFJFZHZIS1FyRUJtRWx4QjE5djd3TFQxWXlLdU1uWkJqc1Y1ODh2VUpxOE80QThlQ1NCc2J5ZkMzMTN6TlhLdjFaaTF4NHAxZG5WVlNmTE9SakZ3RmVhOU9fdzFVRHJ2aGpQVjBudXROUDA3MGFEbG5tdw?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxOdlZzbXZBSXdlVzBnX0xmM3hKZmw0Z0llSHB6SDFIa2ZNeWRaRkRUQ1BrTUFnb05UV1FCSVJYemFhTURKMU1ydkNHUXl5RGRRZnlxZWpfQldNYVQycVluMlNTY2hCai13ek9mTkRLeUN2TFBPWXlfM0pPNWdGMU5aT1g3dDN5bXJraUF4dUxsdHQwNDh4ZWNLeEFzd1haa2pNVmdpVEFtb1QzYnptWFJTcHlOREI?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxOcmp2NHV0R19LcEN0REFYOXBQUUNWdDhpYjdzUmxJWkVTS2VIMjVJQnJhYWlCalBXM3E1cF90VS02ZXF4QXZYazFRSTNJdmZDMjJTeDVJNmpnaEJQd3AxOFpkcEhtVHBfbjZVd1hyQUdyaXV2Y29tVkhlSlZJdnZISkZYR3FpbmZpMWQzWlBscDExZDdMNVloV2NzLXVYZS0wWWNzTG1OSjRCMmNPUHRXTDdIa3NkTVBwUzFzWDBCXzRZNHN5eU1rcmR3?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxNbFlUVFY3dllzQzZ0ZVk1QWUzOWpZV3RldlQ3N3VaR2hTOUpLVXh6cHp0V1dxaExrdUUtTzEydlAxUjVwQkxySDlGN2U1RHd5TkxMaUpVQlk3NmIzdFFmU0JZbVgwLXliUUxzc2xINXlZVzdRSmNZbTZOdU84c1JEVmV1QlR0OXAzcW01Z3p2LThhQ0Vlck55aFNhR1dsanR5S2RHUmdmYmV5LWY0UGY5RzBIZ2Z3S0hEcmd5T2JfTGZ3S3NZNDRpLXJMWVBELXpxanlQSFVB?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPbXcwak96bkxfc3BSU1J0Qk9uYVpRazlpWmZfQllVc2ZEbENUMWQyTGFmV2o0cl84ZUVuV2wxY1FqRWgyc1gzMDk4UlRzYnBHY3dnU3Z4dHdhLWItZlppMGs0M1oxZHJoUFF6SWFzdXF3SzMtcnRrRkE2SkdSVmxlRXJ3elBXaUh0X29xcFJHQWVfQmwwZmc?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxNMWtFcTBVdEpmeGloZDhHSUZRUmlKYUk3UEN1eXRLcS1MSHdHb2pDNFlPU0F2RU5OVERvd19EOWFTWWJWVjlzVG1BRlUzUDNDY2RtTlI0NWZiVFF5OUpUaVJPYXQ4RUpPREVzVzZHTFFyaGlrWWdOeldTRVN3dnhTdEluUmdLOHRBT1hyMjdScld2eWRYSmxHa09DM091SlM0OXRCT3Q5WFh4d2tMWWpNR1Zlakc4Ymk3MXotNXpiTzQtOG5qbzB0Q09R?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxPeGVMU3N1U2h3X1pTYWpESkhzMFpMTUdTdHpMU0JxSUQyLWFTWVVrQVNoMEd6VmZscjMyS3RrLUFNYXB6Q3VIQWxTUTRsRnl5U1ZPeFdCWWJneWsxa2V6a3UtYlpQRE93ekhzWmM4Mkk3TkpNTkJ1d2NIZm5vdFROMW9Ha2w2UFJtWVpyNjZBRGdXam1wN2NONWNXdUY0VEhwdHhDRzBHZEsyTkw0dFBNM2pYcHVGbGNRbDFHRnh0LWY1MDVKQWlmS0hiQXgtZw?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNbHd6ck5QMXNUS2R2ZldzaHBLOU1Ubng2R01wQmV2Tm5hdjkyRkdXcnZOQzFtZ1RJNDk5Vlo5NEJmMlVqMmp1YkYtSkpIdVpmdUt6YzZrOEdIU2h6RW1KTHAwVm4tbDVQel9lMmFSaU1hSWFFRGZtWklDbXFzeWt3ejM0cDg3c3JpRFFmRV9nT1BROHhzSTlQOWZqbjhwdTNQNkhRXw?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNSFJiYWZacGdmYkJCdlE0SllyeHEwMFNTRU1fR1VVM3NWU3dHZnRBOGpfYm1HTzF5aDA1Q3lYNVN3RWVaSURCa21MNm1HVkU0cy1GMi1PWllZUGNVT2NFLW5ocWtBUmpUT0J4Wk1DV2VES0RNOTZWZmtLdWdaT0p4ZkMzQm5zVjh3c3NtUzhrQmxGdEdvbE4tdExjSEpaZlRXclNrcHlBQ0FtbmxtZE5mdl9ycWZUQk1EX1NMdTQ0ektyVDdsWVE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
