# Real-Market Evidence Status (v3.23.0)

**Generated:** `2026-12-06T13:50:45.772745+00:00`
**As of:** `2026-12-06T13:50:45.707869+00:00`
**Git HEAD:** `9e46a1d5c3cd5c870a0fbd15513f97194ed4632b`
**Current blocker:** **`NO_REAL_MARKET_DATA`**

## Opportunities today

| Metric | Value |
|---|---|
| Total ledger rows today | `1731` |
| Shadow-eligible today (risk_decision in (APPROVE,DETECTED) & confidence >= 0.50) | `0` |
| Observation records today (DO NOT count toward unlock) | `0` |

## By monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 1731 |

## By strategy

| Strategy | Count |
|---|---|
| `crypto-breakdown` | 192 |
| `crypto-momentum` | 1377 |
| `crypto-oversold-bounce` | 162 |

## By symbol (top 10)

| Symbol | Count |
|---|---|
| `LINK/USD` | 190 |
| `AVAX/USD` | 177 |
| `AAVE/USD` | 177 |
| `SOL/USD` | 176 |
| `LTC/USD` | 176 |
| `BTC/USD` | 175 |
| `ETH/USD` | 165 |
| `DOT/USD` | 165 |
| `BCH/USD` | 165 |
| `UNI/USD` | 165 |

## Confidence-score distribution

| Bucket | Count |
|---|---|
| `0.0-0.5` | 60 |
| `0.5-0.65` | 21 |
| `0.65-0.80` | 0 |
| `0.80+` | 0 |
| `null` | 1650 |

## Gate-decision distribution

| Decision | Count |
|---|---|
| `UNKNOWN` | 1731 |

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
| Last workflow run id | `47429945241` |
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
