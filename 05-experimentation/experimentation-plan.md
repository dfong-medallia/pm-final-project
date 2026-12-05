# A/B Experiment Brief, RouteLogic (B2B)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | a closed-loop route change alert (v1: driver push, changed-stop highlight, Acknowledge tap, board status) |
| Persona | Fleet Dispatcher |
| Expected outcome | Dispatchers stop calling or texting drivers to check that a route change arrived. |
| Primary success metric | % of route changes with no dispatcher call or text to that driver within 15 min of the latest save. |
| Baseline rate | Unknown; measured in weeks 1 and 2, Will use 50% placeholder |
| Guardrail metric | CSAT among exposed dispatchers (≥ 4.0) and missed or late stops on changed routes (no more than 2 pts worse than control) |
| Guardrail boundary | CSAT ≥ 4.0 with 80% of exposed dispatchers responding (under 20 responses is directional only, so we interview all); a stops breach holds launch for case review |
| Second guardrail | Driver CSAT, must stay ≥ 4.0 (current 4.3). It measures the driver side, which is a different type of harm |
| Minimum Detectable Effect | +20 pts |
| Sample size per arm | 150 route changes |
| Traffic split | 50/50 |
| Test duration | 2-week baseline, then 4 full weeks of testing. |
| Significance threshold | p < 0.05 two-sided, 80% power, clustered by driver with small-sample correction, one final analysis |

## Control vs. Variant
- **Control (A):** A dispatcher saves a route change. The driver gets no push, has no Acknowledge button and the board shows no confirmation status. The dispatcher follows up as they do today.
- **Variant (B):** One capability, a closed-loop route change alert. On save, the driver gets a "Route changed" push that opens the updated route with changed stops highlighted. The driver taps Acknowledge. The dispatcher's row shows delivery status and confirmation time. An Overdue flag appears 15 min after the latest save if unacknowledged. Each new save replaces the earlier version, resets the acknowledgment and restarts the 15-min timer.
- **Held constant (isolation check):** We claim the whole capability reduces contact, not any one part; pending status may itself prompt calls. Contact data comes from telephony logs in both arms from baseline onward. Randomized by driver, balanced within account, analyzed with errors clustered by driver. Same in both arms: app build apart from the feature flag, how changes are created and saved, board row order, contact logging from the baseline weeks onward, accounts, dispatchers, compliance and handoff flows, ETA display. Offline Route Cache is off for both; low-signal drivers stay in the main result and are also reported separately. Different: push, highlight, Acknowledge button, board status (including pending) and 15-min flag.

## Hypothesis
> I believe that a closed-loop route change alert (v1: driver push, changed-stop highlight, Acknowledge tap, board status) for Fleet Dispatcher will result in Dispatchers stop calling or texting drivers to check that a route change arrived., as measured by a +20 pts change in % of route changes with no dispatcher call or text to that driver within 15 min of the latest save. within 2-week baseline, then 4 full weeks of testing.. We will protect CSAT among exposed dispatchers (≥ 4.0) and missed or late stops on changed routes (no more than 2 pts worse than control) throughout the test.

## Shipping criteria
> We will **ship** if % of route changes with no dispatcher call or text to that driver within 15 min of the latest save. improves by ≥ +20 pts at p < 0.05 two-sided, 80% power, clustered by driver with small-sample correction, one final analysis and CSAT among exposed dispatchers (≥ 4.0) and missed or late stops on changed routes (no more than 2 pts worse than control) does not reach CSAT ≥ 4.0 with 80% of exposed dispatchers responding (under 20 responses is directional only, so we interview all); a stops breach holds launch for case review after 2-week baseline, then 4 full weeks of testing..
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 2-week baseline, then 4 full weeks of testing., no results reviewed before this date.
