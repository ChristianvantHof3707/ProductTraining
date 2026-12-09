# A/B Experiment Brief, RouteLogic (B2B)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | One-Click Compliance Checklist |
| Persona | A regional delivery driver responsible for completing dozens of time-sensitive residential and commercial stops per day under unpredictable physical and weather conditions |
| Expected outcome | 80% reduction in average completion time (from 14.6 minutes to under 3 minutes) and a 42-percentage-point increase in step retention (from 48% to 90%) |
| Primary success metric | time to complete the compliance step |
| Baseline rate | There's only a 48% retention in the Compliance Checks step. The time to complete this is 14.6 mins, +11.6 min compared to the benchmark |
| Guardrail metric | Later steps in the process must not take longer. |
| Guardrail boundary | proof-of-delivery photo upload success rate must not drop |
| Second guardrail | · |
| Minimum Detectable Effect | -75% |
| Sample size per arm | 50 / arm |
| Traffic split | 50 / 50 |
| Test duration | 14 days |
| Significance threshold | 0.05 |

## Control vs. Variant
- **Control (A):** tanding on a customer’s doorstep in the pouring rain, holding a heavy package in one hand, and being forced to tap through three separate, slow-loading screens just to mark a single stop as delivered—ultimately giving up and texting his dispatcher instead. There's only a 48% retention in the Compliance Checks step. The time to complete this is 14.6 mins, +11.6 min compared to the benchmark
- **Variant (B):** FR-1 (Offline Caching): The app must write status updates to local cache in under 500ms and display a success state immediately, completely bypassing server network handshakes 3.

FR-2 (Background Photo Queue): Captured POD photos must be stored locally and queued in a background thread that retries upload every 60 seconds until a success confirmation is received from the server 3.

FR-3 (Zero-Touch Compliance): The app must automatically match the driver’s current GPS coordinates with the scheduled stop’s coordinates to pre-validate the “Location Verified” compliance field 3.

FR-4 (Lockscreen Access): The “Mark Delivered” lockscreen action must launch the camera capture interface directly over the lockscreen without requiring device authentication 3.

FR-5 (Local Database Backup): All queued transactions must persist in local storage across device reboots or application crashes, preventing any data loss (BUG-2031) 3.

FR-6 (Silent Failure Handling): If a photo upload fails due to weak signal (BUG-2061), the app must not display an error popup to the driver; it must silently retry in the background 3.
- **Held constant (isolation check):** Users, average length of routes

## Hypothesis
> I believe that One-Click Compliance Checklist for A regional delivery driver responsible for completing dozens of time-sensitive residential and commercial stops per day under unpredictable physical and weather conditions will result in 80% reduction in average completion time (from 14.6 minutes to under 3 minutes) and a 42-percentage-point increase in step retention (from 48% to 90%), as measured by a -75% change in time to complete the compliance step within 14 days. We will protect Later steps in the process must not take longer. throughout the test.

## Shipping criteria
> We will **ship** if time to complete the compliance step improves by ≥ -75% at 0.05 and Later steps in the process must not take longer. does not reach proof-of-delivery photo upload success rate must not drop after 14 days.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 14 days, no results reviewed before this date.
