# Feature coverage — Windows v0.0.9 and ARM64 Review 14

## Trading profile and performance reports

Open **Trading Journal → Trading profile**. Choose 30, 90 or 365 days, or all available history. The profile combines local accounts. Each score requires five eligible observations. Current risk limits apply retrospectively to saved plans. Fee efficiency compares fees with absolute realized P&L. These scores describe the available records and do not predict performance.

In Activity, use **Strategy Tags** for Exit as planned and Followed strategy. Use **Mistake Tags** for Early exit, Late exit, Unplanned exit or Off strategy. Conflicting and missing verdicts are skipped. Local LM Studio can select explanations from verified statements when journal access is enabled. The app calculates the scores independently.

A share card requires evidence in all three groups. Its overall score averages the scored categories equally. The PNG shows scores, coverage and branding. It excludes wallet addresses, balances, dollar amounts and journal notes. Downloading does not publish anything.

Use **Trading Journal → Performance reports** to compare completed calendar periods and export a public summary. Check coverage before interpreting changes. Plans may never have been executed.

## Cost comparisons and market data

With matched live funding, the calculator ranks alternative markets for the same symbol by estimated opening fees plus funding for the chosen direction and dollar size. The default holding period is 24 hours. Use **Show full fee and funding comparison** to change it. The four cards show the same two alternatives when available. Red indicates payments, green indicates credits and gray indicates zero. Individual components can cost more even if the total is lower.

Alternative quotes use standard rate assumptions. USD, USDC and USDT are treated at parity. Verify market identity and fees before use. Funding changes, spreads, slippage, execution limits and exit costs can change the outcome. Referral links do not affect rankings.

Lighter, GRVT, Nado and BULK met the $15 million normalized 24-hour volume threshold in the December 25 DeFiLlama Perps snapshot. Their integrations use public market data for the calculator, candle scans, manually entered holdings and journal prices. They do not import wallet histories or place orders. Live connectivity to those four APIs was not verified during release testing.

Potential Position signals now support optional Dynamic Oscillator and Price selections, with a single percentage per chosen projection or retracement.

## Calculator and risk

The **Open Risk** card shows estimated net risk as a percentage and an amount. Negative values in green indicate an estimated gain at the modeled stops. Positive values in red indicate an estimated loss. Risk limits ignore projected gains when calculating available risk.

For uncovered Hyperliquid default perpetual positions, the app can add a separate estimate based on the distance from entry to the exchange liquidation price for the uncovered quantity only. This portion excludes fees, funding and slippage. Cross-margin liquidation prices can change, and summed scenarios may exceed equity. Missing order data stays unknown. Liquidation estimates never satisfy stop protection requirements.

Named risk presets support four decimal places. Default wallets and order types are platform-specific. Open-risk monitoring aggregates selected saved accounts. Direct readers cover supported Hyperliquid default perpetuals, Aster Pro one-way USDT perpetuals, and GMX V2 isolated positions on supported networks. Other platforms require compatible local snapshot feeds. Missing or unprotected quantities cannot produce a passing total-risk check. Same-market additions require combined stop allocation. Estimates exclude unknown future funding and slippage; they are not guarantees.

For Hyperliquid, the position table shows size, side, entry, qualifying stop triggers and uncovered quantity. If historical fees or funding are missing, the affected rows identify the excluded costs. A protected subtotal cannot establish full account risk. Stop estimates assume execution at the trigger price.

## Journal and scanning

Historical before/after chart reconstruction supports Hyperliquid and Aster, with two Dynamic Oscillator/RSI slots, selectable chart style and colors, and entry/stop overlays. These are reconstructed historical charts, not private TradingView screenshots. Missing history is reported rather than fabricated. Live journal capture requires the tab to remain open; it is not a background service. 

Filter Test runs in the background while the local app is running. Start one scan each for Hyperliquid, Aster and Contango. On Hyperliquid, progress includes a breakdown by perpetual DEX. A short candle history leaves unavailable rates of change blank. Select **All** to review partial results. **Resume failed scan** keeps the original time and results. **Restart as a new scan** fetches a fresh catalog.

## Portfolio and lending

Asset comparisons use CoinGecko and CoinMarketCap separately and can compare your Hyperliquid wallet with up to two others on matching completed UTC dates. CoinMarketCap history may require paid API access. Wallet returns use an approximate daily P&L/prior-equity index. When equity history is unavailable, the separately labeled activity estimate uses net realized P&L divided by traded notional on active days. It cannot measure whole-account returns.

Lending coverage: Aave V3 and SparkLend Ethereum main pools; HyperLend HyperEVM core pool; JustLend TRON V1; Hyperliquid native borrow/lend. Jupiter Lend Borrow requires its API key. Morpho, Venus and Euler use DeBank Pro indexed coverage. Keyed integrations still require live validation with authorized keys; not every deployment is covered. Missing health values are not interpreted as safe.

## Storage and signing

Local backups include supported saved data and optional screenshots. Cloud backup requires an owner-configured Supabase backend; no hosted service is provisioned by downloading the app.

Hyperliquid wallet signing is an experimental TESTNET preview. Mainnet execution is disabled. Regular perpetual Market/Limit plans only; existing same-market positions/orders, vaults, subaccounts and HIP-3 are not supported for signing. Real wallet end-to-end approval has not been verified. Never supply a private key or recovery phrase to the app.

## Signal webhooks

The chat ID is masked on screen and included in the copied TradingView JSON. In **Signal → Telegram destination**, save an HTTPS webhook URL on a trusted browser. The URL is stored in plain text in that browser profile and is excluded from the JSON payload. Use **Forget** to clear it.

## Privacy

The release executable excludes personal Telegram destinations, saved wallets, journals, screenshots and private settings. Public promotional/referral links remain. Updating the executable does not erase existing local settings on the user's computer.
