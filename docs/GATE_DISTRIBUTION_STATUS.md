# Gate Distribution Status (v3.24.0)

**Generated:** `2026-12-06T13:50:46.106968+00:00`
**As of:** `2026-12-06T13:50:45.942805+00:00`
**Git HEAD:** `9e46a1d5c3cd5c870a0fbd15513f97194ed4632b`
**Window:** last 7 days
**Total ledger rows:** `18890`
**Shadow-eligible rows:** `0`

## Why `shadow_eligible_count = 0`

| Factor | Share % | Explanation |
|---|---|---|
| `confidence_decision=BLOCK` | 0.9% | 169/18890 rows blocked at the confidence gate (BLOCK) |

## Top 3 blockers overall

| Blocker | Count |
|---|---|
| `NO_BLOCKER` | 18890 |

## Top blocker per monitor

| Monitor | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-monitor` | `NO_BLOCKER` | 18890 | 100.0% |

## Top blocker per strategy

| Strategy | Top blocker | Count | Share |
|---|---|---|---|
| `crypto-momentum` | `NO_BLOCKER` | 18136 | 100.0% |
| `crypto-oversold-bounce` | `NO_BLOCKER` | 492 | 100.0% |
| `crypto-breakdown` | `NO_BLOCKER` | 262 | 100.0% |

## Rows by monitor

| Monitor | Count |
|---|---|
| `crypto-monitor` | 18890 |

## Rows by strategy

| Strategy | Count |
|---|---|
| `crypto-momentum` | 18136 |
| `crypto-oversold-bounce` | 492 |
| `crypto-breakdown` | 262 |

## Rows by risk_decision

| Risk decision | Count |
|---|---|
| `UNKNOWN` | 18890 |

## Rows by confidence_decision

| Confidence decision | Count |
|---|---|
| `OBSERVE_ONLY_SKIP` | 18620 |
| `BLOCK` | 169 |
| `ALERT_ONLY` | 101 |

## Rows by gate blocker

| Gate blocker | Count |
|---|---|
| `NO_BLOCKER` | 18890 |

## Rows by data-failure token

| Token | Count |
|---|---|
| (none) | 0 |

## Shadow eligibility distribution

| Bucket | Count |
|---|---|
| `risk_blocked` | 18890 |

## Actionable next-fix advice

| Priority | Hint |
|---|---|
| `P2` | 18620 OBSERVE_ONLY_SKIP rows present. Verify v3.24 confidence emitter promotes top-level fields (or extend readers to consume raw_signal.* sentinels). |

## Standing markers

- `EDGE_GATE_ENABLED=false`
- `ALLOW_BROKER_PAPER=false`
- `LIVE_TRADING_UNSUPPORTED`
- `NO_ORDER_PLACEMENT`
- `OBSERVATIONS_DO_NOT_COUNT_AS_OPPORTUNITIES`
- `REAL_MARKET_EVIDENCE_REMAINS_REQUIRED`
- `GATE_DISTRIBUTION_IS_READ_ONLY`
