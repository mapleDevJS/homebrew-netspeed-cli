# Contributing to the Homebrew tap

This repository distributes Netspeed CLI through Homebrew. For CLI features, measurement bugs, and general documentation, work in [the upstream repository](https://github.com/mapleDevJS/netspeed-cli).

- For a Homebrew install or upgrade problem, use the issue form. Include your OS and architecture, Homebrew version, attempted command, expected result, and the relevant error. Remove private paths, credentials, and network details before sharing logs.
- Keep changes scoped to the tap. For a version bump or a formula behavior change, start with the [upstream formula and release workflow](https://github.com/mapleDevJS/netspeed-cli/blob/main/HOMEBREW_PUBLISHING.md). Treat the published tap formula as generated; do not hand-edit release checksums.
- When testing formula changes, report the exact commit, platform, result of the install, and `netspeed-cli --version`. Distinguish a clean source build from a test of an existing installation. Do not run a live speed test as part of package acceptance.
- Keep changes in a pull request for review. A passing check is not permission to publish or deploy.

Our shared [Code of Conduct](CODE_OF_CONDUCT.md) applies here.
