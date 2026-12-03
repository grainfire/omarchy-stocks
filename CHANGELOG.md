# Changelog

All notable changes to this plugin are documented here.

## [Unreleased]

### Added

- Bar (OHLC) chart style for the detail chart, toggled with the `Line`/`Bars` chip or `b`, saved in state.
- Market cap in the detail stats table, from Yahoo's crumb-free fundamentals timeseries, converted to the display currency when a rate is available.
- Hollow candle chart style: colour is close vs previous close, the body is hollow when close ≥ open and filled otherwise. The style chip and `b` cycle Line → Bars → Candles; right-click or `B` goes back.
- Volume histogram in a band under the price in the detail chart, sharing its x slots and coloured like the bars or candles above it.

### Fixed

- Market cap loads again. Yahoo stopped returning `trailingMarketCap` rows, so it falls back to the latest reported ordinary share count × live price, shown with "≈". For ADRs the share count is of ordinary shares, so the estimate can be off by the ADS ratio.

### Changed

- Gains and losses always use conventional green and red instead of the theme's `green`/`red`, which generated themes may set to any hue.

### Fixed

- The 5-minute refresh no longer downloads the range chart (or market cap) while the panel is closed; only bar quotes refresh in the background.

## [1.2.2] - 2026-11-07

### Fixed

- Validate chart timestamps against the requested range and derive 1D grid ticks from the received samples, so a tiny malicious response cannot amplify into millions of axis ticks.

## [1.2.1] - 2026-11-07

### Fixed

- Cap external responses at 1 MiB (`--max-filesize` plus a streamed `head -c`) and limit multi-symbol quote fetches to 30 symbols, so a compromised or oversized response cannot buffer unbounded data in the shell.
- Selecting a symbol that was not part of the last fetch now refreshes it immediately with the selected symbol prioritized.

### Changed

- Watchlists are limited to 30 symbols; adding a 31st shows a warning and is rejected.

## [1.2.0] - 2026-11-07

### Added

- Drag across the detail chart to measure chronological price and percentage changes, with gain/loss shading and endpoint prices and dates. Click to clear the selection.

## [1.1.0] - 2026-11-07

### Added

- Watchlist sparklines show the previous close as a dotted line across the full width, tinted like the surrounding text.
- Detail chart grid with hour/session guides for intraday ranges, evenly spaced guides for longer ranges, and horizontal guides scaled to the visible price range. Axis labels now sit on each guide.

### Fixed

- Intraday charts (1D/5D and watchlist sparklines) now grow from the session open and leave the rest of the session blank, instead of stretching a partial day across the whole width.
- Charts plot one x-slot per bar, so overnight, weekend and holiday gaps no longer widen the plot or draw long straight close-to-open lines.

## [1.0.0] - 2026-11-05

### Added

- Two-pane Stocks panel with ticker search, watchlists and a selected-ticker detail view.
- Yahoo Finance symbol search with debounced results and duplicate prevention.
- Watchlist creation, renaming, switching and deletion; the last watchlist is protected.
- Ticker add/remove, sparkline, price and previous-close change badge.
- 1D/5D/1M/6M/1Y charts, currency conversion and key quote statistics.
- Compact bar widget showing the selected ticker's price and daily change.
- Persistent watchlists and preferences in `~/.local/state/omarchy/stocks/state.json`.
- Keyboard controls for search, selection, watchlists, ranges and currency.
