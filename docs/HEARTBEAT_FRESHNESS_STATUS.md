# Heartbeat Freshness Status

- Generated at: `2026-12-06T13:50:45.552514+00:00`
- US market session: **CLOSED** (weekend)
- Stale threshold in effect: `86400s`
- Exit code: `0`

- Summary: FRESH=8, STALE=0, MISSING=3, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 271 | 2026-12-06T13:46:14.479125+00:00 |
| `defense-monitor` | FRESH | 578 | 2026-12-06T13:41:07.355167+00:00 |
| `twitter-monitor` | FRESH | 256 | 2026-12-06T13:46:29.553008+00:00 |
| `reddit-monitor` | FRESH | 39152 | 2026-12-06T02:58:13.751404+00:00 |
| `geo-monitor` | FRESH | 2073 | 2026-12-06T13:16:12.598994+00:00 |
| `politician-monitor` | FRESH | 3122 | 2026-12-06T12:58:43.154521+00:00 |
| `options-monitor` | MISSING | n/a | — |
| `options-exit-monitor` | FRESH | 284 | 2026-12-06T13:46:01.257887+00:00 |
| `price-monitor` | MISSING | n/a | — |
| `exit-monitor` | FRESH | 284 | 2026-12-06T13:46:01.754961+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

