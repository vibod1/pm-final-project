# PRD & Prototype Sprint (Module 4)

## Pick & scope with MoSCoW
- **The “Now” feature I’m scoping (name + one-line core description):** B1 · One-Click Compliance Checklist — A mobile-friendly, pre-filled delivery compliance form that lets drivers complete required checks, report exceptions and confirm delivery in one simple flow, including offline use.
- **My finalized Must-Haves (after overriding the AI):** My finalized Must-Haves (after overriding the AI)
#	Final Must-Have
1	Single-screen compliance checklist – Complete all mandatory checks without navigating multiple screens.
2	Pre-filled delivery information – Automatically populate available order and delivery details.
3	Mandatory Yes/No checks – Provide a simple, structured compliance checklist.
4	Predefined exception reporting – Allow drivers to report delivery issues without calling dispatch or using WhatsApp.
5	Delivery confirmation and submission – Enable drivers to complete and submit compliance checks in one flow.
6	Offline completion and automatic sync – Allow checklist completion without internet connectivity and sync when connectivity returns.
7	Basic audit tracking – Capture driver identification and timestamps for compliance traceability.
Final decision: Keep these 7 requirements as Must-Haves. Move photo attachments, dispatch notifications and review/edit functionality to Should-Haves. Exclude AI features and advanced analytics from the first sprint.
- **What I demoted from Must → Should/Won’t, and why:** What I demoted from Must → Should/Won’t, and why
Feature	Final category	Reason for demotion
Photo attachments for delivery exceptions	Should Have	Useful supporting evidence, but not essential for completing the compliance checklist.
Automatic dispatch notifications	Should Have	Improves operational visibility, but drivers can complete the core workflow without it.
Review and edit entries before submission	Should Have	Improves usability and reduces errors, but can be added after the initial release.
Voice-to-text exception reporting	Could Have	Nice usability enhancement, not essential to solving the current problem.
AI-powered exception categorisation	Won't Have (Now)	Adds technical complexity without directly reducing compliance completion time.
Advanced compliance analytics dashboard	Won't Have (Now)	Not required to deliver the initial driver experience.
AI-based delivery recommendations	Won't Have (Now)	Outside the scope of the compliance checklist.
Route optimisation and dispatch redesign	Won't Have (Now)	Unrelated to the immediate compliance pain point.

My reasoning: I prioritised features that directly reduce the 14.6-minute compliance process and eliminate the need for multiple screens and manual workarounds. I moved features that improve convenience, visibility or analytics into later phases to keep Sprint 1 lean and achievable.

## Generate your Simplified PRD
- **One thing my PRD makes explicit that a vague brief would have missed:** Offline-first compliance completion with explicit submission states.

Your PRD makes it clear that drivers must be able to complete compliance checks even without internet connectivity, with submissions retained locally and automatically synchronised when connectivity returns.

It also requires the system to distinguish between Submitted, Pending Sync and Failed rather than simply displaying a success message.

A vague brief might have produced a basic online checklist. Your PRD forces the prototype to address a real frontline operational problem: drivers must never lose compliance records or mistake an unsynchronised delivery confirmation for a successful submission.

## Prompt-to-prototype sprint
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** The prototype revealed a gap in the offline submission logic: your PRD said drivers could complete checklists offline and that submissions would sync automatically, but it did not initially make the different submission states and failure handling explicit enough.

I had to make the workflow clearer:
1. Distinguish submission states: Submitted versus Pending Sync — completing a checklist offline does not mean it has reached the central system.
2. Handle sync failures: Keep the locally saved checklist and retry synchronisation if the connection fails.
3. Prevent duplicate submissions: Retrying must not create duplicate compliance records.
4. Clarify confirmation: Show a successful submission only when it has actually been submitted; otherwise show Pending Sync.
The key update: I made offline handling a complete workflow, not just an offline toggle. The driver must know whether the record is saved locally, successfully submitted, or awaiting synchronisation.

This strengthened the PRD's reliability and auditability requirements without expanding the feature's scope.
- **My prototype, as a link or a screenshot (publish or share from your tool; in Lovable that is Share → Share Preview, in Bolt Publish → Web. No share URL? Screenshot the working flow):** https://htmlpreview.github.io/?https://github.com/vibod1/pm-final-project/blob/main/04-roadmap/routelogic_editable_delivery_map_prototype.html
