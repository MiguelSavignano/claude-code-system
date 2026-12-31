---
name: epic-evidence
description: Summarise what an epic has delivered as user-facing capabilities supported by dated evidence. Use when asked how an epic is going, what users can access today, or whether the closure condition is met. Invoke as /epic-evidence <epic>.
argument-hint: "<epic>"
---

# Evidence of epic delivery

Read the epic's outcome, closure condition and linked work. If the closure condition is missing,
surface the question for the owner and report what can be verified today.

1. Group work by capability in the user's terms. Put enabling changes under the capability they
   support. For each capability, record who can use it, where, and what they can do.
2. Check delivery evidence at the intended environment and audience. Start with `ci-cd` for what
   was deployed, `feature-flags` for who can access it, then use an authorised read-only smoke
   check, owner confirmation or usage evidence. Use `test-apps` and `observability` as needed.
   For a document or process, verify the agreed artifact and its availability to the audience.
3. Record each source and when it was checked. PRs and tickets help trace the work. A merge, a
   green pipeline or a closed ticket alone cannot establish user access. If adoption is part of
   the closure condition, verify adoption separately.
4. Compare the evidence with the closure condition and list remaining decisions, their owners
   where known and the next check. Return the summary as a draft. Publish it only when asked.
   Apply tracker gate policy separately from the evidence report.

| Status | Meaning |
| --- | --- |
| Available | Evidence confirms the intended audience can use the capability. |
| Partial | Some scope is delivered, or rollout is limited to part of the audience. |
| Pending | Evidence shows delivery is still outstanding or blocked. |
| Unverified | Evidence or access is insufficient to judge. Say what would verify it. |

## Output

- Epic goal, closure condition, verdict (met, unmet or unverified), and date checked.
- Table with capability, audience and location, status, evidence, and what remains.
- Decisions and gaps that affect closure. Include sources and observation dates beside claims.
