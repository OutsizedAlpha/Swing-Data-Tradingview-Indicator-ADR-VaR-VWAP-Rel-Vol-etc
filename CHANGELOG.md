# Changelog

## v6.7 — 2 December 2026 (intraday daily-table and RVOL repair)

- Restored intraday cumulative RVOL and participation history by giving both identical lower-timeframe source requests the same **100,000-bar** allocation. The earlier two-bar request could truncate the nested daily engine's history.
- Aligned current daily statistics, regular-session OHLCV and the daily engine on intraday charts. Developing daily overrides are consumed only by the last-bar table; completed-return risk samples remain unchanged.
- Decoupled basic session metrics from historical-engine availability while retaining alignment and sample checks for history-dependent readings.
- Corrected optional Per-block RVOL so its current block fraction is measured on one intraday-feed basis and scaled to the daily cumulative volume. Cumulative mode is unchanged by this additional correction.
- Evaluated the daily up-volume sum on every bar to remove the existing compiler consistency warning without changing its formula.
- Preserved all input names/defaults, 40 row controls, v6.6 styling, percentage-only VWAP distance, historical sample floors and the higher-period calculation engine.
- Published one current source, `OutsizedAlpha_Swing_Data_v6_7_Intraday_Fix.pine`, with build `OUTSIZEDALPHA-SWING-DATA-v3.7`; retained the MPL-2.0 and upstream attribution header. The superseded v6.6 file remains in Git history.
- Native validation: zero compiler errors/warnings; intraday checks on ONT, APP and GOOG; an actual 65-minute calculation context; daily/weekly/monthly regressions; and independent code review. The 65-minute test did not inspect rendered UI, and differing weekly feed snapshots limit volume-sensitive numerical comparisons. See [validation results](./docs/VALIDATION.md).

## v6.6 — 22 October 2026 (user-approved table restyle)

- Restyled the Swing Data table to visually match OutsizedAlpha ADR Extension: **muted cobalt-blue header** (`#3F589D`), **opaque slate-grey body** (`#4E525C`), bold white text, and a thin light-grey outer frame.
- Added separately configurable positive green (`#3FE28C`), negative red (`#FF686D`) and warning yellow (`#FFD36B`) presentation colours. The existing metric-based colouring **conditions remain unchanged**.
- Added a blue **OA SWING DATA** header showing chart timeframe and selected table preset.
- Changed the table text size default to **Small**, disabled the optional top spacer by default, and updated the names of colour inputs to help avoid older saved colour settings overriding the redesigned defaults.
- Preserved **all 40 optional metric rows**, all nine table anchor positions, and Custom/Compact/Full Research behaviour.
- **No financial/statistical calculations, data requests, risk or Expected Shortfall formulas, VWAP definitions, or alert rules changed** relative to tested v6.5.
- User approved the v6.6 design for publication. Publication itself does not constitute independent cross-symbol native Pine validation.

## v6.5 — 22 October 2026 (previous calculation release)

- Added **1% Expected Shortfall** as a separately selectable table row, enabled by default and used in Compact instead of ES5.
- Preserved selectable **5% Expected Shortfall**, off by default in Custom; both appear in Full Research.
- Calculated ES1 and ES5 from **preceding completed returns** with the same sample conventions as their related historical VaR metrics.
- Daily, intraday daily-mirror and 2D+/weekly/monthly calculations now support both ES measures.
- With 252 returns, ES1 averages the worst **3** observations; ES5 the worst **13**. The discrete `ceil(alpha × n)` implementation is an empirical tail approximation.
- Total selectable table metrics increased from **39 to 40**.
- User confirmed both the 1% and 5% Expected Shortfall measurements work in TradingView. This does not independently certify numerical parity across all feeds and timeframes.

## v6.4 — 22 October 2026

- Repaired a Pine history-buffer issue: the Expected Shortfall helper is now called **on every bar**, so its parameter history is available when a completed-return tail calculation is requested.
- Preserved the existing risk and VWAP percentage conventions without introducing new price normalisers.

## v6.3 — initial public repository snapshot (21 October 2026)

- Imported the full OutsizedAlpha Swing Data Pine Script v6.3 source with **comment-only MPL-2.0 and upstream attribution header**.
- Switched to **Custom as the default table preset**, allowing 39 individual Display check boxes to control their respective rows. Compact and Full Research have explicitly disabled overrides; Compact retains a fixed 15-row layout.
- Added clear input tooltips for Directional Efficiency, float-turnover price response, separate 5% VaR, 5% Expected Shortfall, Source/Samples, estimated Days to Liquidate, VWAP percentage distance and range normalisation.
- Retained 9 table anchors, 5 text sizes, dense layout without hidden-row gaps, and existing mathematical calculations from the prior working engine.
- Retained the source's historical-float and same-time-volume proxy distinctions and effective sample-quality reporting.

### Earlier development represented in the imported source, not retroactive commits

**v6.2**
- Repaired scope of intraday-mirror projection counters and restored the required `tfDaily` table-context flag.
- Preserved prior indentation repair near VWAP/directional-efficiency assignments.

**v6.1**
- Corrected the indentation error that blocked the native Pine parser near one VWAP assignment.

**v6.0 extensive review**
- Introduced completed-return empirical VaR, 5% Expected Shortfall and an optional legacy stress heuristic.
- Added share-count reconciliation, historical seasonal volume projections, directional metrics and estimated liquidation days.
- Extended same-time historical scanning, RS calibration validation, and display presets.
- Preserved the percentage-only VWAP distance; no ATR/ADR multiple was added to it.

Development before this GitHub repository took place in separate exchanges. These entries document the imported source history; the repository **does not fabricate earlier Git commits or claim they were fully native-compiler-tested**.

## Planned improvements

Broader native TradingView UI and cross-feed validation beyond the recorded v6.7 checks; reproducible OHLCV/financial-data fixtures; efficiency profiling for large intrabar datasets; targeted corrections when supported by observed discrepancies.
