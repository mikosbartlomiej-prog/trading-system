# Gate Distribution Status (v3.24.0)

**Generated:** `2027-01-02T11:42:02.937225+00:00`
**As of:** `2027-01-02T11:42:02.755889+00:00`
**Git HEAD:** `ffda0c8ff2e735681822b12ab4e7b8e056874689`
**Window:** last 7 days
**Total ledger rows:** `18452`
**Shadow-eligible rows:** `0`

## Why `shadow_eligible_count = 0`

| Factor | Share % | Explanation |
|---|---|---|
| `confidence_decision=BLOCK` | 1.1% | 209/18452 rows blocked at the confidence gate (BLOCK) |

## Top 3 blockers overall

| Blocker | Count |
|---|---|
| `NO_BLOCKER` | 18452 |

## Top blocker per monitor

| Monitor | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-monitor` | `NO_BLOCKER` | 18452 | 100.0% |

## Top blocker per strategy

| Strategy | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-momentum` | `NO_BLOCKER` | 17724 | 100.0% |
| `crypto-oversold-bounce` | `NO_BLOCKER` | 584 | 100.0% |
| `crypto-breakdown` | `NO_BLOCKER` | 144 | 100.0% |

## Rows by monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 18452 |

## Rows by strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 17724 |
| `crypto-oversold-bounce` | 584 |
| `crypto-breakdown` | 144 |

## Rows by risk_decision

| Risk decision | Count |
|---|---|
| `UNKNOWN` | 18452 |

## Rows by confidence_decision

| Confidence decision | Count |
|---|---|
| `OBSERVE_ONLY_SKIP` | 18160 |
| `BLOCK` | 209 |
| `ALERT_ONLY` | 83 |

## Rows by gate blocker

| Gate blocker | Count |
|---|---|
| `NO_BLOCKER` | 18452 |

## Rows by data-failure token

| Token | Count |
|---|---|
| (none) | 0 |

## Shadow eligibility distribution

| Bucket | Count |
|---|---|
| `risk_blocked` | 18452 |

## Actionable next-fix advice

| Priority | Hint |
|---|---|
| `P2` | 18160 OBSERVE_ONLY_SKIP rows present. Verify v3.24 confidence emitter promotes top-level fields (or extend readers to consume raw_signal.* sentinels). |

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
- `GATE_DISTRIBUTION_IS_READ_ONLY`
