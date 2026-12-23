# Crypto Trading Toolkit

A Windows desktop application for planning crypto trades, calculating position size and risk, analyzing portfolios, creating trade signals, and evaluating liquidity positions.

## Download

[Download the latest Windows application](https://github.com/therealcoreycrypo/cryptotradingtoolkit/releases/latest/download/CryptoTradingToolkit.exe)

[Release notes and all downloads](https://github.com/therealcoreycrypo/cryptotradingtoolkit/releases/latest)

1. Download **CryptoTradingToolkit.exe** from the release Assets.
2. Close any running older version, then open the downloaded executable.
3. The local app opens in your browser. No separate Python installation is required.

Use the executable, not GitHub's automatically generated Source code ZIP/TAR downloads. This repository currently distributes the Windows application and documentation; it does not contain the application source code.

## Current release v0.0.4

- Run up to three background scans across Hyperliquid, Aster and Contango. Review progress by market and resume interrupted scans.
- See open positions even when fill history is incomplete. A protected subtotal shows only the portion with a stop estimate.
- Set a default wallet per platform and review stop distance and leverage under Results.
- Compare wallet performance on matching dates and review benchmark ratios.
- Save a TradingView webhook in your browser and copy it separately from signal JSON.

See [feature coverage and limitations](FEATURE_UPDATES.md).

## Updating and personal settings

Replacing the executable preserves your existing local settings. Saved Telegram IDs and wallets can therefore reappear on your own computer; they are not bundled in the download. App data is stored under `%LOCALAPPDATA%\HyperliquidPositionCalculator\data`.

For update checks, use `therealcoreycrypo/cryptotradingtoolkit` in Settings. If you already have a preview labeled 0.0.4 or higher, download this release manually.

## Verify v0.0.4

SHA-256 of the published CryptoTradingToolkit.exe:

```text
37e1cacda9cc4b9c6341b49d797bd9d1ff231f469e526e7f04d9a007d727e76b
```

This is an early, unsigned Windows release. Windows may display a security warning. Do not disable security software; verify the download source and checksum before deciding whether to run it.

## Important

Calculations are estimates for planning and educational use. Verify data and risk independently before trading. Provider availability and API access vary. Cloud backup requires a configured backend. Never enter a wallet recovery phrase or private key.
