# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** Diego, the Delivery Driver
- **Goal, what is this user ultimately trying to achieve?:** Mark each stop delivered quickly and move on without fighting the app.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** Standing at a doorstep in the rain with a package in one hand, tapping through three screens to mark a stop delivered, so he has started texting his dispatcher instead. (UXR-01, BUG-2055)
- **External tools, the outside platforms or tools the user is forced to use:** Text messaging (SMS or a messaging app) to his dispatcher, used in place of the app's "Mark Delivered" flow. This is the only tool the research attributes to Diego (UXR-01).
- **The process, the 3 to 5 manual steps the user takes to get the job done:** The research states the behavior but not the exact sequence, so the steps below are a reasonable reconstruction, not documented fact. Worth validating in a follow-up interview.

Arrives at the doorstep and hands over or drops off the package.
Gets his phone out, often in the rain and with one hand occupied.
Skips the app's three-screen flow.
Texts the dispatcher that the stop is delivered.
Moves on to the next stop.
(Implied) The dispatcher then has to read the text and update the delivery status on the platform, or leave it unrecorded.
- **Core frustration, the exact moment the process feels most “broken”:** He's standing at a doorstep in the rain, a package in one hand, and has to tap through three screens just to mark a stop delivered. That's the point where he decides the app isn't worth it and texts his dispatcher instead.
- **The evidence, a specific quote or behavior from the research that proves this:** Corroborating evidence:

BUG-2055 (High): "Mark delivered" requires 3 taps across 3 screens, with no single-tap completion. It is described as the top frontline complaint and the driver of off-platform workarounds.
UXR-12 (focus group): All seven drivers said speed of core actions matters more than any new feature, which shows Diego's frustration isn't an outlier.

The quote supplies the scene (rain, doorstep, one hand full) and the behavior (texting instead), while the bug report confirms the cause is a real, logged product defect rather than one driver's opinion.
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** [journey-map.html](https://github.com/prdas2/pm-final-project/blob/main/02-discovery/journey-map.html)
