# Water Tracking App: Discovery Sprint Brainstorm

Target: busy adults, 25 to 40, who know they should drink more but forget.

Scope note: the existing `water_tracking_app_mindmap.md` and `water_tracking_app_full_mindmap.md` map what we build. This file is different. It maps why people need the app, where current behavior breaks down, which ideas to test first, how the business could make money, and where retention could fail. Effort and impact scores below are PM judgment, not measured data. Validate them in discovery.

## Mind map

```mermaid
mindmap
  root((Water Tracking Discovery))
    1 Core jobs to be done
      Remember to drink without thinking about it
        Ambient cues in the day
        Reminders tied to real moments
      Know if I am on track today
        One glance progress
        Clear target I trust
      Build a habit that sticks
        Low-effort logging
        Streaks that do not punish misses
      Adjust when my day changes
        Workouts, heat, travel, illness
        Caffeine and alcohol context
      Feel in control of my health data
        Clear privacy stance
        Easy export or deletion
    2 Friction in current behavior
      Forgetting is the main failure
        Reminders get ignored or dismissed
        Out of sight means out of mind
      Logging is a chore
        Multiple taps per entry
        Users log in bulk at night, if at all
        Recall errors on past intake
      Goals feel arbitrary
        One number for every body and day
        Missing a goal feels like failing
      Notifications breed opt-out
        Once disabled, rarely re-enabled
      Other apps already cover this
        Health apps bundle water logging
        Users do not switch to a new app for one habit
      Tension: friction reduction vs accuracy
        Fewer taps means fewer and less precise logs
    3 Feature ideas by effort vs impact
      Quick wins: low effort, high impact
        One-tap quick add with usual sizes
        Lock screen and home widgets
        Smart reminders with snooze and quiet hours
        Daily progress ring on home screen
      Strategic bets: high effort, high impact
        HealthKit and Google Fit two-way sync
        Adaptive goal from workouts and weather
        Apple Watch logging app
      Fill-ins: low effort, low to medium impact
        Badges for milestones
        Calendar-based reminder context
        Beverage types with hydration factor
      Avoid or defer: high effort, unclear impact
        Friends leaderboard
        Medical or clinician-led mode
        Full AI coach chat
      Tension: smart reminders vs notification fatigue
    4 Monetization paths
      Freemium subscription
        Free: manual logging and basic reminders
        Paid: integrations, insights, adaptive goals
        Tradeoff: paywall must not gate core logging
      One-time purchase
        Simple, low churn in consumer trust
        Tradeoff: no recurring revenue for updates
      Premium coaching or programs
        Higher price, works for habit-building
        Tradeoff: needs human cost and content
      Employer or wellness program B2B
        Larger contracts, de-identified data
        Tradeoff: longer sales cycle and privacy scrutiny
      Brand partnerships
        Beverage or hydration product tie-ins
        Tradeoff: conflicts of interest in goals and advice
      Data or insurance partnerships
        Possible high value
        Tradeoff: high privacy risk, likely to break trust
      Tension: monetize retention drivers vs keep core free
    5 Retention risks and mitigations
      Novelty decay after week two
        Mitigate: evolving goals, fresh insights
      Notifications turned off
        Mitigate: ask at value moment, adjust frequency
      Logging fatigue
        Mitigate: passive logging via sync, quick add
      Missed-goal guilt drives churn
        Mitigate: forgiveness streaks, trend over daily score
      Life changes such as travel or illness
        Mitigate: pause mode, schedule-aware reminders
      Device switch or data loss
        Mitigate: account backup, export
      Tension: social and gamified features vs wellbeing risks
        Eating-disorder and overhydration risks
        Social comparison stress
```

## 1. Core user jobs to be done

- **Remember to drink without thinking about it.** The main job. Forgetting, not motivation, is the failure point for this group.
- **Know if I am on track today.** Users want one glance, not a dashboard.
- **Build a habit that sticks.** Logging has to take seconds, and a missed day should not wipe out progress.
- **Adjust when my day changes.** Workouts, heat, travel, illness, and caffeine or alcohol all shift needs.
- **Feel in control of my health data.** Privacy and easy export or deletion matter for this audience.

## 2. Friction points in existing behavior

- **Forgetting is the main failure.** Reminders get dismissed, and out-of-sight bottles stay out of mind.
- **Logging is a chore.** Several taps per entry, and many users catch up in bulk at night or stop logging.
- **Goals feel arbitrary.** One fixed number for every body and every day. Missing it feels like failing.
- **Notifications breed opt-out.** Once a user disables them, they rarely come back.
- **Other apps already cover this.** Health platforms bundle water logging, so users may not switch for one habit.

## 3. Feature ideas ranked by effort vs impact

Scores are rough judgments. Rank by the quadrant first, then by the discovery evidence we gather.

| Rank | Idea | Effort | Impact | Why |
|---|---|---|---|---|
| 1 | One-tap quick add with saved sizes | Low | High | Directly reduces logging friction |
| 2 | Lock screen and home screen widgets | Low to medium | High | Puts the reminder in view, which fixes forgetting |
| 3 | Smart reminders with snooze and quiet hours | Medium | High | Addresses the main failure, but needs careful tuning |
| 4 | Daily progress ring | Low | Medium | Fast answer to "am I on track?" |
| 5 | HealthKit and Google Fit two-way sync | High | High | Passive logging, and a common reason users stay |
| 6 | Adaptive goal from workouts and weather | Medium to high | Medium to high | Makes the goal feel personal; trust depends on the formula |
| 7 | Apple Watch logging app | High | Medium | Strong for a subset of users, small total reach |
| 8 | Badges for milestones | Low | Low to medium | Cheap motivation, can wear thin |
| 9 | Beverage types with hydration factors | Low | Medium | Useful, but factors are debated, so accuracy claims need care |
| 10 | Friends leaderboard | Medium | Uncertain | Some users like it; others find it stressful |
| 11 | Clinician-led or medical mode | High | Uncertain | Regulatory and liability exposure; defer until validated |

**Recommended discovery order:** items 1 through 4 first (they are cheap to test). Then test item 5 with a prototype or survey. Park items 10 and 11.

## 4. Monetization paths and tradeoffs

- **Freemium subscription.** Free tier covers manual logging and basic reminders. Paid tier covers sync, insights, and adaptive goals.
  - *Tradeoff:* the paywall must not block core logging, or trust and retention drop.
- **One-time purchase.** Simple and trusted by users who dislike subscriptions.
  - *Tradeoff:* no recurring revenue to fund updates or integrations.
- **Premium coaching or habit programs.** Higher price point, and good for habit-building.
  - *Tradeoff:* human cost and content production do not scale like software.
- **Employer or wellness B2B.** Larger contracts, possibly with aggregated, de-identified data.
  - *Tradeoff:* long sales cycles and heavy privacy and security review.
- **Brand partnerships.** Beverage or hydration product tie-ins.
  - *Tradeoff:* a sponsor's products can influence goals and advice, which creates a conflict of interest.
- **Data or insurance partnerships.** Potentially high value.
  - *Tradeoff:* high privacy risk, and likely to break user trust. Flag for leadership before any exploration.

**Strategic tension to debate:** the features that drive retention (integrations, insights, adaptive goals) are also the most natural paywall. Gating them can lower retention, and free access can leave revenue unclaimed.

## 5. Retention risks and how to address them

- **Novelty decay after week two.** Address with evolving goals and new insights each week.
- **Notifications turned off.** Ask for permission at a moment of value, not at first launch. Let users tune frequency.
- **Logging fatigue.** Reduce manual entry through sync and quick add. Passive logging beats willpower.
- **Missed-goal guilt drives churn.** Use forgiveness in streaks and show trends rather than a daily pass or fail.
- **Life changes such as travel or illness.** Offer a pause mode and schedule-aware reminders.
- **Device switch or data loss.** Provide account backup and export.

## Strategic tensions to debate

1. **Friction vs accuracy.** The fewer taps we require, the less precise the logs. Decide whether accuracy or ease wins for the core user.
2. **Reminders vs notification fatigue.** Smart reminders can drive habit, but too many push users to opt out.
3. **Monetization vs core value.** Gating integrations or insights may protect revenue but can weaken retention. Gating logging is a clear no.
4. **Personalized goals vs general-wellness positioning.** Adaptive or condition-aware goals feel better to users, but they raise regulatory scope and liability. Confirm the regulatory position before building.
5. **Health-data integrations vs privacy scope.** Sync improves accuracy and stickiness, but health data brings HIPAA and GDPR obligations. Requires a privacy and security review before scoping.
6. **Social and gamification vs wellbeing risk.** Leaderboards and streaks can motivate, but they can also harm users with disordered-eating histories or increase social comparison stress. Decide whether to offer them as opt-in only.
7. **Brand partnerships vs user trust.** Sponsorship can fund the product, but it can also compromise hydration advice. Set rules on any sponsor involvement before testing.

## Discovery questions to answer

- Which of the friction points above do users name unprompted in interviews?
- Do users prefer passive logging or active logging, and how does that change with sync?
- What share of target users already use a health platform's water logging, and do they stay with it?
- Would users pay for sync or adaptive goals, and at what price?
- How do users feel about social features, and does that differ by age or gender?
- Which regulatory position do we take on goal-setting, and what does counsel say?

## Human review note

AI-generated brainstorm content needs review by the product, legal, privacy, and security owners before it informs decisions. Any health-data, regulatory, or data-partnership claim here is a hypothesis to verify, not a conclusion.
