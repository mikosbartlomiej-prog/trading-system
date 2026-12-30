# Heartbeat Freshness Status

- Generated at: `2026-12-30T12:09:45.842995+00:00`
- US market session: **CLOSED** (pre_market)
- Stale threshold in effect: `86400s`
- Exit code: `0`

- Summary: FRESH=10, STALE=0, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 199 | 2026-12-30T12:06:26.708921+00:00 |
| `defense-monitor` | FRESH | 189 | 2026-12-30T12:06:37.003603+00:00 |
| `twitter-monitor` | FRESH | 187 | 2026-12-30T12:06:39.199187+00:00 |
| `reddit-monitor` | FRESH | 35019 | 2026-12-30T02:26:06.452135+00:00 |
| `geo-monitor` | FRESH | 476 | 2026-12-30T12:01:50.025678+00:00 |
| `politician-monitor` | FRESH | 1311 | 2026-12-30T11:47:55.196749+00:00 |
| `options-monitor` | FRESH | 38036 | 2026-12-30T01:35:49.562099+00:00 |
| `options-exit-monitor` | FRESH | 206 | 2026-12-30T12:06:20.105968+00:00 |
| `price-monitor` | FRESH | 37953 | 2026-12-30T01:37:13.306451+00:00 |
| `exit-monitor` | FRESH | 212 | 2026-12-30T12:06:14.010804+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

