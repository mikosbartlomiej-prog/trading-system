# Heartbeat Freshness Status

- Generated at: `2027-01-02T11:42:02.432060+00:00`
- US market session: **CLOSED** (weekend)
- Stale threshold in effect: `86400s`
- Exit code: `0`

- Summary: FRESH=10, STALE=0, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 336 | 2027-01-02T11:36:25.986179+00:00 |
| `defense-monitor` | FRESH | 336 | 2027-01-02T11:36:26.355495+00:00 |
| `twitter-monitor` | FRESH | 313 | 2027-01-02T11:36:49.740531+00:00 |
| `reddit-monitor` | FRESH | 33414 | 2027-01-02T02:25:08.579169+00:00 |
| `geo-monitor` | FRESH | 3426 | 2027-01-02T10:44:56.265949+00:00 |
| `politician-monitor` | FRESH | 7720 | 2027-01-02T09:33:22.787751+00:00 |
| `options-monitor` | FRESH | 54111 | 2027-01-01T20:40:11.271283+00:00 |
| `options-exit-monitor` | FRESH | 341 | 2027-01-02T11:36:21.709939+00:00 |
| `price-monitor` | FRESH | 35953 | 2027-01-02T01:42:49.828890+00:00 |
| `exit-monitor` | FRESH | 341 | 2027-01-02T11:36:21.419559+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

