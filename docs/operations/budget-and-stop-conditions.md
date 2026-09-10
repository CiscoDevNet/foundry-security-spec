# Budget & Stop Conditions

**Audience:** a platform engineer implementing the budget governor ([`spec.md` §9.3](../../spec.md#93-budget)) and yield-gated auto-stop ([`spec.md` §9.4](../../spec.md#94-yield-auto-stop)) without misimplementing [Principle VI](../../constitution.md#vi-coverage-before-yield).

The conjunction "yield low AND coverage complete AND minimum runtime AND trailing window full" is the only correct auto-stop condition. This page is the worked-example companion to that conjunction.

---

## Budget tracking (§9.3)

### Required signals

The Orchestrator must track and surface:

- [ ] Cumulative settled LLM spend across all runs of an evaluation, in currency.
- [ ] Outstanding cost reservations for admitted calls that have not settled.
- [ ] Cumulative active wall-clock runtime across all runs, excluding operator-requested pauses and without multiplying time by fleet width.
- [ ] Per-call cost attribution (FR-113), including which fraction is provider-reported vs estimated.
- [ ] Whether spend admission is open or closed and the durable reason for the latest stop decision.

### Cost attribution

For every model call, record:

- Stable local call id; provider request id when one is available.
- Role (`detector`, `triager`, etc.) and agent instance.
- Tool name (if applicable).
- Provider and model (in case you have multiple — though Principle V cautions against multi-provider abstraction).
- Request, completion, or failure timestamps and outcome.
- Token count by category when reported (input, output, cached input, reasoning).
- Immutable rate-card identity and reserved maximum cost.
- Reported cost OR estimated settled cost from token rates.
- Whether reported or estimated.

Record a separately billed retry as a new call. Make ingestion idempotent on the local call id so replaying one accounting event cannot charge the evaluation twice.

The "fraction estimated" surfacing requirement (FR-113) exists because internal estimates drift from provider invoices. Compute it by currency value — `estimated settled cost / total settled cost` — rather than by number of calls. A thousand cheap estimated calls should not obscure one expensive provider-reported call, or vice versa.

### Admission, reservation, and settlement

A check performed only after provider calls return is not a hard spend ceiling in a concurrent fleet. Every spend-creating call therefore passes through one atomic admission path:

```text
admit(call_id, maximum_cost):
  transaction:
    return prior result if call_id already exists
    deny if admission is closed
    deny if cap is set and settled + reserved + maximum_cost > cap
    persist reservation(call_id, maximum_cost, rate_card_id)
    reserved += maximum_cost
  dispatch provider call

settle(call_id, actual_or_estimated_cost):
  transaction:
    return prior result if call_id is already settled
    reserved -= reservation(call_id)
    settled += actual_or_estimated_cost
    persist settlement exactly once
    if actual_or_estimated_cost > reservation(call_id):
      close admission and surface a degraded-state discrepancy
```

The maximum is computed from the complete request, including its maximum output-token allowance, every billable token category, and an immutable snapshot of the applicable provider/model rates. If the spend cap is unset, the same ledger path records and settles the reservation but does not reject for insufficient budget.

Reservation is budget admission, not rate governance. It answers “has the operator authorized enough total spend for this call?” It does not answer “how fast may we call the provider?” and therefore does not conflict with Principle V or FR-105.

### Active runtime

Runtime is elapsed evaluation time, not aggregate agent-process time:

- Start or resume advances the active-runtime clock.
- An operator-requested pause freezes it.
- Ten agents running concurrently for one hour add one hour, not ten.
- Restarting a run continues the same evaluation's cumulative clock unless the operator explicitly resets it.
- Reaching the runtime cap closes spend admission and begins shutdown within one governor polling interval; already-reserved calls still settle.

### Budget caps

- [ ] Cap configurable for both spend and runtime ([FR-112](../../spec.md#93-budget)).
- [ ] Default unset (unlimited) ([FR-114](../../spec.md#93-budget)).
- [ ] Pre-flight warning when both are unset ([FR-114](../../spec.md#93-budget)).
- [ ] Atomic denial before a new call would reserve beyond the spend cap ([FR-112a](../../spec.md#93-budget)).
- [ ] Spend admission closes and shutdown begins when either cap is reached.

### Refusing a re-run after a hit cap

[FR-011](../../spec.md#51-orchestrator): the Orchestrator MUST refuse to start a new evaluation run after a hard-cap stop unless the exhausted cap has been raised enough to admit work or the operator explicitly resets the corresponding cumulative accounting. The error message must identify the cap, show current settled/reserved spend or active runtime, and say how to raise or reset it.

This prevents the operator from blindly restarting a runaway run while preserving an explicit, auditable recovery path.

---

## Yield definition (§9.4)

[FR-115](../../spec.md#94-yield-auto-stop): trailing yield = severity-weighted, exploited-multiplied confirmed findings divided by settled spend, over a trailing spend window.

```
yield(t) = ΣᵢweightedSeverity(findingᵢ) × exploitedMultiplier(findingᵢ)
                                  ÷
                  settled spend in trailing window W
```

Where:

- The accounting events are ordered chronologically by settlement timestamp, with a durable sequence id breaking ties.
- The window is the newest suffix whose spend is at least `W` and would be below `W` if its oldest event were removed.
- The sum runs over confirmed findings whose `true-positive` confirmation timestamp falls between the oldest included event's settlement timestamp and now.
- Before cumulative settled spend reaches `W`, the window is not full and yield cannot trigger auto-stop.
- Because calls are indivisible, the denominator may exceed `W` by the oldest included call's cost; consumers must use that actual denominator.
- `weightedSeverity` follows a geometric scale (FR-117 rationale): roughly 3.15× per tier, calibrated against multi-year bug-bounty payout ratios.
- `exploitedMultiplier` is 2× for findings with `exploited=true`.

### Worked example: a five-tier severity scheme

| Tier | Weight (≈3.15× per tier) |
|---|---|
| Critical | 100 |
| High | 32 |
| Medium | 10 |
| Low | 3 |
| Informational | 1 |

(`exploited` doubles the weight at any tier.)

A trailing window of $1,000 spend that contains:

- 1 Critical, exploited
- 2 High
- 1 Medium

Yields:

```
yield = (100 × 2 + 32 × 2 + 10) / 1000
      = 274 / 1000
      = 0.274
```

The threshold is operator-set ([FR-117](../../spec.md#94-yield-auto-stop)). If the operator's threshold is 0.05, this evaluation is well above it and should not auto-stop.

---

## Auto-stop conjunction (§9.4 / FR-116)

The Orchestrator halts only when **all** of the following hold:

| Condition | Source | Why |
|---|---|---|
| (a) At least one full trailing window of spend has accumulated. | Budget governor. | Without this, the metric is noise. |
| (b) Configured minimum runtime has elapsed. | Budget governor. | Without this, an early dry spell kills a young evaluation. |
| (c) Coverage-complete flag is set. | Coverage-Guide ([§5.7](../../spec.md#57-coverage-guide)). | Without this, "we found nothing in the first six hours" stops the run before the work was done. |
| (d) Trailing yield falls below the operator-set threshold. | Computed continuously. | The actual "we appear to be done" signal. |

### Worked example: stop, do not stop

#### Scenario 1: stop

Six hours into an evaluation. Coverage-Guide has set the coverage-complete flag (every checklist item attempted). Trailing window is full. Yield over the last $200 of spend is 0.02. Operator threshold is 0.05.

- (a) ✓ trailing window full.
- (b) ✓ 6h > minimum.
- (c) ✓ coverage-complete.
- (d) ✓ yield 0.02 < threshold 0.05.

**Auto-stop fires.** Honest done signal: we looked everywhere and the rate of new findings has flatlined.

#### Scenario 2: do not stop

Two hours into an evaluation. Trailing yield is 0.01 (very low). Coverage flag is *not* set (Detector and exploratory roles have not yet attempted half the targeted areas).

- (a) Maybe.
- (b) Probably ✓ (depends on minimum runtime configuration).
- (c) ✗ coverage not complete.
- (d) ✓ yield below threshold.

**Auto-stop does not fire.** Stopping here would mean ending an evaluation that has not yet done the requested work — exactly the failure Principle VI prevents.

#### Scenario 3: nearly there

Eight hours in. Yield 0.04 (just under threshold). Coverage 95% complete (a few areas still being attempted). Trailing window full.

- (a) ✓
- (b) ✓
- (c) ✗ coverage not yet complete (95% ≠ 100%).
- (d) ✓.

**Auto-stop does not fire.** The remaining 5% of coverage work continues; if yield rises above threshold during that work, condition (d) flips and stop is averted naturally. If it does not, stop fires once coverage flag flips.

---

## Stop transition and hot reload

Every hard-cap or low-yield decision uses one idempotent state transition:

1. Atomically close admission of new spend-creating calls.
2. Persist one stop reason and a snapshot of settled spend, reservations, active runtime, coverage, and yield.
3. Signal the Orchestrator to drain.
4. Allow already-reserved calls to settle; do not admit cleanup calls that create new LLM spend.
5. Perform bounded non-LLM cleanup, release claims, and stop.

Budget hot reload keeps the same accounting history:

- Lowering a spend cap below `settled + reserved`, or a runtime cap below active runtime, invokes the stop transition immediately.
- Raising the cap that caused the prior hard stop clears the FR-011 restart block.
- Removing a cap makes that dimension unlimited but does not erase what was consumed.
- Resetting cumulative accounting is a separate explicit operator action and must be durably recorded.

---

## Yield-window and minimum-runtime tuning

### Trailing window

The window must be wide enough that yield is not dominated by single findings, but narrow enough to track changes responsively.

- **Too narrow:** yield jumps wildly on each finding; auto-stop oscillates near the threshold.
- **Too wide:** yield smooths; auto-stop fires late or never.

Reasonable default: $50–$500 of spend (one or two hours of full-fleet operation). Tune per target.

### Minimum runtime

The minimum runtime gate prevents auto-stop from firing on the first hour, when nothing has had time to ramp up.

Reasonable default: 30 minutes for small targets; 2+ hours for large targets. Tune per target.

### Severity weights

[FR-117](../../spec.md#94-yield-auto-stop) is explicit: weights should track the relative real-world value of findings at each tier.

- Geometric scale (constant ratio, ~3.15× per tier per the seed authors).
- 2× multiplier for `exploited` (reflects higher reviewer trust per [Principle VII](../../constitution.md#vii-exploited-means-demonstrated)).
- **Do not** default to a linear scale (1, 2, 3, 4, 5). Linear scales let low-severity volume dominate yield, which is wrong economically.

---

## Coverage-complete: what "coverage" means

The coverage flag is set by the Coverage-Guide ([§5.7](../../spec.md#57-coverage-guide)) based on the substrate's actual contents — every checklist item has been credibly attempted. Specifically:

- It does NOT mean "no bugs remain" (no system can know that).
- It DOES mean "the (area × technique) checklist the operator configured has each cell attempted by some agent".
- It is computed from the coverage log ([FR-046](../../spec.md#54-detector)), which is append-only.

Forbidden:

- Setting the flag based on agent claims that "this area is covered" — those are advisory ([Principle X](../../constitution.md#x-the-operator-outranks-every-agent), [FR-102](../../spec.md#83-inter-agent-communication)).
- Setting the flag manually to satisfy auto-stop.
- Inferring coverage from yield ("yield is low therefore coverage must be done") — that is exactly the inversion Principle VI prevents.

---

## Anti-patterns

| Pattern | Why it fails |
|---|---|
| Auto-stop on yield alone. | Fires on the first dry spell; kills young evaluations. |
| Auto-stop on runtime alone. | Says nothing about whether the work was done. |
| Setting coverage-complete to suppress auto-stop. | Defeats the conjunction; reproduces the failure Principle VI exists for. |
| Linear severity scale. | Low-severity volume dominates yield economically. |
| Per-call cost without role attribution. | Cannot identify where spend is going (FR-123 violated). |
| Checking the spend cap only after calls return. | Concurrent in-flight calls can overshoot the supposed hard ceiling. |
| Counting calls rather than using idempotent call ids. | Retries and replayed events can charge the same work twice. |
| Treating runtime as the sum of agent runtimes. | Increasing fleet width burns a time budget faster without increasing elapsed evaluation time. |
| Recomputing historical estimates with today's prices. | Identical accounting history changes when a provider updates its rates. |
| Pre-throttling LLM calls below provider limit "to control budget". | Forbidden — Principle V. Use the budget cap, not the rate cap, to control spend. |

## Conformance cases

| Case | Required assertion |
|---|---|
| Twenty calls concurrently request reservations whose sum exceeds the remaining cap. | The serialized admitted reservations fit within the cap; every denied call is rejected before provider dispatch. |
| The same settlement event is delivered twice. | Settled spend changes once. |
| A retry is separately billed by the provider. | The retry has a distinct local call id and both billable attempts appear once. |
| The evaluation is paused for one hour. | Active runtime does not advance during the pause. |
| Ten agents run for one hour. | Active runtime advances by one hour, not ten. |
| Two consumers replay the same ordered accounting and finding events. | Both select the same trailing suffix and compute the same yield. |
| A cap is lowered below settled spend plus reservations. | Admission closes immediately, one stop reason is persisted, and repeated checks do not create additional stop records. |
| A cap is raised after a cap-triggered stop. | FR-011's restart block clears while cumulative accounting remains unchanged. |

## See also

- [`observability-checklist.md`](observability-checklist.md) — surfacing yield, coverage, and budget on the dashboard.
- [`sandbox-patterns.md`](sandbox-patterns.md) — sandbox patterns; budget and sandbox are independent concerns.
- [`../architecture/role-interactions.md#3-coverage-guide-feedback-loop`](../architecture/role-interactions.md#3-coverage-guide-feedback-loop) — the Coverage-Guide flow.
- [`../principles/anti-patterns.md#vi-coverage-before-yield`](../principles/anti-patterns.md#vi-coverage-before-yield) — failure modes when the conjunction is dropped.
- [`../../spec.md#94-yield-auto-stop`](../../spec.md#94-yield-auto-stop) — canonical requirements.
