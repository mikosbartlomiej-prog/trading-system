# Gate Distribution Status (v3.24.0)

**Generated:** `2027-01-01T13:05:46.980506+00:00`
**As of:** `2027-01-01T13:05:46.775159+00:00`
**Git HEAD:** `7b5da4f9a6d20fa990d5e9fede6d5f71df1ba384`
**Window:** last 7 days
**Total ledger rows:** `18695`
**Shadow-eligible rows:** `0`

## Why `shadow_eligible_count = 0`

| Factor | Share % | Explanation |
|---|---|---|
| `confidence_decision=BLOCK` | 1.2% | 221/18695 rows blocked at the confidence gate (BLOCK) |

## Top 3 blockers overall

| Blocker | Count |
|---|---|
| `NO_BLOCKER` | 18695 |

## Top blocker per monitor

| Monitor | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-monitor` | `NO_BLOCKER` | 18695 | 100.0% |

## Top blocker per strategy

| Strategy | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-momentum` | `NO_BLOCKER` | 17941 | 100.0% |
| `crypto-oversold-bounce` | `NO_BLOCKER` | 610 | 100.0% |
| `crypto-breakdown` | `NO_BLOCKER` | 144 | 100.0% |

## Rows by monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 18695 |

## Rows by strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 17941 |
| `crypto-oversold-bounce` | 610 |
| `crypto-breakdown` | 144 |

## Rows by risk_decision

| Risk decision | Count |
|---|---|
| `UNKNOWN` | 18695 |

## Rows by confidence_decision

| Confidence decision | Count |
|---|---|
| `OBSERVE_ONLY_SKIP` | 18390 |
| `BLOCK` | 221 |
| `ALERT_ONLY` | 84 |

## Rows by gate blocker

| Gate blocker | Count |
|---|---|
| `NO_BLOCKER` | 18695 |

## Rows by data-failure token

| Token | Count |
|---|---|
| (none) | 0 |

## Shadow eligibility distribution

| Bucket | Count |
|---|---|
| `risk_blocked` | 18695 |

## Actionable next-fix advice

| Priority | Hint |
|---|---|
| `P2` | 18390 OBSERVE_ONLY_SKIP rows present. Verify v3.24 confidence emitter promotes top-level fields (or extend readers to consume raw_signal.* sentinels). |

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
- `GATE_DISTRIBUTION_IS_READ_ONLY`
