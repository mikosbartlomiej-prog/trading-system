# Gate Distribution Status (v3.24.0)

**Generated:** `2026-12-28T13:36:02.450184+00:00`
**As of:** `2026-12-28T13:36:02.273906+00:00`
**Git HEAD:** `0aa4d064e2430f67c62193630f243a176a1f69fe`
**Window:** last 7 days
**Total ledger rows:** `18692`
**Shadow-eligible rows:** `0`

## Why `shadow_eligible_count = 0`

| Factor | Share % | Explanation |
|---|---|---|
| `confidence_decision=BLOCK` | 0.3% | 48/18692 rows blocked at the confidence gate (BLOCK) |

## Top 3 blockers overall

| Blocker | Count |
|---|---|
| `NO_BLOCKER` | 18692 |

## Top blocker per monitor

| Monitor | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-monitor` | `NO_BLOCKER` | 18692 | 100.0% |

## Top blocker per strategy

| Strategy | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-momentum` | `NO_BLOCKER` | 18272 | 100.0% |
| `crypto-oversold-bounce` | `NO_BLOCKER` | 264 | 100.0% |
| `crypto-breakdown` | `NO_BLOCKER` | 156 | 100.0% |

## Rows by monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 18692 |

## Rows by strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 18272 |
| `crypto-oversold-bounce` | 264 |
| `crypto-breakdown` | 156 |

## Rows by risk_decision

| Risk decision | Count |
|---|---|
| `UNKNOWN` | 18692 |

## Rows by confidence_decision

| Confidence decision | Count |
|---|---|
| `OBSERVE_ONLY_SKIP` | 18560 |
| `ALERT_ONLY` | 84 |
| `BLOCK` | 48 |

## Rows by gate blocker

| Gate blocker | Count |
|---|---|
| `NO_BLOCKER` | 18692 |

## Rows by data-failure token

| Token | Count |
|---|---|
| (none) | 0 |

## Shadow eligibility distribution

| Bucket | Count |
|---|---|
| `risk_blocked` | 18692 |

## Actionable next-fix advice

| Priority | Hint |
|---|---|
| `P2` | 18560 OBSERVE_ONLY_SKIP rows present. Verify v3.24 confidence emitter promotes top-level fields (or extend readers to consume raw_signal.* sentinels). |

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
- `GATE_DISTRIBUTION_IS_READ_ONLY`
