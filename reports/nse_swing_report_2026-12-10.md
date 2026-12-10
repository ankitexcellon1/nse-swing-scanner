# NSE Swing Scanner Report

Report date: 2026-12-10
Run time: 2026-12-10 09:41 IST
Universe intended: Nifty 50
Universe source: Fallback test universe; official Nifty 50 CSV fetch failed: Remote end closed connection without response
Stocks verified: 10
Market condition: Selective swing environment
Data confidence: Medium
Report status: Technical MVP / Data-limited

## Benchmark Context
- Nifty close: 25955.5
- Nifty return: -0.03%
- Nifty EMA20: 25493.5
- Nifty EMA50: 24709.16
- Note: Market condition is based only on Nifty price/EMA context. Breadth and sector data are not included in this MVP.

## Scan Funnel
- Stocks with verified OHLC: 10
- Stocks with computed EMA/RSI/ATR: 10
- Passed technical filter: 8
- Passed momentum filter: 3
- Passed volume filter: 0
- Passed relative strength filter: 3
- Passed risk-reward filter: 3
- Final qualified candidates: 0

## Executive Summary
No clean qualified swing-trading candidate found today under the defined MVP rules.
The system did not force recommendations. Watchlist names are not buy calls.

## Final Qualified Candidates

No clean qualified swing-trading candidate found today under the defined rules.

## Watchlist / Manual Review Only

### ICICI Bank (ICICIBANK.NS)
- Score: 65/100
- Close: 1670.0
- Setup type: Trend watchlist / below resistance
- RSI14: 58.05
- Volume vs AvgVol20: 1131447 vs 13872539
- Relative strength vs Nifty: 0.31%
- Nearest support: 1563.1
- Nearest resistance: 1685.1
- Stop-loss: 1609.3
- Target 1: 1685.1
- Risk-reward: 0.25

Pass/Fail:
- Technical pass: Yes
- Momentum pass: Yes
- Volume pass: No
- Relative strength pass: Yes
- Not overextended: Yes
- Risk-reward pass: No

Why not a final candidate:
- Volume failed: volume is not above 1.5x 20-day average volume.
- Risk-reward failed: setup does not offer minimum 1:2 risk-reward.

IQ200 Red-Team Review:
- Main objection: volume confirmation is weak, so breakout/follow-through may fail.
- Trade-plan concern: target versus stop-loss does not justify the risk.
- Avoid entry if the stock opens with a large gap-up, fails near resistance, or market direction turns weak.

### HDFC Bank (HDFCBANK.NS)
- Score: 50/100
- Close: 863.85
- Setup type: Trend watchlist / below resistance
- RSI14: 63.62
- Volume vs AvgVol20: 4008333 vs 33968788
- Relative strength vs Nifty: -0.28%
- Nearest support: 798.0
- Nearest resistance: 877.95
- Stop-loss: 833.11
- Target 1: 877.95
- Risk-reward: 0.46

Pass/Fail:
- Technical pass: Yes
- Momentum pass: Yes
- Volume pass: No
- Relative strength pass: No
- Not overextended: Yes
- Risk-reward pass: No

Why not a final candidate:
- Volume failed: volume is not above 1.5x 20-day average volume.
- Relative strength failed: stock did not outperform Nifty.
- Risk-reward failed: setup does not offer minimum 1:2 risk-reward.

IQ200 Red-Team Review:
- Main objection: volume confirmation is weak, so breakout/follow-through may fail.
- Relative strength concern: the stock is not clearly outperforming Nifty.
- Trade-plan concern: target versus stop-loss does not justify the risk.
- Avoid entry if the stock opens with a large gap-up, fails near resistance, or market direction turns weak.

### Larsen & Toubro (LT.NS)
- Score: 50/100
- Close: 4131.3
- Setup type: Trend watchlist / below resistance
- RSI14: 42.24
- Volume vs AvgVol20: 114301 vs 1583961
- Relative strength vs Nifty: -0.12%
- Nearest support: 4091.1
- Nearest resistance: 4259.0
- Stop-loss: 4091.1
- Target 1: 4259.0
- Risk-reward: 3.18

Pass/Fail:
- Technical pass: Yes
- Momentum pass: No
- Volume pass: No
- Relative strength pass: No
- Not overextended: Yes
- Risk-reward pass: Yes

Why not a final candidate:
- Momentum failed: RSI is outside preferred 55-70 range.
- Volume failed: volume is not above 1.5x 20-day average volume.
- Relative strength failed: stock did not outperform Nifty.

IQ200 Red-Team Review:
- Main objection: volume confirmation is weak, so breakout/follow-through may fail.
- Momentum caution: RSI is not strong enough for a clean swing setup.
- Relative strength concern: the stock is not clearly outperforming Nifty.
- Avoid entry if the stock opens with a large gap-up, fails near resistance, or market direction turns weak.

### State Bank of India (SBIN.NS)
- Score: 50/100
- Close: 1137.8
- Setup type: Trend watchlist / below resistance
- RSI14: 45.1
- Volume vs AvgVol20: 1812945 vs 14177557
- Relative strength vs Nifty: 0.5%
- Nearest support: 1052.85
- Nearest resistance: 1181.6
- Stop-loss: 1099.9
- Target 1: 1181.6
- Risk-reward: 1.16

Pass/Fail:
- Technical pass: Yes
- Momentum pass: No
- Volume pass: No
- Relative strength pass: Yes
- Not overextended: Yes
- Risk-reward pass: No

Why not a final candidate:
- Momentum failed: RSI is outside preferred 55-70 range.
- Volume failed: volume is not above 1.5x 20-day average volume.
- Risk-reward failed: setup does not offer minimum 1:2 risk-reward.

IQ200 Red-Team Review:
- Main objection: volume confirmation is weak, so breakout/follow-through may fail.
- Momentum caution: RSI is not strong enough for a clean swing setup.
- Trade-plan concern: target versus stop-loss does not justify the risk.
- Avoid entry if the stock opens with a large gap-up, fails near resistance, or market direction turns weak.

### ITC (ITC.NS)
- Score: 50/100
- Close: 300.75
- Setup type: Trend watchlist / below resistance
- RSI14: 49.71
- Volume vs AvgVol20: 1012216 vs 18648262
- Relative strength vs Nifty: 0.11%
- Nearest support: 280.65
- Nearest resistance: 313.05
- Stop-loss: 292.33
- Target 1: 313.05
- Risk-reward: 1.46

Pass/Fail:
- Technical pass: Yes
- Momentum pass: No
- Volume pass: No
- Relative strength pass: Yes
- Not overextended: Yes
- Risk-reward pass: No

Why not a final candidate:
- Momentum failed: RSI is outside preferred 55-70 range.
- Volume failed: volume is not above 1.5x 20-day average volume.
- Risk-reward failed: setup does not offer minimum 1:2 risk-reward.

IQ200 Red-Team Review:
- Main objection: volume confirmation is weak, so breakout/follow-through may fail.
- Momentum caution: RSI is not strong enough for a clean swing setup.
- Trade-plan concern: target versus stop-loss does not justify the risk.
- Avoid entry if the stock opens with a large gap-up, fails near resistance, or market direction turns weak.

### Axis Bank (AXISBANK.NS)
- Score: 50/100
- Close: 1419.7
- Setup type: Trend watchlist / below resistance
- RSI14: 59.19
- Volume vs AvgVol20: 386062 vs 8026449
- Relative strength vs Nifty: -0.48%
- Nearest support: 1295.2
- Nearest resistance: 1462.7
- Stop-loss: 1361.3
- Target 1: 1462.7
- Risk-reward: 0.74

Pass/Fail:
- Technical pass: Yes
- Momentum pass: Yes
- Volume pass: No
- Relative strength pass: No
- Not overextended: Yes
- Risk-reward pass: No

Why not a final candidate:
- Volume failed: volume is not above 1.5x 20-day average volume.
- Relative strength failed: stock did not outperform Nifty.
- Risk-reward failed: setup does not offer minimum 1:2 risk-reward.

IQ200 Red-Team Review:
- Main objection: volume confirmation is weak, so breakout/follow-through may fail.
- Relative strength concern: the stock is not clearly outperforming Nifty.
- Trade-plan concern: target versus stop-loss does not justify the risk.
- Avoid entry if the stock opens with a large gap-up, fails near resistance, or market direction turns weak.

## Rejected Stocks
- Tata Consultancy Services (TCS.NS): Score 35/100. Momentum failed: RSI is outside preferred 55-70 range.; Volume failed: volume is not above 1.5x 20-day average volume.; Relative strength failed: stock did not outperform Nifty.; Risk-reward failed: setup does not offer minimum 1:2 risk-reward.
- Infosys (INFY.NS): Score 35/100. Momentum failed: RSI is outside preferred 55-70 range.; Volume failed: volume is not above 1.5x 20-day average volume.; Relative strength failed: stock did not outperform Nifty.; Risk-reward failed: setup does not offer minimum 1:2 risk-reward.
- Bharti Airtel (BHARTIARTL.NS): Score 25/100. Technical trend failed: price/EMA structure is not clean.; Momentum failed: RSI is outside preferred 55-70 range.; Volume failed: volume is not above 1.5x 20-day average volume.; Relative strength failed: stock did not outperform Nifty.
- Reliance Industries (RELIANCE.NS): Score 15/100. Technical trend failed: price/EMA structure is not clean.; Momentum failed: RSI is outside preferred 55-70 range.; Volume failed: volume is not above 1.5x 20-day average volume.; Relative strength failed: stock did not outperform Nifty.

## Full Scan Table

| Symbol | Close | Score | Tech | RSI | Vol | RS vs Nifty | RR | Qualified |
|---|---:|---:|---|---|---|---:|---:|---|
| ICICIBANK.NS | 1670.0 | 65 | Yes | Yes | No | 0.31% | 0.25 | No |
| HDFCBANK.NS | 863.85 | 50 | Yes | Yes | No | -0.28% | 0.46 | No |
| LT.NS | 4131.3 | 50 | Yes | No | No | -0.12% | 3.18 | No |
| SBIN.NS | 1137.8 | 50 | Yes | No | No | 0.5% | 1.16 | No |
| ITC.NS | 300.75 | 50 | Yes | No | No | 0.11% | 1.46 | No |
| AXISBANK.NS | 1419.7 | 50 | Yes | Yes | No | -0.48% | 0.74 | No |
| TCS.NS | 2672.7 | 35 | Yes | No | No | -0.72% | 0.52 | No |
| INFY.NS | 1233.1 | 35 | Yes | No | No | -1.54% | 0.49 | No |
| BHARTIARTL.NS | 2028.9 | 25 | No | No | No | -0.21% | 9.54 | No |
| RELIANCE.NS | 1314.1 | 15 | No | No | No | -0.79% | 5.47 | No |

## Data Limitations
- This MVP uses free public data through yfinance.
- Delivery percentage, official NSE bhavcopy, fundamentals, sector trend, market breadth, and news checks are not included yet.
- Relative strength is based only on one-day stock return versus one-day Nifty return.
- Support/resistance is approximated using the previous 20 trading days.
- Use this report for research only.

This is a swing-trading research shortlist, not a guaranteed buy/sell recommendation. Use manual confirmation, position sizing, and stop-loss discipline before taking any trade.