# Future-State Journey Map: Fleet Dispatcher

**Persona:** Fleet Dispatcher
**Goal:** Get reassignments and status changes to drivers quickly, so routes run on time and the dispatch board shows what is actually happening.
**Strategy:** Reclaim operational simplicity by stripping away legacy noise and ensuring the tool is the fastest for everyday work.

## Current workaround (for reference)

Dispatch reassigns a route in the platform, then relays the change through a WhatsApp group, calls, and texts. Reassignments take 8–15 minutes to reach drivers with no push notification (BUG-2044). On the night shift, a stop can show "in progress" when it was delivered an hour earlier (BUG-2072), so dispatch confirms status by message and relies on memory.

## Timeline

```
 1 Reassign in one step ──► 2 Driver sees it instantly ──► 3 Board shows live status ──► 4 Exceptions handled in-app
   Plan change saved          Push + offline route cache       One-tap delivery update       Retries and audit trail
   Pain: 8–15 min lag         Pain: no push, blank offline     Pain: 3 taps, 20–60 min lag   Pain: silent upload failures
```

## Stages

### 1. Reassign in one step

- **User action:** Dispatcher changes the route in RouteLogic.
- **Internal state:** The change is saved and versioned.
- **Pain point addressed:** 8–15 minute propagation delay (BUG-2044); drivers driving the wrong way (UXR-02).
- **Action → Benefit:**
  - Dispatcher reassigns route in one step → change reaches the driver in seconds, not 10–15 minutes.

### 2. Driver sees it instantly

- **User action:** Driver receives a push notification with the updated stop list.
- **Internal state:** The route is cached on the device, so it works offline.
- **Pain point addressed:** No push on route change (BUG-2044); blank route without signal (BUG-2050; UXR-06).
- **Action → Benefit:**
  - Driver gets a push with the updated stop list → no wrong-way driving from missed changes.
  - Route caches offline on the device → rural drivers keep a working stop list without signal.

### 3. Board shows live status

- **User action:** Driver marks a stop delivered in one tap.
- **Internal state:** The dispatcher dashboard updates within seconds.
- **Pain point addressed:** Three taps across three screens (BUG-2055; UXR-01); 20–60 minute status lag (BUG-2072; UXR-09).
- **Action → Benefit:**
  - Driver marks a stop delivered in one tap → the dashboard reflects reality, with no "in progress" ghosts.

### 4. Exceptions handled in-app

- **User action:** Dispatcher resolves failed or unconfirmed stops in the app.
- **Internal state:** Failed uploads are retried automatically and every change is kept in an audit trail.
- **Pain point addressed:** Silent proof-of-delivery upload failures (BUG-2061; UXR-07); reporting gaps when work happens off-platform.
- **Action → Benefit:**
  - Dispatcher resolves flagged stops in-app → exceptions stay visible, and reporting stays complete.

## Competitive advantages over the manual workaround

1. **Speed:** Changes reach drivers in seconds, replacing WhatsApp and call relays that take 10–15 minutes.
2. **One source of truth:** The board, the delivery record, and the reports match, so dispatch no longer reconciles status from chat history and memory.
3. **Resilience:** Offline caching and upload retries replace paper manifests and screenshot backups.

## Open items

- The "seconds" timing is a target for the future state, not a measured figure. Validate it against a feasible sync design before it appears in stakeholder materials.
- The current-state steps are inferred from the research. Confirm them with two or three dispatchers.
