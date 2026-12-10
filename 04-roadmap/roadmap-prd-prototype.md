# Roadmap, PRD & Prototype (Module 4)

## Your strategic anchors
- **Persona (M2), who are you solving for?:** The frontline execution user Role: A regional delivery driver responsible for completing daily delivery routes, recording proof of delivery and reporting exceptions.
- **Primary success metric (M3), your leading indicator:** Primary Success Metric (M3) – Leading Indicator

Increase the percentage of delivery confirmations and compliance checks successfully completed within RouteLogic by frontline drivers, rather than through manual workarounds.
- Baseline: 64% Driver Compliance Checklist adoption.
- Target: Increase adoption to ≥85%.
- Supporting metric: Reduce average Compliance Check completion time by at least 50%, from 14.6 minutes to ≤7 minutes.
- Behavioural outcome: Reduce daily time spent on manual workarounds from 31 minutes to less than 15 minutes.
- **Moment of misery (M2), the specific friction blocking the goal:** Moment of Misery (M2) – Specific Friction Blocking the Goal

Marking or confirming a delivery requires navigating three screens and multiple taps, even when the driver is working in challenging field conditions, such as driving in the rain with a package in one hand. When RouteLogic becomes cumbersome or crashes mid-route, drivers abandon the app and fall back on WhatsApp, phone calls, paper delivery manifests and repeated photo uploads.

Core problem: The delivery confirmation process is too slow, complicated and unreliable, preventing drivers from completing their work efficiently while keeping dispatch updated.
- **Guardrail metric (M3), what must not drop or break:** Guardrail Metric (M3) – What Must Not Drop or Break?

Maintain existing Core Dispatch performance and delivery audit accuracy while simplifying the delivery confirmation workflow.
- Core Dispatch adoption: Must not drop below 88% (current Driver DAU adoption).
- Core Dispatch CSAT: Must remain at or above 4.2/5 (current baseline 4.3/5).
- Delivery audit accuracy: Must not deteriorate.
- Compliance data completeness: Must not decrease.
- App stability: Mid-route crash rates must not increase.
In one sentence for your M3 submission:

Maintain Core Dispatch adoption (≥88%) and CSAT (≥4.2/5), while ensuring delivery audit accuracy, compliance data completeness and app stability do not deteriorate as we simplify the three-screen delivery confirmation process into a single-tap, offline-resilient workflow.

## Scan the backlog & set a human baseline
- **My instinctive “quick wins” before touching the AI (2 to 3 feature IDs + why):** My instinctive quick wins before touching AI:
1. B1 – One-Click Compliance Checklist: Simplifies the 14.6-minute compliance process into a pre-filled, one-click workflow, directly addressing Diego's biggest pain point.
2. B3 – Shift Handoff Wizard: Saves approximately 6.8 minutes per day and improves handoff completion by guiding Coordinators through the process.
3. B2 – Smart Daily Report Auto-Fill: Reduces manual reporting effort and tackles the low 18% report completion rate.
Why these three? They address existing, measurable workflow bottlenecks, deliver immediate operational value, and don't depend on introducing new AI capabilities.

My instinct: Fix the broken workflows first; add intelligence later.

## Audit, override & decide
- **Where did you override the AI? (feature + old vs. new score + why):** I would override the AI on B7 – Contextual AI ETA Display.
Feature	AI's original priority	My revised priority
B7 – Contextual AI ETA Display	Next / High	Cut / Defer

Why I overrode it:
- Current adoption is only 11%.
- It doesn't address Diego's primary pain point: the three-screen delivery confirmation and compliance process.
- B1 and B3 offer more immediate, measurable operational improvements.
- Introducing more AI before fixing basic usability risks adding complexity rather than value.
My decision: Prioritise workflow simplification over new AI capabilities. Reconsider B7 once frontline adoption and core workflow completion improve.

Note: The original numerical AI score wasn't included in the supplied feature table, so I can identify the priority override but cannot honestly provide an old-versus-new numerical score.
- **Did the AI over-value a Sales/Eng request your M2 interviews don’t support?:** Yes. B8 – Fleet Analytics Manager View is the clearest potential example.
- AI over-valuation: A Sales-driven request for an executive dashboard with drill-down capabilities.
- M2 interview evidence: Diego's biggest pain is completing delivery confirmations quickly in difficult field conditions. The interviews support frontline usability and workflow simplification, not executive dashboard investment.
- My override: Move B8 from a potentially high AI priority to Later.
- Why: It may provide management visibility, but it doesn't solve the validated frontline problem or directly improve the primary success metrics.
My takeaway: Don't let Sales visibility or stakeholder enthusiasm outweigh evidence from actual users. Prioritise validated user pain over stakeholder-driven feature requests.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Yes. The AI may have underweighted B1 – One-Click Compliance Checklist and B2 – Smart Daily Report Auto-Fill.

The M3 data strongly supports prioritising these features:
Feature	M3 evidence	My revised priority
B1 – Compliance Checklist	14.6 min vs. 3 min benchmark; Driver adoption only 64%; CSAT 2.8/5	Now
B2 – Daily Report Auto-Fill	Only 18% workflow completion; 6.7 min above benchmark	Now / Next
B3 – Shift Handoff Wizard	31% completion; 6.8 min above benchmark	Now

Why override the AI?

The funnel and cohort data reveal substantial friction in compliance, reporting and handoffs. These are measurable operational problems, not speculative opportunities.

My decision: Give evidence-backed workflow improvements more weight than attractive AI features or stakeholder-driven requests.

Principle: Follow the data, not the hype.

## Generate your interactive roadmap
- **My “Now” lane (this sprint), the 2 to 3 quick wins I’ll build first:** I will build these 3 quick wins first:
Feature	Why build it now?
B1 – One-Click Compliance Checklist	Reduce the 14.6-minute compliance process with a smart pre-filled, one-click workflow. Directly addresses Diego's biggest pain point.
B3 – Shift Handoff Wizard	Address the 31% handoff completion rate and save approximately 6.8 minutes per day.
B2 – Smart Daily Report Auto-Fill	Address the low 18% report completion rate and reduce manual reporting effort.

Why these three?
- Directly supported by M3 funnel and workflow evidence.
- Deliver measurable operational improvements.
- Reduce manual workarounds and frontline frustration.
- Can deliver value without introducing additional AI complexity.
Sprint principle: Fix compliance, handoffs and reporting first. Prove adoption and time savings before investing in more advanced AI features.
- **What I cut, and the “no” I’m protecting the scope from:** What I cut – and the "No" I'm protecting scope from
Cut / Defer: B7 – Contextual AI ETA Display
- Current adoption is only 11%.
- It doesn't address the validated frontline compliance problem.
- Adding more AI now risks increasing complexity before fixing basic usability.
Move to Later:
- B8 – Fleet Analytics Manager View: Sales-driven request without strong supporting evidence from M2 frontline interviews.
- B5 – Step Progress Indicator: Nice-to-have usability enhancement, but doesn't remove the underlying workflow bottleneck.
- B10 – In-App Coordinator Training: Improve the product workflow before investing in training around it.
The "No" I'm protecting the scope from
I'm saying NO to adding more AI capabilities, executive dashboards and secondary enhancements this sprint when frontline users still struggle with basic delivery confirmation, compliance and reporting.

My scope principle: Evidence over enthusiasm. Fix the biggest user pain first, prove measurable impact, and only then expand the product.
- **Prototype/roadmap screenshot link (paste into your deliverables):** https://htmlpreview.github.io/?https://github.com/vibod1/pm-final-project/blob/main/04-roadmap/routelogic_velocity_roadmap.html
