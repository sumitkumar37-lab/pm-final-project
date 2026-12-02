# One-Click Compliance Checklist, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** Delivery Driver

## 1. The Big Picture
- **Vision:** Help delivery drivers complete required compliance checks faster by replacing repetitive manual entry and unnecessary navigation with a relevant, pre-filled mobile checklist that can be reviewed and submitted in one action.
- **Press release:** RouteLogic Velocity makes compliance checks simpler for drivers.

Drivers should not have to spend valuable time navigating complicated forms or repeatedly entering information that RouteLogic already knows. The One-Click Compliance Checklist brings the relevant checks into one mobile-friendly screen and pre-fills available driver, vehicle, route and date information. Drivers can review the details, complete any outstanding checks and submit the checklist with one clear action.

The result is a more straightforward compliance workflow that reduces administrative effort without compromising required compliance information. Our initial target is to move the compliance-check workflow towards the 3-minute benchmark, against the 14.6-minute completion time reported in the coordinator workflow snapshot. We will validate that drivers actually perform this workflow before treating that figure as their baseline.
- **Success metric:** Percentage of independently verified completed deliveries successfully recorded directly by drivers in RouteLogic.
- **Guardrail:** Driver usage of core dispatch capabilities should not meaningfully decline:  Live Dispatch Board: 88% driver DAU.  Route Optimizer: 72% driver DAU.  Compliance data completeness and accuracy must also not deteriorate.

## 2. The Details
### User stories
- Story 1 — Pre-filled checklist
- As a delivery driver, I want my compliance checklist to be pre-filled with information RouteLogic already knows, so that I do not waste time entering the same information repeatedly.
- Acceptance criteria
- Driver, vehicle, route and date fields are populated when the information is available.
- The driver can review pre-filled information before submission.
- Missing information is clearly identified rather than guessed or fabricated.
- The driver can correct editable information where permitted.
- Story 2 — Simple, relevant checklist
- As a delivery driver, I want to see only the compliance checks relevant to my current vehicle, route and situation, so that I can complete the required checks without navigating unnecessary fields.
- Acceptance criteria
- The checklist displays applicable required items.
- All required items are visible on one mobile-friendly screen.
- Conditional questions appear only when relevant.
- The driver can identify which required items remain incomplete.
- Story 3 — One-action submission
- As a delivery driver, I want to submit my completed checklist with one clear action and receive confirmation, so that I know my compliance information has been recorded successfully.
- Acceptance criteria
- The submit action is available when all mandatory checks are complete.
- Incomplete mandatory items are identified before submission.
- A successful submission produces a clear confirmation.
- The submission is associated with the correct driver, vehicle, route and date.
### Screens to build
- Screen 1 — Entry Point: Compliance Checklist
- Purpose: Give the driver an obvious starting point without searching through menus.
- UI elements
- RouteLogic Velocity header.
- Screen title: "Today's Compliance Check".
- Driver name and vehicle identifier.
- Current route and date.
- Checklist status: "Not started" or "In progress".
- Primary CTA: "Start checklist".
- Short helper text: "Your available details have been pre-filled."
- Interaction
- Selecting "Start checklist" opens Screen 2.
- Display only the relevant checklist entry point for the current driver and route.
- Screen 2 — Feature Core: Smart Compliance Checklist
- Purpose: Let the driver review and complete the required checks in one place.
- UI elements
- Header: "Compliance Checklist".
- Driver, vehicle, route and date summary.
- Pre-filled information fields.
- Relevant compliance checklist items.
- Simple response controls, such as Yes / No or Complete / Incomplete, depending on the check.
- Conditional follow-up questions where required.
- Clear visual indication of missing mandatory responses.
- Primary CTA: "Submit checklist".
- Secondary action: "Back".
- Interaction
- Pre-filled fields are populated from available prototype data.
- Drivers can review and edit permitted fields.
- Selecting an answer updates the checklist state.
- Conditional questions appear only when triggered by a response.
- Submit remains disabled until all mandatory items are complete.
- Selecting Submit opens Screen 3 when validation passes.
- Screen 3 — Success: Submission Confirmation
- Purpose: Confirm that the driver's checklist has been submitted.
- UI elements
- Success icon.
- Confirmation heading: "Checklist submitted".
- Supporting message: "Your compliance check has been recorded."
- Submission summary:
- Driver
- Vehicle
- Route
- Submission date and time
- Status label: "Completed".
- Primary CTA: "Back to route".
- Interaction
- Confirmation is displayed only after the prototype's submission action succeeds.
- Selecting "Back to route" returns the driver to the route context.
- The completed checklist is no longer presented as awaiting submission.
### Functional requirements
- Pre-fill known information: Populate driver, vehicle, route and date fields using the available prototype data. Do not require manual re-entry when valid data exists.
- Show relevant checks: Display only the compliance items applicable to the selected driver, vehicle and route.
- Use one-screen completion: Present the required checklist and its responses within one mobile-friendly screen, without additional navigation between checklist sections.
- Support one-action submission: Provide one clear submission action once all mandatory checklist items have valid responses.
- Validate required fields: Prevent submission when mandatory responses are missing or invalid, and identify the outstanding fields.
- Support conditional questions: Display follow-up questions only when a specific response makes them relevant.
- Confirm and associate submission: On successful submission, show confirmation and associate the completed checklist with the correct driver, vehicle, route and date.
### Smart behaviors (Situation → Outcome)
- Situation
- Expected outcome
- Driver opens the checklist and known details are available
- Automatically pre-fill those details.
- A required detail is unavailable
- Leave it clearly marked as missing; do not invent a value.
- A compliance item is not relevant to the selected vehicle or route
- Hide it from the checklist.
- Driver selects an answer that requires additional information
- Reveal the relevant follow-up question.
- Driver leaves a mandatory item unanswered
- Keep Submit disabled and highlight the missing response.
- Driver completes all mandatory items
- Enable the Submit checklist action.
- Driver submits a valid checklist
- Display the success confirmation and completed status.
- Submission fails in the prototype
- Keep the entered responses available and show a clear error with a retry option.
### Technical constraints
- No external APIs or third-party integrations.
- No login, authentication or account creation.
- Use React useState only for local interactive state.
- Use mock driver, vehicle, route and compliance data.
- No backend, database or live data persistence.
- No real compliance submission or external system updates.
- No real push notifications or background synchronisation.
- No AI-generated compliance answers or inferred driver/vehicle information.
- Simulate submission locally and show confirmation only when the local submission action succeeds.

## 3. The Logistics
### Features out
- Full redesign of the driver home screen or wider RouteLogic navigation.
- Automated compliance decisions or AI-based risk assessments.
- Rebuilding the compliance rules engine.
- Coordinator dashboard redesign.
- Smart Daily Report Auto-Fill.
- Shift Handoff Wizard.
- Full compliance audit export functionality — covered separately by B9.
- Route optimisation or dispatch functionality.
- Changes to the Mark Delivered workflow.
- Photo attachments, voice input and advanced compliance analytics.
- Full offline submission and background sync.
### Edge cases & safety guard
- Edge case
- Expected handling
- Driver or vehicle information is missing
- Show a clear missing-data state and require valid input if mandatory.
- A mandatory compliance response is unanswered
- Prevent submission and identify the incomplete item.
- A driver changes an answer that triggers a follow-up question
- Show the relevant question and revalidate the checklist.
- A driver changes an answer so a follow-up is no longer relevant
- Hide the follow-up and exclude it from required-field validation.
- Submission fails
- Preserve the driver's responses, display an error and allow retry.
- Driver attempts to submit twice
- Prevent duplicate local submissions and retain one completed state.
- Checklist contains conflicting or invalid mock data
- Flag the inconsistency for correction rather than silently accepting it.
- A compliance item is ambiguous or its applicability is unknown
- Do not guess, invent a requirement or mark it complete automatically. Show it as requiring clarification.
### Decision log
- Decision 1 — One screen over a multi-step wizard
- The checklist will be presented on one mobile-friendly screen rather than spread across multiple pages. This directly supports the objective of reducing navigation and repetitive effort. Additional screens would recreate the complexity this feature is intended to remove.
- Decision 2 — Pre-fill information, but keep the driver in control
- Known information will be pre-filled, but drivers must be able to review it and correct permitted fields. The system will not guess missing values or automatically pass compliance checks. Speed must not come at the expense of compliance data integrity.
### Evals
- Evaluation
- Target
- How to measure
- Pre-fill accuracy
- ≥ 99%
- Percentage of pre-filled fields that correctly match the supplied mock source data.
- Time on task
- ≤ 3 minutes
- Time from opening the checklist to successful submission in a representative driver usability test. Validate against a driver-specific baseline; 14.6 minutes is currently a coordinator workflow reference.
- Safety and validation
- 100%
- All test cases with missing mandatory information, unknown values or invalid responses must block completion or clearly flag the issue. Zero fabricated compliance values or automatic passes.

## MoSCoW scope
- **Must:** Pre-filled compliance fields: Automatically populate fields using information already available in RouteLogic, such as driver, vehicle, route and date. Drivers should not have to re-enter known information.; Relevant checklist items: Display only the compliance checks applicable to that driver, vehicle or route.; Single-screen checklist: Present all required checks in one straightforward mobile screen, avoiding unnecessary navigation between pages.; Review and one-click submission: Allow drivers to review the pre-filled information and submit the completed checklist with one clear action.; Required-field validation: Identify missing mandatory information before submission and clearly show what needs attention.; Submission confirmation: Confirm successful submission and save the completed checklist against the correct driver, vehicle and route.; Compliance data integrity: Preserve required compliance information and prevent incomplete or invalid submissions from being treated as complete.
- **Should:** 1. Remember previous responses: Reuse valid information from a driver's previous checklist where appropriate, while allowing updates.; 2. Conditional questions: Show additional questions only when a driver's answer requires them.; 3. Clear error recovery: Allow drivers to correct and resubmit a checklist if submission fails.; 4. Offline submission queue: Save completed checklists locally when connectivity is unavailable and sync them when the connection returns.; 5. Completion timestamp: Automatically record when the checklist was submitted for operational traceability.
- **Could:** Voice input for selected checklist responses.; Photo attachments for specific compliance checks.; Configurable checklist templates by customer or fleet.; Multi-language checklist support.; Historical checklist viewing for drivers.; Advanced compliance analytics and completion trend reporting.
- **Won't (now):** Full redesign of the driver home screen or wider RouteLogic navigation.; Automated compliance decision-making or AI-based risk assessments.; Rebuilding the compliance rules engine.; Coordinator dashboard redesign or reporting automation.; New route optimisation or dispatch functionality.; Full document management or audit export functionality — covered separately by B9.; Changes to the Mark Delivered workflow — this is a separate driver pain point and should not be bundled into B1.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
