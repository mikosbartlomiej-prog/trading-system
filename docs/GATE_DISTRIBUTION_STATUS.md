# Gate Distribution Status (v3.24.0)

**Generated:** `2026-12-17T11:12:15.413772+00:00`
**As of:** `2026-12-17T11:12:15.132602+00:00`
**Git HEAD:** `67bc59f8c73717e84716acea2649701cff131263`
**Window:** last 7 days
**Total ledger rows:** `18073`
**Shadow-eligible rows:** `0`

## Why `shadow_eligible_count = 0`

| Factor | Share % | Explanation |
|---|---|---|
| `confidence_decision=BLOCK` | 0.3% | 47/18073 rows blocked at the confidence gate (BLOCK) |

## Top 3 blockers overall

| Blocker | Count |
|---|---|
| `NO_BLOCKER` | 18073 |

## Top blocker per monitor

| Monitor | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-monitor` | `NO_BLOCKER` | 18073 | 100.0% |

## Top blocker per strategy

| Strategy | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-momentum` | `NO_BLOCKER` | 17786 | 100.0% |
| `crypto-oversold-bounce` | `NO_BLOCKER` | 166 | 100.0% |
| `crypto-breakdown` | `NO_BLOCKER` | 121 | 100.0% |

## Rows by monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 18073 |

## Rows by strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 17786 |
| `crypto-oversold-bounce` | 166 |
| `crypto-breakdown` | 121 |

## Rows by risk_decision

| Risk decision | Count |
|---|---|
| `UNKNOWN` | 18073 |

## Rows by confidence_decision

| Confidence decision | Count |
|---|---|
| `OBSERVE_ONLY_SKIP` | 17978 |
| `ALERT_ONLY` | 48 |
| `BLOCK` | 47 |

## Rows by gate blocker

| Gate blocker | Count |
|---|---|
| `NO_BLOCKER` | 18073 |

## Rows by data-failure token

| Token | Count |
|---|---|
| (none) | 0 |

## Shadow eligibility distribution

| Bucket | Count |
|---|---|
| `risk_blocked` | 18073 |

## Actionable next-fix advice

| Priority | Hint |
|---|---|
| `P2` | 17978 OBSERVE_ONLY_SKIP rows present. Verify v3.24 confidence emitter promotes top-level fields (or extend readers to consume raw_signal.* sentinels). |

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
- `GATE_DISTRIBUTION_IS_READ_ONLY`
