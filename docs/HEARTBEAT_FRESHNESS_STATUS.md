# Heartbeat Freshness Status

- Generated at: `2027-01-01T13:05:46.355921+00:00`
- US market session: **CLOSED** (pre_market)
- Stale threshold in effect: `86400s`
- Exit code: `0`

- Summary: FRESH=10, STALE=0, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 574 | 2027-01-01T12:56:12.427884+00:00 |
| `defense-monitor` | FRESH | 570 | 2027-01-01T12:56:16.249747+00:00 |
| `twitter-monitor` | FRESH | 255 | 2027-01-01T13:01:31.492224+00:00 |
| `reddit-monitor` | FRESH | 40526 | 2027-01-01T01:50:20.610689+00:00 |
| `geo-monitor` | FRESH | 267 | 2027-01-01T13:01:19.459859+00:00 |
| `politician-monitor` | FRESH | 1984 | 2027-01-01T12:32:42.711977+00:00 |
| `options-monitor` | FRESH | 248 | 2027-01-01T13:01:38.551216+00:00 |
| `options-exit-monitor` | FRESH | 271 | 2027-01-01T13:01:15.049453+00:00 |
| `price-monitor` | FRESH | 261 | 2027-01-01T13:01:25.325218+00:00 |
| `exit-monitor` | FRESH | 269 | 2027-01-01T13:01:17.047302+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

