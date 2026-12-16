# Feature coverage — v0.0.3

## Calculator and risk

Named risk presets support four decimal places. Default wallets and order types are platform-specific. Open-risk monitoring aggregates selected saved accounts. Direct readers cover supported Hyperliquid default perpetuals, Aster Pro one-way USDT perpetuals, and GMX V2 isolated positions on supported networks. Other platforms require compatible local snapshot feeds. Missing or unprotected quantities cannot produce a passing total-risk check. Same-market additions require combined stop allocation. Estimates exclude unknown future funding and slippage; they are not guarantees.

## Journal and scanning

Historical before/after chart reconstruction supports Hyperliquid and Aster, with two Dynamic Oscillator/RSI slots, selectable chart style and colors, and entry/stop overlays. These are reconstructed historical charts, not private TradingView screenshots. Missing history is reported rather than fabricated. Live journal capture requires the tab to remain open; it is not a background service. Filter Test supports Hyperliquid and Aster within available candle history.

## Portfolio and lending

Asset comparisons use CoinGecko and CoinMarketCap separately and can compare up to two Hyperliquid wallet histories. CoinMarketCap history may require paid API access. Wallet returns use an approximate daily P&L/prior-equity index.

Lending coverage: Aave V3 and SparkLend Ethereum main pools; HyperLend HyperEVM core pool; JustLend TRON V1; Hyperliquid native borrow/lend. Jupiter Lend Borrow requires its API key. Morpho, Venus and Euler use DeBank Pro indexed coverage. Keyed integrations still require live validation with authorized keys; not every deployment is covered. Missing health values are not interpreted as safe.

## Storage and signing

Local backups include supported saved data and optional screenshots. Cloud backup requires an owner-configured Supabase backend; no hosted service is provisioned by downloading the app.

Hyperliquid wallet signing is an experimental TESTNET preview. Mainnet execution is disabled. Regular perpetual Market/Limit plans only; existing same-market positions/orders, vaults, subaccounts and HIP-3 are not supported for signing. Real wallet end-to-end approval has not been verified. Never supply a private key or recovery phrase to the app.

## Privacy

The release executable excludes personal Telegram destinations, saved wallets, journals, screenshots and private settings. Public promotional/referral links remain. Updating the executable does not erase existing local settings on the user's computer.
