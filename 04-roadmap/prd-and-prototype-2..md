# One-Tap Delivery Completion, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** Delivery Driver

## 1. The Big Picture
- **Vision:** Make marking a delivery complete the fastest action in RouteLogic, so drivers never need to text a dispatcher to say they're done.
- **Press release:** Delivery drivers told us marking a stop delivered meant three taps across three screens, often in the rain with a package in one hand (UXR-01, BUG-2055). Some drivers gave up on RouteLogic and texted dispatchers instead. Today we're launching One-Tap Delivery Completion. One large button on the active stop screen records the delivery and confirms it instantly.

  In the 4-week pilot with 3 accounts, dispatchers see completions that come from the driver in RouteLogic, not from a text message. Required proof-of-delivery steps stay in place, and the Live Dispatch Board (88% driver DAU) and Route Optimizer (72%) are untouched.
- **Success metric:** Driver-originated in-app delivery completion rate. This is the share of independently verified completed deliveries that the driver records in RouteLogic. Target is +20 percentage points over a baseline measured in weeks 1-2.
- **Guardrail:** Delivery-status accuracy (the share of in-app completions not reversed or disputed) stays within 2 percentage points of the pre-pilot baseline. Core dispatch usage (Live Dispatch Board 88%, Route Optimizer 72%) is monitored as a health check.

## 2. The Details
### User stories
1. As a delivery driver, I want to mark a stop delivered with one tap so that I can finish in seconds, even with one hand free.
   - Acceptance: The button is visible on the active stop screen without scrolling or navigation. Completion takes 1 tap on non-POD stops. Median time to complete is under 3 seconds, against a three-screen baseline.
2. As a delivery driver, I want clear confirmation that the delivery is saved so that I don't text my dispatcher "just in case".
   - Acceptance: Confirmation shows within 1 second of the tap. It shows stop name, time and "Saved". The next stop is one tap away.
3. As a fleet dispatcher, I want completions to come from the driver in the app so that I can trust the status without calling or checking WhatsApp.
   - Acceptance: Each completion carries the driver ID, a timestamp and a "driver-originated" flag. Dispatcher edits are flagged separately.

### Screens to build
1. **Entry: Active Stop**
   - Stop name and address, and stop number such as "4 of 22".
   - A full-width Mark Delivered button at the bottom, in thumb reach, at least 64 px tall.
   - Secondary links for Navigate and Can't Deliver. They stay small so they aren't tapped by mistake.
2. **Core: Completion Action**
   - The single Mark Delivered tap, with button pressed state.
   - For stops where POD is mandatory: an inline photo capture or signature panel opens directly, and completion follows capture.
   - A 5-second Undo bar, shown after the tap.
3. **Success: Confirmation**
   - A green check, "Delivered" and the timestamp.
   - A "Saved" state, or "Saved, will sync" when offline.
   - Undo, counting down.
   - A Next Stop button and a progress count such as "5 of 22".

### Functional requirements
1. Mark Delivered is 1 tap from the Active Stop screen, with no screen in between.
2. Non-POD stops complete in a single tap. POD stops need one capture step and nothing more.
3. Confirmation appears within 1 second of the final action.
4. Every completion stores driver ID, stop ID, timestamp and origin = "driver".
5. The button is disabled right after a tap, preventing duplicates.
6. Status reaches the dispatcher view through the existing sync path, with no new sync mechanism.
7. The button is at least 64 px tall and 90% of screen width.
8. Taps, time to complete and completions per driver are logged.

### Smart behaviors (Situation → Outcome)
| Situation | Expected outcome |
|---|---|
| Driver taps Mark Delivered on a non-POD stop | Stop is marked delivered, confirmation is shown, and a 5-second Undo bar appears. |
| Stop requires proof of delivery | The tap opens capture. The delivery is saved only after capture succeeds. |
| Driver taps twice quickly | The second tap is ignored and one record is saved. |
| Driver taps Undo within 5 seconds | Status reverts to pending and the undo is logged. |
| No signal at tap time | Show "Saved, will sync", retry automatically, and show a failed state if it can't sync. |
| Stop is already completed | Button shows "Delivered" and is disabled. |
| Driver taps Can't Deliver | Keep today's failed-delivery behaviour. Do not mark delivered. |

### Technical constraints (what not to build)
- No external APIs or third-party integrations.
- No login, authentication or account creation.
- Use React useState only for local interactive state.
- Use mock driver, route and stop data.
- No backend, database or persistence. Simulate sync and offline states locally.
- No maps, geolocation or camera hardware. POD capture is a simulated placeholder.
- No auto-complete and no AI-inferred delivery status.
- No new design system. Reuse existing RouteLogic components and tokens.

## 3. The Logistics
### Features out
- Compliance checklist (B1), daily report auto-fill and shift handoff changes.
- Dispatcher or coordinator dashboard redesign.
- Fixing the 20-60 min sync lag (BUG-2072), a separate backend fix.
- Photo upload reliability rework (BUG-2061), beyond not breaking it.
- Route-change notifications (B6), whole-route offline mode and crash fixes.
- Weakening any required proof-of-delivery control.
- Failed-delivery or exception flows, which keep today's behaviour.

### Edge cases & safety guard
| Edge case | Expected handling |
|---|---|
| Mis-tap on the wrong stop | Show stop name and address on the confirmation. The 5-second Undo reverts the status and the revert is logged for accuracy audits. |
| POD capture fails | Stay on the capture panel with a retry. Do not record the delivery as complete. |
| Offline at tap time | Queue the completion and show "Saved, will sync". Never show a plain "Delivered" that isn't saved. |
| Sync fails after retries | Show a clear failed state and keep the driver's tap. Do not lose it silently. |
| Double tap | Ignore the second tap. Retain one completed state. |
| Stop already completed | Disable the button and show "Delivered". |
| **Safety guard** | The button never completes a stop on its own. There is no auto-complete and no AI inference. A completion needs an explicit driver tap, and POD-mandatory stops cannot complete without POD. |

### Decision log
- **Decision 1: Undo is built into the prototype, even though it is a Should.** It protects the delivery-status accuracy guardrail at low effort. It also replaces a confirmation dialog, which would add a tap and bring the three-screen friction back.
- **Decision 2: No geofence or auto-complete in V1.** It adds location permissions, error cases and a safety risk of false "delivered" statuses. It would also hide whether the simpler tap changes driver behaviour.

### Evals
| Evaluation | Target | How to measure |
|---|---|---|
| Time on task | Median under 3 seconds, 1 tap on non-POD stops | Tap-to-confirmation time from event logs and a prototype usability test, against the three-screen baseline. |
| Accuracy | Undo or revert rate under 3% of completions, and delivery-status accuracy within 2 points of baseline | Reversed or disputed completions divided by in-app completions during the pilot. |
| Adoption and safety | Driver-originated completion rate up 20 percentage points, zero completions on POD-mandatory stops without POD, no drop in Live Dispatch Board or Route Optimizer usage | Pilot metrics across 3 accounts, plus test cases for POD-mandatory stops. |

*Assumptions to confirm: the 3-second, 3% and 64 px targets are proposals, not measured numbers. Confirm with engineering that the existing sync carries status fast enough for the pilot.*

## MoSCoW scope
- **Must:**
  - A prominent "Mark Delivered" button on the active stop screen, one tap with no extra navigation.
  - Each completion is stored as driver-originated, with timestamp and driver ID. Dispatcher edits are flagged separately, so the metric stays clean.
  - Instant on-screen confirmation, so the driver trusts the tap worked and doesn't text "just in case".
  - Status reaches the dispatcher view through the existing sync path. No new sync work.
  - Existing proof-of-delivery rules stay intact. Where POD is mandatory, the tap leads straight into capture.
  - Event instrumentation for taps, time to complete and completions per driver.
- **Should:**
  - Undo for 5-10 seconds after the tap, to protect the delivery-status accuracy guardrail.
  - Local queue with retry on weak signal, showing "saved, will sync".
  - Large tap target and glove or rain-friendly layout.
  - Per-account pilot feature flag with a rollback switch.
- **Could:**
  - Swipe-to-complete from the stop list.
  - Haptic or sound feedback.
  - Geofence "arrived, mark delivered?" suggestion.
  - Batch-complete multiple stops at one address.
  - Driver "completed today" summary.
- **Won't (now):**
  - Compliance checklist (B1), daily report auto-fill, shift handoff.
  - Dispatcher or coordinator dashboard redesign.
  - Fixing the 20-60 min sync lag (BUG-2072).
  - Photo upload reliability rework (BUG-2061), beyond not breaking it.
  - Route-change notifications (B6), whole-route offline mode, crash fixes.
  - Weakening any required POD control.
  - Failed-delivery or exception flows. They keep today's behaviour.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
