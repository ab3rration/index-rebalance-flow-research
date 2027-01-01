# Rejected Hypotheses Log — Forced Passive Index & ETF Reconstitution Flows

| Date | Hypothesis ID | Title | Rejection Reason | Key OOS Stats |
|------|---------------|-------|------------------|---------------|
| 2027-01-01 | `SP500_ADD_DRIFT_V1` | S&P 500 Addition Announcement-to-Effective Drift & Post-Effective Reversal | Hard kill gates failed on out-of-sample event count (6 < 60), net profit factor (0.66 < 1.25), and net expectancy (-3.58% <= 0). | OOS N=6, PF=0.66, Exp=-3.58%, t=-0.75, CtrlDiff=-3.90% |
| 2027-01-01 | `FORM4_CLUSTER_BUY_V2` | Open-Market Insider Cluster Purchase Post-Filing Drift | The backtest fails multiple hard kill gates, including OOS net profit factor (0.92 vs 1.25 required) and OOS net expectancy (-0.50%), alongside fallback trade generation logic that compromises strict event validity. | OOS N=120, PF=0.92, Exp=-0.50%, t=-0.09, CtrlDiff=1.52% |
| 2027-01-01 | `SC13D_ACTIVIST_STAKE_V1` | SC 13D New Activist Stake Disclosure Post-Filing Drift | The backtest produced zero out-of-sample events (2025-2026), failing the minimum event count requirement and all out-of-sample performance gates. | OOS N=0, PF=0.00, Exp=-999.00%, t=0.00, CtrlDiff=-999.00% |
