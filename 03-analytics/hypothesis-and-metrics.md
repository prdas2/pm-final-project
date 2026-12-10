# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** Diego, the Delivery Driver
- **Goal , what this user is ultimately trying to achieve:** Mark each stop delivered quickly and move on without fighting the app.
- **Friction / moment of misery , the specific pain blocking their goal:** Standing at a doorstep in the rain with a package in one hand, tapping through three screens to mark a stop delivered, so he has started texting his dispatcher instead. (UXR-01, BUG-2055)
- **Current workaround , the external tool or manual process they rely on (M2):** Text messaging (SMS or a messaging app) to his dispatcher, used in place of the app's "Mark Delivered" flow. This is the only tool the research attributes to Diego (UXR-01).
- **Problem Hook , your one-sentence framing of the business crisis (M1):** We must address declining adoption, customer dissatisfaction and potential revenue loss at RouteLogic by simplifying the app experience, enabling fleet coordinators and drivers to complete essential tasks efficiently without relying on time-consuming workarounds
- **Value Proposition , the outcome your initiative promised to deliver (M1):** For fleet coordinators and enterprise logistics teams, we will deliver a simpler, faster and more intuitive logistics platform that enables them to manage daily operations efficiently while retaining access to advanced enterprise capabilities, because declining frontline adoption and the threat of losing major customers to simpler competitors make it critical to restore operational efficiency now.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** _(not filled in)_
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** _(not filled in)_
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** _(not filled in)_
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** My persona is the driver and I miss the tools used by him. However the Shift Scheduling module shows 15 % which is very low and drivers need to interact with it even if coordinators fill in the data
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** The complete shift handoff shows 31% and then the compliance check has a massive drop from 71% to48%.
The driver finds it quite tedious to spend the time in the app to log compliance check and then complete shift handoff. It is easier and saves time to do this over whatsapp communication.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** There is weak compliance, critical scheduling , reporting and AI predictions

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** Standing at a doorstep in the rain with a package in one hand, tapping through three screens to mark a stop delivered, so he has started texting his dispatcher instead. (UXR-01, BUG-2055)
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** Accounts citing complexity as churn reason	4 of 5	1 of 8
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** Drivers like Diego
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** Single tap mark delivered
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** From: Drivers skip the app for core actions and fall back on texting dispatchers, paper manifests, and screenshots.
To: Drivers complete the core loop (start route, mark delivered, confirm) inside RouteLogic, because it's now the fastest option.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** In-app completion rate: the percentage of stops that are marked delivered in RouteLogic by the driver, out of all stops completed.

Formula: stops marked delivered by the driver in-app ÷ total stops completed (in-app plus those logged by a dispatcher on the driver's behalf)
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Crash rate / crash-free sessions
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** Decision	Condition
Scale	Primary metric meets or beats the target (e.g., the 20% lift in your hypothesis) and no guardrail breached
Pivot	Primary metric moves some (e.g., half the target) but stalls, or drivers still use workarounds. This suggests the one-tap flow helped but another cause is at play, such as offline failure, sync lag, or upload failures
Kill	Little or no movement in the primary metric after week 6 and qualitative follow-ups show drivers still avoid the app for other reasons
Stop immediately	Any guardrail breach beyond its pre-set limit (e.g., crash rate rises, photo upload success falls), regardless of the primary metric
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** ased on driver interviews (UXR-01, UXR-11, UXR-12) and bug data (BUG-2055, BUG-2079), I believe that replacing the three-tap, three-screen "Mark Delivered" flow with a single-tap action on the stop screen for frontline delivery drivers like Diego will result in drivers logging deliveries in the app instead of texting dispatchers or using other workarounds, as measured by a 20% increase in the share of stops marked delivered in-app, with a 50% drop in median time to complete a stop. I will protect crash rate (no increase) and proof-of-delivery photo upload success (no decrease from the ~65% baseline) and will make a go/no-go decision after six weeks of post-release data, covering at least [N] active drivers.
