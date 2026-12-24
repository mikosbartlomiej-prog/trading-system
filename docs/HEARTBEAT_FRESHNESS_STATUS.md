# Heartbeat Freshness Status

- Generated at: `2026-12-24T11:51:36.907641+00:00`
- US market session: **CLOSED** (pre_market)
- Stale threshold in effect: `86400s`
- Exit code: `0`

- Summary: FRESH=10, STALE=0, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 322 | 2026-12-24T11:46:14.657134+00:00 |
| `defense-monitor` | FRESH | 294 | 2026-12-24T11:46:42.487350+00:00 |
| `twitter-monitor` | FRESH | 308 | 2026-12-24T11:46:28.520347+00:00 |
| `reddit-monitor` | FRESH | 34606 | 2026-12-24T02:14:51.118670+00:00 |
| `geo-monitor` | FRESH | 2126 | 2026-12-24T11:16:10.859476+00:00 |
| `politician-monitor` | FRESH | 210 | 2026-12-24T11:48:07.067751+00:00 |
| `options-monitor` | FRESH | 43366 | 2026-12-23T23:48:51.312101+00:00 |
| `options-exit-monitor` | FRESH | 323 | 2026-12-24T11:46:13.840012+00:00 |
| `price-monitor` | FRESH | 43304 | 2026-12-23T23:49:53.117518+00:00 |
| `exit-monitor` | FRESH | 316 | 2026-12-24T11:46:21.386385+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

