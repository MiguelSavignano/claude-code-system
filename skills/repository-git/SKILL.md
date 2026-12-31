---
name: repository-git
description: Git conventions for maintaining the claude-code-system source repository. Use when preparing commits or pull requests in this repository. Invoke as /repository-git.
disable-model-invocation: true
---

# Maintain the repository history

These rules apply to the source repository of this plugin. Check the Git root, branch,
upstream and working tree before changing anything. Use the upstream default branch
(`main` in the canonical repository) as the base for independent changes. Preserve other
branches and existing work. Reuse `gitflow` and `pull-request` for branch and PR conventions.

- Keep one coherent change per PR. Stage the reviewed paths explicitly and use a descriptive
  Conventional Commit title for the PR, for example `feat(product): add epic evidence`.
- In the PR body, describe the user-facing result and verification, with links to related
  issues when there are any. Prepare the version with `release-version` in the same PR.
- Integrate through a squash merge after checks pass so one change maps to one main commit.
  Refresh the version against main if another PR lands first.
- Check the release workflow and report the resulting tag, commit and release URL. Keep
  published tags immutable. Fix errors with another PR and version.
