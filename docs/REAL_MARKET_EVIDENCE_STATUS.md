# Real-Market Evidence Status (v3.23.0)

**Generated:** `2026-12-18T10:44:57.975289+00:00`
**As of:** `2026-12-18T10:44:57.899299+00:00`
**Git HEAD:** `2d364d03c2ecd809d9b0ff32f38457ec017ecafe`
**Current blocker:** **`NO_REAL_MARKET_DATA`**

## Opportunities today

| Metric | Value |
|---|---|
| Total ledger rows today | `1316` |
| Shadow-eligible today (risk_decision in (APPROVE,DETECTED) & confidence >= 0.50) | `0` |
| Observation records today (DO NOT count toward unlock) | `0` |

## By monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 1316 |

## By strategy

| Strategy | Count |
|---|---|
| `crypto-breakdown` | 36 |
| `crypto-momentum` | 1208 |
| `crypto-oversold-bounce` | 72 |

## By symbol (top 10)

| Symbol | Count |
|---|---|
| `ETH/USD` | 140 |
| `BCH/USD` | 140 |
| `AAVE/USD` | 140 |
| `BTC/USD` | 128 |
| `SOL/USD` | 128 |
| `AVAX/USD` | 128 |
| `LINK/USD` | 128 |
| `DOT/USD` | 128 |
| `LTC/USD` | 128 |
| `UNI/USD` | 128 |

## Confidence-score distribution

| Bucket | Count |
|---|---|
| `0.0-0.5` | 0 |
| `0.5-0.65` | 36 |
| `0.65-0.80` | 0 |
| `0.80+` | 0 |
| `null` | 1280 |

## Gate-decision distribution

| Decision | Count |
|---|---|
| `UNKNOWN` | 1316 |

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
| Last workflow run id | `50172691133` |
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
