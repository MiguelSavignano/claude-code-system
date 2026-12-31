# claude-code-system

Skills and agents for Claude Code that encode how a web team works with AI: from refining a
ticket to shipping, observing and operating the change in production.

[![Claude Code takes a Jira ticket through implementation and testing, then checks each acceptance criterion before returning evidence to the ticket.](docs/images/ai-engineering-workflow.png)](https://miguelsavignano.wordpress.com/2026/10/24/building-my-own-ai-engineering-environment/)

The diagram comes from [Building My Own AI Engineering Environment](https://miguelsavignano.wordpress.com/2026/10/24/building-my-own-ai-engineering-environment/).
To design a first workflow, copy or symlink just the `skills/first-system` folder into your
project's `.claude/skills/` or your personal `~/.claude/skills/`. Run `/first-system` in Claude
Code to get a shortlist of skills to install and the MCP connection your workflow needs.

They are **company-agnostic**. Organization-specific facts (repo names, clusters, namespaces, tracker
project, design-system links, which app uses which secret store) are left as placeholders or
"Fill this in for your organization" tables. Fill them in your own fork, or better, keep them in your
team wiki and let the skills read them from there.

## Install

In Claude Code, add the GitHub marketplace and install the plugin:

```text
/plugin marketplace add MiguelSavignano/claude-code-system
/plugin install engineering-system@claude-code-system
```

Run `/reload-plugins` if prompted. Try `/engineering-system:opportunity <problem>` or
`/engineering-system:epic-evidence <epic>`. To use the Product Owner, ask Claude Code to use
the `engineering-system:product-owner` agent to draft or review an epic.

To update, run `/plugin marketplace update claude-code-system` followed by
`/plugin update engineering-system@claude-code-system`. To pin a release when adding the
marketplace, use `MiguelSavignano/claude-code-system#v0.1.0`.

### Install individual skills

Individual skills also use the GitHub-based installation pattern from
[docs-ingestion](https://github.com/devmasx/docs-ingestion):

```sh
npx skills add https://github.com/MiguelSavignano/claude-code-system --skill opportunity --skill epic-evidence
```

The native plugin includes the agents and the full skill set. The selective installer
copies the skills you name. Install companion skills as needed or use the native plugin
for the full workflow.

## Placeholders

| Placeholder | Meaning |
|---|---|
| `<org>` | Your GitHub / tracker organization |
| `<app>` | An application / repository; `api`, `web`, `worker` are example apps |
| `<reference-app>` | The repo your team treats as the model for conventions |
| `PROJ`, `PROJ-123` | Your tracker project and ticket keys (`#123` on GitHub) |
| `<cluster>` | Your Kubernetes cluster / kube-context |
| `<app>-<env>` | Namespace convention (`staging`, `production`) |

## Skills

**Product**

| Skill | What it covers |
|---|---|
| `/opportunity` | Decide whether a user problem merits discovery and write a sourced brief |
| `/epic-evidence` | Verify which capabilities an epic has delivered and assess its closure condition |

The tables use short skill names. In the native plugin, prepend `/engineering-system:`
to the name, as in `/engineering-system:opportunity`.

**Ticket lifecycle**

| Skill | What it covers |
|---|---|
| `/ticket-lifecycle` | The overall model: the ticket is the state, four checkpoints, who can pass each one |
| `/task-tracker` | Project, ticket hierarchy, epics, board states, discarding a ticket — for Jira, GitHub Projects, Asana or any tracker |
| `/refinement-context` | Where to find a ticket's context and how to write it down |
| `/acceptance-criteria` | Writing testable acceptance criteria and output artifacts |
| `/definition-of-ready` | Pass/fail check before a ticket moves to Refined |
| `/gate-policies` | Checkpoint policies as ticket labels (feature flag, QA, design, rollout) |

**Building and shipping**

| Skill | What it covers |
|---|---|
| `/gitflow` | Short-lived branches, conventional commits, squash merge, one subtask = one PR |
| `/pull-request` | Opening a PR with the team template and the ticket key linked |
| `/ci-cd` | What runs on the PR and how each app deploys |
| `/feature-flags` | Shipping unfinished work safely behind a flag |
| `/rollout-plan` | Sequencing breaking or destructive changes |
| `/app-design` | Screen designs with design systems and per-repo canvases |

**Configuration and operations**

| Skill | What it covers |
|---|---|
| `/secret-or-setting` | Decide whether a config value is a secret, a setting or a runtime switch |
| `/credentials` | Read and write secrets per store (sops, Rails credentials, GitHub secrets) |
| `/observability` | JSON logs in Loki, OpenTelemetry traces in Tempo, log contracts |
| `/grafana-dashboards` | Which panels to build from an app's log events, and their LogQL |
| `/kubectl` | Inspect and operate an app's namespace safely (staging default, production confirmed) |
| `/test-apps` | Smoke-test a UI or API against staging or local |

**Meta**

| Skill | What it covers |
|---|---|
| `/first-system` | Choose which skills to install or skip and which MCP connection you need for your first Claude Code workflow |
| `/skill-design` | How to write or review a skill in this repo |
| `/repository-git` | Branch, commit and PR conventions for contributors to this repository |
| `/release-version` | Choose the next plugin version and verify its release |

See [`docs/skill-design.md`](docs/skill-design.md) for how the skills fit together.

## Agents

| Agent | What it does |
|---|---|
| `architect` | Senior architect and reviewer: designs implementations and stops technical debt from spreading |
| `product-owner` | Drafts and reviews epics, stories and discovery questions as checkable product outcomes |

## Releases

Read the [release notes](https://github.com/MiguelSavignano/claude-code-system/releases)
for each version. Every PR increments the version in `.claude-plugin/plugin.json`.
Once the change lands on `main`, GitHub Actions creates its annotated `v<version>` tag and
publishes the release notes. See [contributor instructions](AGENTS.md).
