# Crypto Capital Toolkit

A Windows desktop application and Raspberry Pi ARM64 server for planning crypto trades, calculating position size and risk, analyzing portfolios, creating trade signals, and evaluating liquidity positions.

## Download

[Download the latest Windows application](https://github.com/therealcoreycrypo/cryptotradingtoolkit/releases/latest/download/CryptoTradingToolkit.exe)

[Release notes and all downloads](https://github.com/therealcoreycrypo/cryptotradingtoolkit/releases/latest)

1. Download **CryptoTradingToolkit.exe** from the release Assets. We kept the original filename so existing download links continue to work.
2. Close any running older version, then open the downloaded executable.
3. The local app opens in your browser. No separate Python installation is required.

Use the executable, not GitHub's automatically generated Source code ZIP/TAR downloads. The Windows release contains the executable and checksum. The separate ARM64 installers include the server source.

## Raspberry Pi and Linux ARM64

[Download Server 0.0.8 Review 14](https://github.com/therealcoreycrypo/cryptotradingtoolkit/releases/tag/server-v0.0.8-review14) for Raspberry Pi OS 64-bit or Linux ARM64. Choose either installer and verify its SHA-256 against the server release's SHA256SUMS.txt. Back up your data first. For an existing installation, extract the portable archive into an empty directory and run `sudo bash server/update.sh` from the extracted `crypto-toolkit-server` directory. Check `sudo systemctl is-active crypto-toolkit` and confirm Review 14 in the sidebar.

## Current Windows release v0.0.9

- Open **Trading Journal → Trading profile** for five evidence-based scores and a share card that excludes wallets, balances and dollar results.
- Review weekly, monthly, quarterly and yearly reports with period comparisons, history and public summaries.
- Check pre-trade risk and preview a revised size before accepting changes. Choose the calculator boxes in **Results display settings**. They appear four per row on desktop.

- See up to two lower-cost alternatives automatically inside both funding and opening fee cards. Open the full comparison to see up to three alternatives or change the holding period.
- Explore Lighter, GRVT, Nado and BULK in the calculator, Filter Test, portfolio valuation and journal pricing.
- Build Potential Position signals with optional oscillator and price presets.

- The Position Size Calculator puts Open Risk on the right. Select **See More** to check stop coverage and any liquidation estimates.
- Save a risk preset and input preference. Expand the wallet and risk panel to adjust funding and fees. Use **Funding interval** to switch between hourly and daily amounts.
- Display position size in USDC, asset units or both. Click result cards to copy values. Aster prices follow the selected market's tick size when available.
- Telegram chat IDs are masked. Reopening the Windows app reconnects to the active session.

See [feature coverage and limitations](FEATURE_UPDATES.md).

## Updating and personal settings

Replacing the executable preserves your existing local settings. Saved Telegram IDs and wallets can therefore reappear on your own computer; they are not bundled in the download. App data is stored under `%LOCALAPPDATA%\HyperliquidPositionCalculator\data`.

For update checks, use `therealcoreycrypo/cryptotradingtoolkit` in Settings. If you already have a preview labeled 0.0.9 or higher, download this release manually.

## Verify Windows v0.0.9

SHA-256 of the published CryptoTradingToolkit.exe:

```text
8c82a85709d3119f6d1c3b89b7ac3448d965b24f5dc598bb4b84568065722fcc
```

This is an early, unsigned Windows release. Windows may display a security warning. Do not disable security software. Verify the download source and checksum before deciding whether to run it.

## Important

Calculations are estimates for planning and educational use. Verify data and risk independently before trading. Provider availability and API access vary. Cloud backup requires a configured backend. Never enter a wallet recovery phrase or private key.
