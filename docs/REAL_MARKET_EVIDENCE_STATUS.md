# Real-Market Evidence Status (v3.23.0)

**Generated:** `2026-12-24T11:51:37.159700+00:00`
**As of:** `2026-12-24T11:51:37.091092+00:00`
**Git HEAD:** `f816ac630038256c6c88bbc9cf3d6bed65f3fbd2`
**Current blocker:** **`NO_REAL_MARKET_DATA`**

## Opportunities today

| Metric | Value |
|---|---|
| Total ledger rows today | `1432` |
| Shadow-eligible today (risk_decision in (APPROVE,DETECTED) & confidence >= 0.50) | `0` |
| Observation records today (DO NOT count toward unlock) | `0` |

## By monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 1432 |

## By strategy

| Strategy | Count |
|---|---|
| `crypto-breakdown` | 58 |
| `crypto-momentum` | 1330 |
| `crypto-oversold-bounce` | 44 |

## By symbol (top 10)

| Symbol | Count |
|---|---|
| `SOL/USD` | 153 |
| `BTC/USD` | 151 |
| `ETH/USD` | 141 |
| `AVAX/USD` | 141 |
| `LINK/USD` | 141 |
| `DOT/USD` | 141 |
| `LTC/USD` | 141 |
| `BCH/USD` | 141 |
| `UNI/USD` | 141 |
| `AAVE/USD` | 141 |

## Confidence-score distribution

| Bucket | Count |
|---|---|
| `0.0-0.5` | 0 |
| `0.5-0.65` | 22 |
| `0.65-0.80` | 0 |
| `0.80+` | 0 |
| `null` | 1410 |

## Gate-decision distribution

| Decision | Count |
|---|---|
| `UNKNOWN` | 1432 |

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
| Last workflow run id | `51421396830` |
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
