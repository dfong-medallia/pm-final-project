# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Finalized product hypothesis

> Based on fleet dispatchers relaying reassignments through WhatsApp because changes take 8–15 minutes to reach drivers (BUG-2044), and on 31 minutes/day of manual workarounds (up from 9) and a Coordinator NPS drop from +18 to −12, I believe that getting reassignments to drivers in near real time for Fleet Dispatchers will result in dispatchers making route changes inside RouteLogic instead of through WhatsApp and calls, as measured by at least 80% of reassignments confirmed by the driver within 3 minutes of the dispatcher saving them. I will protect Core Dispatch CSAT (at or above 4.0) and Driver CSAT (at or above 4.0), and make a go/no-go decision after a 1-week baseline and a 6-week pilot across at least 3 accounts (including the at-risk enterprise account) and at least 300 reassignments.

**Decision rule:** Go if at least 80% of reassignments meet the 3-minute threshold by the end of the 6-week pilot and both CSAT guardrails hold. If either condition fails, stop and investigate the propagation path before scaling.

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| Median time from reassignment saved to driver confirmation | North-star | Baseline: 20% driver holdout group (no push), measured in a 1-week window, which also shows the time from sent to delivered; reduce from 8–15 min | Measures the core friction directly |
| % of reassignments confirmed by the driver within 3 min of save | Leading indicator | ≥ 80% | Concrete, measurable signal that the propagation gap is closing |
| % of reassignments followed by a call or WhatsApp message to the same driver within 15 min | Secondary (behavior) | Decreasing from baseline | Tests whether dispatchers actually stop using the workaround |
| Core Dispatch CSAT (coordinators) | Guardrail | ≥ 4.0 (current baseline 4.1) | Protects the existing base |
| Driver CSAT | Guardrail | ≥ 4.0 (current baseline 4.3) | Protects the receiving side of the workflow |

**Definition of "confirmed":** The driver explicitly taps Acknowledge on the updated route after the change is saved. Opening the route or receiving the push does not count. The time is taken at server receipt of the tap, measured from the latest save. Instrumentation must be in place before the baseline starts.

**M3 metric rules:**
- One M3 result per chain (one driver's reassignment), timed from the latest save. A new save before acknowledgement restarts the clock.
- Superseded versions are excluded from M3 and never go overdue.
- The clock does not pause while a push is undelivered. Offline time counts against the 3-minute window.
- Chains from low-signal routes (driver offline at save) are reported separately from the overall M3 figure.
- The readout needs at least 300 chains.
