# Park Labs Offline Solana CSV Cleaner (Free)

**Try it live in your browser (100% offline, nothing uploaded): https://parklabs-dev.github.io/solana-csv-cleaner-free/**

A single-file, 100% offline browser tool that normalizes messy Solana wallet CSV exports (**Solscan**, **Phantom**, **Jupiter**, **Helius**, or generic CSVs) into one clean, formula-injection-safe ledger CSV.

**Zero uploads. Zero network calls. Zero tracking.** Strict Content-Security-Policy (`default-src 'none'`) blocks all outbound requests.

## Quick Start

1. Open the live demo link above, or download `solana-csv-cleaner.html` from this repository.
2. Open it directly in any modern browser (Chrome, Firefox, Safari, Brave, Edge) — works completely offline.
3. Drop a Solscan, Phantom, Jupiter, or Helius CSV export (or click a built-in sample button) and click **Export Clean CSV**.

## What It Does

- **Auto-detects Solana CSV formats:** Solscan SPL transfers & transactions, Phantom activity exports, Jupiter swap history, Helius enhanced transactions, plus a flexible generic fallback with custom column mapping.
- **Canonical 12-column schema:** `timestamp_utc`, `signature`, `source`, `tx_type` (`swap`, `transfer_in`, `transfer_out`, `stake`, `fee`, `airdrop`, `unknown`), `token_in`, `amount_in`, `token_out`, `amount_out`, `fee_sol`, `usd_value`, `wallet`, `notes`.
- **Flags data issues:** duplicate signatures, zero-value/dust/spam airdrops, missing USD valuations, malformed timestamps, and unparseable rows.
- **Formula-injection-safe CSV export:** safely neutralizes leading `=`, `+`, `-`, `@` cells for Excel and Google Sheets.

## Need Multi-Wallet PnL & Tax-Prep Exports?

**[Park Labs Offline Solana CSV & PnL Cleaner Pro ($9 USDC)](https://parklabs-checkout-mainnet.ops-checkout.workers.dev/buy/solana-csv-cleaner-pro)** adds:
- Multi-wallet merge, cross-explorer signature deduplication, and internal transfer tagging between your own wallets
- Realized PnL & cost-basis estimator supporting **FIFO**, **LIFO**, and **HIFO** with short-term vs long-term (>365 days) holding period tracking
- Export templates for **Form 8949-style Realized Gains**, **CoinTracker**, and **Koinly**
- Configurable spam/dust filter + custom token blocklist

*(Informational bookkeeping estimate only — not tax, accounting, or legal advice. Verify all figures with a qualified tax professional before filing.)*

## License

MIT License — see `LICENSE`.
