# Real-Market Evidence Status (v3.23.0)

**Generated:** `2026-12-10T20:01:22.014627+00:00`
**As of:** `2026-12-10T20:01:21.946597+00:00`
**Git HEAD:** `efbb5c471b08aa4b08d994531e3f522e4eb927ca`
**Current blocker:** **`NO_REAL_MARKET_DATA`**

## Opportunities today

| Metric | Value |
|---|---|
| Total ledger rows today | `2291` |
| Shadow-eligible today (risk_decision in (APPROVE,DETECTED) & confidence >= 0.50) | `0` |
| Observation records today (DO NOT count toward unlock) | `20` |

## By monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 2291 |

## By strategy

| Strategy | Count |
|---|---|
| `crypto-breakdown` | 12 |
| `crypto-momentum` | 2257 |
| `crypto-oversold-bounce` | 22 |

## By symbol (top 10)

| Symbol | Count |
|---|---|
| `UNI/USD` | 239 |
| `BTC/USD` | 228 |
| `ETH/USD` | 228 |
| `SOL/USD` | 228 |
| `AVAX/USD` | 228 |
| `LINK/USD` | 228 |
| `DOT/USD` | 228 |
| `LTC/USD` | 228 |
| `BCH/USD` | 228 |
| `AAVE/USD` | 228 |

## Confidence-score distribution

| Bucket | Count |
|---|---|
| `0.0-0.5` | 11 |
| `0.5-0.65` | 0 |
| `0.65-0.80` | 0 |
| `0.80+` | 0 |
| `null` | 2280 |

## Gate-decision distribution

| Decision | Count |
|---|---|
| `UNKNOWN` | 2291 |

## Data-failure signature (latest workflow_health diagnostic_token_counts)

| Token | Count |
|---|---|
| (none) | 0 |

## Progress toward N=50 unlock

| Metric | Value |
|---|---|
| `real_market_opportunities_count` (lifetime) | `0` |
| Target | `50` |
| Rolling window (days) | `3` |
| Rolling avg opportunities/day | `0.000` |
| Estimated days to N=50 | `UNKNOWN` |

## Workflow context

| Field | Value |
|---|---|
| Last workflow run id | `48472008594` |
| Last workflow run conclusion | `success` |
| Last collector status | `SHADOW_COLLECTION_SKIPPED_NO_MARKET_DATA` |
| Secrets status | `SECRETS_AVAILABLE` |

## Safety invariants

- `edge_gate_enabled`: `false`
- `allow_broker_paper`: `false`
- `live_trading_supported`: `false`
- `observations_count_as_opportunities`: `false`

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
