# Crypto Capital Toolkit

A Windows desktop application for planning crypto trades, calculating position size and risk, analyzing portfolios, creating trade signals, and evaluating liquidity positions.

## Download

[Download the latest Windows application](https://github.com/therealcoreycrypo/cryptotradingtoolkit/releases/latest/download/CryptoTradingToolkit.exe)

[Release notes and all downloads](https://github.com/therealcoreycrypo/cryptotradingtoolkit/releases/latest)

1. Download **CryptoTradingToolkit.exe** from the release Assets. We kept the original filename so existing download links continue to work.
2. Close any running older version, then open the downloaded executable.
3. The local app opens in your browser. No separate Python installation is required.

Use the executable, not GitHub's automatically generated Source code ZIP/TAR downloads. This repository currently distributes the Windows application and documentation; it does not contain the application source code.

## Current release v0.0.8

- See up to two lower-cost alternatives automatically inside both funding and opening fee cards. Open the full comparison to see up to three alternatives or change the holding period.
- Explore Lighter, GRVT, Nado and BULK in the calculator, Filter Test, portfolio valuation and journal pricing.
- Build Potential Position signals with optional oscillator and price presets.

- The Position Size Calculator puts Open Risk on the right. Select **See More** to check stop coverage and any liquidation estimates.
- Save a risk preset and input preference. Expand **Risk** to adjust funding and fees. Choose hourly or daily funding beside **Results**.
- Display position size in USDC, asset units or both. Click result cards to copy values. Aster prices follow the selected market's tick size when available.
- Telegram chat IDs are masked. Reopening the Windows app reconnects to the active session.

See [feature coverage and limitations](FEATURE_UPDATES.md).

## Updating and personal settings

Replacing the executable preserves your existing local settings. Saved Telegram IDs and wallets can therefore reappear on your own computer; they are not bundled in the download. App data is stored under `%LOCALAPPDATA%\HyperliquidPositionCalculator\data`.

For update checks, use `therealcoreycrypo/cryptotradingtoolkit` in Settings. If you already have a preview labeled 0.0.8 or higher, download this release manually.

## Verify v0.0.8

SHA-256 of the published CryptoTradingToolkit.exe:

```text
6f7a53b09e790781f2fee2c5c7f567d6a8f8a7c3583ee9d71aa5fcd7d3f0ec8e
```

This is an early, unsigned Windows release. Windows may display a security warning. Do not disable security software. Verify the download source and checksum before deciding whether to run it.

## Important

Calculations are estimates for planning and educational use. Verify data and risk independently before trading. Provider availability and API access vary. Cloud backup requires a configured backend. Never enter a wallet recovery phrase or private key.
