---
name: release-version
description: Choose and track the next claude-code-system plugin version. Use when preparing or verifying a release of this repository. Invoke as /release-version.
disable-model-invocation: true
---

# Version a repository change

`.claude-plugin/plugin.json` owns the version. The marketplace reads it from the plugin
manifest. Every change integrated into `main` gets its own version and release.

1. Read the version from the latest upstream `main`. Choose the next SemVer version:
   patch for fixes, maintenance and documentation, minor for additive capabilities, major
   for incompatible changes to the supported interface.
2. Update the manifest in the same PR as the change. Check `git diff --check` and run
   `claude plugin validate . --strict`. When another release lands first, update the base and
   recompute the version before merging.
3. After merge, the release workflow tags the exact main commit as `v<version>` with an annotated
   tag and publishes GitHub release notes. Verify the SHA and release URL. If publishing fails,
   inspect the run and rerun it after resolving the cause. A tag at another SHA requires
   investigation; use a new version for a corrective release.
