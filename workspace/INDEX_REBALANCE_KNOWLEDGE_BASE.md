# Index Rebalance Flow Research Knowledge Base

## Target Domain
Empirical falsification of **Rule-Bound Forced Passive Index & ETF Reconstitution Flows** using free public data (`sec_edgar_utils.py`, public index press releases / Wikipedia historical S&P tables, `yfinance`).

## Core Hypotheses to Test
1. **S&P 500 / S&P 400 / S&P 600 Addition & Deletion Drift:** Announcement date (`T_ann` close / `T_ann+1` open) -> Effective date (`T_eff`) run-up vs. post-effective mean reversion (`T_eff` Close -> `T_eff+5`).
2. **Annual Russell 2000 / 3000 Reconstitution (May-June):** Pre-reconstitution small-cap addition momentum vs. deletion oversold bounce.
3. **Quarterly Nasdaq-100 & Sector ETF Weight-Cap Rebalances:** Forced rebalancing of overweight constituents at quarterly close.

## Explicit Exclusions
- Exclude ETF calendar seasonality (Repo #4) and company-specific SEC filings unrelated to index membership (Repo #2).

## Mandatory Guardrails
- **Zero Look-Ahead:** Entry strictly AFTER public index announcement timestamp (`T_ann+1` Open or `T_eff` Close). Never enter before announcement!
- **Real Data Only:** Real historical membership changes + `yfinance` OHLCV. Zero synthetic/random data.
- **Slippage & Realism:** `10-15 bps` round-trip slippage, `< $2,000` Fidelity cash account, long-only.
- **Kill Gates:** `OOS (2025-2026) Events >= 60`, `OOS Profit Factor >= 1.25`, `date-clustered t-stat >= 2.5`, `Control Diff >= +0.25%`, `top1_trade_profit_share <= 0.40`.
