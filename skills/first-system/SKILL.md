---
name: first-system
description: >-
  Design a first Claude Code workflow around one recurring task. Ask a few questions about the
  user's needs, tools, working preferences and desired autonomy. Recommend which skills from this
  repo to install for the pilot and which to skip. Identify any missing MCP capability and how
  to verify the pilot.
  Use when someone wants to build their first Claude Code system or decide where Claude Code and MCP
  could help most. Invoke as /first-system.
---

# Design your first Claude Code system

Agree on one recurring workflow that Claude can run with a clear input, an observable result
and an explicit point for human judgment.

## Ask at most four questions

Ask them together and skip any the user has already answered.

1. What recurring job would you most like Claude Code to help with? Walk through one recent example
   and point out where you spent time or had to correct a mistake.
2. Which systems hold the input and the result (repo, issue tracker, docs, CI or another service)?
3. What do you prefer Claude to do on its own, and where do you want to review or approve its work?
4. Which MCP servers can Claude Code already use in this project, and is there room to develop
   and maintain a small integration if a capability is missing?

## Choose which skills to install

Use the repository's README as the catalog. Read a candidate's `SKILL.md` before recommending
it. If the catalog is unavailable locally, consult the
[public repository](https://github.com/MiguelSavignano/claude-code-system). Check which skills
the user already has. Reuse those when they cover a pilot step.

Put a skill in **Install now** only if you can name the exact step where the pilot uses it.
Give its name, source folder and the project or personal install destination from the README.
Include only dependencies the selected steps actually need. An empty install list is fine
when the user already has what they need.

Put close candidates in **Later** with an observable trigger for adding them. Group unrelated
skills in **Skip for this workflow** with a short reason. For example, a pilot that only
drafts acceptance criteria can skip deployment, operations and credentials skills.
Keep the recommendation scoped to the pilot even if the user may expand it later.

## Choose the capability the workflow needs

Use the tools visible in the session and Claude Code's `/mcp` status if available. If this
session cannot inspect the user's setup, ask for server names and connection status. Record
what each relevant server can actually do for this workflow and what still needs checking.

Start with the handoff the user repeats most. MCP (Model Context Protocol) can give Claude
typed tools to read authoritative data, perform an allowed action or verify its result. This
can reduce copying errors and let Claude complete more of the workflow without handoffs.
Reuse a trusted connector when it exposes the operation you need. If the operation is
specific to your team, scope a custom MCP server as extra development: name the underlying
API, one narrow tool with explicit inputs and outputs, and who will own authentication,
tests and maintenance. Start with read-only access where that is enough. For writes,
specify the approval point, how to verify the result and how a retry avoids duplicates.
If the tool is unavailable, unauthenticated or returns an ambiguous result, record the
blocker and preserve the handoff for a person.

Source for checking server status and connecting a server:
[Claude Code MCP docs](https://code.claude.com/docs/en/mcp). Checked 2026-12-31.

## Return a one-page design

- **Pilot:** one recurring task, its trigger and an example input.
- **Workflow:** who does what, where the output goes and when a person takes over.
- **Skills:** what to reuse, install now, defer and skip. Give exact install paths for the
  shortlist so the user can copy just those skill folders.
- **MCP:** existing capabilities, the first connection worth testing and any custom development
  it needs. Say if the pilot can already run with current tools.
- **First run:** how to verify success on one representative example and what evidence to keep.

Example: the user chooses ticket refinement and wants to approve anything written to the
tracker. Claude reads one issue and its linked context through the tracker MCP, drafts
acceptance criteria in chat and cites the sources. If neither skill is installed, copy
`skills/refinement-context` and `skills/acceptance-criteria` into the project's
`.claude/skills/` directory. Defer `/definition-of-ready` until the user wants a formal
readiness check. Skip operations and delivery skills. The pilot passes when the user can
check each criterion against the ticket and identify every decision still open.
