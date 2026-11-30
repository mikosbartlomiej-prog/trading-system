# Rebalance run 2026-11-30 (scheduled) — ABORTED

- Target: VOO 40 / QQQ 20 / VXUS 15 / VWO 10 / GLD 10 / Cash 5
- Step 1 (portfolio-snapshot): FAILED. Alpaca paper API (https://paper-api.alpaca.markets) returned HTTP 401 Unauthorized
  on /v2/account, /v2/positions, /v2/orders, /v2/clock using the routine sandbox's APCA_API_KEY_ID / APCA_API_SECRET_KEY.
  This is the same known issue as 2026-05-13: the sandbox credentials differ from the GitHub Secrets.
- Deviations: not computed (no account data).
- Trades proposed / sent to risk-officer / placed: 0.
- Allocator incident gate (local, read-only): ALLOW_ALLOCATOR, safe_mode inactive, no broker_repair symbols.
- Note: this target allocation (passive ETFs) conflicts with the v3.x aggressive momentum allocator
  (config/aggressive_profile.json + morning-allocator). If both run, they will fight over the same capital.
- Market was closed at run time (08:11 UTC Mon).
