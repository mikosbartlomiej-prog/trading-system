# Heartbeat Freshness Status

- Generated at: `2026-12-01T22:59:34.911103+00:00`
- US market session: **CLOSED** (after_hours)
- Stale threshold in effect: `86400s`
- Exit code: `0`

- Summary: FRESH=10, STALE=0, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 195 | 2026-12-01T22:56:20.024135+00:00 |
| `defense-monitor` | FRESH | 796 | 2026-12-01T22:46:19.142404+00:00 |
| `twitter-monitor` | FRESH | 179 | 2026-12-01T22:56:36.059218+00:00 |
| `reddit-monitor` | FRESH | 45365 | 2026-12-01T10:23:29.822454+00:00 |
| `geo-monitor` | FRESH | 914 | 2026-12-01T22:44:21.180411+00:00 |
| `politician-monitor` | FRESH | 10603 | 2026-12-01T20:02:51.550210+00:00 |
| `options-monitor` | FRESH | 10995 | 2026-12-01T19:56:20.141636+00:00 |
| `options-exit-monitor` | FRESH | 195 | 2026-12-01T22:56:20.037056+00:00 |
| `price-monitor` | FRESH | 10988 | 2026-12-01T19:56:26.847722+00:00 |
| `exit-monitor` | FRESH | 197 | 2026-12-01T22:56:18.112147+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

