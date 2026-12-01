# Real-Market Evidence Status (v3.23.0)

**Generated:** `2026-12-01T22:59:35.252656+00:00`
**As of:** `2026-12-01T22:59:35.147227+00:00`
**Git HEAD:** `d73206f59eb1863ebd08fe9cffc71093596a3cbc`
**Current blocker:** **`NO_REAL_MARKET_DATA`**

## Opportunities today

| Metric | Value |
|---|---|
| Total ledger rows today | `2708` |
| Shadow-eligible today (risk_decision in (APPROVE,DETECTED) & confidence >= 0.50) | `0` |
| Observation records today (DO NOT count toward unlock) | `20` |

## By monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 2708 |

## By strategy

| Strategy | Count |
|---|---|
| `crypto-breakdown` | 12 |
| `crypto-momentum` | 2600 |
| `crypto-oversold-bounce` | 96 |

## By symbol (top 10)

| Symbol | Count |
|---|---|
| `LINK/USD` | 302 |
| `AAVE/USD` | 278 |
| `BTC/USD` | 266 |
| `ETH/USD` | 266 |
| `SOL/USD` | 266 |
| `AVAX/USD` | 266 |
| `DOT/USD` | 266 |
| `LTC/USD` | 266 |
| `BCH/USD` | 266 |
| `UNI/USD` | 266 |

## Confidence-score distribution

| Bucket | Count |
|---|---|
| `0.0-0.5` | 27 |
| `0.5-0.65` | 21 |
| `0.65-0.80` | 0 |
| `0.80+` | 0 |
| `null` | 2660 |

## Gate-decision distribution

| Decision | Count |
|---|---|
| `UNKNOWN` | 2708 |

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
| Last workflow run id | `46573337702` |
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
