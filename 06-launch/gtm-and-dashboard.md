# GTM Launch Plan, RouteLogic (B2B)

| Field | Value |
|---|---|
| Feature | One-Tap Delivery Completion |
| Goal | Engagement |
| Launch tier | M, Targeted |

## Goal & Audience
- **Goal:** Engagement, Drivers already have the app. The problem is that they bypass it for completions. Awareness isn't the gap, and nobody needs to be converted or sold anything. Success means existing drivers switch their completion behaviour from texting to tapping.
- **Target audience:** Primary: Delivery Driver
Secondary: Dispatchers

## Launch Tier
- **M, Targeted**, Reach is limited to existing drivers, so a broad campaign is unnecessary. There is no revenue forecast. The feature supports retention: four of five churning accounts cite complexity. A targeted, in-product and customer-success-led launch is enough.

## Channels
1. **Owned: In-app announcement and first-run tooltip on the driver's stop screen. It reaches every driver at the moment they complete a stop.**
2. **Owned: Customer success and account manager outreach to dispatchers and fleet managers at pilot and target accounts, including a short brief and a dispatcher note asking drivers to use the app. Dispatchers are the habit-setters for drivers.**
3. **Owned: _(not filled in)_**

## Enablement & Assets
Pilot-account reference and short quote or case from a fleet manager, used in customer webinars and renewal conversations. It builds credibility for enterprise accounts weighing complexity and churn. No paid channel is needed.

## Ownership, Budget & Timeline
- **Ownership & budget:** Product manager : Launch plan, metrics and go/no-go. 
Engineering lead: feature flag, instrumentation and rollback. 
Designer: in-app announcement and tooltip. 
CS lead: account outreach and dispatcher brief. 
Support lead: FAQ and escalation path.
- **Timeline:** Phase 1, beta (weeks 1-4): 4-week pilot at 3 accounts, baseline in weeks 1-2, enablement tested with Customer Success.
Phase 2, launch (weeks 5-8): Go/no-go review, then global release with in-app announcement, CS outreach and dispatcher brief.
Phase 3, post-launch (week 9 onward): Review at 30 and 60 days, fix the top issues, publish a customer story.

## Success Metrics
- **Metrics:** 1. Driver-originated in-app completion rate: +20 percentage points over baseline.
2. Share of active drivers who complete at least one stop with one tap each week (adoption of the new flow).
- **Bad signal to watch for:** Mis-taps and data quality: The Undo or reversal rate rises above 3%. Drivers are tapping Delivered by mistake, which threatens the delivery-status accuracy guardrail.
- **Likely post-launch decision:** Iterate. If completion is up 20 points and accuracy holds, roll out to more accounts and move to the V2 items (swipe, geofence suggestion).
