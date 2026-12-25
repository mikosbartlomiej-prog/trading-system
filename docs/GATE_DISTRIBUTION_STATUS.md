# Gate Distribution Status (v3.24.0)

**Generated:** `2026-12-25T11:45:10.519673+00:00`
**As of:** `2026-12-25T11:45:10.257308+00:00`
**Git HEAD:** `f27557978151199ceccd30879bb42086c2a34ec2`
**Window:** last 7 days
**Total ledger rows:** `18487`
**Shadow-eligible rows:** `0`

## Why `shadow_eligible_count = 0`

| Factor | Share % | Explanation |
|---|---|---|
| `confidence_decision=BLOCK` | 0.2% | 34/18487 rows blocked at the confidence gate (BLOCK) |

## Top 3 blockers overall

| Blocker | Count |
|---|---|
| `NO_BLOCKER` | 18487 |

## Top blocker per monitor

| Monitor | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-monitor` | `NO_BLOCKER` | 18487 | 100.0% |

## Top blocker per strategy

| Strategy | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-momentum` | `NO_BLOCKER` | 18074 | 100.0% |
| `crypto-oversold-bounce` | `NO_BLOCKER` | 212 | 100.0% |
| `crypto-breakdown` | `NO_BLOCKER` | 201 | 100.0% |

## Rows by monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 18487 |

## Rows by strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 18074 |
| `crypto-oversold-bounce` | 212 |
| `crypto-breakdown` | 201 |

## Rows by risk_decision

| Risk decision | Count |
|---|---|
| `UNKNOWN` | 18487 |

## Rows by confidence_decision

| Confidence decision | Count |
|---|---|
| `OBSERVE_ONLY_SKIP` | 18370 |
| `ALERT_ONLY` | 83 |
| `BLOCK` | 34 |

## Rows by gate blocker

| Gate blocker | Count |
|---|---|
| `NO_BLOCKER` | 18487 |

## Rows by data-failure token

| Token | Count |
|---|---|
| (none) | 0 |

## Shadow eligibility distribution

| Bucket | Count |
|---|---|
| `risk_blocked` | 18487 |

## Actionable next-fix advice

| Priority | Hint |
|---|---|
| `P2` | 18370 OBSERVE_ONLY_SKIP rows present. Verify v3.24 confidence emitter promotes top-level fields (or extend readers to consume raw_signal.* sentinels). |

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
- `GATE_DISTRIBUTION_IS_READ_ONLY`
