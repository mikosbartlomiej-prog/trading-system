# Heartbeat Freshness Status

- Generated at: `2026-12-23T11:46:00.412921+00:00`
- US market session: **CLOSED** (pre_market)
- Stale threshold in effect: `86400s`
- Exit code: `0`

- Summary: FRESH=10, STALE=0, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 278 | 2026-12-23T11:41:22.880035+00:00 |
| `defense-monitor` | FRESH | 269 | 2026-12-23T11:41:31.292401+00:00 |
| `twitter-monitor` | FRESH | 265 | 2026-12-23T11:41:35.597203+00:00 |
| `reddit-monitor` | FRESH | 41422 | 2026-12-23T00:15:38.270266+00:00 |
| `geo-monitor` | FRESH | 874 | 2026-12-23T11:31:26.304352+00:00 |
| `politician-monitor` | FRESH | 11109 | 2026-12-23T08:40:51.051558+00:00 |
| `options-monitor` | FRESH | 42430 | 2026-12-22T23:58:50.029723+00:00 |
| `options-exit-monitor` | FRESH | 280 | 2026-12-23T11:41:20.432487+00:00 |
| `price-monitor` | FRESH | 42418 | 2026-12-22T23:59:01.933781+00:00 |
| `exit-monitor` | FRESH | 285 | 2026-12-23T11:41:15.509818+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

