# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_Anchors: persona Fleet Dispatcher · primary metric M3 (% of reassignments confirmed by the driver within 3 min of save) · guardrail: Core Dispatch CSAT and driver CSAT ≥ 4.0 · team of 2 eng + 1 designer + 1 CS lead · 4-week pilot on 3 accounts._

### Scoring

Quadrant rule: Value 4–5 = high value; Effort 1–2 = low effort. Quick Win = high value + low effort · Major Project = high value + high effort · Fill-In = low value + low effort · Time Sinker = low value + high effort.

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist, v1 (top fields pre-filled, 3 pilot accounts) | 5 | 3 | Major Project | 70 Core | Now | Attacks the 14.6-min compliance step that the team's goal targets; v1 is scoped to the pilot so 2 eng can ship it in 4 weeks. |
| B6 | Driver Alert Notifications, v1 (push on reassignment save) | 5 | 2 | Quick Win | 20 Adjacent | Now | Closes the missing push on route change (BUG-2044, Critical) and moves M3 directly; a driver-facing channel, so Adjacent. |
| B1 | One-Click Compliance Checklist, full rollout (all fields, all accounts) | 5 | 4 | Major Project | 70 Core | Next | Full rollout only after B1a proves the pre-fill is accurate in the pilot. |
| B3 | Shift Handoff Wizard | 4 | 3 | Major Project | 70 Core | Next | Saves ~6.8 min/day on handoff, but does not move M3 this cycle, so it waits behind the Now items. |
| B2 | Smart Daily Report Auto-Fill | 4 | 4 | Major Project | 10 Explore | Later | Unproven AI generation for a compliance report; needs B1's structured data first. It is the explore bet, so it sits in Later. |
| B4 | Mobile-First Coordinator Dashboard | 4 | 5 | Major Project | 20 Adjacent | Later | Phone-first dispatch could speed reassignments, but Effort 5 cannot fit a 2-eng, 4-week pilot. |
| B5 | Step Progress Indicator | 2 | 1 | Fill-In | 70 Core | Later | Cosmetic workflow aid; does not move M3, compliance time, or the CSAT guardrail. |
| B7 | Contextual AI ETA Display | 3 | 2 | Fill-In | 70 Core | Later | Existing feature at 11% adoption; ETA quality is limited while driver status lags 20–60 min. |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | 70 Core | Later | Helps audits, but not the reassignment or compliance-friction problem this pilot targets. |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Exec persona is outside the pilot; no link to M3 or the CSAT guardrail. |
| B10 | In-App Coordinator Training | 2 | 3 | Time Sinker | 70 Core | Cut | Onboarding for new coordinators; the 3 pilot accounts do not need it and it has no M3 effect. |

### Now

Week 1: baseline M3 and compliance-step time on the 3 pilot accounts. Then:

- **B1a — One-Click Compliance Checklist, v1 (Major Project, 70 Core).** Ships in Week 3 to the 3 pilot accounts: top compliance fields pre-filled from the dispatch record; the coordinator reviews and submits. Done at the Week 4 readout when median compliance-step time is ≤ 7 min (from the 14.6-min baseline) and Core Dispatch CSAT stays ≥ 4.0. *The 7-min target is a proposal to confirm.*
- **B6 — Driver Alert Notifications, v1 (Quick Win, 20 Adjacent).** Ships in Week 3: a push goes to the assigned driver when a route change is saved. Done at the Week 4 readout when M3 is reported against the Week 1 baseline and driver CSAT stays ≥ 4.0. *The ≥ 80% M3 target is a proposal until the baseline is in.*

_Gap: no backlog row addresses driver status lag (20–60 min) or stale "in progress" stops (BUG-2072). The Now lane does not fix these; add a row before the next scoring pass._

### Next

- **B1 — One-Click Compliance Checklist, full rollout.** Scope: extend pre-fill to all compliance fields and every account, gated on the B1a readout.
- **B3 — Shift Handoff Wizard.** Scope: guided handoff steps for shift change, measured against the ~6.8 min/day saving.

### Later

| ID | Outcome | Where the request came from |
|---|---|---|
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

**Actual: 50 / 50 / 0** (Core / Adjacent / Explore), across two items: B1a (Core) and B6 (Adjacent).

The Now lane is capped at one major project plus one quick win, so it cannot hit 70 / 20 / 10 exactly. The only Explore bet with Value 4 or higher is B2, which is a major project and cannot take the quick-win slot under that rule.

_____

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
