# Heartbeat Freshness Status

- Generated at: `2026-12-05T13:39:15.456090+00:00`
- US market session: **CLOSED** (weekend)
- Stale threshold in effect: `86400s`
- Exit code: `0`

- Summary: FRESH=7, STALE=0, MISSING=4, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 219 | 2026-12-05T13:35:36.088443+00:00 |
| `defense-monitor` | FRESH | 500 | 2026-12-05T13:30:55.280668+00:00 |
| `twitter-monitor` | FRESH | 188 | 2026-12-05T13:36:07.866112+00:00 |
| `reddit-monitor` | MISSING | n/a | — |
| `geo-monitor` | FRESH | 515 | 2026-12-05T13:30:40.729419+00:00 |
| `politician-monitor` | FRESH | 2257 | 2026-12-05T13:01:38.430866+00:00 |
| `options-monitor` | MISSING | n/a | — |
| `options-exit-monitor` | FRESH | 222 | 2026-12-05T13:35:33.600181+00:00 |
| `price-monitor` | MISSING | n/a | — |
| `exit-monitor` | FRESH | 223 | 2026-12-05T13:35:32.711953+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

