# Gate Distribution Status (v3.24.0)

**Generated:** `2026-12-16T00:38:32.775444+00:00`
**As of:** `2026-12-16T00:38:32.635143+00:00`
**Git HEAD:** `05250b146c6f0df9daf25524f30ed030ebbfcc7c`
**Window:** last 7 days
**Total ledger rows:** `16774`
**Shadow-eligible rows:** `0`

## Why `shadow_eligible_count = 0`

| Factor | Share % | Explanation |
|---|---|---|
| `confidence_decision=BLOCK` | 0.3% | 58/16774 rows blocked at the confidence gate (BLOCK) |

## Top 3 blockers overall

| Blocker | Count |
|---|---|
| `NO_BLOCKER` | 16774 |

## Top blocker per monitor

| Monitor | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-monitor` | `NO_BLOCKER` | 16774 | 100.0% |

## Top blocker per strategy

| Strategy | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-momentum` | `NO_BLOCKER` | 16453 | 100.0% |
| `crypto-oversold-bounce` | `NO_BLOCKER` | 188 | 100.0% |
| `crypto-breakdown` | `NO_BLOCKER` | 133 | 100.0% |

## Rows by monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 16774 |

## Rows by strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 16453 |
| `crypto-oversold-bounce` | 188 |
| `crypto-breakdown` | 133 |

## Rows by risk_decision

| Risk decision | Count |
|---|---|
| `UNKNOWN` | 16774 |

## Rows by confidence_decision

| Confidence decision | Count |
|---|---|
| `OBSERVE_ONLY_SKIP` | 16668 |
| `BLOCK` | 58 |
| `ALERT_ONLY` | 48 |

## Rows by gate blocker

| Gate blocker | Count |
|---|---|
| `NO_BLOCKER` | 16774 |

## Rows by data-failure token

| Token | Count |
|---|---|
| (none) | 0 |

## Shadow eligibility distribution

| Bucket | Count |
|---|---|
| `risk_blocked` | 16774 |

## Actionable next-fix advice

| Priority | Hint |
|---|---|
| `P2` | 16668 OBSERVE_ONLY_SKIP rows present. Verify v3.24 confidence emitter promotes top-level fields (or extend readers to consume raw_signal.* sentinels). |

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
- `GATE_DISTRIBUTION_IS_READ_ONLY`
