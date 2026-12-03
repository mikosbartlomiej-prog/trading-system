# Gate Distribution Status (v3.24.0)

**Generated:** `2026-12-03T04:08:50.853865+00:00`
**As of:** `2026-12-03T04:08:50.589806+00:00`
**Git HEAD:** `e6f381ea831a06efdcde507a5af5050383a2f3b4`
**Window:** last 7 days
**Total ledger rows:** `17564`
**Shadow-eligible rows:** `0`

## Why `shadow_eligible_count = 0`

| Factor | Share % | Explanation |
|---|---|---|
| `confidence_decision=BLOCK` | 0.3% | 51/17564 rows blocked at the confidence gate (BLOCK) |

## Top 3 blockers overall

| Blocker | Count |
|---|---|
| `NO_BLOCKER` | 17564 |

## Top blocker per monitor

| Monitor | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-monitor` | `NO_BLOCKER` | 17564 | 100.0% |

## Top blocker per strategy

| Strategy | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-momentum` | `NO_BLOCKER` | 17211 | 100.0% |
| `crypto-oversold-bounce` | `NO_BLOCKER` | 188 | 100.0% |
| `crypto-breakdown` | `NO_BLOCKER` | 165 | 100.0% |

## Rows by monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 17564 |

## Rows by strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 17211 |
| `crypto-oversold-bounce` | 188 |
| `crypto-breakdown` | 165 |

## Rows by risk_decision

| Risk decision | Count |
|---|---|
| `UNKNOWN` | 17564 |

## Rows by confidence_decision

| Confidence decision | Count |
|---|---|
| `OBSERVE_ONLY_SKIP` | 17470 |
| `BLOCK` | 51 |
| `ALERT_ONLY` | 43 |

## Rows by gate blocker

| Gate blocker | Count |
|---|---|
| `NO_BLOCKER` | 17564 |

## Rows by data-failure token

| Token | Count |
|---|---|
| (none) | 0 |

## Shadow eligibility distribution

| Bucket | Count |
|---|---|
| `risk_blocked` | 17564 |

## Actionable next-fix advice

| Priority | Hint |
|---|---|
| `P2` | 17470 OBSERVE_ONLY_SKIP rows present. Verify v3.24 confidence emitter promotes top-level fields (or extend readers to consume raw_signal.* sentinels). |

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
- `GATE_DISTRIBUTION_IS_READ_ONLY`
