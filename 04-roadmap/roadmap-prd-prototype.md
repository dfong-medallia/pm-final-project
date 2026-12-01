# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_Anchors: persona Fleet Dispatcher · primary metric M3 (% of reassignments confirmed by the driver within 3 min of save) · guardrail: Core Dispatch CSAT and driver CSAT ≥ 4.0 · team of 2 eng + 1 designer + 1 CS lead · **Phase 1 = the first 4 weeks of the 6-week pilot committed in M3**, on 3 accounts, with a minimum of 300 reassignments for the M3 readout._

### Scoring

Quadrant rule: Value 4–5 = high value; Effort 1–2 = low effort. Quick Win = high value + low effort · Major Project = high value + high effort · Fill-In = low value + low effort · Time Sinker = low value + high effort.

| ID | Feature | Value (1 to 5) | Effort (1 to 5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B6 | Driver Alert + Acknowledgement, v1 (push on reassignment save; driver taps to acknowledge; dispatch board shows confirmation time) | 5 | 2 | Quick Win | 70 Core | Now | Driver push is part of the core dispatch workflow; closes the missing push on route change (BUG-2044, Critical) and is the confirmation signal M3 is measured on. |
| B12 | Offline Route Cache | 4 | 3 | Major Project | 70 Core | Now | Drivers without signal can't acknowledge within 3 min, so they set the upper limit on M3. |
| B1a | One-Click Compliance Checklist, v1 (top fields pre-filled, 3 pilot accounts) | 4 | 3 | Major Project | 70 Core | Next | Cuts the 14.6-min compliance step but does not move M3; sequenced after the Now items. |
| B3 | Shift Handoff Wizard | 4 | 3 | Major Project | 70 Core | Next | Saves ~6.8 min/day on handoff, but does not move M3 this cycle, so it waits behind the Now items. |
| B1 | One-Click Compliance Checklist, full rollout (all fields, all accounts) | 4 | 4 | Major Project | 70 Core | Later | Deliberately out of scope for this pilot (PM's own scoping decision); compliance does not move M3. |
| B2 | Smart Daily Report Auto-Fill | 4 | 4 | Major Project | 10 Explore | Later | Unproven AI generation for a compliance report; needs structured compliance data first. It is the explore bet, so it sits in Later. |
| B4 | Mobile-First Coordinator Dashboard | 4 | 5 | Major Project | 20 Adjacent | Later | Phone-first dispatch could speed reassignments, but Effort 5 cannot fit a 2-eng, 4-week pilot. |
| B5 | Step Progress Indicator | 2 | 1 | Fill-In | 70 Core | Later | Cosmetic workflow aid; does not move M3, compliance time, or the CSAT guardrail. |
| B7 | Contextual AI ETA Display | 3 | 2 | Fill-In | 70 Core | Later | Existing feature at 11% adoption; ETA quality is limited while driver status lags 20–60 min. |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | 70 Core | Later | Helps audits, but not the reassignment or compliance-friction problem this pilot targets. |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Exec persona is outside the pilot; no link to M3 or the CSAT guardrail. |
| B10 | In-App Coordinator Training | 2 | 3 | Time Sinker | 70 Core | Cut | Onboarding for new coordinators; the 3 pilot accounts do not need it and it has no M3 effect. |

### Now

Phase 1 (Weeks 1–4). Week 1: baseline M3 and driver-confirmation timing on the 3 pilot accounts. Then:

- **B6 — Driver Alert + Acknowledgement, v1 (Quick Win, 70 Core).** Ships in Week 3: a push goes to the assigned driver when a route change is saved; the driver taps to acknowledge; the dispatch board shows confirmation time per reassignment. Done at the Week 4 readout when M3 is reported against the Week 1 baseline and driver CSAT stays ≥ 4.0. *The ≥ 80% M3 target is a proposal until the baseline is in.*
- **B12 — Offline Route Cache (Major Project, 70 Core).** Ships in Week 3: the assigned route is cached on the driver's device so a driver with no signal can still open and acknowledge it. Done at the Week 4 readout when % of reassignments confirmed within 3 min is reported separately for low-signal routes.

_Lane note: Now holds one major project (B12) and one quick win (B6), as the lane rule asks._

_Gap: no backlog row addresses driver status lag (20–60 min) or stale "in progress" stops (BUG-2072). The Now lane does not fix these. Stage 3 (not in this pilot): driver delivery confirmation, split out of B6, to address the BUG-2072 stops; add a row before the next scoring pass._

### Next

- **B1a — One-Click Compliance Checklist, v1.** Scope: pre-fill the top compliance fields from the dispatch record for the 3 pilot accounts; coordinator reviews and submits.
- **B3 — Shift Handoff Wizard.** Scope: guided handoff steps for shift change, measured against the ~6.8 min/day saving.

### Later

| ID | Outcome | Where the request came from |
|---|---|---|
| B1 | Compliance pre-fill extended to all fields and every account. | PM's own scoping decision: deliberately out of scope for this pilot. |
| B2 | Coordinators review and submit a pre-drafted daily report in one click. | Backlog row B2; no customer or stakeholder request on file. |
| B4 | Dispatch, compliance, and handoff done from a phone in two taps. | Backlog row B4; no request on file. |
| B5 | Coordinators can see where they are in the dispatch workflow. | Backlog row B5; no request on file. |
| B7 | Predictive ETA is used inline, lifting the 11% adoption. | Existing feature usage data (11% adoption). |
| B9 | One-click audit PDF for regulators. | Backlog row B9; no request on file. |

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B8 | Fleet Analytics Manager View | Time Sinker (Value 2, Effort 4). Exec persona is outside this pilot and has no effect on M3 or the CSAT guardrail. |
| B10 | In-App Coordinator Training | Time Sinker (Value 2, Effort 3). New-coordinator onboarding does not address reassignment speed or compliance time in a 3-account pilot. |

### Now lane mix (70 / 20 / 10)

**Actual: 100 / 0 / 0** (Core / Adjacent / Explore), across two items: B6 and B12, both Core.

The pilot tests one core hypothesis: that confirmation within 3 min of save rises when the driver is pushed the change and can acknowledge it, including on low-signal routes. Every Now item serves that test, so the lane has no Adjacent item. The Explore bet B2 stays in Later because no Explore item moves M3. The 70 / 20 / 10 mix is a portfolio target, not a per-lane rule, so this lane does not meet it by design.

_____

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
