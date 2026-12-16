# Heartbeat Freshness Status

- Generated at: `2026-12-16T15:34:35.194518+00:00`
- US market session: **OPEN** (open)
- Stale threshold in effect: `7200s`
- Exit code: `3`

- Summary: FRESH=8, STALE=2, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 218 | 2026-12-16T15:30:57.604788+00:00 |
| `defense-monitor` | FRESH | 217 | 2026-12-16T15:30:57.701338+00:00 |
| `twitter-monitor` | FRESH | 207 | 2026-12-16T15:31:08.369009+00:00 |
| `reddit-monitor` | STALE | 32989 | 2026-12-16T06:24:45.706585+00:00 |
| `geo-monitor` | FRESH | 1125 | 2026-12-16T15:15:49.881828+00:00 |
| `politician-monitor` | STALE | 7734 | 2026-12-16T13:25:40.769454+00:00 |
| `options-monitor` | FRESH | 497 | 2026-12-16T15:26:18.574389+00:00 |
| `options-exit-monitor` | FRESH | 223 | 2026-12-16T15:30:52.304508+00:00 |
| `price-monitor` | FRESH | 513 | 2026-12-16T15:26:02.566200+00:00 |
| `exit-monitor` | FRESH | 221 | 2026-12-16T15:30:54.253753+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

