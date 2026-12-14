# Real-Market Evidence Status (v3.23.0)

**Generated:** `2026-12-14T21:25:12.553029+00:00`
**As of:** `2026-12-14T21:25:12.484140+00:00`
**Git HEAD:** `16d5d7d5295b6b11de90089faa073ac92a5c42db`
**Current blocker:** **`NO_REAL_MARKET_DATA`**

## Opportunities today

| Metric | Value |
|---|---|
| Total ledger rows today | `2535` |
| Shadow-eligible today (risk_decision in (APPROVE,DETECTED) & confidence >= 0.50) | `0` |
| Observation records today (DO NOT count toward unlock) | `0` |

## By monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 2535 |

## By strategy

| Strategy | Count |
|---|---|
| `crypto-breakdown` | 84 |
| `crypto-momentum` | 2405 |
| `crypto-oversold-bounce` | 46 |

## By symbol (top 10)

| Symbol | Count |
|---|---|
| `DOT/USD` | 262 |
| `UNI/USD` | 262 |
| `SOL/USD` | 261 |
| `BTC/USD` | 250 |
| `ETH/USD` | 250 |
| `AVAX/USD` | 250 |
| `LINK/USD` | 250 |
| `LTC/USD` | 250 |
| `BCH/USD` | 250 |
| `AAVE/USD` | 250 |

## Confidence-score distribution

| Bucket | Count |
|---|---|
| `0.0-0.5` | 35 |
| `0.5-0.65` | 0 |
| `0.65-0.80` | 0 |
| `0.80+` | 0 |
| `null` | 2500 |

## Gate-decision distribution

| Decision | Count |
|---|---|
| `UNKNOWN` | 2535 |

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
| Last workflow run id | `48942975682` |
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
