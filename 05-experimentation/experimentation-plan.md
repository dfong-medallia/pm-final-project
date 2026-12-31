# A/B Experiment Brief, RouteLogic (B2B)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | a closed-loop route change alert (v1: driver push, changed-stop highlight, Acknowledge tap, board status) |
| Persona | Fleet Dispatcher |
| Expected outcome | Dispatchers stop calling or texting drivers to check that a route change arrived. |
| Primary success metric | % of route changes with no dispatcher call or text to that driver within 15 min of the latest save. |
| Baseline rate | Unknown; measured in the Week 1 baseline (no push for any driver). Will use 50% placeholder until then |
| Guardrail metric | CSAT among exposed dispatchers (≥ 4.0) and missed or late stops on changed routes (no more than 2 pts worse than control) |
| Guardrail boundary | CSAT ≥ 4.0 with 80% of exposed dispatchers responding (under 20 responses is directional only, so we interview all); a stops breach holds launch for case review |
| Second guardrail | Driver CSAT, must stay ≥ 4.0 (current 4.3). It measures the driver side, which is a different type of harm |
| Minimum Detectable Effect | +20 pts |
| Sample size | ~470 route-change chains in total (~375 push / ~95 holdout). This gives the same power as 150 per arm at 50/50, adjusted for the 80/20 split. The push arm also covers the ≥ 300 chains the PRD requires for the M3 readout |
| Traffic split | 80/20 (push / holdout), assigned per driver at pilot start, balanced within account |
| Test duration | 1-week baseline (Week 1), then 4 full weeks of testing (Weeks 3–6, flag on at the start of Week 3). Week 2 is onboarding with no push |
| Significance threshold | p < 0.05 two-sided, 80% power, clustered by driver with small-sample correction, one final analysis |

## Control vs. Variant
- **Control (A), 20% driver holdout:** A dispatcher saves a route change. The driver gets no push. The route screen, changed-stop highlight and Acknowledge button are still there if the driver opens the route on their own, and any tap is logged with the holdout flag. The board shows the same status and Overdue flag as the variant. The dispatcher follows up as they do today.
- **Variant (B), 80% of drivers:** One capability, a closed-loop route change alert. On save, the driver gets a "Route changed" push within 10 s that opens the updated route with changed stops highlighted. The driver taps Acknowledge. The dispatcher's row shows Sending → Not delivered → Delivered → "Confirmed mm:ss." An Overdue flag appears 3:00 after the latest save if unacknowledged. Each new save marks earlier unacknowledged versions "Superseded," resets the acknowledgement and restarts the 3:00 clock.
- **Held constant (isolation check):** The arms differ only in the push. We claim the push closes the loop and reduces contact, because it makes the driver open and acknowledge the change. Board status and the Overdue flag are shown in both arms, so any calls they prompt affect both arms equally. Contact data comes from telephony logs in both arms from the baseline onward. Texts and WhatsApp are not visible to RouteLogic; the measurement method is an open decision in the GTM plan. Randomized by driver, balanced within account, analyzed with errors clustered by driver. Same in both arms: app build apart from the push, route screen, changed-stop highlight, Acknowledge button, board status and Overdue flag, how changes are created and saved, board row order, contact logging, accounts, dispatchers, compliance and handoff flows, ETA display, and Offline Route Cache (B12, on for both arms from Week 3). Low-signal drivers stay in the main result and are also reported separately. Different: the push only.

## Hypothesis
> I believe that a closed-loop route change alert (v1: driver push, changed-stop highlight, Acknowledge tap, board status) for Fleet Dispatchers will result in dispatchers no longer calling or texting drivers to check that a route change arrived. This will be measured by a +20 pts lift in the % of route changes with no dispatcher call or text to that driver within 15 min of the latest save, push arm vs. 20% holdout, over 4 full weeks of testing after a 1-week baseline. Throughout the test we will protect dispatcher CSAT (≥ 4.0), driver CSAT (≥ 4.0), and missed or late stops on changed routes (no more than 2 pts worse than control).

## Shipping criteria
> We will **ship** if the % of route changes with no dispatcher call or text within 15 min of the latest save improves by ≥ +20 pts (p < 0.05 two-sided, clustered by driver with small-sample correction, one final analysis), **and** dispatcher CSAT and driver CSAT stay ≥ 4.0 (with 80% of exposed dispatchers responding; under 20 responses is directional only, so we interview all), **and** missed or late stops are no more than 2 pts worse than control. A stops breach holds launch for case review.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of Week 6 (1-week baseline, then 4 full weeks of testing). No results are reviewed before this date. If fewer than ~470 chains are collected by then, the test extends 2 weeks and is read once at that point.
