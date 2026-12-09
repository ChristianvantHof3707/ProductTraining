# Feature Roadmap, Module 4 · RouteLogic Velocity

**Team:** 2 engineers + 1 designer + 1 CS lead

## Strategic anchors
- **Persona:** regional delivery driver responsible for completing dozens of time-sensitive residential and commercial stops per day under unpredictable physical and weather conditions
- **Primary metric:** Doorstep Confirmation Time (specifically, the average time to complete the “Compliance Checks” / delivery confirmation step, targeting a reduction from 14.6 minutes to under 3 minutes)
- **Moment of misery:** tanding on a customer’s doorstep in the pouring rain, holding a heavy package in one hand, and being forced to tap through three separate, slow-loading screens just to mark a single stop as delivered—ultimately giving up and texting his dispatcher instead
- **Guardrail:** Downstream proof-of-delivery (POD) photo upload success rate (ensuring photo upload failures remain below 5% to protect data integrity and compliance reporting for our C-suite buyer)

## Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| B1 One-Click Compliance Checklist | 5 | 3 | Major Project | Next | Biggest contributor to the primary success metric |
| B2 Smart Daily Report Auto-Fill | 3 | 4 | Time Sinker | Cut | Unclear who benefits from this. |
| B3 Shift Handoff Wizard | 5 | 4 | Major Project | Next | Second biggest contributor to the primary success metric |
| B4 Mobile-First Coordinator Dashboard | 5 | 5 | Major Project | Later | Good improvement but the foundations must be in place first. |
| B5 Step Progress Indicator | 3 | 2 | Fill-In | Later | Likely low effort, but unclear to what extent this will contribute to the key metric. |
| B6 Driver Alert Notifications | 5 | 3 | Major Project | Next | Unclear how much effort this is without having a good understanding of required changes to underlying infra. |
| B7 Contextual AI ETA Display | 5 | 2 | Quick Win | Now | If low effort then that will help dispatchers being better at  live tracking/rerouting |
| B8 Fleet Analytics Manager View | 3 | 3 | Time Sinker | Cut | Unclear if current reporting suite is insufficient. |
| B9 Compliance Audit Trail Export | 3 | 1 | Fill-In | Now | Should be an easy fix but unclear how it contributes to the overall goals |
| B10 In-App Coordinator Training | 4 | 4 | Major Project | Next | Will elevate the usage of certain functions. |

## Roadmap
### NOW, Pilot (4 weeks, 3 accounts)
- **B7 Contextual AI ETA Display**, If low effort then that will help dispatchers being better at  live tracking/rerouting
- **B9 Compliance Audit Trail Export**, Should be an easy fix but unclear how it contributes to the overall goals

### NEXT, GA Release (weeks 5-8)
- **B1 One-Click Compliance Checklist**, Biggest contributor to the primary success metric
- **B3 Shift Handoff Wizard**, Second biggest contributor to the primary success metric
- **B6 Driver Alert Notifications**, Unclear how much effort this is without having a good understanding of required changes to underlying infra.
- **B10 In-App Coordinator Training**, Will elevate the usage of certain functions.

### LATER, backlog
- **B4 Mobile-First Coordinator Dashboard**, Good improvement but the foundations must be in place first.
- **B5 Step Progress Indicator**, Likely low effort, but unclear to what extent this will contribute to the key metric.

### ✂ Cut List
- **B2 Smart Daily Report Auto-Fill**, Unclear who benefits from this.
- **B8 Fleet Analytics Manager View**, Unclear if current reporting suite is insufficient.

![Screenshot of the roadmap](roadmap.png)
