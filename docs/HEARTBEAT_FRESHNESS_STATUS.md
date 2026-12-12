# Heartbeat Freshness Status

- Generated at: `2026-12-12T19:58:33.716639+00:00`
- US market session: **CLOSED** (weekend)
- Stale threshold in effect: `86400s`
- Exit code: `0`

- Summary: FRESH=10, STALE=0, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 251 | 2026-12-12T19:54:22.783139+00:00 |
| `defense-monitor` | FRESH | 377 | 2026-12-12T19:52:16.702222+00:00 |
| `twitter-monitor` | FRESH | 111 | 2026-12-12T19:56:42.703455+00:00 |
| `reddit-monitor` | FRESH | 29746 | 2026-12-12T11:42:47.562078+00:00 |
| `geo-monitor` | FRESH | 731 | 2026-12-12T19:46:22.557917+00:00 |
| `politician-monitor` | FRESH | 3879 | 2026-12-12T18:53:54.241409+00:00 |
| `options-monitor` | FRESH | 49064 | 2026-12-12T06:20:49.635232+00:00 |
| `options-exit-monitor` | FRESH | 145 | 2026-12-12T19:56:09.146622+00:00 |
| `price-monitor` | FRESH | 48961 | 2026-12-12T06:22:33.102313+00:00 |
| `exit-monitor` | FRESH | 115 | 2026-12-12T19:56:38.509862+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

