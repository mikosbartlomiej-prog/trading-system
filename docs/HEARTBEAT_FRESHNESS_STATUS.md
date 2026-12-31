# Heartbeat Freshness Status

- Generated at: `2026-12-31T12:38:56.959400+00:00`
- US market session: **CLOSED** (pre_market)
- Stale threshold in effect: `86400s`
- Exit code: `0`

- Summary: FRESH=10, STALE=0, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 185 | 2026-12-31T12:35:52.153181+00:00 |
| `defense-monitor` | FRESH | 482 | 2026-12-31T12:30:54.603771+00:00 |
| `twitter-monitor` | FRESH | 171 | 2026-12-31T12:36:06.330765+00:00 |
| `reddit-monitor` | FRESH | 37803 | 2026-12-31T02:08:54.218885+00:00 |
| `geo-monitor` | FRESH | 473 | 2026-12-31T12:31:03.773561+00:00 |
| `politician-monitor` | FRESH | 2291 | 2026-12-31T12:00:45.898994+00:00 |
| `options-monitor` | FRESH | 41987 | 2026-12-31T00:59:09.930264+00:00 |
| `options-exit-monitor` | FRESH | 191 | 2026-12-31T12:35:46.326486+00:00 |
| `price-monitor` | FRESH | 41950 | 2026-12-31T00:59:47.297148+00:00 |
| `exit-monitor` | FRESH | 189 | 2026-12-31T12:35:47.601866+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

