# Crypto Trading Toolkit

A Windows desktop application for planning crypto trades, calculating position size and risk, analyzing portfolios, creating trade signals, and evaluating liquidity positions.

## Download

[Download the latest Windows application](https://github.com/therealcoreycrypo/cryptotradingtoolkit/releases/latest/download/CryptoTradingToolkit.exe)

[Release notes and all downloads](https://github.com/therealcoreycrypo/cryptotradingtoolkit/releases/latest)

1. Download **CryptoTradingToolkit.exe** from the release Assets.
2. Close any running older version, then open the downloaded executable.
3. The local app opens in your browser. No separate Python installation is required.

Use the executable, not GitHub's automatically generated Source code ZIP/TAR downloads. This repository currently distributes the Windows application and documentation; it does not contain the application source code.

## Current release: v0.0.3

- Simplified Home and Guided/Advanced navigation.
- Named risk presets with four decimal places, saved defaults and customizable result cards.
- Estimated open risk and proposed-trade rule checks within supported account coverage.
- Trade signals, portfolio analysis, lending monitoring and journal tools.
- Before/after historical journal chart reconstruction with indicator and display controls.
- Experimental Hyperliquid TESTNET signing preview; real-money execution is disabled.

See [feature coverage and limitations](FEATURE_UPDATES.md).

## Updating and personal settings

Replacing the executable preserves your existing local settings. Saved Telegram IDs and wallets can therefore reappear on your own computer; they are not bundled in the download. App data is stored under `%LOCALAPPDATA%\HyperliquidPositionCalculator\data`.

Users already on version 0.0.3 must download this updated build manually: the version-based update checker cannot distinguish two builds sharing the same version. Update checking also requires the correct repository to be configured in Settings: `therealcoreycrypo/cryptotradingtoolkit`.

## Verify v0.0.3

SHA-256 of the published CryptoTradingToolkit.exe:

```text
3f41955b0565d99e843a94727c519d84d41d6da2010c61efc713b77fbb896367
```

This is an early, unsigned Windows release. Windows may display a security warning. Do not disable security software; verify the download source and checksum before deciding whether to run it.

## Important

Calculations are estimates for planning and educational use. Verify data and risk independently before trading. Provider availability and API access vary. Cloud backup requires a configured backend. Never enter a wallet recovery phrase or private key.
