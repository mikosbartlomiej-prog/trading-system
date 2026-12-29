# Gate Distribution Status (v3.24.0)

**Generated:** `2026-12-29T12:57:37.460762+00:00`
**As of:** `2026-12-29T12:57:37.225673+00:00`
**Git HEAD:** `87db0850d020a8bae7b8630c4e1e61711402dd38`
**Window:** last 7 days
**Total ledger rows:** `18650`
**Shadow-eligible rows:** `0`

## Why `shadow_eligible_count = 0`

| Factor | Share % | Explanation |
|---|---|---|
| `confidence_decision=BLOCK` | 0.5% | 94/18650 rows blocked at the confidence gate (BLOCK) |

## Top 3 blockers overall

| Blocker | Count |
|---|---|
| `NO_BLOCKER` | 18650 |

## Top blocker per monitor

| Monitor | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-monitor` | `NO_BLOCKER` | 18650 | 100.0% |

## Top blocker per strategy

| Strategy | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-momentum` | `NO_BLOCKER` | 18054 | 100.0% |
| `crypto-oversold-bounce` | `NO_BLOCKER` | 380 | 100.0% |
| `crypto-breakdown` | `NO_BLOCKER` | 216 | 100.0% |

## Rows by monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 18650 |

## Rows by strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 18054 |
| `crypto-oversold-bounce` | 380 |
| `crypto-breakdown` | 216 |

## Rows by risk_decision

| Risk decision | Count |
|---|---|
| `UNKNOWN` | 18650 |

## Rows by confidence_decision

| Confidence decision | Count |
|---|---|
| `OBSERVE_ONLY_SKIP` | 18460 |
| `ALERT_ONLY` | 96 |
| `BLOCK` | 94 |

## Rows by gate blocker

| Gate blocker | Count |
|---|---|
| `NO_BLOCKER` | 18650 |

## Rows by data-failure token

| Token | Count |
|---|---|
| (none) | 0 |

## Shadow eligibility distribution

| Bucket | Count |
|---|---|
| `risk_blocked` | 18650 |

## Actionable next-fix advice

| Priority | Hint |
|---|---|
| `P2` | 18460 OBSERVE_ONLY_SKIP rows present. Verify v3.24 confidence emitter promotes top-level fields (or extend readers to consume raw_signal.* sentinels). |

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
- `GATE_DISTRIBUTION_IS_READ_ONLY`
