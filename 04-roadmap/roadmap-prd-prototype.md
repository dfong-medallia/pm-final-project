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

**Title:** Driver Alert + Acknowledgement (v1) · **Author:** Danica Fong (PM) · **Status:** Draft · **Target:** High-Fidelity Prototype

### 1. The Big Picture

**Vision:** A reassignment reaches the driver in seconds, and the dispatcher sees that it landed without making a call.

**Press release**

Today a reassignment takes 8–15 minutes to reach a driver, and RouteLogic sends no push on a route change (BUG-2044, Critical). Dispatchers close the gap by calling or texting the driver and then re-entering the change in RouteLogic, which costs them about 31 minutes a day. With Driver Alert + Acknowledgement, the moment a dispatcher saves a change, the assigned driver gets a push that opens the updated route. The driver taps Acknowledge once, and the dispatch board shows "Confirmed mm:ss" against that reassignment.

Dispatchers stop calling drivers to check, and drivers are less likely to keep driving a stale route (UXR-02). Acknowledgement is an explicit driver tap, so the board only shows what a driver actually confirmed. Push is always on. A 20% driver holdout group receives no push and serves as the baseline. The test runs on 3 accounts, including the at-risk enterprise account.

**Success metrics**
- **Primary (M3):** ≥ 80% of reassignment chains acknowledged by the driver within 3 min of the latest save, using server timestamps. Baseline: the 20% driver holdout group (no push), measured over a 1-week window before the pilot. That window also measures the time from sent to delivered.
- **North star:** median time from latest save to driver acknowledgement, down from the 8–15 minute propagation delay.
- **Guardrails:** Core Dispatch CSAT ≥ 4.0 and Driver CSAT ≥ 4.0.

**Metric rules (M3)**
- One M3 result per chain, timed from the latest save. Each chain counts once.
- Superseded versions are excluded from M3 and never go overdue.
- The clock does not pause while a push is undelivered. Offline time counts against the 3:00 window.
- Chains from low-signal routes (driver offline at save) are reported separately from the overall M3 figure.
- The readout needs at least 300 chains.

### 2. The Details

**User stories**

1. **As a fleet dispatcher,** I want each reassignment to show "Confirmed mm:ss" or "Not confirmed," so that I stop calling drivers to check.
   - The board shows one row per driver chain, sorted: Not delivered → Overdue → Not confirmed → Confirmed.
   - Status follows Sending → Not delivered (no delivery receipt in 30 s) → Delivered → "Confirmed mm:ss."
   - A chain still unconfirmed 3:00 after its latest save shows an Overdue flag.
   - The board row updates within 10 s of the driver's tap, and the status is readable without a phone call.

2. **As a route driver,** I want a push that opens the changed route with one Acknowledge tap, so that I know my new stop order without reading a text thread.
   - Tapping the push opens the route screen at the saved version.
   - Changed stops are highlighted.
   - One tap on Acknowledge records the confirmation, and the screen then shows "Acknowledged hh:mm:ss" from the server.

3. **As a fleet dispatcher,** I want a second save to restart the clock, so that the board never shows an old acknowledgement as current.
   - A new save marks earlier unacknowledged versions "Superseded." They never go overdue and are excluded from M3.
   - The board shows the version count per chain, e.g. "3 versions · 2 superseded."
   - An acknowledgement of an earlier version does not close the new one. The clock runs from the latest save.

**Screens to build (exactly 3)**

1. **Entry point: driver push notification.**
   - Title: "Route changed."
   - Body: count of changed stops, e.g. "2 stops changed."
   - Tap target opens screen 2.
2. **Feature core: route screen (updated version).**
   - Version label with the save time, e.g. "Updated 14:02."
   - Changed stops highlighted.
   - Full-width Acknowledge button, at least 44 pt tall.
   - After tap: "Acknowledged 14:03," with the button disabled.
   - If the route changes again while open: a "Route updated, review the new version" banner, and the Acknowledge button resets.
3. **Success/confirmation: dispatch board reassignment row.**
   - Four driver rows (one marked Offline): driver, chain ID, version count with superseded count, latest status, elapsed time from the latest save.
   - Status: Sending → Not delivered → Delivered → "Confirmed 02:14."
   - Overdue flag at 3:00 from the latest save, shown as text and an icon, not colour alone.
   - Save change button per driver row.

**Functional requirements (from MUST HAVE)**

1. A push is sent to the assigned driver within 10 s of save for ≥ 99% of saves. Push is always on. For an offline driver, the push is queued, and "Not delivered" shows if no delivery receipt arrives within 30 s.
2. 100% of push taps open the route screen at the saved route version ID.
3. One tap on Acknowledge writes one acknowledgement event. The screen shows the server-confirmed time, and no device time is stored.
4. Save time and acknowledgement time are recorded at server receipt. An acknowledgement applies only to the latest version. A new save marks earlier unacknowledged versions "Superseded" and starts a new clock.
5. The board shows the status sequence Sending → Not delivered → Delivered → "Confirmed mm:ss" (acknowledgement minus latest save), sorted Not delivered → Overdue → Not confirmed → Confirmed, and refreshes within 10 s.
6. The Overdue flag appears at 3:00:00 from the latest save when there is no acknowledgement. It never applies to superseded versions.
7. A 20% driver holdout group is assigned per driver at pilot start. Holdout drivers receive no push, and each chain is logged with its holdout flag. Save and acknowledgement logging runs for every driver, holdout included.
8. v1 accepts only changes within one driver's route. A driver-to-driver reassignment is blocked with "Not supported in v1."

**Smart behaviors (If/Then)**

| Situation | Outcome |
|---|---|
| Save, driver taps Acknowledge within 3:00 | Board: "Confirmed mm:ss" (≤ 03:00). Counts toward M3. |
| Save, no tap by 3:00 | Board: "Not confirmed" with Overdue flag. No re-push in v1 (S2 is Could). |
| Second save before acknowledgement | Earlier unacknowledged version becomes "Superseded" (never overdue, excluded from M3). New version's clock starts at the new save. |
| Driver taps Acknowledge on a superseded version | Tap is blocked. Screen shows "Route updated, review the new version" and reloads. |
| No delivery receipt within 30 s (offline driver) | Status shows "Not delivered." The clock keeps running. "Bring online" delivers the queued push. Overdue at 3:00 from the save if still unconfirmed. |
| Driver in the 20% holdout | No push is sent. Acknowledge is still available on the route screen and is logged the same way, with the holdout flag. |
| Driver-to-driver reassignment attempted | Save is blocked with "Not supported in v1." |

**Technical constraints (what not to build)**
- No external APIs: no real push provider, maps, ETA service, or messaging integration in the prototype.
- No login: the prototype uses four hard-coded drivers (one offline) and one dispatcher view. The 20% holdout is a PRD design and is not shown in the UI.
- `useState` only: no backend, no storage library. State resets on reload.
- No driving-mode detection and no offline route cache in this build. The offline driver's push queue is simulated.

### 3. The Logistics

**Features out (from WON'T HAVE)**
- Acknowledge as a notification action (the route screen only).
- Driver-to-driver reassignment (v2).
- Delivery confirmation (stage 3, under the BUG-2072 gap).
- Offline route cache (B12, separate PRD).
- The three-tap "mark delivered" flow (BUG-2055) and proof-of-delivery photo retries (BUG-2061).
- Driver status lag fix (20–60 min).
- WhatsApp integration and dashboards.
- Automatic re-push at 3 min (Could; it fires after the M3 window closes).

**Edge cases**
- **Double tap on Acknowledge:** the second tap is ignored; one event is logged.
- **Driver offline at save:** the push is queued and shows "Not delivered" after 30 s. The clock keeps running. When the driver comes back online, the queued push delivers. A late acknowledgement counts, and the chain is reported as low-signal.
- **Route changes while the driver has the screen open:** the banner appears, and a new Acknowledge is required.
- **Device clock is wrong:** all timestamps come from the server, so device time is never used.
- **Acknowledge tap fails (signal lost):** the button shows "Not sent, tap to retry." The screen never shows "Acknowledged" until the server confirms.
- **Driver status lags 20–60 min:** the board may show "Not confirmed" for a driver who has already acknowledged. The dispatcher should check the route screen before calling. Logged as a known limit, not fixed in v1.
- **Safety/hallucination guard:** the route screen renders only stop data from the saved reassignment record. The prototype never shows an ETA, and never shows "Acknowledged" without a server response.
- **Open safety question:** Acknowledge is a tap on a screen the driver may use while moving. Does v1 need a driving mode, such as a single large button or a stopped-vehicle check, before the 80% target is set?

**Decision log**
1. **Acknowledge on the route screen only, not as a notification action.** A notification tap could confirm a change the driver never read. That would inflate M3 and hide the stale-route problem (UXR-02).
2. **Automatic re-push moved to Could.** It fires at 3:00, after the M3 window closes, so it cannot move M3. Leaving it out keeps the pilot to one push and one tap.

**Evals (proposed targets)**
1. **Accuracy:** 100% of chains in the pilot log carry one M3 result timed from the latest server save, with the matching route version ID and holdout flag. Superseded versions are excluded. Check a sample of 50 chains per account.
2. **Time on task:** median time from opening the route screen to the Acknowledge tap is ≤ 10 s, in a prototype test with 5 drivers.
3. **Safety trigger:** 0 "Acknowledged" states shown without a server response, and 0 acknowledgements recorded against superseded versions, across the prototype test script and the pilot log.

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

Prototype: `04-roadmap/prototype.html` (open in a browser; no dependencies). It shows the M3 core flow across four drivers: a save starts a chain, the push is Sending → Delivered (or Not delivered for an offline driver), the driver taps Acknowledge, and the board sorts Not delivered and Overdue chains first. A re-save supersedes earlier unacknowledged versions, and "Bring online" delivers a queued push.
