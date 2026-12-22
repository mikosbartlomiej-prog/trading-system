# Heartbeat Freshness Status

- Generated at: `2026-12-22T11:59:13.694831+00:00`
- US market session: **CLOSED** (pre_market)
- Stale threshold in effect: `86400s`
- Exit code: `0`

- Summary: FRESH=10, STALE=0, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 185 | 2026-12-22T11:56:08.698981+00:00 |
| `defense-monitor` | FRESH | 171 | 2026-12-22T11:56:22.201225+00:00 |
| `twitter-monitor` | FRESH | 165 | 2026-12-22T11:56:28.399495+00:00 |
| `reddit-monitor` | FRESH | 51852 | 2026-12-21T21:35:01.459369+00:00 |
| `geo-monitor` | FRESH | 765 | 2026-12-22T11:46:28.699483+00:00 |
| `politician-monitor` | FRESH | 10564 | 2026-12-22T09:03:10.003714+00:00 |
| `options-monitor` | FRESH | 52367 | 2026-12-21T21:26:26.795661+00:00 |
| `options-exit-monitor` | FRESH | 183 | 2026-12-22T11:56:11.050359+00:00 |
| `price-monitor` | FRESH | 52252 | 2026-12-21T21:28:21.788259+00:00 |
| `exit-monitor` | FRESH | 185 | 2026-12-22T11:56:08.267044+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

