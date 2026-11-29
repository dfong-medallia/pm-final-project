# Competitive Analysis & Journey Map

> **Module 2 · Lab 2 — ★ Deliverable 2.** Repo file `02-discovery/competitive-and-journey.md` — part of your submission.
> Do the lab in the **Module 2 · Exercise 2 Guide** (linked from the Module 2 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Competitive Analysis & Journey Map** slide of your Module 6 final deck. Builds on your `ai-synthesis.md` and your Module 1 `problem-hook.md`.

## Responses

### Persona 1: Fleet dispatcher (primary)

- **Role, who are you solving for?:** A fleet dispatcher or coordinator in the office who re-plans live routes as conditions change during the day.
- **Goal, what is this user ultimately trying to achieve?:** Keep every driver on the current route so the dispatch board matches what is happening on the road.
- **Friction, the main barrier (moment of misery) stopping them:** Reassignments take 8–15 minutes to reach drivers, with no push notification on route change (BUG-2044, Critical). Driver status lags 20–60 minutes, and completed stops still show "in progress" on the dashboard (BUG-2072). The board can't be trusted, so the dispatcher makes the change by phone and text, then re-enters it in RouteLogic afterward because the system updates too slowly for the situation.
- **External tools the user is forced to use:** Phone calls, group texts (including WhatsApp groups), Google Sheets, pen and paper, and screenshots.
- **The process, the 3–5 manual steps they take:**
  1. Learn of a change (a closure, a late pickup, a new urgent stop) from a driver call or an outside source.
  2. Call or group-text the affected driver(s) with the new stop order.
  3. Record the change on a shared spreadsheet or paper so the team has a current view.
  4. Confirm by call that the driver has the change, because the board may not show it yet.
  5. Re-enter the change in RouteLogic after the fact, so the platform becomes the record rather than the working tool.
- **Core frustration, where the process feels most "broken":** Step 4 and step 5. The dispatcher does the work twice: once to get the change to the driver and again to make RouteLogic match. Nothing on the board can be trusted without a call.
- **The evidence, a quote or behavior from the research:** Behavior, from `ai-synthesis.md` (Platform Sync & Data Integrity, BUG-2044 and BUG-2072): dispatchers "cannot trust the board," and both dispatchers and drivers "have moved coordination to off-platform channels." Operations leaders report that frontline usage is falling, which is the renewal risk in `problem-hook.md`. *Verify before citing: the source research for BUG-2044 and BUG-2072 is not in this repo, and the timings have not been checked against it.*

### Persona 2: Route driver (supporting)

- **Role:** A field driver completing delivery stops on a route, often in bad weather or on rural routes.
- **Goal:** Complete each stop quickly and get proof of delivery recorded without redoing work.
- **Friction:** "Mark delivered" takes three taps across three screens with no single-tap option. This is the top frontline complaint and a direct driver of off-platform workarounds (BUG-2055). Proof-of-delivery photos fail silently about 35% of the time on weak signal, and drivers retake them up to three times (BUG-2061). The route stop list may not cache offline, leaving a blank route on rural routes (BUG-2050).
- **External tools the user is forced to use:** Paper manifests, screenshots of routes, phone calls to the office, and group messages with the office.
- **The process, the 3–5 manual steps they take:**
  1. Check the route for the next stop, which may already be out of date (reassignments arrive late).
  2. Navigate to the stop and complete the delivery, using three screens to mark it delivered.
  3. Take the proof-of-delivery photo, retaking it if the upload fails silently.
  4. Call the office if the route or status is wrong or the app is down.
  5. Keep a paper copy or screenshot as insurance in case the app fails.
- **Core frustration, where the process feels most "broken":** Step 2 and step 3. Completing a delivery in the rain with a package in hand takes a three-screen sequence, and a failed upload gives no confirmation, so the driver can't tell whether the work was saved.
- **The evidence, a quote or behavior from the research:** Behavior, from `ai-synthesis.md` (Core Workflow Efficiency, and Technical Stability): "Mark delivered" requires three taps across three screens (BUG-2055). Drivers "keep paper manifests and screenshots as insurance" (the synthesis generalizes this; the source says 5 of 7 drivers keep paper copies "just in case," so treat it as a majority, not all). *Verify before citing: the BUG IDs, the 35% figure and the offline-cache finding are not in this repo.*

## Journey map

- **Journey map, a shareable link or the map file you committed:** _Not yet created. Build it from the process steps above for both personas, then add the link or file path here._
