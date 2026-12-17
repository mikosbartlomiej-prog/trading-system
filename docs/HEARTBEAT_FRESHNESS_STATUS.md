# Heartbeat Freshness Status

- Generated at: `2026-12-17T11:12:14.594723+00:00`
- US market session: **CLOSED** (pre_market)
- Stale threshold in effect: `86400s`
- Exit code: `2`

- Summary: FRESH=9, STALE=1, MISSING=1, TOTAL=11

| Component | Status | Age (s) | Last seen |
|---|---|---|---|
| `crypto-monitor` | FRESH | 386 | 2026-12-17T11:05:48.295448+00:00 |
| `defense-monitor` | FRESH | 380 | 2026-12-17T11:05:54.755928+00:00 |
| `twitter-monitor` | FRESH | 372 | 2026-12-17T11:06:02.840834+00:00 |
| `reddit-monitor` | STALE | 103649 | 2026-12-16T06:24:45.706585+00:00 |
| `geo-monitor` | FRESH | 1572 | 2026-12-17T10:46:02.918054+00:00 |
| `politician-monitor` | FRESH | 10471 | 2026-12-17T08:17:43.570321+00:00 |
| `options-monitor` | FRESH | 49292 | 2026-12-16T21:30:42.555839+00:00 |
| `options-exit-monitor` | FRESH | 358 | 2026-12-17T11:06:16.166634+00:00 |
| `price-monitor` | FRESH | 49222 | 2026-12-16T21:31:52.458023+00:00 |
| `exit-monitor` | FRESH | 385 | 2026-12-17T11:05:49.690870+00:00 |
| `incident-pattern-detector` | MISSING | n/a | — |

## Standing markers

- EDGE_GATE_ENABLED = false
- ALLOW_BROKER_PAPER = false
- LIVE_TRADING_UNSUPPORTED
- NO_ORDER_PLACEMENT

_This report is observability-only. It never places orders, never imports `alpaca_orders`, never mutates runtime state._

