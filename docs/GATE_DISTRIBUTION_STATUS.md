# Gate Distribution Status (v3.24.0)

**Generated:** `2026-12-08T15:48:58.932760+00:00`
**As of:** `2026-12-08T15:48:58.691100+00:00`
**Git HEAD:** `5df2a1b000a1a961940c6509397fb247714742a2`
**Window:** last 7 days
**Total ledger rows:** `19141`
**Shadow-eligible rows:** `0`

## Why `shadow_eligible_count = 0`

| Factor | Share % | Explanation |
|---|---|---|
| `confidence_decision=BLOCK` | 1.0% | 182/19141 rows blocked at the confidence gate (BLOCK) |

## Top 3 blockers overall

| Blocker | Count |
|---|---|
| `NO_BLOCKER` | 19141 |

## Top blocker per monitor

| Monitor | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-monitor` | `NO_BLOCKER` | 19141 | 100.0% |

## Top blocker per strategy

| Strategy | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-momentum` | `NO_BLOCKER` | 18163 | 100.0% |
| `crypto-oversold-bounce` | `NO_BLOCKER` | 574 | 100.0% |
| `crypto-breakdown` | `NO_BLOCKER` | 404 | 100.0% |

## Rows by monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 19141 |

## Rows by strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 18163 |
| `crypto-oversold-bounce` | 574 |
| `crypto-breakdown` | 404 |

## Rows by risk_decision

| Risk decision | Count |
|---|---|
| `UNKNOWN` | 19141 |

## Rows by confidence_decision

| Confidence decision | Count |
|---|---|
| `OBSERVE_ONLY_SKIP` | 18830 |
| `BLOCK` | 182 |
| `ALERT_ONLY` | 129 |

## Rows by gate blocker

| Gate blocker | Count |
|---|---|
| `NO_BLOCKER` | 19141 |

## Rows by data-failure token

| Token | Count |
|---|---|
| (none) | 0 |

## Shadow eligibility distribution

| Bucket | Count |
|---|---|
| `risk_blocked` | 19141 |

## Actionable next-fix advice

| Priority | Hint |
|---|---|
| `P2` | 18830 OBSERVE_ONLY_SKIP rows present. Verify v3.24 confidence emitter promotes top-level fields (or extend readers to consume raw_signal.* sentinels). |

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
- `GATE_DISTRIBUTION_IS_READ_ONLY`
