# Gate Distribution Status (v3.24.0)

**Generated:** `2026-12-07T15:59:26.949630+00:00`
**As of:** `2026-12-07T15:59:26.701799+00:00`
**Git HEAD:** `80eba47cdb865802ce444f0e96ae02debed073a1`
**Window:** last 7 days
**Total ledger rows:** `19181`
**Shadow-eligible rows:** `0`

## Why `shadow_eligible_count = 0`

| Factor | Share % | Explanation |
|---|---|---|
| `confidence_decision=BLOCK` | 1.0% | 197/19181 rows blocked at the confidence gate (BLOCK) |

## Top 3 blockers overall

| Blocker | Count |
|---|---|
| `NO_BLOCKER` | 19181 |

## Top blocker per monitor

| Monitor | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-monitor` | `NO_BLOCKER` | 19181 | 100.0% |

## Top blocker per strategy

| Strategy | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-momentum` | `NO_BLOCKER` | 18296 | 100.0% |
| `crypto-oversold-bounce` | `NO_BLOCKER` | 574 | 100.0% |
| `crypto-breakdown` | `NO_BLOCKER` | 311 | 100.0% |

## Rows by monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 19181 |

## Rows by strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 18296 |
| `crypto-oversold-bounce` | 574 |
| `crypto-breakdown` | 311 |

## Rows by risk_decision

| Risk decision | Count |
|---|---|
| `UNKNOWN` | 19181 |

## Rows by confidence_decision

| Confidence decision | Count |
|---|---|
| `OBSERVE_ONLY_SKIP` | 18870 |
| `BLOCK` | 197 |
| `ALERT_ONLY` | 114 |

## Rows by gate blocker

| Gate blocker | Count |
|---|---|
| `NO_BLOCKER` | 19181 |

## Rows by data-failure token

| Token | Count |
|---|---|
| (none) | 0 |

## Shadow eligibility distribution

| Bucket | Count |
|---|---|
| `risk_blocked` | 19181 |

## Actionable next-fix advice

| Priority | Hint |
|---|---|
| `P2` | 18870 OBSERVE_ONLY_SKIP rows present. Verify v3.24 confidence emitter promotes top-level fields (or extend readers to consume raw_signal.* sentinels). |

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
- `GATE_DISTRIBUTION_IS_READ_ONLY`
