# Validation and release acceptance

**Status:** Current repository source is **v6.7**, build `OUTSIZEDALPHA-SWING-DATA-v3.7`. The intraday repair was validated on **2 December 2026** using native TradingView compilation/runtime and independent code review. The repository preserves its eight-line MPL/attribution header above the exact delivered calculation body.

**No claims of automated end-to-end signal validation, feed parity, cross-venue numerical accuracy or investment performance are made.**

## Observed v6.7 checks

The delivered calculation body is 2,189 lines with SHA-256 `bc5b7603d0f4db77887ebed93f4b0e0f3b21615443a19891c7d59a41454860b6`. Excluding the repository's eight comment-only licence/attribution lines reproduces that body exactly. Runtime diagnostics used temporary instrumented copies; no diagnostic plots are included in the released source.

| Check | Observed result |
| --- | --- |
| Final delivered body, native Pine compiler | **0 errors, 0 warnings** |
| Independent source review | Full original, primary fix and final Per-block follow-up reviewed; no blocking defects |
| Controlled duplicate-request budget, GOOG 1h | Original two-bar allocation produced **0/40** valid historical sessions; equal 100,000-bar allocations produced **40/40** |
| Original eight-element request tuple, APP; sparse ONT source | Failure/repair reproduced on APP; ONT supplied **40/40** valid sessions with sparse trading intervals accepted |
| ONT 1h, cumulative mode | Daily engine aligned; RVOL **n=21**, participation **n=252**, affected basic session readings populated |
| GOOG 1h and 1m with five-minute historical sampling | RVOL **n=21** and participation **n=252** populated |
| ONT 1h with one-minute historical sampling | RVOL and participation populated |
| APP 1h, participation lookback 756 | RVOL **n=21**, participation **n=756**, no missing historical intrabar days or cumulative-volume mismatches |
| Deliberately unavailable historical engine | Basic session readings remained available; historical RVOL and participation correctly unavailable |
| Final Per-block follow-up, GOOG 1h | Finite **0.632870x** RVOL with **21** matched sessions |
| Exact 65-minute engine, final body, APP and lookback 756 | Engine/context **3,900 seconds**, last-bar flag **1**, RVOL **n=21**, participation **n=756**, aligned engine and no missing days or volume mismatches |
| Original/repaired-candidate GOOG 1D, 1W and 1M | Six full-script executions succeeded; stable range, VaR, ES1 and historical sample counts matched exactly |
| Weekly source reconciliation | Two additional executions confirmed turnover matched each supplied native volume snapshot with zero arithmetic error |

### Exact 65-minute test and its limit

The connector rejects a 65-minute carrier-chart interval. An instrumented copy removed only the table renderer, set `indicator(timeframe='65', timeframe_gaps=false)`, and exposed diagnostic plots. A 4h carrier exposed the latest intrinsic 65-minute bar; both the engine's main timeframe and context returned 3,900 seconds and its last-bar flag was 1. This validates the **actual 65-minute calculation engine**, not the rendered 65-minute chart UI.

At that final APP snapshot, cumulative RVOL difference was **−67.3199115%**, float turnover **0.6372911%**, day-range position **27.3125%**, directional efficiency **−51.3125%**, and VWAP distance **−0.2886034%**. These are timestamp-dependent diagnostic readings, not fixed acceptance targets for a later live run.

### Daily, weekly and monthly regression limits

| Stable output | 1D | 1W | 1M |
| --- | ---: | ---: | ---: |
| ADR/range % | 3.7178852488 | 7.4402298431 | 16.2575519709 |
| Selected VaR % | −5.0704739414 | −9.8442309541 | −17.6461736974 |
| ES1 % | −8.0900642803 | −10.7955969057 | −18.0116327899 |
| RVOL sample | 21 | 21 | 21 |
| Participation sample | 252 | 252 | 152 |

Independent weekly requests supplied different native volume snapshots (approximately **86.72 million** and **131.47 million** shares); the discrepancy reversed between original and repaired versions on a second paired run. Requested volume equalled native chart volume in each run, and float turnover equalled `100 × volume / float` exactly. These checks establish unchanged arithmetic for the supplied data, not numerical equality of volume-sensitive readings across differing feed snapshots.

The D/W/M paired runs preceded the final optional Per-block follow-up. That follow-up was independently reviewed and natively exercised; it preserves cumulative-mode calculations and is algebraically equivalent at the close for valid source arrays. The exact final body also passed the 65-minute test above.

The supplied screenshots used an indicative feed. Feed entitlements, subscription history limits, sparse source data and developing bars still affect availability and current values. No saved TradingView indicator was updated or published during these tests.

## Native Pine acceptance checklist

The observed checks above do not certify every procedure below. This broader checklist remains for **manual TradingView acceptance**, especially rendered table controls, additional venues and boundary cases.

- [ ] Paste the complete `OutsizedAlpha_Swing_Data_v6_7_Intraday_Fix.pine` source and **compile**. Capture exact errors if any.
- [ ] Check 1D US equity with a long history, standard candles, regular session; inspect Market Cap, Float %, Float Turnover, ADR%, ATR%, VaR, VaR 5%, ES 1%, ES 5%, RVOL@Time and VWAP%.
- [ ] Ensure **Table Preset → Custom** makes each corresponding Display tick box change only its own row; no blank gaps.
- [ ] Check **Compact** yields its fixed 15-row content and greys out row controls. Check **Full Research** yields all 40 rows and disables individual controls.
- [ ] Confirm the blue **OA SWING DATA** header, slate-grey cells, thin border, bold white normal text, and existing green/red/yellow conditional readings appear as expected.
- [ ] Confirm all **nine table positions** and five text sizes; the new default is **Small**, and 40 large-font rows can exceed the chart height.
- [ ] Change **Header Background Colour, Body Background Colour, Body Text Colour, Positive/Negative/Warning Highlight Colour, Outer Border Colour** and confirm these are display-only.
- [ ] Confirm **Top Spacer Above Table** is off by default and enabling it adds space above the blue header.
- [ ] Change table colours and alignment; confirm no unintended signal changes.
- [ ] Compare the same symbol's daily table with a 60-minute chart during regular trading. On the 60-minute chart, metrics intended as the **daily mirror** should use daily sessions, not one-hour sessions.
- [ ] Check 2D, W and M charts: risk sample periods and regular-session VWAP anchors should follow the chart period, not the daily clock.
- [ ] Compare a stock with missing float data, an ETF and a newly listed security. Unavailable data should show **N/A/—**, not fictitious 0% float or a spurious RS percentile.
- [ ] Check **Float %** using a trustworthy contemporaneous share-count report and examine any disagreement.
- [ ] Check the selected historical VaR and 5% VaR against an **independently calculated** sample of prior completed returns; confirm the current candle is not included.
- [ ] Independently recompute **both** tail means: the worst `ceil(0.01 × n)` completed returns for ES1 and worst `ceil(0.05 × n)` for ES5; confirm neither becomes a dash when VaR has sufficient valid data.
- [ ] Verify **Compact shows ES1 by default**, **Custom can toggle ES1 and ES5 independently**, and Full Research shows both.
- [ ] Run RVOL@Time intraday and after the close; inspect historical sample `n`, rejected sessions and whether a full-day value is being compared with a same-time historical value.
- [ ] Check 15-minute opening suppression and daily projected share/dollar volume against the stated historical completion fractions.
- [ ] Check Distance from VWAP against the chart's **regular-hours, HLC3, one-minute, session-anchored VWAP**; investigate source-feed discrepancies rather than forcing equality.
- [ ] Check Days to Liquidate shows **Enter position shares** at zero and recomputes when a realistic share position and ADV participation limit are entered.
- [ ] Check that missing `request.seed()` calibration returns **N/A** rather than an assumed RS 99.

## Boundary cases

Test an IPO with less history than the configured lookback, a thinly traded symbol that may lack one-minute data near the open/close, a holiday-shortened week, a chart with long missing historical intervals, and a current period that is still developing.

Check the case of zero high−low range; the indicator should show unavailable efficiency/position metrics rather than divide by zero. Check negligible float turnover before interpreting the price-response ratio.

## Future automation

Automated tests would benefit from an independently reproducible OHLCV dataset with matching exchange session/timestamp and financial-float snapshots. A Python fixture for VaR/ES maths is insufficient to verify `request.security_lower_tf`, nested request context, or live TradingView bar-finalisation behaviour.

**Do not mark a check as passed until it has actually been observed.** Log symbol, exchange, session type, timestamp, timeframe, TradingView subscription/data source, settings and expected versus observed output in each issue.
