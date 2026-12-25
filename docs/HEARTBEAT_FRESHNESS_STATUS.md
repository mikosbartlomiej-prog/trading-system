# Heartbeat Freshness Status

- Generated at: `2026-12-25T11:45:09.693156+00:00`
- US market session: **CLOSED** (holiday)
- Stale threshold in effect: `86400s`
- Exit code: `0`

- Summary: FRESH=8, STALE=0, MISSING=3, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 239 | 2026-12-25T11:41:10.737779+00:00 |
| `defense-monitor` | FRESH | 231 | 2026-12-25T11:41:19.000118+00:00 |
| `twitter-monitor` | FRESH | 219 | 2026-12-25T11:41:30.218013+00:00 |
| `reddit-monitor` | FRESH | 34503 | 2026-12-25T02:10:06.726978+00:00 |
| `geo-monitor` | FRESH | 843 | 2026-12-25T11:31:06.624104+00:00 |
| `politician-monitor` | FRESH | 10644 | 2026-12-25T08:47:46.119800+00:00 |
| `options-monitor` | MISSING | n/a | — |
| `options-exit-monitor` | FRESH | 222 | 2026-12-25T11:41:27.441320+00:00 |
| `price-monitor` | MISSING | n/a | — |
| `exit-monitor` | FRESH | 240 | 2026-12-25T11:41:09.610629+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

