# META Intelligence Report

- ticker: **META**
- Report as_of: **2026-12-01**
- Market data as_of: **2026-12-01**
- Quant sources: https://finance.yahoo.com/quote/META/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/META/key-statistics/
- AI analysis snapshot as_of: **2026-12-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-02T20:04:51.409112+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 9, 'ai': 7, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261201T140841Z-f5e3bf44/META** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 12 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 20.0%; oldest publication 2026-11-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 647.9700 |
| Return 1D (%) | 2.2890 |
| Return 1W (%) | 9.8589 |
| Return 1M (%) | 5.3627 |
| Return YTD (%) | -1.5834 |
| Return 1Y (%) | 1.4508 |
| Annualized volatility (%) | 42.7301 |
| Beta vs SPY | 1.3995 |
| Max drawdown (%) | -28.7332 |
| Sharpe (rf=0) | 0.2452 |
| Downside deviation (rf=0, %) | 28.3276 |
| Sortino (rf=0) | 0.3699 |
| Historical VaR 95% (1D, %) | 3.8949 |
| Historical ES 95% (1D, %) | 5.8049 |
| Correlation vs SPY | 0.4918 |
| Tracking error vs SPY (%) | 37.6853 |
| P/E (trailing) | 21.97 |
| P/B | 6.04 |
| EV/EBITDA | 14.53 |
| Revenue growth (%) | 26.10 |
| Forward P/E (estimate) | 18.05 |
| Gross margin (%) | 81.03 |
| Operating margin (%) | 37.78 |
| Return on equity (%) | 32.26 |
| Free cash flow yield (%) | 1.02 |
| MA50 | 668.8386 |
| Close vs MA50 (%) | -3.1201 |
| MA200 | 626.6437 |
| Close vs MA200 (%) | 3.4033 |
| RSI (14, Wilder) | 54.7379 |
| MACD (12,26) | -8.7953 |
| MACD signal (9) | -14.9040 |
| MACD histogram | 6.1087 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'META': 293, 'SPY': 293}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 647.9700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.2890 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 9.8589 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 5.3627 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -1.5834 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 1.4508 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 42.7301 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 28.3276 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3699 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.8949 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8049 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4918 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 37.6853 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3995 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.7332 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2452 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.0490 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 81.0340 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7770 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 32.2640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.0236 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 21.9686 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 54.7379 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 6.1087 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -3.1201 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 3.4033 -> Slightly above the moving-average trend level.

## TAILWINDS

### Meta Stock Climbs: What's Going On? - Meta Platforms (NASDAQ:META)
- Summary: Meta Stock Climbs: What's Going On? - Meta Platforms (NASDAQ:META)
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNbjFJTkRlT3l6WjFMc3hyNWNISGpoemg3S0FROWtKRnU3ck5YY2hTSzRQdnVVTnpabVR4M3d4NEdoVXMtdmdJU0ZkYk45cVBKdjNfSkpXX3VFQjhiZ3dtNVFYOVBtS2xJWFk4OHNxaXNnUWx5Vnh6WVZCUkhnSUx1eWo2UVJjdlMzR2d1R1pmRVJvM0tCNnJ0ZA?oc=5>

### Meta Platforms stock rating upgraded by Scotiabank on improved AI risk/reward
- Summary: Meta Platforms stock rating upgraded by Scotiabank on improved AI risk/reward
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxOenRfc01SYldsWWNDUG04dFQ1dWtiek1MeWlDVVJFX1JVVjJTQmR6X1JaTV9JOFhad0hraF9fTjNmR1BQUWRFbkU3YS02cENIZzdkeFhnWUlCZTdBNmp6SFpqUzM3TzEwVnBUNE9vMGZOWElHLWpmakhtVmx4clBtSWFDSjFLT1pDdzkyN1p1QUdyNWNodWFHejBkZ3FCaW5MU2xVLWV1ZzNQOWtIUVdPQlVDN3RyaDlvanlpZjFPMkc5cGM0bU03N3BxZmlVQ1JVR3c?oc=5>

### Meta Platforms (NASDAQ:META) Stock Jumps 2.3% Following Analyst Upgrade
- Summary: Meta Platforms (NASDAQ:META) Stock Jumps 2.3% Following Analyst Upgrade
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQZHhDYnFkR0lHN1hacWQyUFZVWGkzeXpObFRvNWI1ekVzNDlpazR0Y1hHMDNaOWRRWGZ1OE1fVVJQWWtIMEdVOWhSZXk3cE9ONDJuTUlVaGtIT2luZUw2WHo4NE5YalBULU1iUFJ4ZmRfZ0JxelphUkRnV1ZjbDVVaG1GUTYxby01OUYxRjA2SnJBNEVmMUE4VnJpLVNGUjU5bnpibGlPUE41dDZzbHlaVmRIOXFXVko4WFBXUld4RGZ2NXVZSkE?oc=5>

### Meta Stocks Gain 2.05% as Scotiabank Upgrade Lifts Target to $750
- Summary: Meta Stocks Gain 2.05% as Scotiabank Upgrade Lifts Target to $750
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxNeXp2cDlfNGxEMm94SktDanJ0UUhCOFd3UlNCUG13NnByVWJqTGs5N242dHUxXy1aR3JmNFBTQWxpUUxFWDNXQV9QUDBmS3FSX0Y5YzNldC14dG5WNmt0aU9PS2M0VFlKbXpmcW52cTlzLTJlU3o2aDFPMVloNU5GaC1UVTZuczNLaUpScGRtNk9zQlJYT25Qb3F4Ni1YT3FlQkw0UlJEOEVGcWs1Z2xvOVRQYjJ5OHY2eThSbXR2TEw?oc=5>

### Meta Platforms (NASDAQ:META) Stock Ticks Up Pre-Market Today on Scotiabank's Upgrade and Fast Muse AI Adoption
- Summary: Meta Platforms (NASDAQ:META) Stock Ticks Up Pre-Market Today on Scotiabank's Upgrade and Fast Muse AI Adoption
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxQVnhzOERJQXRpZFIzZEwxdElmQW9adUtseEZmaHRva3M3bEp1b25PN3lfTjZIc0lzcTRrUWUtRGRSbE1CbTNuQkNGZXlpbE1Ea3ZSVy1pOGdzdFlhZGdTdWxEQTFlSEJVcDNXWW41dlE3Z1lrUWxJakQ0dnRRVy1rYWhKODhmUkdkYjFDOUZHZ21reWJqZU90VkhKLXZUbjIzYUl5V1ZBbFFsTl9OcEppODFkODg1SjNhSEtWNFkyUGF2ZVJ5Z3dJaktjVjhLYU9QMzRqdjNhWDg4eHRyZmc?oc=5>

### Meta: The AI Opportunity Wall Street Misses (NASDAQ:META)
- Summary: Meta highlights AI opportunities.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxON1A5dGdjQXhUWkEyY1M4RG1iU202ME1NcTZlalJGa3BLNzdMQVNUbDZEQjNiYTFzdXJ4OVJTbzZIRldUY0xFQUwyeUgzR2ZaNUFVNzcyT1g1Ym9fWnloSUNLZGtLSDdaZERDS0R1UkE0NkpialJ3cW50Tk9MbTVwWWE5VzF3TnE0NjFn?oc=5>

### Meta Platforms Stocks Edge Higher as EU Makes Content-Reporting Pledges Binding
- Summary: Meta shares rise after EU content-reporting pledges.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxONUZNNE9lNXRoSjBBRzFyTFF5bFJGNVZZaEdqUkozNFBzRUk4a3p3TzNHeVE3WGM1R1BUVU02ZTZrb1VoZW9KZUtWNzQ0cjN5SjR4TjM3NDFsNlREVjg4LUc2amwxREd4VnJKS3lHWjcyS1JRWWZwYy1BbjZxbzZTZXhFSzJjYjRodHdfd3BpZDIzWWpFTmFRb0luRWxkV0llUndWVVlVMXdPajFSWndla1hBdVJRWFo1b3M0cTk4Smw3MHJraEpOV09TVndsUkVSeDBrRkRB?oc=5>

## HEADWINDS

### Meta Stock Dips: What's Going On? - Meta Platforms (NASDAQ:META)
- Summary: Meta shares fall, market reaction.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxONG1USC01dW5MV05MYS0tLU45d2lZeUJBc0Z1LWVxSHBtMk9SUEhvN2I0WDBBMG90bWpFQ1dNbmlKUWxzN2xoTnZaa2dMakRsZkxVZWRxdXdmT3pfRXpDUUtQSHFUdXFZQnhDNjNtYUxCa3UwRlRRZ3F6cGZMdVN2bXlUbTVuaTUwWFhuMk9tcE1rcGFVYkE?oc=5>

### Meta stock: Scotiabank says AI risk-reward has flipped
- Summary: Scotiabank warns AI risk-reward flipped.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxOVTM1QzZ4SDZaNkhXdk9kd0R5blRNQVhScVp1c3lGclB1b09TTWNlN1lQellCWXlPZVRRaHNpN05IN05lTWlCRGFtdFpDajViZkdLYmtNMmo4ZmFueGlySFFaMmRJUG9GSm9iY3BxZmZMbXlwT292eFRIZ2dSM0k1ZGY4QUZjRGlldVdpMU54eVBYUzg4WVpPVVVoRVdvc2VoMmVKUjRZck9iTHI1bHc?oc=5>

## CATALYSTS

### Meta Has Shed 4% Year-to-Date: Multiple Analysts Predict 50% Gains Within 12 Months
- Summary: Meta Has Shed 4% Year-to-Date: Multiple Analysts Predict 50% Gains Within 12 Months
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxPTjhWX20tdW5Rb0lhR3NWZEdnbWU2T1Y5d1oybTJ4RmRRUWpMTmNxbTJVREMyUmpZTHBvVDlOWjU2WlFKRmdDQXlNZE9IcURiVFJFZHZIS1FyRUJtRWx4QjE5djd3TFQxWXlLdU1uWkJqc1Y1ODh2VUpxOE80QThlQ1NCc2J5ZkMzMTN6TlhLdjFaaTF4NHAxZG5WVlNmTE9SakZ3RmVhOU9fdzFVRHJ2aGpQVjBudXROUDA3MGFEbG5tdw?oc=5>

### Meta Platforms, Inc. $META Stock Sold by Diversify Advisory Services LLC
- Summary: Meta Platforms, Inc. $META Stock Sold by Diversify Advisory Services LLC
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxOcmp2NHV0R19LcEN0REFYOXBQUUNWdDhpYjdzUmxJWkVTS2VIMjVJQnJhYWlCalBXM3E1cF90VS02ZXF4QXZYazFRSTNJdmZDMjJTeDVJNmpnaEJQd3AxOFpkcEhtVHBfbjZVd1hyQUdyaXV2Y29tVkhlSlZJdnZISkZYR3FpbmZpMWQzWlBscDExZDdMNVloV2NzLXVYZS0wWWNzTG1OSjRCMmNPUHRXTDdIa3NkTVBwUzFzWDBCXzRZNHN5eU1rcmR3?oc=5>

### Meta Platforms, Inc. $META Stock Purchased by Coastal Bridge Advisors LLC
- Summary: Meta Platforms, Inc. $META Stock Purchased by Coastal Bridge Advisors LLC
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxNN1A5LXp4dmRMSl92NWpfdEJPOFk3dFA0cG5fN1k1aWNpclJ5S2VISWJBWTRhRzYzOHdCcWIxdldSQ05xd0ZfVmFjdnp0SW5JRmpwSHl6dWRxREhHYkp5THBhcS05YUxvNDItQ0d2djdHWHlIdEUtUlJVbkdyR3ZYVUMwa2tuaEs4MW9Uc3BwTXNqcEItdEdEU3dGRmZDbGdEVmZFNjlpU3RlRXRXYWtnOERZYlJYQ1IzNjZyZ2k4UTFzYS1IUjZyMXcyVQ?oc=5>

### Meta Platforms, Inc. $META Stock: Groupama Asset Managment Reduces Position
- Summary: Meta Platforms, Inc. $META Stock: Groupama Asset Managment Reduces Position
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxOcThwTWZyNHROeHZDVTdBdzF3Sk5DZVJiWW4xN0ltajNOUnhpVUhBVFhxd3Zwa2V4cUxRekRKZGlINmxxWGxVRDRudkNsREVUcV9JVXJiX0RNZF9yX1JJa0JiM2hsN1AzMEItVVhPUEswTXNtVUllRW1tUUJpeXY3MHlVNmozZnV0b2Qydk5mN3lQTkVYb1RzTE8xc1NoSDlwWXo4dDBqbUI5S2thUnlhTE5rWFItMnRTQUtvY1BNXzZUQzdSalRZRkpVYkg?oc=5>

### Analysts Offer Insights on Communication Services Companies: Meta Platforms (META) and Spotify (SPOT)
- Summary: Analyst coverage on Meta and Spotify.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgJBVV95cUxQbDluSGlUenAwUUlkU3FxMy1NNDR1MXZjVGlNWkpiOV9rck1NdHBWc3lrR0xfcERROGJLckRzaG5ibXBYQ0xhYldhSE8tOHJSMDhIYTNRWS1tMElUWm1NT1ZpbGR3c283Q296VEJlWjNPSWI5QmxCTUhUeUpsVlZBUXRGZjdHNHQxSlZrVlJ4VFJ3eXhRMEdfdUVYZ0Q2RzhxOFViSzhWY2NzaGRQdTFzV19OWmsyVnpNa2k5bmpsdjdnT3FGd08ydjBrZGRWalFZaFhpSTRHZnlCSEdXQm9xYVFKYTJ4WVZuemV0Z3NVcDh5OFdkZU85X0tPYjgzTmVrYWFlZkRROWxfR09OcEE?oc=5>

### Meta Platforms (NASDAQ:META) Stock Bumped Up to "Sector Outperform" by Scotiabank
- Summary: Scotiabank upgrades Meta to sector outperform.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxNbFlUVFY3dllzQzZ0ZVk1QWUzOWpZV3RldlQ3N3VaR2hTOUpLVXh6cHp0V1dxaExrdUUtTzEydlAxUjVwQkxySDlGN2U1RHd5TkxMaUpVQlk3NmIzdFFmU0JZbVgwLXliUUxzc2xINXlZVzdRSmNZbTZOdU84c1JEVmV1QlR0OXAzcW01Z3p2LThhQ0Vlck55aFNhR1dsanR5S2RHUmdmYmV5LWY0UGY5RzBIZ2Z3S0hEcmd5T2JfTGZ3S3NZNDRpLXJMWVBELXpxanlQSFVB?oc=5>

## RISKS

### Will Superintelligence Change Meta? Alexandr Wang’s AI Warning Explained for META Investors.
- Summary: AI warning suggests potential future changes to Meta’s operations.
- Date: 2026-11-30 | Impact: medium | Horizon: medium | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxNOWRuUkFscVZPblNnS1l4ME9ZUVNIZ2k5NWNGZkxkQm9ET05CR0d0RlI5WEZ0SzdNaWNKZGx2SGRKVUV4Vll4azJNZzJKRTNWeFloNzdZVGhXTVF4OGdxdkE1SDlpdE9IcWFnb2RwZ0RFdjdzUW1scTlTRXI5bmphOUw4SjdiS2xyaHh3aUhZR0hQWG4wb2tGT3NtdlBaUmJpcmhiR2xPOFQ5cVk?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **META** | **21.97** | **6.04** | **14.53** | **26.10** | **1,645,963,771,904.00 USD** | **1.45** |
| GOOGL | 15.18 | 5.46 | 19.36 | 24.70 | 3,597,962,051,584.00 USD | -4.49 |
| SNAP | N/A | 4.46 | 61.31 | 14.30 | 10,001,196,032.00 USD | -22.25 |
| PINS | 86.12 | 3.97 | 40.31 | 11.90 | 12,347,624,448.00 USD | -20.68 |

Peers fetched as_of: 2026-12-01; META reuses existing data (market data as_of: 2026-12-01); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-01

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
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxOenRfc01SYldsWWNDUG04dFQ1dWtiek1MeWlDVVJFX1JVVjJTQmR6X1JaTV9JOFhad0hraF9fTjNmR1BQUWRFbkU3YS02cENIZzdkeFhnWUlCZTdBNmp6SFpqUzM3TzEwVnBUNE9vMGZOWElHLWpmakhtVmx4clBtSWFDSjFLT1pDdzkyN1p1QUdyNWNodWFHejBkZ3FCaW5MU2xVLWV1ZzNQOWtIUVdPQlVDN3RyaDlvanlpZjFPMkc5cGM0bU03N3BxZmlVQ1JVR3c?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQZHhDYnFkR0lHN1hacWQyUFZVWGkzeXpObFRvNWI1ekVzNDlpazR0Y1hHMDNaOWRRWGZ1OE1fVVJQWWtIMEdVOWhSZXk3cE9ONDJuTUlVaGtIT2luZUw2WHo4NE5YalBULU1iUFJ4ZmRfZ0JxelphUkRnV1ZjbDVVaG1GUTYxby01OUYxRjA2SnJBNEVmMUE4VnJpLVNGUjU5bnpibGlPUE41dDZzbHlaVmRIOXFXVko4WFBXUld4RGZ2NXVZSkE?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxNeXp2cDlfNGxEMm94SktDanJ0UUhCOFd3UlNCUG13NnByVWJqTGs5N242dHUxXy1aR3JmNFBTQWxpUUxFWDNXQV9QUDBmS3FSX0Y5YzNldC14dG5WNmt0aU9PS2M0VFlKbXpmcW52cTlzLTJlU3o2aDFPMVloNU5GaC1UVTZuczNLaUpScGRtNk9zQlJYT25Qb3F4Ni1YT3FlQkw0UlJEOEVGcWs1Z2xvOVRQYjJ5OHY2eThSbXR2TEw?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxQVnhzOERJQXRpZFIzZEwxdElmQW9adUtseEZmaHRva3M3bEp1b25PN3lfTjZIc0lzcTRrUWUtRGRSbE1CbTNuQkNGZXlpbE1Ea3ZSVy1pOGdzdFlhZGdTdWxEQTFlSEJVcDNXWW41dlE3Z1lrUWxJakQ0dnRRVy1rYWhKODhmUkdkYjFDOUZHZ21reWJqZU90VkhKLXZUbjIzYUl5V1ZBbFFsTl9OcEppODFkODg1SjNhSEtWNFkyUGF2ZVJ5Z3dJaktjVjhLYU9QMzRqdjNhWDg4eHRyZmc?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxON1A5dGdjQXhUWkEyY1M4RG1iU202ME1NcTZlalJGa3BLNzdMQVNUbDZEQjNiYTFzdXJ4OVJTbzZIRldUY0xFQUwyeUgzR2ZaNUFVNzcyT1g1Ym9fWnloSUNLZGtLSDdaZERDS0R1UkE0NkpialJ3cW50Tk9MbTVwWWE5VzF3TnE0NjFn?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxONUZNNE9lNXRoSjBBRzFyTFF5bFJGNVZZaEdqUkozNFBzRUk4a3p3TzNHeVE3WGM1R1BUVU02ZTZrb1VoZW9KZUtWNzQ0cjN5SjR4TjM3NDFsNlREVjg4LUc2amwxREd4VnJKS3lHWjcyS1JRWWZwYy1BbjZxbzZTZXhFSzJjYjRodHdfd3BpZDIzWWpFTmFRb0luRWxkV0llUndWVVlVMXdPajFSWndla1hBdVJRWFo1b3M0cTk4Smw3MHJraEpOV09TVndsUkVSeDBrRkRB?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxONG1USC01dW5MV05MYS0tLU45d2lZeUJBc0Z1LWVxSHBtMk9SUEhvN2I0WDBBMG90bWpFQ1dNbmlKUWxzN2xoTnZaa2dMakRsZkxVZWRxdXdmT3pfRXpDUUtQSHFUdXFZQnhDNjNtYUxCa3UwRlRRZ3F6cGZMdVN2bXlUbTVuaTUwWFhuMk9tcE1rcGFVYkE?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxOVTM1QzZ4SDZaNkhXdk9kd0R5blRNQVhScVp1c3lGclB1b09TTWNlN1lQellCWXlPZVRRaHNpN05IN05lTWlCRGFtdFpDajViZkdLYmtNMmo4ZmFueGlySFFaMmRJUG9GSm9iY3BxZmZMbXlwT292eFRIZ2dSM0k1ZGY4QUZjRGlldVdpMU54eVBYUzg4WVpPVVVoRVdvc2VoMmVKUjRZck9iTHI1bHc?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxPTjhWX20tdW5Rb0lhR3NWZEdnbWU2T1Y5d1oybTJ4RmRRUWpMTmNxbTJVREMyUmpZTHBvVDlOWjU2WlFKRmdDQXlNZE9IcURiVFJFZHZIS1FyRUJtRWx4QjE5djd3TFQxWXlLdU1uWkJqc1Y1ODh2VUpxOE80QThlQ1NCc2J5ZkMzMTN6TlhLdjFaaTF4NHAxZG5WVlNmTE9SakZ3RmVhOU9fdzFVRHJ2aGpQVjBudXROUDA3MGFEbG5tdw?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxOcmp2NHV0R19LcEN0REFYOXBQUUNWdDhpYjdzUmxJWkVTS2VIMjVJQnJhYWlCalBXM3E1cF90VS02ZXF4QXZYazFRSTNJdmZDMjJTeDVJNmpnaEJQd3AxOFpkcEhtVHBfbjZVd1hyQUdyaXV2Y29tVkhlSlZJdnZISkZYR3FpbmZpMWQzWlBscDExZDdMNVloV2NzLXVYZS0wWWNzTG1OSjRCMmNPUHRXTDdIa3NkTVBwUzFzWDBCXzRZNHN5eU1rcmR3?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxNN1A5LXp4dmRMSl92NWpfdEJPOFk3dFA0cG5fN1k1aWNpclJ5S2VISWJBWTRhRzYzOHdCcWIxdldSQ05xd0ZfVmFjdnp0SW5JRmpwSHl6dWRxREhHYkp5THBhcS05YUxvNDItQ0d2djdHWHlIdEUtUlJVbkdyR3ZYVUMwa2tuaEs4MW9Uc3BwTXNqcEItdEdEU3dGRmZDbGdEVmZFNjlpU3RlRXRXYWtnOERZYlJYQ1IzNjZyZ2k4UTFzYS1IUjZyMXcyVQ?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxOcThwTWZyNHROeHZDVTdBdzF3Sk5DZVJiWW4xN0ltajNOUnhpVUhBVFhxd3Zwa2V4cUxRekRKZGlINmxxWGxVRDRudkNsREVUcV9JVXJiX0RNZF9yX1JJa0JiM2hsN1AzMEItVVhPUEswTXNtVUllRW1tUUJpeXY3MHlVNmozZnV0b2Qydk5mN3lQTkVYb1RzTE8xc1NoSDlwWXo4dDBqbUI5S2thUnlhTE5rWFItMnRTQUtvY1BNXzZUQzdSalRZRkpVYkg?oc=5
- https://news.google.com/rss/articles/CBMijgJBVV95cUxQbDluSGlUenAwUUlkU3FxMy1NNDR1MXZjVGlNWkpiOV9rck1NdHBWc3lrR0xfcERROGJLckRzaG5ibXBYQ0xhYldhSE8tOHJSMDhIYTNRWS1tMElUWm1NT1ZpbGR3c283Q296VEJlWjNPSWI5QmxCTUhUeUpsVlZBUXRGZjdHNHQxSlZrVlJ4VFJ3eXhRMEdfdUVYZ0Q2RzhxOFViSzhWY2NzaGRQdTFzV19OWmsyVnpNa2k5bmpsdjdnT3FGd08ydjBrZGRWalFZaFhpSTRHZnlCSEdXQm9xYVFKYTJ4WVZuemV0Z3NVcDh5OFdkZU85X0tPYjgzTmVrYWFlZkRROWxfR09OcEE?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxNbFlUVFY3dllzQzZ0ZVk1QWUzOWpZV3RldlQ3N3VaR2hTOUpLVXh6cHp0V1dxaExrdUUtTzEydlAxUjVwQkxySDlGN2U1RHd5TkxMaUpVQlk3NmIzdFFmU0JZbVgwLXliUUxzc2xINXlZVzdRSmNZbTZOdU84c1JEVmV1QlR0OXAzcW01Z3p2LThhQ0Vlck55aFNhR1dsanR5S2RHUmdmYmV5LWY0UGY5RzBIZ2Z3S0hEcmd5T2JfTGZ3S3NZNDRpLXJMWVBELXpxanlQSFVB?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxNOWRuUkFscVZPblNnS1l4ME9ZUVNIZ2k5NWNGZkxkQm9ET05CR0d0RlI5WEZ0SzdNaWNKZGx2SGRKVUV4Vll4azJNZzJKRTNWeFloNzdZVGhXTVF4OGdxdkE1SDlpdE9IcWFnb2RwZ0RFdjdzUW1scTlTRXI5bmphOUw4SjdiS2xyaHh3aUhZR0hQWG4wb2tGT3NtdlBaUmJpcmhiR2xPOFQ5cVk?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
