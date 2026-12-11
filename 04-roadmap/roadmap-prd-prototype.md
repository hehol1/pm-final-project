# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## High-level product roadmap

**RouteLogic Velocity:** Help fleet coordinators share correct route changes promptly and reduce reliance on external workarounds. The proposed pilot target is to make at least 99% of submitted route changes visible to the assigned driver in under 15 seconds, without reducing assignment accuracy. The threshold is not user-validated.

- **Now — four-week pilot, three accounts:** B2 Smart Daily Report Auto-Fill and B6 Driver Alert Notifications. B2 addresses reporting time separately; B6 supports driver awareness but does not by itself fix route synchronization.
- **Next — planned weeks 5–8:** B1 One-Click Compliance Checklist and B4 Mobile-First Coordinator Dashboard, subject to pilot results and capacity.
- **Later:** B5 Step Progress Indicator.
- **Cut from this roadmap:** B3 Shift Handoff Wizard, B7 Contextual AI ETA Display, B8 Fleet Analytics Manager View, B9 Compliance Audit Trail Export, and B10 In-App Coordinator Training. Assess any legal obligations for B9 separately.

[Interactive roadmap](velocity-roadmap.html)

## PRD snippets

**B6 Driver Alert Notifications:** Notify the assigned driver of a route change and make the correct current route available. Distinguish pending, failed, delivered, and driver-confirmed states; never present a stale route as current. Investigate and address synchronization delays as a dependency of the route-visibility target.

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

[Driver alert prototype](driver-alert-prototype.html) — a simulation of coordinator reassignment, driver alerts and confirmation, not a production synchronization implementation.
