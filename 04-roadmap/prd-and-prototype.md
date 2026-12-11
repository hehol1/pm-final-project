## Your strategic anchors
- **Persona (M2), who are you solving for?:** A coordinator or dispatcher managing routes and monitoring drivers across a mid-size delivery fleet.
- **Primary success metric (M3), your leading indicator:** Percentage of submitted route changes visible to the assigned driver in under 15 seconds. Proposed target: at least 99% of all submitted changes, including failures; validate the threshold with users and report connected and offline cases separately.
- **Moment of misery (M2), the specific friction blocking the goal:** A dispatcher reassigns a route, but the driver doesn’t see it for 8–15 minutes and may drive the wrong way. The team relies on a WhatsApp group as “the real system.”
- **Guardrail metric (M3), what must not drop or break:** Route-change accuracy—the percentage of applied changes that match the dispatcher’s intended assignment. It must not decline as updates become faster; establish a baseline and acceptance threshold before the pilot.

## Scan the backlog & set a human baseline
- **My instinctive “quick wins” before touching the AI (2 to 3 feature IDs + why):** B1: Address the largest measured workflow time gap, the compliance-check step. This is separate from route-change delivery.

B4: simplify the tool so people want to use it

B6: notify directly when there is an update

## Audit, override & decide
- **Where did you override the AI? (feature + old vs. new score + why):** B1 — Compliance Checklist  2 → 5  It addresses the largest measured workflow time gap: 14.6 minutes versus a 3-minute benchmark.  B4 — Coordinator Dashboard  2 → 4  A simpler interface could make core work easier and encourage use.  B6 — Driver Alerts  3 → 5  Notifications could make drivers aware of route changes sooner.
- **Did the AI over-value a Sales/Eng request your M2 interviews don’t support?:** No. The AI gave the Sales-requested Fleet Analytics Manager View (B8) a Value score of 1, because it serves managers rather than the dispatcher’s core friction. None of the listed features was identified as an Engineering request.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Yes. The AI scored B1 — One-Click Compliance Checklist at 2 for Value, even though M3 shows a major coordinator bottleneck: compliance checks take 14.6 minutes versus a 3-minute benchmark, and workflow completion falls from 71% at route assignment to 48% at compliance checks.The low score was consistent with the chosen route-visibility metric, but it underweighted the broader compliance pain shown in the data.

## Generate your interactive roadmap
- **My “Now” lane (this sprint), the 2 to 3 quick wins I’ll build first:** B2: Smart Daily Report Auto-Fill
Give coordinators time back by reducing manual reporting

B6: Driver Alert Notifications
Bring route changes to drivers' attention sooner, helping teams coordinate with greater confidence.
- **What I cut, and the “no” I’m protecting the scope from:** B3, B7, B8, B9, and B10 are cut from this roadmap; B5 is in Later. These decisions protect the four-week pilot from additional handoff, navigation, AI prediction, manager analytics, export, and training work. Any legal requirement for B9 needs separate assessment.
- **Prototype/roadmap screenshot link (paste into your deliverables):** https://github.com/hehol1/pm-final-project/blob/main/04-roadmap/velocity-roadmap.html

## Driver alert prototype
- **Now feature:** B6 Driver Alert Notifications, helping drivers notice route changes and access their correct current assignment.
- **Core requirement:** An alert alone is not delivery; surface pending or failed changes and do not present a stale route as current. Investigate the synchronization delay as a dependency of the route-visibility target.
- **Prototype:** [Driver alert prototype](driver-alert-prototype.html). Driver confirmation and coordinator status are simulated; no real notifications or route changes are sent.
- **Validation:** Test the proposed under-15-second target with dispatchers and drivers. The prototype does not establish production delivery speed.
