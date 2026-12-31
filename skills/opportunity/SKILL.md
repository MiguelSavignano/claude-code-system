---
name: opportunity
description: Assess whether a recurring user problem merits discovery and draft a sourced opportunity brief. Use when requests point to a broader problem, or before committing to an epic with uncertain value. Invoke as /opportunity <problem or sources>.
argument-hint: "<problem or sources>"
---

# Assess a product opportunity

Start with what the user is trying to do. Read the supplied evidence and use connected sources
when available. Cite who reported each scenario and when. Distinguish observed impact, reported
impact and hypotheses. State the estimate basis for numbers and leave unknowns explicit.

Look for a recognisable audience, concrete examples of the same friction, and a material
consequence for time, cost, quality or risk. Ask how often it happens, what people do today,
and how they would recognise improvement. A single high-impact event can justify discovery
if the impact is documented and the unresolved problem is likely to recur.

Recommend one outcome:

- **Explore.** The evidence supports a meaningful problem. Name the question discovery should
  answer and suggest the smallest way to test it.
- **Handle as a work item.** The scope is already bounded, or the request is a known defect or
  enabling task. Describe it so it can be routed with `task-tracker`.
- **Gather evidence.** Name the missing scenario, source or owner and the decision it blocks.

## Brief

Write the audience and goal, scenarios with sources, current workaround, impact and confidence,
and the desired outcome. Close with the recommendation, a question or next check, and the
owner when known. Keep suggested implementations as hypotheses for later discussion. Draft
the brief and seek explicit direction before publishing or creating tracker items.
