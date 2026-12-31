# GTM Launch Plan, RouteLogic (B2B)

| Field | Value |
|---|---|
| Feature | Driver Alert + Acknowledgement (v1): when a dispatcher saves a route change, the driver gets a push that opens the updated route with changed stops highlighted. The driver taps Acknowledge once, and the dispatch board shows "Confirmed mm:ss." |
| Goal | Engagement: move dispatchers' route changes back into RouteLogic |
| Launch tier | M, Targeted (pilot, 3 accounts). Re-tier for general availability at the Week 6 go decision. |

## Goal & Audience
- **Goal:** Engagement. This feature goes to accounts that already pay for RouteLogic, so brand awareness and new revenue aren't the aim. The problem is that frontline usage is falling. Dispatchers run reassignments over calls and WhatsApp because changes take 8–15 min to reach drivers (BUG-2044). That costs them about 31 min/day in workarounds, and Coordinator NPS has dropped from +18 to −12. Our largest account is trialing a leaner competitor. **The launch succeeds if dispatchers stop calling or texting drivers to confirm route changes and trust the board instead** (main metric below).
- **Target audience:**
  - **Main audience A: Fleet Dispatchers** at the 3 pilot accounts (~[TBD] people), including the at-risk enterprise account. They make live route changes and today confirm them by phone or WhatsApp. *Desired behavior:* make the change in RouteLogic and trust "Confirmed" instead of calling.
  - **Main audience B: Route drivers** on those accounts (~[TBD] people, 80% in the treatment group). The board status is only trustworthy if they acknowledge, so they are a main audience with their own adoption target, not a secondary one. *Desired behavior:* open the push and tap Acknowledge within 3:00.
  - **Stakeholder: the enterprise account's [Ops/Fleet Manager, name TBD]**, who decides the renewal. They need proof of results, not a walkthrough. *Desired outcome:* sees results at the Week 6 readout and agrees to be a reference.
  - **Holdout note:** 20% of drivers get no push. Their dispatchers will keep seeing "Not confirmed" for them and will keep calling. Every dispatcher-facing asset must explain this, or dispatchers will conclude the board is unreliable.
  - **Naming:** "Coordinator" NPS and "Fleet Dispatcher" refer to [TBD: the same role / different roles]. If different, state how a dispatcher win shows up in coordinator NPS.

## Launch Tier
- **M, Targeted (pilot).** The reach is narrow: one persona on 3 pilot accounts, delivered in-product to existing customers. The revenue stakes are high because the largest enterprise account is evaluating a competitor:
  - Account ARR: [TBD]
  - Renewal date: [TBD]
  - Competitor trial end date: [TBD]. **If the trial ends before the Week 6 readout, the timeline must be pulled forward or the CSM must ask for an extension.**

  Silence would also be costly. If dispatchers don't know the board now shows confirmation, they keep calling drivers and the feature looks like it failed. If drivers aren't briefed, they ignore the push. Press or paid campaigns (L/XL) would be over-investment for a pilot-stage v1 that hasn't hit its ship criteria yet.
- **Re-tier at Week 6:** a "go" triggers a separate tier decision for the general-availability rollout to all accounts.

## Channels
| # | Channel | Audience | How it reaches them | Owner |
|---|---|---|---|---|
| 1 | **Owned: in-product walkthrough** on the dispatch board | Dispatchers | "What's new" walkthrough explaining the status sequence, the Overdue flag at 3:00, and why holdout drivers show no confirmation. Shown on first board load after the flag turns on. Completion is tracked. | Designer (build), PM (copy) |
| 2 | **Owned: driver first-run prompt + notification-permission check** | Drivers | First-run prompt explaining the push and Acknowledge. **If notifications are off, the push never arrives and the prompt never appears**, so the app also checks permission and shows an in-app banner asking the driver to turn notifications on. | Designer (build), Eng (permission check) |
| 3 | **Owned: depot / shift briefing + quick-start card** | Drivers | Drivers are at the depot and in the cab, not in email. Each account's fleet supervisor runs a 5-min briefing at shift start in launch week and hands out the card. | Fleet supervisor at each account (customer side, names TBD), coordinated by CS lead |
| 4 | **Owned: CSM email** | Account admins / managers (not dispatchers) | Sent launch day: what changed, what dispatchers will see, the holdout, and the Week 6 readout date. | Enterprise CSM (+ CSMs for the other 2 accounts) |
| 5 | **Earned: CSM-carried reference story** | Other pilot accounts; enterprise renewal | Dispatcher champions at the enterprise account have used the feature by ~Week 5. Dispatchers at different companies don't talk to each other, so the story travels through CSMs in account reviews and the renewal conversation. Scheduled for Week 6+, only if it's a go. | CS lead (champions), Enterprise CSM (story) |
| — | **Paid: none** | — | Every target user can be reached in-product or through CS, so paid would be waste. | — |

## Enablement & Assets
| Asset | Owner | Due |
|---|---|---|
| 15-min onboarding session per account (dispatchers) | CS lead | Week 2–3, before flag-on |
| One-page dispatcher guide: Sending → Not delivered → Delivered → Confirmed, Overdue at 3:00, supersede behavior, holdout explanation | Designer | Week 2 |
| Driver quick-start card: the push, and that Acknowledge is on the route screen only | Designer | Week 2 (printed by Week 3) |
| Support FAQ on known limits: offline drivers show "Not delivered," driver status lags 20–60 min (check the route screen before calling), driver-to-driver reassignment not supported in v1 | PM writes, CS lead reviews | Week 0 |
| Support briefing + escalation path | CS lead | Week 0 |
| Short demo GIF from the prototype | Designer | Week 2 |
| CSM talking points for the at-risk account's renewal conversation | Enterprise CSM, reviewed by PM | Week 2; refreshed after Week 6 readout |
| CSM email | Enterprise CSM | Week 3 (launch day) |

## Ownership, Budget & Timeline
- **Ownership:**
  - **PM:** GTM plan, holdout design, Support FAQ, weekly health checks, M3 readout, and the ship/iterate/kill call.
  - **Eng (2 engineers):** B6 push + acknowledgement and B12 offline cache, feature flag, notification-permission check, server-timestamp instrumentation and telephony logging, ready before baseline. Eng lead + PM own the kill switch.
  - **Designer:** in-app walkthrough, driver first-run prompt, dispatcher one-pager, driver quick-start card, demo GIF.
  - **CS lead:** account onboarding, champion recruitment, dispatcher and driver CSAT surveys, Support briefing, coordinating depot briefings.
  - **Enterprise CSM:** renewal talking points, CSM email, reference story.
  - **Exec sponsor for the at-risk account:** [TBD, name needed]. Steps in if the readout is negative or the account escalates.
  - **Fleet supervisors (customer side):** depot briefings and card handout. [TBD, one name per account]
- **Budget:** $[TBD] incremental. Covers printing driver cards and any driver survey incentive. CS time: ~[TBD] hours (3 onboarding sessions, surveys, 3 weeks of weekly monitoring).
- **Rollback:** if a guardrail is breached (see early-warning triggers), PM and Eng lead decide within 24 h whether to turn the flag off at that account. Pre-agreed rule: the flag stays on unless a guardrail is breached for 2 weeks running or the account asks for it to be turned off.
- **Timeline:**
  - **Phase 1, pre-launch (Weeks 0–2):**
    - Week 0: instrumentation live, Support and CSMs briefed, FAQ published.
    - Week 1: baseline. No driver gets a push. Measures contact rate and the time from sent to delivered.
    - Weeks 2–3: champion recruitment and dispatcher onboarding sessions at the 3 accounts. Assets finished and cards printed.
  - **Phase 2, launch moment (Week 3):** B6 + B12 ship behind a flag. 80% of drivers get the push; the 20% holdout does not. In-app walkthrough, driver prompt and CSM email go out the same day, and fleet supervisors run depot briefings at the next shift start.
  - **Phase 3, post-launch (Weeks 3–6, 4 full test weeks):** weekly health checks against the early-warning triggers. These are operational checks, not significance reads. End of Week 6: single go/no-go readout on ~470 chains (~375 push / ~95 holdout; the push arm covers the ≥ 300 chains needed for M3). If fewer are collected by Week 6, extend 2 weeks and decide then. Expected volume: ~[TBD] chains/week across the 3 accounts. Then a case study with the enterprise account if it's a go.

## Open Decisions Before Sign-off
1. **Holdout at the at-risk account.** Withholding the push from 20% of drivers at the largest account, during a competitor trial, is a commercial risk. Options: (a) get written agreement from the account's ops lead, or (b) put the holdout only on the other 2 accounts, which costs statistical power. **Owner: PM. Decision: [TBD].**
2. **Measuring WhatsApp contact.** Telephony logs capture calls from dispatch phones only. RouteLogic cannot see WhatsApp. Choose one approach: (a) the customer exports telephony data, (b) dispatchers self-report on a sample of changes, or (c) the main metric counts calls only, with WhatsApp tracked through a diary study. **Owner: PM. Decision: [TBD].**
3. **Privacy / data use.** Any option above involves driver and dispatcher communication data. Confirm the customer contract or DPA covers it and get privacy/legal sign-off before Week 0. **Owner: PM.**
4. **Ship criteria.** Confirm that B6 fixes the BUG-2044 delivery delay. Link the ship criteria from the PRD. **Owner: Eng lead.**
5. **Competitor trial end date vs. Week 6** (see Launch Tier). **Owner: Enterprise CSM.**

## Success Metrics
| Role | Metric | Target | Measured how / when |
|---|---|---|---|
| **Main** | % of route changes with no dispatcher call or text to that driver within 15 min of the latest save | Treatment ≥ control **+20 pts** | Calls: telephony log. Texts: [method from Open Decision 2]. Single read at end of Week 6 on ~470 chains (80/20 split) |
| Supporting (M3) | % of reassignment chains acknowledged by the driver within 3:00 of the latest save | ≥ 80% | Server timestamps, push arm, end of Week 6 (≥ 300 chains) |
| Supporting | Median time from save to Delivered (treatment vs. baseline week) | ≤ 1 min (baseline 8–15 min) | Server timestamps |
| Supporting | Median time from save to Confirmed | ≤ 3:00 | Server timestamps |
| Supporting | Route changes saved in RouteLogic per dispatcher per day | ≥ baseline + [TBD]% | Product analytics, weekly |
| Guardrail | Dispatcher CSAT / driver CSAT | ≥ 4.0 / ≥ 4.0 | CS surveys, Week 4 and Week 6 |
| Guardrail | Missed or late stops on changed routes | No more than 2 pts worse than control | Weekly |
| Guardrail | % of chains that hit Overdue | ≤ [TBD]% | Weekly |
| Outcome (lagging) | Enterprise account renewal; Coordinator NPS | Renewal signed; NPS ≥ 0 by [TBD date] | Enterprise CSM, after the readout |

- **Early-warning triggers** (checked every Monday, Weeks 4–6; health checks, not significance reads):
  - **Acknowledgement without trust:** acknowledgement ≥ 70% but treatment call/text rate within 5 pts of control → within 48 h, CS lead interviews 3 dispatchers per account. PM checks walkthrough completion and how often Overdue fires falsely.
  - **Drivers not engaging:** acknowledgement < 50%, or "Not delivered" on > 15% of pushes → PM checks the notification-permission rate. Fleet supervisor reruns the depot briefing.
  - **Dispatchers not onboarded:** walkthrough completion < 80% of dispatchers by Day 3 → CS lead runs a 10-min follow-up session at that account.
  - **Guardrail breach:** either CSAT < 4.0, or Overdue > [TBD]%, for 2 weeks running → PM and Eng lead decide within 24 h whether to turn the flag off at that account.
- **Likely post-launch decision:** Ship if the main metric improves by ≥ +20 pts and no guardrail is breached. Iterate if the direction is positive but below the MDE. Kill if contact rates don't move.
